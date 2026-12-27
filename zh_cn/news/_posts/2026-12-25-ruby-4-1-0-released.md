---
layout: news_post
title: "Ruby 4.1.0 已发布"
author: "naruse"
translator: "GAO Jun"
date: 2026-12-25 00:00:00 +0000
lang: zh_cn
---

{% assign release = site.data.releases | where: "version", "4.1.0" | first %}
我们很高兴地宣布 Ruby {{ release.version }} 已发布。
Ruby 4.1 让 ZJIT 更快、内存占用更低，在 OpenSSL 和 RubyGems 中支持后量子密码学，按 Ractor 运行垃圾回收，为 Windows 带来 YJIT 和官方二进制包，并增加了许多改进。

## ZJIT 变得更快

Ruby 4.0 中引入了 ZJIT，作为 YJIT 的下一代即时（JIT）编译器。Ruby 4.1 中，ZJIT 已可用于生产环境，我们鼓励 YJIT 用户试用它，并在两者中选择在自身应用场景中更快的那个。

截至 12 月 22 日，在 [rubybench](https://rubybench.github.io/) 上，排除微基准测试后，ZJIT 在 49 个基准测试中的 30 个上快于 YJIT，但在最接近真实应用的 16 个基准测试中平均约慢 3%。

ZJIT 现在会内联小方法以及传给这些小方法的块。例如，它可以将下面这个 `each` 方法及其块编译成单个循环，不再留下其他调用：

```ruby
def sum(numbers)
  total = 0
  numbers.each { |n| total += n }
  total
end
```

它还通过直接调用方法来加速许多 `super` 调用以及带块、不定长参数（splats）或关键字参数的调用；并且在多个 Ractor 同时运行时，更多代码会保持已编译状态。有关 ZJIT 性能的更多信息，请参见[我们的博客文章](https://railsatscale.com/2026-12-22-is-zjit-as-fast-as-yjit-yet/)。

要使用 ZJIT，请在运行 Ruby 时使用 `--zjit` 来代替 `--yjit`。在 Rails 应用中，我们建议设置 `config.yjit = false`，并在初始化文件 (initializer) 中调用 `RubyVM::ZJIT.enable`，这样 ZJIT 就会少编译一些仅在启动期间使用的代码。ZJIT 支持 x86-64 和 arm64 上的 macOS、Linux 和 BSD，构建它需要 Rust 1.85.0 或更高版本。

## 更低的内存占用

在 Rails 基准测试 railsbench 上，在 Ruby 3.2 以来的所有版本中，Ruby 4.1 的内存占用最低，仅为 96 MB，比 Ruby 4.0 少 16%。

其中大部分的减少来自更紧凑地存储指令序列（Ruby 对代码的内部表示）。GC 使用的槽大小从 5 种变为 12 种，因此对象浪费的空间更少，小型哈希表的内存占用从 160 字节变为 64 字节。启用 JIT 时，使用 fork 的 Web 服务器还能在进程间共享更多内存。有关 Ruby 4.1 内存使用的更多信息，请参见[我们的博客文章](https://railsatscale.com/2026-12-19-ruby-4-1-is-the-most-memory-efficient-version-of-ruby/)。

## 后量子密码学支持

足够强大的量子计算机可能会破解当今广泛使用的经典公钥密码学，例如 RSA 和椭圆曲线密码。后量子密码学（PQC）的设计目标是抵御此类攻击。NIST 已将 PQC 算法 ML-KEM (FIPS 203)、ML-DSA (FIPS 204) 和 SLH-DSA (FIPS 205) 标准化。

当基于 OpenSSL 3.5 或更高版本，或基于支持这些算法的 OpenSSL 兼容库构建时，Ruby 已经可以通过 openssl 库（`openssl` gem）支持这些算法。
Ruby 4.1 将这种支持扩展到标准库，包括默认 gem 和绑定 gem。[[Feature #22068]]

请注意，使用 PQC 是可选的。这并非 Ruby 4.1 特有，同样适用于较旧的 Ruby 版本。您仍然可以使用经典密码学算法。Ruby 会继承 SSL 库的默认设置。如果该库支持 PQC，TLS 默认会使用包含 PQC 的密钥交换。

Ruby 4.1 中与 PQC 相关的重要变化：

* openssl 库新增了用于密钥封装机制（KEM，例如 ML-KEM）的 `OpenSSL::PKey::PKey#encapsulate` 和 `#decapsulate`
  [[GH-openssl #1062]]。
* RubyGems 使用 ML-DSA 对 gem 进行签名。`gem cert --build` 现在默认创建 ML-DSA-65 密钥，当 OpenSSL 不支持 ML-DSA 时回退到 RSA；`gem install -P HighSecurity` 会验证此类签名。
  RubyGems 和 Bundler 也接受用于 gem 服务器的 ML-DSA 客户端证书。[[GH-rubygems #9697]] [[GH-rubygems #10174]]
* dRuby（`drb` 库）通过 drbssl 协议支持 PQC，既支持现有的 `:SSL*` 配置选项，也支持 Ruby 4.1 新增的 `:SSLContext` 选项。
  当通信双方都使用 OpenSSL 3.5 或更高版本时，默认会使用 X25519MLKEM768 等混合 PQC 密钥交换，并且可以通过 `:SSLCertificate` 和 `:SSLPrivateKey` 设置 ML-DSA 等 PQC 证书。
  若要使用多个证书（例如 ML-DSA 和 RSA），或指定密钥交换组，请使用 `:SSLContext` 选项，它直接接受一个 `OpenSSL::SSL::SSLContext` 对象。
  [[GH-drb #62]]

## 借助 Ractor 实现更快的并行执行

借助新的 Ractor 本地 GC，默认 GC 现在 **按 Ractor** 运行（[[Feature #22227]]），这消除了 Ractor 可扩展性的一大障碍。每个 Ractor 都在自己的线程上回收自己的堆，不会暂停其他 Ractor；只有在确实需要时才会执行全局停止（stop-the-world）垃圾回收。

这里有一个简单的基准测试：主 Ractor（或父进程）会生成 20000×N 个 JSON 文档，并将它们交给 N 个 worker 解析。Ractor 通过 `send(move: true)` 接收每个文档，这会在不复制字符串的情况下移动它；fork 出的进程则通过管道接收该文档（单位：秒，越低越好；x86_64 Linux，16 个逻辑 CPU，两个版本均使用 json 3.3.2，取 5 次运行的中位数）：

| | N=1 | N=2 | N=4 | N=8 | N=16 |
|---|---|---|---|---|---|
| Ruby 4.0 Ractor | 0.46 | 0.68 | 1.20 | 2.72 | 8.27 |
| Ruby 4.1 Ractor | 0.49 | 0.53 | 0.53 | 0.60 | 0.96 |
| Ruby 4.0 fork | 0.45 | 0.46 | 0.52 | 0.85 | 1.35 |
| Ruby 4.1 fork | 0.41 | 0.44 | 0.51 | 0.81 | 1.26 |

在 16 个 worker 时，Ruby 4.1 的 Ractor 比 Ruby 4.0 的 Ractor 快 8.6 倍；在 worker 数为 8 或更多时，它还比 fork 出的进程更快。

我们还改进了 Ractor 规范，使 Ractor 程序更易于编写和理解。例如，现在一个类只能由创建它的 Ractor 修改；`Ractor.new` 的块可以读取引用可共享对象的外部局部变量；接收操作现在支持 `timeout:` 参数。详情请参见 [相关新闻](https://docs.ruby-lang.org/en/4.1/NEWS_md.html)。

基于这些改进，以及可扩展性更好的 M:N 线程调度器等性能改进以及规范方面的改进，`Ractor.new` 不再输出“实验性”警告。Ractor 仍然是实验性特性，但现在已经更接近到达成熟状态。

## 更好的 Windows 支持

使用 Microsoft Visual C++ (mswin) 构建的 Windows 版 Ruby 现在可以运行 YJIT，并且已发布适用于 x64 和 arm64 的官方二进制包。

* YJIT 现在支持 x64 和 arm64 上的 Windows (mswin)。[[Feature #18439]]
* 使用 MSVC 构建的 Ruby 官方二进制包已发布在 <https://cache.ruby-lang.org/pub/ruby/binaries/mswin64/>，适用于 x64 和 arm64，同时还提供基于 master 分支的每日构建。[[Misc #22180]]
* 在 64 位 mswin 上，String、Array 和 MatchData 现在可以达到 2GiB 或更长。为此必须重新构建 C 扩展。[[Feature #22400]]
* arm64 Windows 现在已在 CI 中进行构建和测试，并且 Ruby 可以使用 clang-cl 构建。
* 超过 260 个字符的路径无需 `LongPathsEnabled` 注册表值即可正常使用。[[Bug #18947]]

## Ruby Box 错误修复

许多关于 Ruby Box（Ruby 4.0 引入的实验性特性）的错误已修复，使其在 Ruby Box 内外的行为保持一致。这些修复旨在尽可能保留启用 Ruby Box 时的行为一致性。Ruby Box 本身的功能和方法没有重大变化。

Ruby Box 在 Ruby 4.1 中仍是实验性特性。

## 其他重要变化

```ruby
# 相对于当前文件自动加载文件，类似 require_relative
autoload_relative :Parser, "parser"

class Animal; end
class Dog < Animal; end
class Puppy < Dog; end
Animal.descendants #=> [Dog, Puppy]

# 不使用 FileUtils 实现 mkdir -p 和 rm -r
Dir.mkdir("tmp/cache/assets", parents: true)
File.unlink("tmp", recursive: true)

[1, 2, 1, 2].index(1, offset: 1)              #=> 2
(1..10).clamp(3, 5)                           #=> 3..5
0b1011.bit_count                              #=> 3
/(\d+)-(\d+)/.match("2026-12").integer_at(1)  #=> 2026
ENV.fetch_values("HOME", "USER")              #=> ["/home/matz", "matz"]
```

[[Feature #15330]] [[Feature #9779]] [[Feature #22312]] [[Feature #17056]] [[Feature #22175]] [[Feature #20163]] [[Feature #21932]] [[Feature #21781]]

还新增了 `Proc#refined` [[Feature #22097]]、String 上的位操作 [[Feature #22118]]，以及 `pack` 和 `unpack` 对 LEB128 的支持 [[Feature #21785]]。

调试器（`rdbg` 命令）新增了面向编程智能体的功能：`--batch` 可在无需控制台输入的情况下运行，`--break` 可在启动时设置断点或日志点（`log:`，会输出内容而不停止）。在让编程智能体调试 Ruby 代码时，请让它查看 `rdbg --help`。

## 性能改进

* 默认 GC 使用 bump pointer 分配器，代替 free list。[[PR #17201]]
* `error_highlight`、`did_you_mean` 和 `syntax_suggest` 现在在首次显示错误消息时加载，而不是在启动时加载，从而缩短启动时间。[[Feature #21951]]
* M:N 线程调度器能够随等待线程和 Ractor 数量扩展。
* 在 Windows 上，`sleep(0.001)` 现在约耗时从 15.6 毫秒缩短为 1.5 毫秒。
* YJIT 可通过 `RubyVM::YJIT.max_compile_time_ns=` 接受编译时间预算，从而将预热开销分摊到更长的时间段。[[Feature #22236]]

## 兼容性问题

* 现在所有 `Regexp` 实例都是冻结的。[[Feature #8948]]
* `Symbol#to_s` 现在返回冻结的字符串。[[Feature #22137]]
* `ObjectSpace._id2ref` 已被移除。[[Feature #22135]]
* `Set#to_set`、`Range#to_set` 和 `Enumerable#to_set` 不再接受参数。[[Feature #21390]]
* `ruby2_keywords` 已弃用，并将在 Ruby 4.4 中移除。[[Feature #22205]]
* 某些 `alias` 和 `alias_method` 的用法会触发弃用警告，并将在 Ruby 4.3 中发生变化。[[Bug #22276]] [[Bug #22273]]
* Ractor 不再能够修改其他 Ractor 所拥有的类；在非主 Ractor 中，`at_exit` 和 `END {}` 会抛出 `Ractor::IsolationError`。[[Feature #22226]] [[Feature #22139]]
* prism、tsort 和 win32-registry 现在是绑定 gem，因此在 Bundler 下必须将它们加入 Gemfile。正在运行的解释器的解析器可通过 `Ruby::Prism` 使用。[[Bug #22379]] [[Feature #21442]] [[Bug #21855]]
* `net-ftp` 和 `net-pop` 不再随 Ruby 捆绑提供。它们仍可从 rubygems.org 安装。[[Feature #21835]]
* `require "net/http"` 不再加载 resolv。
* 已弃用多年的 C API 已被移除。[[Feature #21768]]

Windows 特有的变更以及其他 C API 更新，请参见 [相关新闻](https://docs.ruby-lang.org/en/4.1/NEWS_md.html)。

## 支持的平台

* 移除了对 20 个供应商已结束支持的平台（例如 AmigaOS、IRIX 和 NeXTSTEP）以及旧版本 Cygwin、Solaris 和 Linux 的支持代码。
* 使用 MSVC 构建的 Ruby 需要 Windows 10 版本 1809、Windows Server 2019 或更高版本，并且构建它需要 Visual Studio 2017 15.8 或更高版本。
* macOS 上的 Ruby 需要 Mac OS X 10.6 或更高版本。

## 标准库更新

Ruby 4.1 捆绑了 RubyGems 和 Bundler 4.1。

* [RubyGems/Bundler 4.1 的新特性 - RubyGems 博客](https://blog.rubygems.org/2026/11/16/whats-new-rubygems-bundler-4-1.html)
* [4.1.0 已发布 - RubyGems 博客](https://blog.rubygems.org/2026/11/16/4.1.0-released.html)
* [4.1.1 已发布 - RubyGems 博客](https://blog.rubygems.org/2026/11/25/4.1.1-released.html)
* [4.1.2 已发布 - RubyGems 博客](https://blog.rubygems.org/2026/12/09/4.1.2-released.html)

31 个默认 gem 和 24 个绑定 gem 已更新。版本信息请参见 [相关新闻](https://docs.ruby-lang.org/en/4.1/NEWS_md.html)。

更多详情，请参见 [新闻](https://docs.ruby-lang.org/en/4.1/NEWS_md.html) 或 [提交日志](https://github.com/ruby/ruby/compare/v4.0.0...{{ release.tag }})。

自 Ruby 4.0.0 以来，这些变更共计：[{{ release.stats.files_changed }} 个文件变更，新增 {{ release.stats.insertions }} 行(+)，删除 {{ release.stats.deletions }} 行(-)](https://github.com/ruby/ruby/compare/v4.0.0...{{ release.tag }}#file_bucket)！

圣诞快乐，新年快乐，祝您在 Ruby 4.1 中编程愉快！

## 下载

* <{{ release.url.gz }}>

      文件大小: {{ release.size.gz }}
      SHA1: {{ release.sha1.gz }}
      SHA256: {{ release.sha256.gz }}
      SHA512: {{ release.sha512.gz }}

* <{{ release.url.xz }}>

      文件大小: {{ release.size.xz }}
      SHA1: {{ release.sha1.xz }}
      SHA256: {{ release.sha256.xz }}
      SHA512: {{ release.sha512.xz }}

* <{{ release.url.zip }}>

      文件大小: {{ release.size.zip }}
      SHA1: {{ release.sha1.zip }}
      SHA256: {{ release.sha256.zip }}
      SHA512: {{ release.sha512.zip }}

新增适用于 Windows (mswin) 的二进制包。这些包需要 [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist)。

* <https://cache.ruby-lang.org/pub/ruby/binaries/mswin64/ruby-4.1.0-x64-mswin64_140.zip>

      文件大小: 22363311
      SHA1: 20038c054819dd4230403c055a59d9fc2d22fb0c
      SHA256: b08ffbb1931dd84302df00c7fd0d519bef256b992b9900529e98f2460bdcb965
      SHA512: e09636ef76b252682c6f97a93140bfaa00e4f7daf2150aadadb54dca81a7f11e40bcb10d35bdb61da02b5930cd52741abfa4a704b1cc4f6128970cecba69ef13

* <https://cache.ruby-lang.org/pub/ruby/binaries/mswin64/ruby-4.1.0-arm64-mswin64_140.zip>

      文件大小: 22281257
      SHA1: 5aab49e7b43c6d58bcbfb38b24e46d21a4e0a24e
      SHA256: 05b34c09eee7616b2a0df1eb27fe7bb139efcfd11d67b88d27ed150f7ff63843
      SHA512: 2148e65f39d12d00bb44d212f54afe43482b22c1ea2659307cd37df3eca6cb1a565877900a78ddd8c3bc4f50200d43081add85d21d18a29cf66c329c051cf471

## Ruby 是什么

Ruby 最初由 Matz（松本行弘，Yukihiro Matsumoto）于 1993 年开发，
现在以开源软件的形式开发。它可以在多个平台上运行，并在全球得到广泛使用，尤其是 Web 开发领域。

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
[Feature #22312]: https://bugs.ruby-lang.org/issues/22312
[Feature #22400]: https://bugs.ruby-lang.org/issues/22400
[Misc #22180]: https://bugs.ruby-lang.org/issues/22180
[PR #17201]: https://github.com/ruby/ruby/pull/17201
[GH-drb #62]: https://github.com/ruby/drb/pull/62
[GH-openssl #1062]: https://github.com/ruby/openssl/pull/1062
[GH-rubygems #9697]: https://github.com/ruby/rubygems/pull/9697
[GH-rubygems #10174]: https://github.com/ruby/rubygems/pull/10174
