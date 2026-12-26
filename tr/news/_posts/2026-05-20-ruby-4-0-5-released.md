---
layout: news_post
title: "Ruby 4.0.5 Yayınlandı"
author: k0kubun
translator: "Ender Ahmet Yurt"
date: 2026-05-20 00:12:20 +0000
lang: tr
---

Ruby 4.0.5 yayınlandı.

Bu sürüm yalnızca
[CVE-2026-46727: pthread tabanlı getaddrinfo zaman aşımı işleyicisinde serbest bırakılmış belleğin kullanımı](/tr/news/2026/05/20/getaddrinfo-cve-2026-46727/)
için bir güvenlik düzeltmesini ve Ruby 4.0.4'te C yerel ayarı altında ortaya çıkan bir derleme sistemi gerilemesinin düzeltmesini içerir [[Bug #22065]](https://bugs.ruby-lang.org/issues/22065).

Daha fazla ayrıntı için lütfen [GitHub sürümlerine](https://github.com/ruby/ruby/releases/tag/v4.0.5) bakın.

## Yayın Takvimi

En son kararlı Ruby sürümünü (şu anda Ruby 4.0), en son *olağan* yayından sonra her iki ayda bir yayınlamayı planlıyoruz. Ruby 4.0.6 Temmuz'da, 4.0.7 Eylül'de ve 4.0.8 Kasım'da yayınlanacak.

Kullanıcıları önemli ölçüde etkileyen bir değişiklik ortaya çıkarsa, planlanan zamandan önce bir yayın yapılabilir ve sonraki takvim buna göre kayabilir.

## İndir

{% assign release = site.data.releases | where: "version", "4.0.5" | first %}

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
