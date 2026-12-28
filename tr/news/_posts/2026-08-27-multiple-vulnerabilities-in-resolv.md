---
layout: news_post
title: "Güvenlik duyuruları: CVE-2026-80212 ve CVE-2026-80213"
author: "hsbt"
translator: "Ender Ahmet Yurt"
date: 2026-08-27 00:00:00 +0000
tags: security
lang: tr
---

Ruby ile paketlenen `resolv` gem'inde iki güvenlik açığı keşfedildi. Bu açıklara [CVE-2026-80212](https://www.cve.org/CVERecord?id=CVE-2026-80212) ve [CVE-2026-80213](https://www.cve.org/CVERecord?id=CVE-2026-80213) CVE tanımlayıcıları atanmıştır. resolv gem'ini güncellemenizi öneririz.

## CVE-2026-80212: Kötü amaçlı DNS yanıtlarıyla belleğin tüketilmesi

Webhook hedefi veya kullanıcının verdiği bir URL gibi, saldırganın etkileyebildiği bir sunucu adını çözümleyen bir uygulama, sınırsız bellek tüketmeye zorlanabilir. Saldırgan bir alan adını kendi kontrolündeki bir ad sunucusuna yönlendirir ve kütüphanenin kalıcı olarak sakladığı yanıtlar döndürür. Tekrarlanan sorgular, bellek tükenip hizmet durana kadar süreci büyütür.

## CVE-2026-80213: Sunucu adı doğrulamasının atlatılması

Bir sunucu adını izin listesine veya SSRF filtresine göre denetleyip ardından çözümleyen bir uygulama, denetlediğinden farklı bir alan adını sorgulamaya zorlanabilir. Doğrulamadan geçen dize ile ağa ulaşan ad aynı değildir, bu nedenle bağlantı uygulamanın hiç onaylamadığı bir sunucuda sonlanabilir. Bunun için DNS uzunluk sınırlarını aşan bir sunucu adı gerekir; dolayısıyla 255 oktetten uzun adları veya 63 oktetten uzun etiketleri reddeden doğrulamalar etkilenmez.

## Etkilenen sürümler

* resolv gem 0.4.0 ile 0.7.1 arasındaki sürümler
* resolv gem 0.3.1 ve önceki sürümler

Ruby ile paketlenen sürüm seriye göre değişir: Ruby 4.0 resolv 0.7.0, Ruby 3.4 0.7.1 ve Ruby 3.3 0.3.1 ile gelir.

## Neleri kontrol etmelisiniz

Yalnızca adları bu gem aracılığıyla çözümleyen kod etkilenir. `Net::HTTP` ve `TCPSocket` üzerine kurulu her şey dahil olmak üzere sıradan soket bağlantıları işletim sisteminin çözümleyicisini kullanır ve etkilenmez. `Net::HTTP` bu gem'i yükler, ancak yalnızca IP adresi düzenli ifadeleri için; yani gem'in yüklü olması tek başına risk altında olduğunuzu göstermez.

Bir uygulama etkilenen koda, `Resolv`'u doğrudan çağırarak, tüm soket ad çözümlemesini bu gem üzerinden yönlendiren `resolv-replace`'i yükleyerek veya adları bu şekilde çözümleyen bir bağımlılık aracılığıyla ulaşır. Kendi kodunuzun yanı sıra bağımlılıklarınızı da kontrol edin.

## Önerilen işlem

resolv gem'ini 0.7.2 sürümüne güncelleyin. Ruby 3.3 serisi için 0.3.2 sürümüne güncelleyin.

Ruby 3.2 serisiyle gelen 0.2.x hattı için bir sürüm planlanmamaktadır, çünkü bu serinin destek süresi sona ermiştir. Bu seride bunun yerine resolv 0.7.2'yi kurun.

## Teşekkürler

Bu sorunları keşfeden [dalifit](https://hackerone.com/dalifit)'e teşekkürler.

## Geçmiş

* İlk olarak 2026-08-27 00:00:00 (UTC) tarihinde yayınlandı
