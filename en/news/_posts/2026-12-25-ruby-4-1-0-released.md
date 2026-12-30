---
layout: news_post
title: "Ruby 4.1.0 Released"
author: "naruse"
translator:
date: 2026-12-25 00:00:00 +0000
lang: en
---

{% assign release = site.data.releases | where: "version", "4.1.0" | first %}
We are pleased to announce the release of Ruby {{ release.version }}. Ruby 4.1 makes ZJIT faster, lowers memory usage, supports post-quantum cryptography across the standard libraries, runs garbage collection per Ractor, brings YJIT and official binaries to Windows, and adds many improvements.

## ZJIT gets faster

ZJIT is a just-in-time (JIT) compiler introduced in Ruby 4.0 as the next generation of YJIT. ZJIT is ready for production use in Ruby 4.1, and we encourage YJIT users to try it and keep whichever of the two is faster for their application.

On [rubybench](https://rubybench.github.io/) as of December 22, ZJIT is faster than YJIT on 30 of 49 benchmarks, excluding microbenchmarks, but about 3% slower on average on the 16 closest to real applications.

ZJIT now inlines small methods and the blocks passed to them. For example, it can compile this `each` and its block into a single loop, with no calls left:

```ruby
def sum(numbers)
  total = 0
  numbers.each { |n| total += n }
  total
end
```

It also speeds up many `super` calls and calls with blocks, splats or keyword arguments by calling the method directly, and more code stays compiled while multiple Ractors are running. See [our blog post](https://railsatscale.com/2026-12-22-is-zjit-as-fast-as-yjit-yet/) for more about ZJIT's performance.

To use ZJIT, run Ruby with `--zjit` instead of `--yjit`. In Rails applications, we recommend setting `config.yjit = false` and calling `RubyVM::ZJIT.enable` in an initializer, so that ZJIT compiles less code that is only used during boot. ZJIT supports macOS, Linux and BSD on x86-64 and arm64, and building it requires Rust 1.85.0 or later.

## Lower memory usage

On railsbench, a Rails benchmark, Ruby 4.1 uses less memory than any other version since Ruby 3.2. It takes 96 MB, 16% less than Ruby 4.0.

Most of this comes from storing instruction sequences, Ruby's internal representation of code, more compactly. The GC now has 12 slot sizes instead of 5, so that objects waste less space, and small hashes take as little as 64 bytes instead of 160. With a JIT enabled, forking web servers can also share more memory between processes. See [our blog post](https://railsatscale.com/2026-12-19-ruby-4-1-is-the-most-memory-efficient-version-of-ruby/) for more about memory usage in Ruby 4.1.

## Post-quantum cryptography support

A sufficiently powerful quantum computer could break the classical
public-key cryptography widely used today, such as RSA and elliptic curve
cryptography. Post-quantum cryptography (PQC) is designed to resist such
attacks. NIST has standardized the PQC algorithms ML-KEM (FIPS 203),
ML-DSA (FIPS 204), and SLH-DSA (FIPS 205).

Ruby already supports these algorithms through the openssl library
(`openssl` gem) when built against OpenSSL 3.5 or later, or an
OpenSSL-compatible library that supports them.
Ruby 4.1 extends this support across the
standard libraries, including default and bundled gems. [[Feature #22068]]

Note that using PQC is optional. This is not specific to Ruby 4.1; it
also applies to older Ruby versions. You can still use classical cryptographic
algorithms. Ruby inherits the defaults of the SSL library. If the library supports PQC, TLS uses a key exchange that includes PQC by default.

Ruby 4.1's notable changes related to PQC:

* The openssl library adds `OpenSSL::PKey::PKey#encapsulate` and
  `#decapsulate` for key encapsulation mechanisms (KEMs), such as ML-KEM
  [[GH-openssl #1062]].
* RubyGems signs gems with ML-DSA. `gem cert --build` now creates an
  ML-DSA-65 key by default, falling back to RSA when OpenSSL does not
  support ML-DSA, and `gem install -P HighSecurity` verifies such
  signatures. RubyGems and Bundler also accept ML-DSA client
  certificates for gem servers. [[GH-rubygems #9697]] [[GH-rubygems #10174]]
* dRuby (the drb library) supports PQC over the drbssl
  protocol with both the existing `:SSL*` config options and the new
  `:SSLContext` option added in Ruby 4.1. When both peers use OpenSSL 3.5
  or later, a hybrid PQC key exchange such as X25519MLKEM768 is used by
  default, and a PQC certificate such as ML-DSA can be set via
  `:SSLCertificate` and `:SSLPrivateKey`. To use multiple certificates,
  such as ML-DSA and RSA, or to specify key exchange groups, use the
  `:SSLContext` option, which accepts an `OpenSSL::SSL::SSLContext` object
  directly. [[GH-drb #62]]

## Faster parallel execution with Ractor

With the new Ractor-local GC, the default GC now runs **per Ractor** ([[Feature #22227]]), removing a major obstacle to Ractor scalability. Each Ractor collects its own heap on its own thread without stopping the others, and a stop-the-world collection runs only when it is really needed.

Here is a simple benchmark: the main Ractor (or parent process) generates 20000×N JSON documents and hands them to N workers, which parse them. Ractors receive each document with `send(move: true)`, which moves the string without copying it; forked processes receive it through a pipe (seconds, lower is better; x86_64 Linux, 16 logical CPUs, json 3.3.2 for both versions, median of 5 runs):

| | N=1 | N=2 | N=4 | N=8 | N=16 |
|---|---|---|---|---|---|
| Ruby 4.0 Ractor | 0.46 | 0.68 | 1.20 | 2.72 | 8.27 |
| Ruby 4.1 Ractor | 0.49 | 0.53 | 0.53 | 0.60 | 0.96 |
| Ruby 4.0 fork | 0.45 | 0.46 | 0.52 | 0.85 | 1.35 |
| Ruby 4.1 fork | 0.41 | 0.44 | 0.51 | 0.81 | 1.26 |

Ruby 4.1 Ractors are 8.6x faster than Ruby 4.0 with 16 workers, and faster than forked processes with 8 or more.

We have also improved the Ractor specification to make Ractor programs easier to write and reason about. For example, a class can now be modified only by the Ractor that created it, a `Ractor.new` block can read outer local variables that refer to shareable objects, and receiving accepts a `timeout:`. See [NEWS](https://docs.ruby-lang.org/en/4.1/NEWS_md.html) for details.

With these and other performance improvements, such as a more scalable M:N thread scheduler, and the specification improvements, `Ractor.new` no longer prints the "experimental" warning. Ractor is still experimental, but it is now much closer to leaving that status.

## Better Windows support

Ruby for Windows built with Microsoft Visual C++ (mswin) now runs YJIT, and official binary packages for x64 and arm64 are published.

* YJIT now supports Windows (mswin) on x64 and arm64. [[Feature #18439]]
* Official binary packages of Ruby built with MSVC are published for x64 and arm64 at <https://cache.ruby-lang.org/pub/ruby/binaries/mswin64/>, along with daily builds of master. [[Misc #22180]]
* On 64-bit mswin, String, Array and MatchData can now be 2GiB or longer. C extensions have to be rebuilt for this. [[Feature #22400]]
* arm64 Windows is now built and tested in CI, and Ruby can be built with clang-cl.
* Paths longer than 260 characters work without the `LongPathsEnabled` registry value. [[Bug #18947]]

## Ruby Box bugfixes

Many bugs about Ruby Box, an experimental feature introduced in Ruby 4.0, have been fixed to make behaviors consistent between in and out of Ruby Box. These fixes aim to preserve the behavior of existing code as much as possible when Ruby Box is enabled. There have been no significant changes to the functionality or methods of Ruby Box itself.

Ruby Box is still an experimental feature in Ruby 4.1.

## Other notable changes

```ruby
# autoload a file relative to the current file, like require_relative
autoload_relative :Parser, "parser"

class Animal; end
class Dog < Animal; end
class Puppy < Dog; end
Animal.descendants #=> [Dog, Puppy]

# mkdir -p and rm -r without FileUtils
Dir.mkdir("tmp/cache/assets", parents: true)
File.unlink("tmp", recursive: true)

[1, 2, 1, 2].index(1, offset: 1)              #=> 2
(1..10).clamp(3, 5)                           #=> 3..5
0b1011.bit_count                              #=> 3
/(\d+)-(\d+)/.match("2026-12").integer_at(1)  #=> 2026
ENV.fetch_values("HOME", "USER")              #=> ["/home/matz", "matz"]
```

[[Feature #15330]] [[Feature #9779]] [[Feature #22312]] [[Feature #17056]] [[Feature #22175]] [[Feature #20163]] [[Feature #21932]] [[Feature #21781]]

`Proc#refined` [[Feature #22097]], bit operations on String [[Feature #22118]] and LEB128 in `pack` and `unpack` [[Feature #21785]] are also added.

The debugger (`rdbg` command) has new features for coding agents: `--batch` runs without console input, and `--break` sets breakpoints or logpoints (`log:`, which print values without stopping) at startup. When you have a coding agent debug Ruby code, tell it to check `rdbg --help`.

## Performance improvements

* The default GC allocates objects with a bump pointer allocator instead of a free list. [[PR #17201]]
* error_highlight, did_you_mean and syntax_suggest are loaded on the first error display instead of at boot, which reduces startup time. [[Feature #21951]]
* The M:N thread scheduler scales with the number of waiting threads and Ractors.
* On Windows, `sleep(0.001)` takes about 1.5 ms instead of 15.6 ms.
* YJIT accepts a compilation time budget with `RubyVM::YJIT.max_compile_time_ns=`, which spreads the warmup cost over a longer period. [[Feature #22236]]

## Compatibility issues

* All instances of `Regexp` are now frozen. [[Feature #8948]]
* `Symbol#to_s` now returns a frozen string. [[Feature #22137]]
* `ObjectSpace._id2ref` was removed. [[Feature #22135]]
* `Set#to_set`, `Range#to_set` and `Enumerable#to_set` no longer accept arguments. [[Feature #21390]]
* `ruby2_keywords` is deprecated and will be removed in Ruby 4.4. [[Feature #22205]]
* Some uses of `alias` and `alias_method` emit deprecation warnings and will change in Ruby 4.3. [[Bug #22276]] [[Bug #22273]]
* A Ractor can no longer modify classes owned by another Ractor, and `at_exit` and `END {}` raise `Ractor::IsolationError` in a non-main Ractor. [[Feature #22226]] [[Feature #22139]]
* prism, tsort and win32-registry are now bundled gems, so under Bundler they have to be in the Gemfile. The parser of the running interpreter is available as `Ruby::Prism`. [[Bug #22379]] [[Feature #21442]] [[Bug #21855]]
* net-ftp and net-pop are no longer bundled. They can still be installed from rubygems.org. [[Feature #21835]]
* `require "net/http"` no longer loads resolv.
* C APIs deprecated for many years were removed. [[Feature #21768]]

See NEWS for the changes specific to Windows and the other C API updates.

## Supported platforms

* Support code was removed for 20 platforms whose vendors ended support, such as AmigaOS, IRIX and NeXTSTEP, and for old versions of Cygwin, Solaris and Linux.
* Ruby built with MSVC requires Windows 10 version 1809 or Windows Server 2019 or later, and building it requires Visual Studio 2017 version 15.8 or later.
* Ruby on macOS requires Mac OS X 10.6 or later.

## Standard library updates

Ruby 4.1 bundles RubyGems and Bundler 4.1.

* [What's New in RubyGems/Bundler 4.1 - RubyGems Blog](https://blog.rubygems.org/2026/11/16/whats-new-rubygems-bundler-4-1.html)
* [4.1.0 Released - RubyGems Blog](https://blog.rubygems.org/2026/11/16/4.1.0-released.html)
* [4.1.1 Released - RubyGems Blog](https://blog.rubygems.org/2026/11/25/4.1.1-released.html)
* [4.1.2 Released - RubyGems Blog](https://blog.rubygems.org/2026/12/09/4.1.2-released.html)

31 default gems and 24 bundled gems are updated. See NEWS for their versions.

See [NEWS](https://docs.ruby-lang.org/en/4.1/NEWS_md.html) or [commit logs](https://github.com/ruby/ruby/compare/v4.0.0...{{ release.tag }}) for more details.

With those changes, [{{ release.stats.files_changed }} files changed, {{ release.stats.insertions }} insertions(+), {{ release.stats.deletions }} deletions(-)](https://github.com/ruby/ruby/compare/v4.0.0...{{ release.tag }}#file_bucket) since Ruby 4.0.0!

Merry Christmas, a Happy New Year, and Happy Hacking with Ruby 4.1!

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

Binary packages for Windows (mswin) are also available. They need the [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist).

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

Ruby was first developed by Matz (Yukihiro Matsumoto) in 1993,
and is now developed as Open Source. It runs on multiple platforms
and is used all over the world especially for web development.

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
