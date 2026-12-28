---
layout: news_post
title: "GitLab'ın CVE-2026-89078, CVE-2026-93577, CVE-2026-97229 ve CVE-2026-110264 kayıtlarıyla ilgili Regexp derleme düzeltmeleri"
author: "k0kubun"
translator: "Ender Ahmet Yurt"
date: 2026-10-23 03:11:22 +0000
tags: security
lang: tr
---

Ruby 4.0.9, 3.4.12 ve 3.3.13'ü yayınladık. Bu sürümler, Ruby'nin düzenli ifade motorundaki (Onigmo) birkaç hatayı düzeltir. GitLab, bu hataların GitLab sunucularında uzaktan kod yürütmek için kullanılabileceğini tespit etti. GitLab bu sorunlar için dört CVE yayınladı; Ruby sürümleri de Ruby'deki temel hataların düzeltmelerini içeriyor.

## Arka plan

GitLab, CI yapılandırmasındaki desenler gibi, kullanıcılarının verdiği düzenli ifadeleri `Regexp.new` ile derler. GitLab, özel olarak hazırlanmış desenlerin Ruby tarafından derlenirken belleği bozabildiğini ve bunun GitLab sunucularında uzaktan kod yürütmeye dönüştürülebildiğini tespit etti. GitLab, dağıttığı Ruby'yi yamalayarak bu sorunları kendi sürümlerinde giderdi ve aşağıdaki CVE tanımlayıcılarını atadı:

