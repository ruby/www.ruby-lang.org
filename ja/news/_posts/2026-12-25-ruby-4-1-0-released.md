---
layout: news_post
title: "Ruby 4.1.0 リリース"
author: "naruse"
translator:
date: 2026-12-25 00:00:00 +0000
lang: ja
---

{% assign release = site.data.releases | where: "version", "4.1.0" | first %}
Ruby {{ release.version }} が公開されました。Ruby 4.1 では、ZJIT の高速化、メモリ使用量の削減、OpenSSL と RubyGems での耐量子計算機暗号 (PQC) への対応、Ractor ごとのガベージコレクション、Windows での YJIT 対応と公式バイナリの提供など、多くの改善が行われています。

## ZJIT の高速化

ZJIT は、YJIT の次世代版として Ruby 4.0 で導入した JIT コンパイラです。Ruby 4.1 の ZJIT は本番環境で利用できます。YJIT を使っている方は、ぜひ ZJIT も試して、アプリケーションでより速い方を使ってください。

12月22日時点の [rubybench](https://rubybench.github.io/) では、マイクロベンチマークを除く49個のベンチマークのうち30個で ZJIT が YJIT より高速ですが、実際のアプリケーションに近い 16 個では平均で約 3% 遅くなっています。

ZJIT は、小さなメソッドと、そこに渡されたブロックをインライン化するようになりました。例えば、次の `each` とそのブロックは、呼び出しを含まない 1 つのループにコンパイルできます。

```ruby
def sum(numbers)
  total = 0
  numbers.each { |n| total += n }
  total
end
```

また、`super` や、ブロック、splat、キーワード引数を渡す呼び出しの多くで、メソッドを直接呼び出すようになりました。複数の Ractor が動いている間も、より多くのコードがコンパイルされたまま動きます。ZJIT の性能については、[ブログ記事](https://railsatscale.com/2026-12-22-is-zjit-as-fast-as-yjit-yet/)も参照してください。

ZJIT を使うには、`--yjit` の代わりに `--zjit` を付けて Ruby を起動します。Rails アプリケーションでは、起動時にしか使われないコードのコンパイルを減らすため、`config.yjit = false` を設定し、initializer で `RubyVM::ZJIT.enable` を呼ぶことをおすすめします。x86-64 と arm64 の macOS、Linux、BSD に対応しており、ビルドには Rust 1.85.0 以降が必要です。

## メモリ使用量の削減

Rails のベンチマークである railsbench で、Ruby 4.1 のメモリ使用量は Ruby 3.2 以降のどのバージョンよりも少なくなりました。使用量は 96 MB で、Ruby 4.0 より 16% 少なくなっています。

削減の大部分は、Ruby のコードの内部表現である命令列 (ISeq) を、よりコンパクトに保存するようにしたことによるものです。また、GC のスロットのサイズを5種類から12種類に増やしてオブジェクトの無駄な領域を減らし、小さなハッシュのサイズは160バイトから最小64バイトになりました。JIT を有効にしている場合は、fork する Web サーバーがプロセス間で共有できるメモリも増えます。Ruby 4.1 のメモリ使用量については、[ブログ記事](https://railsatscale.com/2026-12-19-ruby-4-1-is-the-most-memory-efficient-version-of-ruby/)も参照してください。

## 耐量子計算機暗号 (PQC) への対応

十分な規模の量子コンピュータが実現すると、現在広く使われている RSA や
楕円曲線暗号などの古典暗号は解読されるおそれがあります。耐量子計算機暗号
(PQC) は、そのような攻撃に耐えるように設計された暗号です。NIST は PQC の
アルゴリズムとして ML-KEM (FIPS 203)、ML-DSA (FIPS 204)、SLH-DSA
(FIPS 205) を標準化しています。

Ruby では、openssl ライブラリ (`openssl` gem) を通じて、
OpenSSL 3.5 以降、または PQC に対応した別の OpenSSL 互換ライブラリと組み合わせて
ビルドした場合に、すでに PQC を使えました。Ruby 4.1 では、この対応を
デフォルト gem やバンドル gem を含む標準ライブラリ全体に広げました。
[[Feature #22068]]

なお、PQC を使うかどうかは任意です。これは Ruby 4.1 に限った話ではなく、
より古い Ruby のバージョンにも当てはまります。従来どおり古典暗号のアルゴリズムも使えます。
Ruby は SSL ライブラリのデフォルト値を引き継ぎます。SSL ライブラリが PQC に対応している場合、TLS ではデフォルトで PQC を含む鍵交換が使われます。

PQC に関連する Ruby 4.1 のおもな変更点:

* openssl ライブラリに、ML-KEM などの鍵カプセル化メカニズム (KEM) のための `OpenSSL::PKey::PKey#encapsulate` と `#decapsulate`
  [[GH-openssl #1062]] を追加しました。
* RubyGems が ML-DSA による gem の署名に対応しました。`gem cert --build`
  はデフォルトで ML-DSA-65 の鍵を作り、OpenSSL が ML-DSA に対応して
  いなければ RSA を使います。署名は `gem install -P HighSecurity` で
  検証できます。RubyGems と Bundler は gem サーバーへの接続に ML-DSA の
  クライアント証明書も使えます。[[GH-rubygems #9697]] [[GH-rubygems #10174]]
* dRuby (`drb` ライブラリ) は、既存の `:SSL*` 設定オプションと、
  Ruby 4.1 で追加された `:SSLContext` オプションのどちらでも、drbssl
  プロトコルで PQC を使えます。両側が OpenSSL 3.5 以降を使う場合、
  X25519MLKEM768 などのハイブリッド PQC 鍵交換がデフォルトで使われ、
  ML-DSA などの PQC 証明書は `:SSLCertificate` と `:SSLPrivateKey` で
  指定できます。ML-DSA と RSA のような複数の証明書を使う場合や、鍵交換の
  グループを指定する場合は、`OpenSSL::SSL::SSLContext` オブジェクトを
  そのまま渡せる `:SSLContext` オプションを使います。[[GH-drb #62]]

## Ractor の並列性能の向上

新しい Ractor-local GC により、デフォルトの GC は **Ractor ごと**に動くようになりました（[[Feature #22227]]）。これで、Ractor のスケーラビリティを妨げていた大きな要因がなくなりました。各 Ractor は自分のヒープを自分のスレッドで回収し、ほかの Ractor を止めません。すべてを止める Global GC は、本当に必要なときにしか走りません。

簡単なベンチマークを示します。main Ractor（または親プロセス）が 20000×N 個の JSON 文書を作って N 個のワーカーに渡し、ワーカーがそれを parse します。Ractor は各文書を `send(move: true)` で受け取るので、文字列はコピーされずに移動します。fork したプロセスは pipe で受け取ります（単位は秒で、小さいほど速い。x86_64 Linux、論理 CPU 16 個、json はどちらも 3.3.2、5 回の中央値）。

| | N=1 | N=2 | N=4 | N=8 | N=16 |
|---|---|---|---|---|---|
| Ruby 4.0 Ractor | 0.46 | 0.68 | 1.20 | 2.72 | 8.27 |
| Ruby 4.1 Ractor | 0.49 | 0.53 | 0.53 | 0.60 | 0.96 |
| Ruby 4.0 fork | 0.45 | 0.46 | 0.52 | 0.85 | 1.35 |
| Ruby 4.1 fork | 0.41 | 0.44 | 0.51 | 0.81 | 1.26 |

Ruby 4.1 の Ractor は、ワーカー 16 個で Ruby 4.0 の 8.6 倍速く、8 個以上では fork より速くなりました。

Ractor の仕様も改善し、Ractor を使ったプログラムを書きやすく、理解しやすくしました。たとえば、クラスを変更できるのはそのクラスを作った Ractor だけになりました。`Ractor.new` のブロックからは、shareable なオブジェクトを指す外側のローカル変数を読めるようになりました。受信には `timeout:` を指定できます。詳しくは [NEWS](https://docs.ruby-lang.org/en/4.1/NEWS_md.html) を見てください。

これらの改善に加えて、M:N スレッドスケジューラのスケーラビリティ向上などの性能改善と仕様の改善により、`Ractor.new` は「experimental」の警告を出さなくなりました。Ractor はまだ experimental ですが、その状態を抜けるところまで大きく近づきました。

## Windows への対応の強化

Microsoft Visual C++ でビルドした Windows 版の Ruby (mswin) で YJIT が使えるようになり、x64 と arm64 の公式バイナリの配布も始めました。

* YJIT が Windows (mswin) の x64 と arm64 に対応しました。[[Feature #18439]]
* MSVC でビルドした Ruby の x64 と arm64 の公式バイナリを、master の日次ビルドとともに <https://cache.ruby-lang.org/pub/ruby/binaries/mswin64/> で配布しています。[[Misc #22180]]
* 64 bit の mswin で、2GiB 以上の String、Array、MatchData を扱えるようになりました。このため C 拡張の再ビルドが必要です。[[Feature #22400]]
* arm64 の Windows を CI でビルドしてテストするようになり、clang-cl でもビルドできるようになりました。
* レジストリの `LongPathsEnabled` を設定しなくても、260 文字を超えるパスを扱えます。[[Bug #18947]]

## Ruby Box のバグ修正

Ruby 4.0 で実験的機能として導入された Ruby Box について、 Box 内外での挙動の一貫性をとるためのバグ修正が多数行われています。これは Ruby Box が無効の状態でのコードの挙動を Ruby Box を有効にしたときにも可能な限り維持するためのものです。 Ruby Box そのものの機能やメソッドには大きな変化はありません。

Ruby Box は Ruby 4.1 でも実験的機能です。

## その他の主な変更

```ruby
# require_relative のように、このファイルからの相対パスで autoload する
autoload_relative :Parser, "parser"

class Animal; end
class Dog < Animal; end
class Puppy < Dog; end
Animal.descendants #=> [Dog, Puppy]

# FileUtils を使わずに mkdir -p と rm -r をする
Dir.mkdir("tmp/cache/assets", parents: true)
File.unlink("tmp", recursive: true)

[1, 2, 1, 2].index(1, offset: 1)              #=> 2
(1..10).clamp(3, 5)                           #=> 3..5
0b1011.bit_count                              #=> 3
/(\d+)-(\d+)/.match("2026-12").integer_at(1)  #=> 2026
ENV.fetch_values("HOME", "USER")              #=> ["/home/matz", "matz"]
```

[[Feature #15330]] [[Feature #9779]] [[Feature #22312]] [[Feature #17056]] [[Feature #22175]] [[Feature #20163]] [[Feature #21932]] [[Feature #21781]]

このほか `Proc#refined` [[Feature #22097]]、String のビット操作 [[Feature #22118]]、`pack` と `unpack` の LEB128 [[Feature #21785]] を追加しました。

デバッガ（rdbg コマンド）に、coding agent 向けの機能が入りました。`--batch` で入力を待たずに動き、`--break` で起動時にブレークポイントや logpoint（`log:`、止めずに値を出力）を置けます。Ruby のデバッグをさせるときは、coding agent に `rdbg --help` を確認するよう指示するとよいでしょう。

## パフォーマンスの改善

* デフォルトの GC が、フリーリストではなくバンプポインタでオブジェクトを割り当てるようになりました。[[PR #17201]]
* error_highlight、did_you_mean、syntax_suggest を起動時ではなく最初のエラー表示のときに読み込むようにし、起動時間を短縮しました。[[Feature #21951]]
* M:N スレッドスケジューラが、待っているスレッドや Ractor の数が増えてもスケールするようになりました。
* Windows で `sleep(0.001)` にかかる時間が 15.6 ms から約 1.5 ms になりました。
* `RubyVM::YJIT.max_compile_time_ns=` で YJIT のコンパイル時間に上限を設定でき、ウォームアップの負荷を長い時間に分散できます。[[Feature #22236]]

## 互換性に関する注意

* `Regexp` のインスタンスはすべて freeze されるようになりました。[[Feature #8948]]
* `Symbol#to_s` は freeze された文字列を返すようになりました。[[Feature #22137]]
* `ObjectSpace._id2ref` を削除しました。[[Feature #22135]]
* `Set#to_set`、`Range#to_set`、`Enumerable#to_set` は引数を受け付けなくなりました。[[Feature #21390]]
* `ruby2_keywords` は非推奨になり、Ruby 4.4 で削除されます。[[Feature #22205]]
* `alias` と `alias_method` の一部の使い方で非推奨の警告が出るようになり、Ruby 4.3 で挙動が変わります。[[Bug #22276]] [[Bug #22273]]
* 他の Ractor が所有するクラスは変更できなくなりました。また、メイン以外の Ractor で `at_exit` と `END {}` を呼ぶと `Ractor::IsolationError` が発生します。[[Feature #22226]] [[Feature #22139]]
* prism、tsort、win32-registry は bundled gem になったので、Bundler の下では Gemfile に書く必要があります。実行中のインタプリタのパーサーは `Ruby::Prism` で使えます。[[Bug #22379]] [[Feature #21442]] [[Bug #21855]]
* net-ftp と net-pop は bundled gem から外れました。rubygems.org からインストールできます。[[Feature #21835]]
* `require "net/http"` は resolv を読み込まなくなりました。
* 長く非推奨だった C API を削除しました。[[Feature #21768]]

Windows 固有の変更とその他の C API の変更は NEWS を参照してください。

## サポートプラットフォーム

* ベンダーのサポートが終了した AmigaOS、IRIX、NeXTSTEP など 20 のプラットフォームと、古い Cygwin、Solaris、Linux 向けのコードを削除しました。
* MSVC でビルドした Ruby は Windows 10 バージョン 1809 または Windows Server 2019 以降が必要で、ビルドには Visual Studio 2017 バージョン 15.8 以降が必要です。
* macOS では Mac OS X 10.6 以降が必要です。

## 標準ライブラリの更新

Ruby 4.1 には RubyGems と Bundler 4.1 が同梱されています。

* [What's New in RubyGems/Bundler 4.1 - RubyGems Blog](https://blog.rubygems.org/2026/11/16/whats-new-rubygems-bundler-4-1.html)
* [4.1.0 Released - RubyGems Blog](https://blog.rubygems.org/2026/11/16/4.1.0-released.html)
* [4.1.1 Released - RubyGems Blog](https://blog.rubygems.org/2026/11/25/4.1.1-released.html)
* [4.1.2 Released - RubyGems Blog](https://blog.rubygems.org/2026/12/09/4.1.2-released.html)

31 の default gem と 24 の bundled gem を更新しました。それぞれのバージョンは NEWS を参照してください。

より詳細な情報は [NEWS](https://github.com/ruby/ruby/blob/{{ release.tag }}/NEWS.md) か [commit logs](https://github.com/ruby/ruby/compare/v4.0.0...{{ release.tag }}) を参照してください。

これらの変更により、Ruby 4.0.0 から [{{ release.stats.files_changed }} ファイルが変更され、{{ release.stats.insertions }} 行が追加され、{{ release.stats.deletions }} 行が削除されました](https://github.com/ruby/ruby/compare/v4.0.0...{{ release.tag }}#file_bucket)。

メリークリスマス、良いお年を、そして Happy Hacking with Ruby 4.1!

## Download

* <{{ release.url.gz }}>

      SIZE: {{ release.size.gz }}
      SHA1: {{ release.sha1.gz }}
      SHA256: {{ release.sha256.gz }}
      SHA512: {{ release.sha512.gz }}

* <{{ release.url.xz }}>

      SIZE: {{ release.size.xz }}
      SHA1: {{ release.sha1.xz }}
      SHA256: {{ release.sha256.xz }}
      SHA512: {{ release.sha512.xz }}

* <{{ release.url.zip }}>

      SIZE: {{ release.size.zip }}
      SHA1: {{ release.sha1.zip }}
      SHA256: {{ release.sha256.zip }}
      SHA512: {{ release.sha512.zip }}

Windows (mswin) 向けのバイナリパッケージもあります。実行には [Microsoft Visual C++ 再頒布可能パッケージ](https://learn.microsoft.com/ja-jp/cpp/windows/latest-supported-vc-redist)が必要です。

* <https://cache.ruby-lang.org/pub/ruby/binaries/mswin64/ruby-4.1.0-x64-mswin64_140.zip>

      SIZE: 22363311
      SHA1: 20038c054819dd4230403c055a59d9fc2d22fb0c
      SHA256: b08ffbb1931dd84302df00c7fd0d519bef256b992b9900529e98f2460bdcb965
      SHA512: e09636ef76b252682c6f97a93140bfaa00e4f7daf2150aadadb54dca81a7f11e40bcb10d35bdb61da02b5930cd52741abfa4a704b1cc4f6128970cecba69ef13

* <https://cache.ruby-lang.org/pub/ruby/binaries/mswin64/ruby-4.1.0-arm64-mswin64_140.zip>

      SIZE: 22281257
      SHA1: 5aab49e7b43c6d58bcbfb38b24e46d21a4e0a24e
      SHA256: 05b34c09eee7616b2a0df1eb27fe7bb139efcfd11d67b88d27ed150f7ff63843
      SHA512: 2148e65f39d12d00bb44d212f54afe43482b22c1ea2659307cd37df3eca6cb1a565877900a78ddd8c3bc4f50200d43081add85d21d18a29cf66c329c051cf471

## What is Ruby

Rubyはまつもとゆきひろ (Matz) によって1993年に開発が始められ、今もオープンソースソフトウェアとして開発が続けられています。Rubyは様々なプラットフォームで動き、世界中で、特にWebアプリケーション開発のために使われています。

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
