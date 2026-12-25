---
layout: news_post
title: "Ruby 4.1.0 Yayınlandı"
author: "naruse"
translator: "Ender Ahmet Yurt"
date: 2026-12-25 00:00:00 +0000
lang: tr
---

{% assign release = site.data.releases | where: "version", "4.1.0" | first %}
Ruby {{ release.version }} sürümünün yayınlandığını duyurmaktan mutluluk duyuyoruz. Ruby 4.1, ZJIT'i hızlandırıyor, bellek kullanımını düşürüyor, OpenSSL ve RubyGems'te kuantum sonrası kriptografiyi destekliyor, çöp toplamayı Ractor başına çalıştırıyor, YJIT'i ve resmi ikili paketleri Windows'a getiriyor ve birçok iyileştirme ekliyor.

## ZJIT hızlanıyor

ZJIT, Ruby 4.0'da YJIT'in yeni nesli olarak tanıtılan bir tam zamanında (JIT) derleyicidir. ZJIT, Ruby 4.1'de üretim ortamında kullanıma hazırdır. YJIT kullanıcılarını ZJIT'i denemeye ve ikisinden hangisi uygulamaları için daha hızlıysa onu kullanmaya teşvik ediyoruz.

22 Aralık itibarıyla [rubybench](https://rubybench.github.io/) üzerinde ZJIT, mikro kıyaslamalar hariç 49 kıyaslamanın 30'unda YJIT'ten daha hızlı, ancak gerçek uygulamalara en yakın 16 kıyaslamada ortalama yaklaşık %3 daha yavaş.

ZJIT artık küçük metotları ve onlara geçirilen blokları satır içine alıyor (inline). Örneğin, aşağıdaki `each`'i ve bloğunu, geriye hiçbir çağrı kalmayacak şekilde tek bir döngüye derleyebiliyor:

```ruby
def sum(numbers)
  total = 0
  numbers.each { |n| total += n }
  total
end
```

Ayrıca birçok `super` çağrısını ve blok, splat veya anahtar kelime argümanı içeren çağrıları, metodu doğrudan çağırarak hızlandırıyor. Birden çok Ractor çalışırken de daha fazla kod derlenmiş halde kalıyor. ZJIT'in performansı hakkında daha fazla bilgi için [blog yazımıza](https://railsatscale.com/2026-12-22-is-zjit-as-fast-as-yjit-yet/) bakın.

ZJIT'i kullanmak için Ruby'yi `--yjit` yerine `--zjit` ile çalıştırın. Rails uygulamalarında, ZJIT'in yalnızca açılış sırasında kullanılan kodu daha az derlemesi için `config.yjit = false` ayarlamanızı ve bir initializer içinde `RubyVM::ZJIT.enable` çağırmanızı öneririz. ZJIT, x86-64 ve arm64 üzerinde macOS, Linux ve BSD'yi destekler; ZJIT'i derlemek için Rust 1.85.0 veya daha yenisi gerekir.

## Daha düşük bellek kullanımı

Bir Rails kıyaslaması olan railsbench'te Ruby 4.1, Ruby 3.2'den bu yana tüm sürümlerden daha az bellek kullanıyor. 96 MB ile Ruby 4.0'dan %16 daha az.

Bunun büyük kısmı, Ruby'nin kodu dahili olarak temsil etme biçimi olan komut dizilerinin (instruction sequence) daha kompakt saklanmasından geliyor. GC'de artık 5 yerine 12 slot boyutu var, böylece nesneler daha az yer israf ediyor; küçük hash'ler ise 160 yerine yalnızca 64 bayt kaplayabiliyor. Bir JIT etkinken, fork kullanan web sunucuları da süreçler arasında daha fazla bellek paylaşabiliyor. Ruby 4.1'de bellek kullanımı hakkında daha fazla bilgi için [blog yazımıza](https://railsatscale.com/2026-12-19-ruby-4-1-is-the-most-memory-efficient-version-of-ruby/) bakın.

## Kuantum sonrası kriptografi desteği

Yeterince güçlü bir kuantum bilgisayar, RSA ve eliptik eğri kriptografisi
gibi günümüzde yaygın olarak kullanılan klasik açık anahtarlı kriptografiyi
kırabilir. Kuantum sonrası kriptografi (PQC) bu tür saldırılara dayanacak
şekilde tasarlanmıştır. NIST, PQC algoritmaları olarak ML-KEM (FIPS 203),
ML-DSA (FIPS 204) ve SLH-DSA'yı (FIPS 205) standartlaştırdı.

Ruby, OpenSSL 3.5 veya daha yenisiyle ya da bu algoritmaları destekleyen
OpenSSL uyumlu bir kütüphaneyle derlendiğinde, bunları openssl kütüphanesi
(`openssl` gem'i) aracılığıyla zaten destekliyor.
Ruby 4.1 bu desteği, varsayılan ve paketle gelen gem'ler dahil olmak üzere
standart kütüphanelere yayıyor. [[Feature #22068]]

PQC kullanımının isteğe bağlı olduğunu unutmayın. Bu, Ruby 4.1'e özgü
değildir; eski Ruby sürümleri için de geçerlidir. Klasik kriptografi
algoritmalarını kullanmaya devam edebilirsiniz. Ruby, SSL kütüphanesinin varsayılanlarını devralır. Kütüphane PQC'yi destekliyorsa, TLS varsayılan olarak PQC içeren bir anahtar değişimi kullanır.

Ruby 4.1'in PQC ile ilgili öne çıkan değişiklikleri:

* openssl kütüphanesi, ML-KEM gibi anahtar kapsülleme mekanizmaları (KEM)
  için `OpenSSL::PKey::PKey#encapsulate` ve `#decapsulate` metotlarını
  ekliyor [[GH-openssl #1062]].
* RubyGems, gem'leri ML-DSA ile imzalıyor. `gem cert --build` artık
  varsayılan olarak bir ML-DSA-65 anahtarı oluşturuyor, OpenSSL ML-DSA'yı
  desteklemiyorsa RSA'ya geri dönüyor; `gem install -P HighSecurity` de bu
  imzaları doğruluyor. RubyGems ve Bundler ayrıca gem sunucuları için ML-DSA
  istemci sertifikalarını kabul ediyor. [[GH-rubygems #9697]] [[GH-rubygems #10174]]
* dRuby (`drb` kütüphanesi), drbssl protokolü üzerinden PQC'yi hem mevcut
  `:SSL*` yapılandırma seçenekleriyle hem de Ruby 4.1'de eklenen yeni
  `:SSLContext` seçeneğiyle destekliyor. Her iki taraf da OpenSSL 3.5 veya
  daha yenisini kullandığında, varsayılan olarak X25519MLKEM768 gibi hibrit
  bir PQC anahtar değişimi kullanılıyor ve `:SSLCertificate` ile
  `:SSLPrivateKey` aracılığıyla ML-DSA gibi bir PQC sertifikası
  ayarlanabiliyor. ML-DSA ve RSA gibi birden çok sertifika kullanmak veya
  anahtar değişim gruplarını belirtmek için, doğrudan bir
  `OpenSSL::SSL::SSLContext` nesnesi kabul eden `:SSLContext` seçeneğini
  kullanın. [[GH-drb #62]]

## Ractor ile daha hızlı paralel yürütme

Yeni Ractor'a özel GC ile varsayılan GC artık **Ractor başına** çalışıyor ([[Feature #22227]]) ve Ractor ölçeklenebilirliğinin önündeki büyük bir engel kalkıyor. Her Ractor kendi heap'ini kendi thread'inde, diğerlerini durdurmadan topluyor; her şeyi durduran (stop-the-world) toplama ise yalnızca gerçekten gerektiğinde çalışıyor.

Basit bir kıyaslama: ana Ractor (veya üst süreç) 20000×N JSON belgesi üretiyor ve bunları ayrıştıran N işçiye dağıtıyor. Ractor'lar her belgeyi, dizeyi kopyalamadan taşıyan `send(move: true)` ile alıyor; fork edilmiş süreçler ise bir pipe üzerinden alıyor (saniye, düşük olan daha iyi; x86_64 Linux, 16 mantıksal CPU, her iki sürüm için json 3.3.2, 5 çalıştırmanın medyanı):

| | N=1 | N=2 | N=4 | N=8 | N=16 |
|---|---|---|---|---|---|
| Ruby 4.0 Ractor | 0.46 | 0.68 | 1.20 | 2.72 | 8.27 |
| Ruby 4.1 Ractor | 0.49 | 0.53 | 0.53 | 0.60 | 0.96 |
| Ruby 4.0 fork | 0.45 | 0.46 | 0.52 | 0.85 | 1.35 |
| Ruby 4.1 fork | 0.41 | 0.44 | 0.51 | 0.81 | 1.26 |

Ruby 4.1 Ractor'ları 16 işçiyle Ruby 4.0'dan 8,6 kat, 8 veya daha fazla işçiyle de fork edilmiş süreçlerden daha hızlı.

Ractor programlarını yazmayı ve anlamayı kolaylaştırmak için Ractor belirtimini de iyileştirdik. Örneğin, bir sınıf artık yalnızca onu oluşturan Ractor tarafından değiştirilebilir, bir `Ractor.new` bloğu paylaşılabilir nesnelere işaret eden dış yerel değişkenleri okuyabilir ve alma işlemi `timeout:` kabul eder. Ayrıntılar için [NEWS](https://docs.ruby-lang.org/en/4.1/NEWS_md.html) belgesine bakın.

Bunlar, daha ölçeklenebilir bir M:N thread zamanlayıcısı gibi diğer performans iyileştirmeleri ve belirtimdeki iyileştirmeler sayesinde `Ractor.new` artık "experimental" uyarısını yazdırmıyor. Ractor hâlâ deneysel, ancak bu durumdan çıkmaya artık çok daha yakın.

## Daha iyi Windows desteği

Microsoft Visual C++ (mswin) ile derlenen Windows için Ruby artık YJIT'i çalıştırıyor ve x64 ile arm64 için resmi ikili paketler yayınlanıyor.

* YJIT artık x64 ve arm64 üzerinde Windows'u (mswin) destekliyor. [[Feature #18439]]
* MSVC ile derlenmiş Ruby'nin x64 ve arm64 için resmi ikili paketleri, master'ın günlük derlemeleriyle birlikte <https://cache.ruby-lang.org/pub/ruby/binaries/mswin64/> adresinde yayınlanıyor. [[Misc #22180]]
* 64 bit mswin'de String, Array ve MatchData artık 2GiB veya daha uzun olabilir. Bunun için C eklentilerinin yeniden derlenmesi gerekir. [[Feature #22400]]
* arm64 Windows artık CI'da derlenip test ediliyor ve Ruby, clang-cl ile derlenebiliyor.
* 260 karakterden uzun yollar, `LongPathsEnabled` kayıt defteri değeri olmadan çalışıyor. [[Bug #18947]]

## Ruby Box hata düzeltmeleri

Ruby 4.0'da tanıtılan deneysel bir özellik olan Ruby Box ile ilgili birçok hata, davranışın Ruby Box içinde ve dışında tutarlı olması için düzeltildi. Bu düzeltmeler, Ruby Box etkinken mevcut kodun davranışını mümkün olduğunca korumayı amaçlıyor. Ruby Box'ın işlevselliğinde veya metotlarında önemli bir değişiklik yapılmadı.

Ruby Box, Ruby 4.1'de hâlâ deneysel bir özelliktir.

## Diğer önemli değişiklikler

```ruby
# require_relative gibi, geçerli dosyaya göre autoload
autoload_relative :Parser, "parser"

class Animal; end
class Dog < Animal; end
class Puppy < Dog; end
Animal.descendants #=> [Dog, Puppy]

# FileUtils olmadan mkdir -p ve rm -r
Dir.mkdir("tmp/cache/assets", parents: true)
File.unlink("tmp", recursive: true)

[1, 2, 1, 2].index(1, offset: 1)              #=> 2
(1..10).clamp(3, 5)                           #=> 3..5
0b1011.bit_count                              #=> 3
/(\d+)-(\d+)/.match("2026-12").integer_at(1)  #=> 2026
ENV.fetch_values("HOME", "USER")              #=> ["/home/matz", "matz"]
```

[[Feature #15330]] [[Feature #9779]] [[Feature #22312]] [[Feature #17056]] [[Feature #22175]] [[Feature #20163]] [[Feature #21932]] [[Feature #21781]]

`Proc#refined` [[Feature #22097]], String üzerinde bit işlemleri [[Feature #22118]] ve `pack` ile `unpack`'te LEB128 [[Feature #21785]] de eklendi.

Hata ayıklayıcı (`rdbg` komutu), kodlama ajanları için yeni özelliklere sahip: `--batch` konsol girdisi olmadan çalışır, `--break` ise başlangıçta kesme noktaları veya günlük noktaları (`log:`, durmadan değerleri yazdırır) ayarlar. Bir kodlama ajanına Ruby kodunda hata ayıklatırken, ona `rdbg --help` çıktısına bakmasını söyleyin.

## Performans iyileştirmeleri

* Varsayılan GC, nesneleri serbest liste yerine bump pointer ayırıcısıyla ayırıyor. [[PR #17201]]
* error_highlight, did_you_mean ve syntax_suggest açılışta değil, ilk hata gösteriminde yükleniyor; bu da başlangıç süresini kısaltıyor. [[Feature #21951]]
* M:N thread zamanlayıcısı, bekleyen thread ve Ractor sayısıyla birlikte ölçekleniyor.
* Windows'ta `sleep(0.001)`, 15,6 ms yerine yaklaşık 1,5 ms sürüyor.
* YJIT, `RubyVM::YJIT.max_compile_time_ns=` ile bir derleme süresi bütçesi kabul ediyor; bu da ısınma maliyetini daha uzun bir süreye yayıyor. [[Feature #22236]]

## Uyumluluk sorunları

* Tüm `Regexp` örnekleri artık dondurulmuş (frozen). [[Feature #8948]]
* `Symbol#to_s` artık dondurulmuş bir dize döndürüyor. [[Feature #22137]]
* `ObjectSpace._id2ref` kaldırıldı. [[Feature #22135]]
* `Set#to_set`, `Range#to_set` ve `Enumerable#to_set` artık argüman kabul etmiyor. [[Feature #21390]]
* `ruby2_keywords` kullanımdan kaldırılıyor ve Ruby 4.4'te tamamen kaldırılacak. [[Feature #22205]]
* `alias` ve `alias_method`'un bazı kullanımları kullanımdan kaldırma uyarısı veriyor ve Ruby 4.3'te değişecek. [[Bug #22276]] [[Bug #22273]]
* Bir Ractor artık başka bir Ractor'a ait sınıfları değiştiremez; `at_exit` ve `END {}`, ana olmayan bir Ractor'da `Ractor::IsolationError` yükseltir. [[Feature #22226]] [[Feature #22139]]
* prism, tsort ve win32-registry artık paketle gelen gem'ler, bu nedenle Bundler altında Gemfile'da bulunmaları gerekiyor. Çalışan yorumlayıcının ayrıştırıcısına `Ruby::Prism` olarak erişilebilir. [[Bug #22379]] [[Feature #21442]] [[Bug #21855]]
* net-ftp ve net-pop artık paketle gelmiyor. Bunlar hâlâ rubygems.org'dan kurulabilir. [[Feature #21835]]
* `require "net/http"` artık resolv'u yüklemiyor.
* Uzun yıllardır kullanımdan kaldırılmış olan C API'leri kaldırıldı. [[Feature #21768]]

Windows'a özgü değişiklikler ve diğer C API güncellemeleri için NEWS'e bakın.

## Desteklenen platformlar

* AmigaOS, IRIX ve NeXTSTEP gibi, üreticilerinin desteği sonlandırdığı 20 platform ile Cygwin, Solaris ve Linux'un eski sürümleri için destek kodu kaldırıldı.
* MSVC ile derlenen Ruby, Windows 10 sürüm 1809 veya Windows Server 2019 ya da daha yenisini; derlenmesi ise Visual Studio 2017 sürüm 15.8 veya daha yenisini gerektirir.
* macOS'ta Ruby, Mac OS X 10.6 veya daha yenisini gerektirir.

## Standart kütüphane güncellemeleri

Ruby 4.1, RubyGems ve Bundler 4.1 ile birlikte gelir.

* [What's New in RubyGems/Bundler 4.1 - RubyGems Blog](https://blog.rubygems.org/2026/11/16/whats-new-rubygems-bundler-4-1.html)
* [4.1.0 Released - RubyGems Blog](https://blog.rubygems.org/2026/11/16/4.1.0-released.html)
* [4.1.1 Released - RubyGems Blog](https://blog.rubygems.org/2026/11/25/4.1.1-released.html)
* [4.1.2 Released - RubyGems Blog](https://blog.rubygems.org/2026/12/09/4.1.2-released.html)

31 varsayılan gem ve 24 paketle gelen gem güncellendi. Sürümleri için NEWS'e bakın.

Daha fazla ayrıntı için [NEWS](https://docs.ruby-lang.org/en/4.1/NEWS_md.html) belgesine veya [commit günlüklerine](https://github.com/ruby/ruby/compare/v4.0.0...{{ release.tag }}) bakın.

Bu değişikliklerle, Ruby 4.0.0'dan bu yana [{{ release.stats.files_changed }} dosya değişti, {{ release.stats.insertions }} ekleme(+), {{ release.stats.deletions }} silme(-)](https://github.com/ruby/ruby/compare/v4.0.0...{{ release.tag }}#file_bucket)!

Mutlu Noeller, Mutlu Yıllar ve Ruby 4.1 ile keyifli kodlamalar!

## İndir

* <{{ release.url.gz }}>

      BOYUT: {{ release.size.gz }}
      SHA1: {{ release.sha1.gz }}
      SHA256: {{ release.sha256.gz }}
      SHA512: {{ release.sha512.gz }}

* <{{ release.url.xz }}>

      BOYUT: {{ release.size.xz }}
      SHA1: {{ release.sha1.xz }}
      SHA256: {{ release.sha256.xz }}
      SHA512: {{ release.sha512.xz }}

* <{{ release.url.zip }}>

      BOYUT: {{ release.size.zip }}
      SHA1: {{ release.sha1.zip }}
      SHA256: {{ release.sha256.zip }}
      SHA512: {{ release.sha512.zip }}

Windows (mswin) için ikili paketler de mevcuttur. Bunlar [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist) gerektirir.

* <https://cache.ruby-lang.org/pub/ruby/binaries/mswin64/ruby-4.1.0-x64-mswin64_140.zip>

      BOYUT: 22363311
      SHA1: 20038c054819dd4230403c055a59d9fc2d22fb0c
      SHA256: b08ffbb1931dd84302df00c7fd0d519bef256b992b9900529e98f2460bdcb965
      SHA512: e09636ef76b252682c6f97a93140bfaa00e4f7daf2150aadadb54dca81a7f11e40bcb10d35bdb61da02b5930cd52741abfa4a704b1cc4f6128970cecba69ef13

* <https://cache.ruby-lang.org/pub/ruby/binaries/mswin64/ruby-4.1.0-arm64-mswin64_140.zip>

      BOYUT: 22281257
      SHA1: 5aab49e7b43c6d58bcbfb38b24e46d21a4e0a24e
      SHA256: 05b34c09eee7616b2a0df1eb27fe7bb139efcfd11d67b88d27ed150f7ff63843
      SHA512: 2148e65f39d12d00bb44d212f54afe43482b22c1ea2659307cd37df3eca6cb1a565877900a78ddd8c3bc4f50200d43081add85d21d18a29cf66c329c051cf471

## Ruby nedir

Ruby ilk olarak 1993 yılında Matz (Yukihiro Matsumoto) tarafından geliştirildi
ve şimdi Açık Kaynak olarak geliştirilmektedir. Birçok platformda çalışır
ve özellikle web geliştirme için tüm dünyada kullanılır.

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