* [CVE-2026-89078](https://www.cve.org/CVERecord?id=CVE-2026-89078): Düzenli İfade Ayrıştırıcısında çift serbest bırakma sorunu ([GitLab 19.4.1](https://docs.gitlab.com/releases/patches/patch-release-gitlab-19-4-1-released/))
* [CVE-2026-93577](https://www.cve.org/CVERecord?id=CVE-2026-93577): Düzenli İfade Derleyicisinde tamsayı taşması sorunu ([GitLab 19.4.1](https://docs.gitlab.com/releases/patches/patch-release-gitlab-19-4-1-released/))
* [CVE-2026-97229](https://www.cve.org/CVERecord?id=CVE-2026-97229): CI/CD Düzenli İfade Derleyicisinde tamsayı taşması sorunu ([GitLab 19.4.2](https://docs.gitlab.com/releases/patches/patch-release-gitlab-19-4-2-released/))
* [CVE-2026-110264](https://www.cve.org/CVERecord?id=CVE-2026-110264): Düzenli İfade Derleyicisinde tamsayı taşması sorunu ([GitLab 19.5.1](https://docs.gitlab.com/releases/patches/patch-release-gitlab-19-5-1-released/))

## Ruby'deki düzeltmeler

Aşağıdaki tablo, her CVE'nin arkasındaki hatayı düzelten Ruby değişikliğini ve her serinin bu değişikliği içeren ilk sürümünü gösterir.

| CVE | Ruby'deki hata | Değişiklik | Ruby duyurusu | Ruby 4.0 | Ruby 3.4 | Ruby 3.3 |
|---|---|---|---|---|---|---|
| CVE-2026-89078 | Bir desenin ayrıştırılması bir alternatiften sonra başarısız olduğunda çift serbest bırakma | [#13332](https://github.com/ruby/ruby/pull/13332) | [GHSA-gfj3-8wj9-qx8p](https://github.com/ruby/ruby/security/advisories/GHSA-gfj3-8wj9-qx8p) | 4.0.0 | 3.4.12 | 3.3.13 |
| CVE-2026-93577, CVE-2026-97229 | Derlenmiş bir desenin boyutunda tamsayı taşması | [#19020](https://github.com/ruby/ruby/pull/19020) | [GHSA-22mf-ggw7-pxfx](https://github.com/ruby/ruby/security/advisories/GHSA-22mf-ggw7-pxfx) | 4.0.8 | 3.4.12 | 3.3.13 |
| CVE-2026-110264 | Çok sayıda tekrar içeren bir desende dahili kimliklerin taşması | [#16801](https://github.com/ruby/ruby/pull/16801) | [GHSA-qm4g-8pfh-6996](https://github.com/ruby/ruby/security/advisories/GHSA-qm4g-8pfh-6996) | 4.0.9 | 3.4.12 | 3.3.13 |

Ruby 4.0.9, 3.4.12 ve 3.3.13 bu düzeltmelerin tümünü içerir.

## Kimler etkileniyor

Bu hatalara yalnızca, bir uygulama saldırganın kontrol ettiği bir dizeden düzenli ifade derlediğinde ulaşılır; örneğin dizeyi `Regexp.new`, `Regexp.union` veya `Regexp.compile`'a geçirerek ya da `/#{input}/` gibi bir düzenli ifade değişmezinin içine yerleştirerek. Yalnızca kendi geliştiricilerinin yazdığı düzenli ifadeleri kullanan uygulamalar etkilenmez.

`Regexp.timeout` bu hatalara karşı koruma sağlamaz. Desenlerin uzunluğunu sınırlamak da güvenilir bir koruma değildir, çünkü bu hataların bazıları kısa desenlerle tetiklenebilir.

## Önerilen işlem

Ruby 4.0.9, 3.4.12, 3.3.13 veya daha yeni bir sürüme güncellemenizi öneririz.

Güncelleme yapamıyorsanız, lütfen güvenilmeyen girdilerden düzenli ifade derlemekten kaçının.

Ruby 3.3, normalde yalnızca güvenlik açıklarına yönelik düzeltmeler yayınladığımız güvenlik bakımı aşamasındadır. GitLab, bu hatalara dayanan sorunlara CVE atadığı için Ruby 3.3.13 bu düzeltmeleri istisna olarak içerir.

## CVE tanımlayıcıları hakkında

Güncelleme (2026-11-20): Ruby'deki bu güvenlik açıklarının CVE tanımlayıcıları, GitLab'ın atadıklarıdır: CVE-2026-89078, CVE-2026-93577, CVE-2026-97229 ve CVE-2026-110264. Ruby duyuruları için ayrı tanımlayıcılar talep ettik, ancak CVE Programı, birden çok ürünün paylaştığı koddaki bir güvenlik açığına tek bir tanımlayıcı atar ve GitLab, dağıttığı Ruby üzerinden etkilenmektedir. Bu sorunları, örneğin bir güvenlik tarayıcısında takip ederken lütfen bu tanımlayıcıları yukarıdaki tabloda listelenen Ruby duyurularıyla birlikte kullanın. CVE kayıtları şu anda etkilenen ürün olarak yalnızca GitLab'ı listeliyor. Kayıtların bakımını yapan GitLab'dan Ruby'yi de eklemesini istedik.

Güncelleme (2026-11-17): Bu sorunları artık Ruby'deki güvenlik açıkları olarak ele alıyoruz. Her biri için ruby/ruby deposunda, yukarıdaki tabloda listelenen bir güvenlik duyurusu yayınladık.

Bu sayfayı ilk yayınladığımızda, aşağıdaki nedenle bu düzeltmeler için Ruby'de CVE tanımlayıcısı talep etmemiştik.

Ruby, güvenilmeyen girdiden oluşturulan bir düzenli ifadeyi derlemeyi ve kullanmayı genel olarak güvensiz kabul etmiştir. Bunu [CVE-2022-28738]({% link en/news/_posts/2022-04-12-double-free-in-regexp-compilation-cve-2022-28738.md %}) duyurusunda belirtmiştik; yine de kapsamlı bir değerlendirmenin ardından Regexp derlemesindeki bir çift serbest bırakma hatasını güvenlik açığı olarak ele almıştık. Aynısını [CVE-2024-27282]({% link en/news/_posts/2024-04-23-arbitrary-memory-address-read-regexp-cve-2024-27282.md %}) için de yaptık.

Ancak [Regexp belgeleri](https://docs.ruby-lang.org/en/master/Regexp.html#class-Regexp-label-Timeouts) güvenilmeyen desenleri yalnızca hizmet reddi açısından ele alıyor ve bunlar için zaman aşımı öneriyordu. Güvenilmeyen bir deseni derlemenin Ruby'nin desteklediği bir kullanım durumu olup olmadığını açıkça belirtmiyordu. O zamandan beri bunu tartıştık ve güvenilmeyen bir desenin derlenmesiyle ulaşılabilen bellek bozulmasının Ruby'de bir güvenlik açığı olduğuna karar verdik. Yukarıdaki duyuruları bu nedenle yayınladık.

## Teşekkürler

[#19020](https://github.com/ruby/ruby/pull/19020) ile düzeltilen tamsayı taşmasını GitLab'ın hata ödül programı aracılığıyla keşfeden Johan Carlsson'a ([joaxcar](https://github.com/joaxcar)) ve bu sorunları bize bildirip düzeltmeleri koordine eden GitLab'a teşekkürler.

## Geçmiş

* İlk olarak 2026-10-23 03:11:22 (UTC) tarihinde yayınlandı
* 2026-11-17 04:28:40 (UTC) tarihinde güncellendi: Ruby güvenlik duyuruları eklendi ve bu sayfa güvenlik duyurusu olarak işaretlendi
* 2026-11-20 00:37:50 (UTC) tarihinde güncellendi: GitLab'ın atadığı CVE tanımlayıcılarının Ruby'deki bu güvenlik açıklarının tanımlayıcıları olduğu belirtildi
