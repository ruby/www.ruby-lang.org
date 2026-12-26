---
layout: news_post
title: "Güvenlik duyuruları: Regexp ve String büyük/küçük harf dönüşümünde birden çok güvenlik açığı"
author: "mame"
translator: "Ender Ahmet Yurt"
date: 2026-11-18 22:00:00 +0000
tags: security
lang: tr
---

Ruby'nin düzenli ifade motorunda ve dizelerin büyük/küçük harf dönüşümünde yedi güvenlik açığı keşfedildi. Bunların bazılarının uzaktan kod yürütmeyi tetiklemek için kullanılabileceğini kanıtlayan PoC'lerden haberdarız. Bunları düzeltmek için Ruby 4.0.10, 3.4.13 ve 3.3.14'ü yayınladık. Güncellemenizi şiddetle öneririz.

Bu güvenlik açıkları için CVE tanımlayıcıları talep edildi ancak henüz atanmadı. Bu nedenle bu duyuru, açıklara GitHub Security Advisory (GHSA) tanımlayıcılarıyla atıfta bulunur.

## [GHSA-34m4-m9fh-gqp5](https://github.com/ruby/ruby/security/advisories/GHSA-34m4-m9fh-gqp5): Dizelerin büyük/küçük harf dönüşümünde heap tampon taşması

Ruby'de, dizelerin büyük/küçük harf dönüşümünde bir baytlık heap tabanlı tampon taşması vardır. Özel olarak hazırlanmış bir dizenin büyük/küçük harfe dönüştürülmesi uzaktan kod yürütmeye olanak tanıyabilir. Bu kusurun bazı senaryolarda RCE'yi tetiklemek için kullanılabileceğini kanıtlayan PoC'lerden haberdarız.

## [GHSA-7x2q-68qv-6p8x](https://github.com/ruby/ruby/security/advisories/GHSA-7x2q-68qv-6p8x): Düzenli ifade derlemesinde çift serbest bırakma

Ruby'nin düzenli ifade motorunda bir çift serbest bırakma hatası vardır. Özel olarak hazırlanmış bir düzenli ifade deseninin derlenmesi, saldırganın kontrol ettiği desenleri derleyen uygulamalarda uzaktan kod yürütmeye olanak tanıyabilir. Bu kusurun bazı senaryolarda RCE'yi tetiklemek için kullanılabileceğini kanıtlayan PoC'lerden haberdarız.

## [GHSA-87fm-7w84-j2px](https://github.com/ruby/ruby/security/advisories/GHSA-87fm-7w84-j2px): Dizelerin büyük/küçük harf dönüşümünde tamsayı taşması

Ruby'de, dizelerin büyük/küçük harf dönüşümünde heap tabanlı tampon taşmasına neden olan bir tamsayı taşması vardır. Özel olarak hazırlanmış bir dizenin büyük/küçük harfe dönüştürülmesi uzaktan kod yürütmeye olanak tanıyabilir. Bu kusurun bazı senaryolarda RCE'yi tetiklemek için kullanılabileceğini kanıtlayan PoC'lerden haberdarız.

## [GHSA-wpqw-5qxg-m68r](https://github.com/ruby/ruby/security/advisories/GHSA-wpqw-5qxg-m68r): Büyük/küçük harfe duyarsız düzenli ifade eşleştirmesinde sınır dışı okuma

Ruby'nin düzenli ifade motorunda bir sınır dışı okuma hatası vardır. Özel olarak hazırlanmış bir düzenli ifade deseniyle eşleştirme yapmak, saldırganın kontrol ettiği desenleri kullanan uygulamalarda uzaktan kod yürütmeye olanak tanıyabilir. Bu kusurun saldırganın kontrol edebildiği bir şekilde bellek bozulmasına yol açabileceğini kanıtlayan PoC'lerden haberdarız.

## [GHSA-3p8q-wmhx-vm2w](https://github.com/ruby/ruby/security/advisories/GHSA-3p8q-wmhx-vm2w): Düzenli ifade derlemesinde heap tampon taşması

Ruby'nin düzenli ifade motorunda, heap tabanlı tampon taşmasına neden olan bir tamsayı taşması vardır. Özel olarak hazırlanmış bir düzenli ifade deseninin derlenmesi, saldırganın kontrol ettiği desenleri derleyen uygulamalarda uzaktan kod yürütmeye olanak tanıyabilir. Bu kusurun bazı senaryolarda RCE'yi tetiklemek için kullanılabileceğini kanıtlayan PoC'lerden haberdarız.

## [GHSA-7whj-cfh7-xgm4](https://github.com/ruby/ruby/security/advisories/GHSA-7whj-cfh7-xgm4): Regexp#to_s'te heap tampon taşması

Ruby'nin `Regexp#to_s` metodunda heap tabanlı bir tampon taşması vardır. Özel olarak hazırlanmış bir düzenli ifadenin dizeye dönüştürülmesi, saldırganın kontrol ettiği desenleri derleyen uygulamalarda bilgi ifşasına veya uzaktan kod yürütmeye olanak tanıyabilir. Bu kusurun bazı senaryolarda RCE'yi tetiklemek için kullanılabileceğini kanıtlayan PoC'lerden haberdarız.

## [GHSA-pvgc-g7gj-pv6h](https://github.com/ruby/ruby/security/advisories/GHSA-pvgc-g7gj-pv6h): Büyük/küçük harfe duyarsız geri başvuru eşleştirmesinde sınır dışı okuma

Ruby'nin düzenli ifade motorunda bir sınır dışı okuma hatası vardır. Özel olarak hazırlanmış bir dizenin eşleştirilmesi bellek içeriğini ifşa edebilir veya süreci çökertebilir.

## Etkilenen sürümler

* Ruby 3.3.13 ve önceki sürümler
* Ruby 3.4.0 ile 3.4.12 arasındaki sürümler
* Ruby 4.0.0 ile 4.0.9 arasındaki sürümler

## Önerilen işlem

Ruby 4.0.10, 3.4.13 veya 3.3.14'e güncellemenizi şiddetle öneririz.

Ruby 3.3 güvenlik bakımı aşamasındadır. Ruby 3.2 ve öncesinin destek süresi sona ermiştir ve bu düzeltmeleri almayacaktır.

## Teşekkürler

* GHSA-34m4-m9fh-gqp5: Stephan Lipp (Ada Logics) ve Anthropic
* GHSA-7x2q-68qv-6p8x: Stephan Lipp (Ada Logics) ve Anthropic
* GHSA-87fm-7w84-j2px: [baba__yaga](https://hackerone.com/baba__yaga)
* GHSA-wpqw-5qxg-m68r: Stephan Lipp (Ada Logics) ve Anthropic
* GHSA-3p8q-wmhx-vm2w: [aphantom](https://hackerone.com/aphantom)
* GHSA-7whj-cfh7-xgm4: Stephan Lipp (Ada Logics) ve Anthropic
* GHSA-pvgc-g7gj-pv6h: Hiroya Fujinami ve Hiroshi SHIBATA

## Geçmiş

* İlk olarak 2026-11-19 00:00:00 (UTC) tarihinde yayınlandı
