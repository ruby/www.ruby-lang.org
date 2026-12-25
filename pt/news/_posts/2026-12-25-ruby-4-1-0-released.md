---
layout: news_post
title: "Ruby 4.1.0 Lançado"
author: "naruse"
translator: "João Gilberto Saraiva"
date: 2026-12-25 00:00:00 +0000
lang: pt
---

{% assign release = site.data.releases | where: "version", "4.1.0" | first %}
Estamos felizes em anunciar o lançamento do Ruby {{ release.version }}. O Ruby 4.1 deixa o ZJIT mais rápido, reduz o uso de memória, oferece suporte a criptografia pós-quântica no OpenSSL e no RubyGems, executa a coleta de lixo separadamente em cada Ractor, leva o YJIT e binários oficiais ao Windows e traz muitas outras melhorias.

## ZJIT mais rápido

O ZJIT é um compilador just-in-time (JIT) introduzido no Ruby 4.0 como a próxima geração do YJIT. No Ruby 4.1, o ZJIT está pronto para uso em produção, e incentivamos quem usa o YJIT a experimentar o ZJIT e a ficar com o mais rápido dos dois para a sua aplicação.

No [rubybench](https://rubybench.github.io/), em 22 de dezembro, o ZJIT é mais rápido que o YJIT em 30 de 49 benchmarks, sem contar os microbenchmarks, mas é em média cerca de 3% mais lento nos 16 mais próximos de aplicações reais.

O ZJIT agora faz o inlining de métodos pequenos e dos blocos passados a eles. Por exemplo, ele pode compilar este `each` e seu bloco em um único loop, sem nenhuma chamada restante:

```ruby
def sum(numbers)
  total = 0
  numbers.each { |n| total += n }
  total
end
```

Ele também acelera muitas chamadas a `super` e chamadas com blocos, splats ou argumentos de palavra-chave, invocando o método diretamente, e mais código permanece compilado enquanto vários Ractors estão em execução. Veja [nosso post no blog](https://railsatscale.com/2026-12-22-is-zjit-as-fast-as-yjit-yet/) para saber mais sobre o desempenho do ZJIT.

Para usar o ZJIT, execute o Ruby com `--zjit` em vez de `--yjit`. Em aplicações Rails, recomendamos definir `config.yjit = false` e chamar `RubyVM::ZJIT.enable` em um initializer, para que o ZJIT compile menos código que só é usado durante a inicialização. O ZJIT oferece suporte a macOS, Linux e BSD em x86-64 e arm64, e compilá-lo requer Rust 1.85.0 ou posterior.

## Menor uso de memória

No railsbench, um benchmark de Rails, o Ruby 4.1 usa menos memória que qualquer outra versão desde o Ruby 3.2. Ele ocupa 96 MB, 16% menos que o Ruby 4.0.

A maior parte desse ganho vem de armazenar de forma mais compacta as sequências de instruções, a representação interna do código no Ruby. O GC agora tem 12 tamanhos de slot em vez de 5, para que os objetos desperdicem menos espaço, e hashes pequenos ocupam a partir de 64 bytes em vez de 160. Com um JIT habilitado, servidores web que usam fork também podem compartilhar mais memória entre os processos. Veja [nosso post no blog](https://railsatscale.com/2026-12-19-ruby-4-1-is-the-most-memory-efficient-version-of-ruby/) para saber mais sobre o uso de memória no Ruby 4.1.

## Suporte a criptografia pós-quântica

Um computador quântico suficientemente poderoso poderia quebrar a
criptografia clássica de chave pública amplamente usada hoje, como RSA e
criptografia de curvas elípticas. A criptografia pós-quântica (PQC) é projetada
para resistir a esses ataques. O NIST padronizou os algoritmos de PQC ML-KEM
(FIPS 203), ML-DSA (FIPS 204) e SLH-DSA (FIPS 205).

O Ruby já oferece suporte a esses algoritmos por meio da biblioteca openssl
(gem `openssl`) quando compilado com o OpenSSL 3.5 ou posterior, ou com uma
biblioteca compatível com o OpenSSL que os suporte.
O Ruby 4.1 estende esse suporte às bibliotecas padrão,
incluindo gems padrão e empacotadas. [[Feature #22068]]

Observe que o uso de PQC é opcional. Isso não é exclusivo do Ruby 4.1 e também
se aplica a versões anteriores do Ruby. Você ainda pode usar algoritmos
criptográficos clássicos. O Ruby herda as configurações padrão da biblioteca SSL. Se a biblioteca oferecer suporte a PQC, o TLS usa por padrão uma troca de chaves que inclui PQC.

Mudanças notáveis do Ruby 4.1 relacionadas a PQC:

* A biblioteca openssl adiciona `OpenSSL::PKey::PKey#encapsulate` e
  `#decapsulate` para mecanismos de encapsulamento de chaves (KEMs), como o
  ML-KEM [[GH-openssl #1062]].
* O RubyGems assina gems com ML-DSA. `gem cert --build` agora cria uma chave
  ML-DSA-65 por padrão, recorrendo a RSA quando o OpenSSL não oferece
  suporte a ML-DSA, e `gem install -P HighSecurity` verifica essas
  assinaturas. O RubyGems e o Bundler também aceitam certificados de cliente
  ML-DSA para servidores de gems. [[GH-rubygems #9697]] [[GH-rubygems #10174]]
* O dRuby (a biblioteca `drb`) oferece suporte a PQC no protocolo drbssl,
  tanto com as opções de configuração `:SSL*` já existentes quanto com a nova
  opção `:SSLContext`, adicionada no Ruby 4.1. Quando os dois lados usam
  OpenSSL 3.5 ou posterior, uma troca de chaves híbrida com PQC, como
  X25519MLKEM768, é usada por padrão, e um certificado PQC, como ML-DSA, pode
  ser definido por meio de `:SSLCertificate` e `:SSLPrivateKey`. Para usar
  vários certificados, como ML-DSA e RSA, ou para especificar grupos de troca
  de chaves, use a opção `:SSLContext`, que aceita diretamente um objeto
  `OpenSSL::SSL::SSLContext`. [[GH-drb #62]]

## Execução paralela mais rápida com Ractor

Com o novo GC local por Ractor, o GC padrão agora roda **separadamente em cada Ractor** ([[Feature #22227]]), o que remove um grande obstáculo à escalabilidade dos Ractors. Cada Ractor coleta seu próprio heap em sua própria thread, sem parar os demais, e uma coleta stop-the-world só é executada quando é realmente necessária.

Veja um benchmark simples: o Ractor principal (ou processo pai) gera 20000×N documentos JSON e os entrega a N workers, que fazem o parsing deles. Os Ractors recebem cada documento com `send(move: true)`, que move a string sem copiá-la; os processos criados com fork o recebem por um pipe (em segundos, menor é melhor; Linux x86_64, 16 CPUs lógicas, json 3.3.2 nas duas versões, mediana de 5 execuções):

| | N=1 | N=2 | N=4 | N=8 | N=16 |
|---|---|---|---|---|---|
| Ruby 4.0 Ractor | 0.46 | 0.68 | 1.20 | 2.72 | 8.27 |
| Ruby 4.1 Ractor | 0.49 | 0.53 | 0.53 | 0.60 | 0.96 |
| Ruby 4.0 fork | 0.45 | 0.46 | 0.52 | 0.85 | 1.35 |
| Ruby 4.1 fork | 0.41 | 0.44 | 0.51 | 0.81 | 1.26 |

Com 16 workers, os Ractors do Ruby 4.1 são 8,6x mais rápidos que os do Ruby 4.0 e, com 8 ou mais, são mais rápidos que processos criados com fork.

Também melhoramos a especificação do Ractor para que programas com Ractors sejam mais fáceis de escrever e de entender. Por exemplo, uma classe agora só pode ser modificada pelo Ractor que a criou, um bloco de `Ractor.new` pode ler variáveis locais externas que se referem a objetos compartilháveis, e o recebimento de mensagens aceita `timeout:`. Veja [NEWS](https://docs.ruby-lang.org/en/4.1/NEWS_md.html) para mais detalhes.

Com essas e outras melhorias de desempenho, como um escalonador de threads M:N mais escalável, e com as melhorias na especificação, `Ractor.new` não exibe mais o aviso "experimental". O Ractor ainda é experimental, mas agora está muito mais perto de deixar esse status.

## Melhor suporte ao Windows

O Ruby para Windows compilado com o Microsoft Visual C++ (mswin) agora executa o YJIT, e pacotes binários oficiais para x64 e arm64 são publicados.

* O YJIT agora oferece suporte ao Windows (mswin) em x64 e arm64. [[Feature #18439]]
* Pacotes binários oficiais do Ruby compilados com MSVC são publicados para x64 e arm64 em <https://cache.ruby-lang.org/pub/ruby/binaries/mswin64/>, junto com builds diários da master. [[Misc #22180]]
* No mswin de 64 bits, String, Array e MatchData agora podem ter 2 GiB ou mais. As extensões em C precisam ser recompiladas para isso. [[Feature #22400]]
* O Ruby para Windows em arm64 agora é compilado e testado na CI, e o Ruby também pode ser compilado com clang-cl.
* Caminhos com mais de 260 caracteres funcionam sem precisar do valor `LongPathsEnabled` no Registro do Windows. [[Bug #18947]]

## Correções de bugs no Ruby Box

Muitos bugs do Ruby Box, um recurso experimental introduzido no Ruby 4.0, foram corrigidos para que o comportamento seja consistente dentro e fora do Ruby Box. Essas correções buscam preservar ao máximo o comportamento do código existente quando o Ruby Box está habilitado. Não houve mudanças significativas na funcionalidade nem nos métodos do Ruby Box em si.

O Ruby Box continua sendo um recurso experimental no Ruby 4.1.

## Outras mudanças notáveis

```ruby
# autoload de um arquivo relativo ao arquivo atual, como require_relative
autoload_relative :Parser, "parser"

class Animal; end
class Dog < Animal; end
class Puppy < Dog; end
Animal.descendants #=> [Dog, Puppy]

# mkdir -p e rm -r sem FileUtils
Dir.mkdir("tmp/cache/assets", parents: true)
File.unlink("tmp", recursive: true)

[1, 2, 1, 2].index(1, offset: 1)              #=> 2
(1..10).clamp(3, 5)                           #=> 3..5
0b1011.bit_count                              #=> 3
/(\d+)-(\d+)/.match("2026-12").integer_at(1)  #=> 2026
ENV.fetch_values("HOME", "USER")              #=> ["/home/matz", "matz"]
```

[[Feature #15330]] [[Feature #9779]] [[Feature #22312]] [[Feature #17056]] [[Feature #22175]] [[Feature #20163]] [[Feature #21932]] [[Feature #21781]]

`Proc#refined` [[Feature #22097]], operações de bits em String [[Feature #22118]] e LEB128 em `pack` e `unpack` [[Feature #21785]] também foram adicionados.

O depurador (comando `rdbg`) tem novos recursos para agentes de programação: `--batch` executa sem entrada pelo console, e `--break` define breakpoints ou logpoints (`log:`, que exibem valores sem interromper a execução) na inicialização. Quando pedir a um agente de programação para depurar código Ruby, diga a ele para consultar `rdbg --help`.

## Melhorias de desempenho

* O GC padrão aloca objetos com um alocador do tipo bump pointer em vez de uma free list. [[PR #17201]]
* error_highlight, did_you_mean e syntax_suggest são carregados na primeira exibição de um erro, e não mais ao iniciar o Ruby, o que reduz o tempo de inicialização. [[Feature #21951]]
* O escalonador de threads M:N escala com o número de threads e Ractors em espera.
* No Windows, `sleep(0.001)` leva cerca de 1,5 ms em vez de 15,6 ms.
* O YJIT aceita um limite de tempo de compilação com `RubyVM::YJIT.max_compile_time_ns=`, que distribui o custo do aquecimento por um período mais longo. [[Feature #22236]]

## Problemas de compatibilidade

* Todas as instâncias de `Regexp` agora são congeladas (frozen). [[Feature #8948]]
* `Symbol#to_s` agora retorna uma string congelada (frozen). [[Feature #22137]]
* `ObjectSpace._id2ref` foi removido. [[Feature #22135]]
* `Set#to_set`, `Range#to_set` e `Enumerable#to_set` não aceitam mais argumentos. [[Feature #21390]]
* `ruby2_keywords` está obsoleto e será removido no Ruby 4.4. [[Feature #22205]]
* Alguns usos de `alias` e `alias_method` emitem avisos de obsolescência e vão mudar no Ruby 4.3. [[Bug #22276]] [[Bug #22273]]
* Um Ractor não pode mais modificar classes que pertencem a outro Ractor, e `at_exit` e `END {}` levantam `Ractor::IsolationError` em um Ractor que não seja o principal. [[Feature #22226]] [[Feature #22139]]
* prism, tsort e win32-registry agora são gems empacotadas; portanto, com o Bundler, elas precisam estar no Gemfile. O parser do interpretador em execução está disponível como `Ruby::Prism`. [[Bug #22379]] [[Feature #21442]] [[Bug #21855]]
* net-ftp e net-pop não são mais empacotadas. Elas ainda podem ser instaladas a partir do rubygems.org. [[Feature #21835]]
* `require "net/http"` não carrega mais a resolv.
* APIs C que estavam obsoletas há muitos anos foram removidas. [[Feature #21768]]

Veja NEWS para as mudanças específicas do Windows e as demais atualizações da API C.

## Plataformas suportadas

* Foi removido o código de suporte a 20 plataformas cujos fornecedores encerraram o suporte, como AmigaOS, IRIX e NeXTSTEP, e a versões antigas de Cygwin, Solaris e Linux.
* O Ruby compilado com MSVC requer o Windows 10 versão 1809 ou o Windows Server 2019, ou posteriores, e compilá-lo requer o Visual Studio 2017 versão 15.8 ou posterior.
* O Ruby no macOS requer o Mac OS X 10.6 ou posterior.

## Atualizações da biblioteca padrão

O Ruby 4.1 inclui o RubyGems e o Bundler 4.1.

* [What's New in RubyGems/Bundler 4.1 - RubyGems Blog](https://blog.rubygems.org/2026/11/16/whats-new-rubygems-bundler-4-1.html)
* [4.1.0 Released - RubyGems Blog](https://blog.rubygems.org/2026/11/16/4.1.0-released.html)
* [4.1.1 Released - RubyGems Blog](https://blog.rubygems.org/2026/11/25/4.1.1-released.html)
* [4.1.2 Released - RubyGems Blog](https://blog.rubygems.org/2026/12/09/4.1.2-released.html)

31 gems padrão e 24 gems empacotadas foram atualizadas. Veja NEWS para saber as versões.

Veja [NEWS](https://docs.ruby-lang.org/en/4.1/NEWS_md.html) ou os [logs de commits](https://github.com/ruby/ruby/compare/v4_0_0...{{ release.tag }}) para mais detalhes.

Com essas mudanças, [{{ release.stats.files_changed }} arquivos alterados, {{ release.stats.insertions }} inserções(+), {{ release.stats.deletions }} deleções(-)](https://github.com/ruby/ruby/compare/v4_0_0...{{ release.tag }}#file_bucket) desde o Ruby 4.0.0!

Feliz Natal, um Próspero Ano Novo e aproveite a programação com Ruby 4.1!

## Download

* <{{ release.url.gz }}>

      TAMANHO: {{ release.size.gz }}
      SHA1: {{ release.sha1.gz }}
      SHA256: {{ release.sha256.gz }}
      SHA512: {{ release.sha512.gz }}

* <{{ release.url.xz }}>

      TAMANHO: {{ release.size.xz }}
      SHA1: {{ release.sha1.xz }}
      SHA256: {{ release.sha256.xz }}
      SHA512: {{ release.sha512.xz }}

* <{{ release.url.zip }}>

      TAMANHO: {{ release.size.zip }}
      SHA1: {{ release.sha1.zip }}
      SHA256: {{ release.sha256.zip }}
      SHA512: {{ release.sha512.zip }}

## O que é Ruby

Ruby foi desenvolvido pela primeira vez por Matz (Yukihiro Matsumoto) em 1993,
e agora é desenvolvido como Open Source. Ele roda em várias plataformas
e é usado em todo o mundo, especialmente para desenvolvimento web.

[Bug #18947]: https://bugs.ruby-lang.org/issues/18947
[Bug #21855]: https://bugs.ruby-lang.org/issues/21855
[Bug #22273]: https://bugs.ruby-lang.org/issues/22273
[Bug #22276]: https://bugs.ruby-lang.org/issues/22276
[Bug #22379]: https://bugs.ruby-lang.org/issues/22379
[Feature #8948]: https://bugs.ruby-lang.org/issues/8948
[Feature #9779]: https://bugs.ruby-lang.org/issues/9779
[Feature #15330]: https://bugs.ruby-lang.org/issues/15330
[Feature #17056]: https://bugs.ruby-lang.org/issues/17056
[Feature #18439]: https://bugs.ruby-lang.org/issues/18439
[Feature #20163]: https://bugs.ruby-lang.org/issues/20163
[Feature #21390]: https://bugs.ruby-lang.org/issues/21390
[Feature #21442]: https://bugs.ruby-lang.org/issues/21442
[Feature #21768]: https://bugs.ruby-lang.org/issues/21768
[Feature #21781]: https://bugs.ruby-lang.org/issues/21781
[Feature #21785]: https://bugs.ruby-lang.org/issues/21785
[Feature #21835]: https://bugs.ruby-lang.org/issues/21835
[Feature #21932]: https://bugs.ruby-lang.org/issues/21932
[Feature #21951]: https://bugs.ruby-lang.org/issues/21951
[Feature #22068]: https://bugs.ruby-lang.org/issues/22068
[Feature #22097]: https://bugs.ruby-lang.org/issues/22097
[Feature #22118]: https://bugs.ruby-lang.org/issues/22118
[Feature #22135]: https://bugs.ruby-lang.org/issues/22135
[Feature #22137]: https://bugs.ruby-lang.org/issues/22137
[Feature #22139]: https://bugs.ruby-lang.org/issues/22139
[Feature #22175]: https://bugs.ruby-lang.org/issues/22175
[Feature #22205]: https://bugs.ruby-lang.org/issues/22205
[Feature #22226]: https://bugs.ruby-lang.org/issues/22226
[Feature #22227]: https://bugs.ruby-lang.org/issues/22227
[Feature #22236]: https://bugs.ruby-lang.org/issues/22236
[Feature #22255]: https://bugs.ruby-lang.org/issues/22255
[Feature #22312]: https://bugs.ruby-lang.org/issues/22312
[Feature #22400]: https://bugs.ruby-lang.org/issues/22400
[Feature #22444]: https://bugs.ruby-lang.org/issues/22444
[Misc #22180]: https://bugs.ruby-lang.org/issues/22180
[PR #17201]: https://github.com/ruby/ruby/pull/17201
[GH-drb #62]: https://github.com/ruby/drb/pull/62
[GH-openssl #1062]: https://github.com/ruby/openssl/pull/1062
[GH-rubygems #9697]: https://github.com/ruby/rubygems/pull/9697
[GH-rubygems #10174]: https://github.com/ruby/rubygems/pull/10174
