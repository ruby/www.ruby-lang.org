---
layout: news_post
title: "Güvenlik duyuruları: CVE-2025-27219, CVE-2025-27220 ve CVE-2025-27221"
author: "hsbt"
translator: "Ender Ahmet Yurt"
date: 2025-02-26 07:00:00 +0000
tags: security
lang: tr
---

CVE-2025-27219, CVE-2025-27220 ve CVE-2025-27221 için güvenlik duyuruları yayınladık. Ayrıntılar için lütfen aşağıyı okuyun.

## CVE-2025-27219: `CGI::Cookie.parse`'ta hizmet reddi

cgi gem'inde DoS'a yol açabilecek bir güvenlik açığı mevcuttur. Bu güvenlik açığına [CVE-2025-27219](https://www.cve.org/CVERecord?id=CVE-2025-27219) CVE tanımlayıcısı atanmıştır. cgi gem'ini güncellemenizi öneririz.

### Ayrıntılar

`CGI::Cookie.parse` metodunun bir çerez dizesini ayrıştırma süresi, bazı durumlarda dizenin uzunluğuna göre doğrusaldan daha hızlı artıyordu. Metoda özel olarak hazırlanmış kötü amaçlı bir çerez dizesi verilmesi hizmet reddine yol açabilir.

Lütfen CGI gem'ini 0.3.5.1, 0.3.7, 0.4.2 veya daha yeni bir sürüme güncelleyin.

### Etkilenen sürümler

* cgi gem <= 0.3.5, 0.3.6, 0.4.0 ve 0.4.1 sürümleri.

### Teşekkürler

Bu sorunu keşfeden [lio346](https://hackerone.com/lio346)'ya teşekkürler. Ayrıca bu güvenlik açığını düzelten [mame](https://github.com/mame)'ye de teşekkürler.

## CVE-2025-27220: `CGI::Util#escapeElement`'te ReDoS

cgi gem'inde düzenli ifade kaynaklı hizmet reddine (ReDoS) yol açabilecek bir güvenlik açığı mevcuttur. Bu güvenlik açığına [CVE-2025-27220](https://www.cve.org/CVERecord?id=CVE-2025-27220) CVE tanımlayıcısı atanmıştır. cgi gem'ini güncellemenizi öneririz.

### Ayrıntılar

`CGI::Util#escapeElement` içinde kullanılan düzenli ifade ReDoS'a karşı savunmasızdır. Özel olarak hazırlanmış girdi yüksek CPU tüketimine yol açabilir.

Bu güvenlik açığı yalnızca Ruby 3.1 ve 3.2'yi etkiler. Bu sürümleri kullanıyorsanız, lütfen CGI gem'ini 0.3.5.1, 0.3.7, 0.4.2 veya daha yeni bir sürüme güncelleyin.

### Etkilenen sürümler

* cgi gem <= 0.3.5, 0.3.6, 0.4.0 ve 0.4.1 sürümleri.

### Teşekkürler

Bu sorunu keşfeden [svalkanov](https://hackerone.com/svalkanov)'a teşekkürler. Ayrıca bu güvenlik açığını düzelten [nobu](https://github.com/nobu)'ya da teşekkürler.


## CVE-2025-27221: `URI#join`, `URI#merge` ve `URI#+` metotlarında kullanıcı bilgisi sızıntısı

uri gem'inde kullanıcı bilgisi (userinfo) sızıntısına yol açabilecek bir güvenlik açığı mevcuttur. Bu güvenlik açığına [CVE-2025-27221](https://www.cve.org/CVERecord?id=CVE-2025-27221) CVE tanımlayıcısı atanmıştır. uri gem'ini güncellemenizi öneririz.

### Ayrıntılar

`URI#join`, `URI#merge` ve `URI#+` metotları, sunucu değiştirildikten sonra bile `user:password` gibi kullanıcı bilgilerini koruyordu. Gizli kullanıcı bilgisi içeren bir URL'den bu metotlarla kötü amaçlı bir sunucuya giden bir URL oluşturulur ve birisi bu URL'ye erişirse, istenmeyen bir kullanıcı bilgisi sızıntısı meydana gelebilir.

Lütfen URI gem'ini 0.11.3, 0.12.4, 0.13.2, 1.0.3 veya daha yeni bir sürüme güncelleyin.

### Etkilenen sürümler

* uri gem < 0.11.3, 0.12.0 ile 0.12.3 arası, 0.13.0, 0.13.1 ve 1.0.0 ile 1.0.2 arası sürümler.

### Teşekkürler

Bu sorunu keşfeden [Tsubasa Irisawa (lambdasawa)](https://hackerone.com/lambdasawa)'ya teşekkürler. Ayrıca bu güvenlik açığı için ek düzeltmeler yapan [nobu](https://github.com/nobu)'ya da teşekkürler.

## Geçmiş

* İlk olarak 2025-02-26 7:00:00 (UTC) tarihinde yayınlandı
