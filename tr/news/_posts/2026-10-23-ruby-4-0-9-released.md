---
layout: news_post
title: "Ruby 4.0.9 Yayınlandı"
author: k0kubun
translator: "Ender Ahmet Yurt"
date: 2026-10-23 03:11:22 +0000
lang: tr
---

Ruby 4.0.9 yayınlandı.

Bu sürüm, GitLab'ın CVE-2026-110264 kaydının dayandığı bir Regexp derleme hatasının düzeltmesini içerir.
Ayrıntılar için lütfen aşağıdaki konuya bakın.

* [GitLab'ın CVE-2026-89078, CVE-2026-93577, CVE-2026-97229 ve CVE-2026-110264 kayıtlarıyla ilgili Regexp derleme düzeltmeleri]({% link tr/news/_posts/2026-10-23-regexp-fixes-for-gitlab-cves.md %})

Daha fazla ayrıntı için lütfen [GitHub sürümlerine](https://github.com/ruby/ruby/releases/tag/v4.0.9) bakın.

## İndir

{% assign release = site.data.releases | where: "version", "4.0.9" | first %}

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

## Yayın Yorumu

Bu yayını yapmamızda bize yardımcı olan birçok geliştirici, katkıcı ve hata bildirimi sağlayan kullanıcılara teşekkür ederiz.
Katkılarınız için teşekkürler.
