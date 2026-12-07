---
layout: page
title: "Resmi Ruby SSS"
lang: tr

header: |
  <div class="multi-page">
    <a href="../" title="İçerik">İçerik</a>
    <span class="separator"> | </span>
    <a href="../1/" title="Bölüm 1">1</a>
    <span class="separator"> | </span>
    <a href="../2/" title="Bölüm 2">2</a>
    <span class="separator"> | </span>
    <strong>3</strong>
    <span class="separator"> | </span>
    <a href="../4/" title="Bölüm 4">4</a>
    <span class="separator"> | </span>
    <a href="../5/" title="Bölüm 5">5</a>
    <span class="separator"> | </span>
    <a href="../6/" title="Bölüm 6">6</a>
    <span class="separator"> | </span>
    <a href="../7/" title="Bölüm 7">7</a>
    <span class="separator"> | </span>
    <a href="../8/" title="Bölüm 8">8</a>
    <span class="separator"> | </span>
    <a href="../9/" title="Bölüm 9">9</a>
    <span class="separator"> | </span>
    <a href="../10/" title="Bölüm 10">10</a>
    <span class="separator"> | </span>
    <a href="../11/" title="Bölüm 11">11</a>
  </div>
  <h1>Resmi Ruby SSS</h1>

---

{% include faq-notice.md %}

## Ruby'yi kurmak

Ruby'yi indirme ve kurma hakkında güncel bilgiler için
[Kurulum](/tr/documentation/installation/)
ya da [İndirmeler](/tr/downloads/) sayfasına bakın.

### Hangi işletim sistemleri Ruby'yi destekler?

{% include warnings/faq-out-of-date.html %}

Ruby, Linux altında geliştirilir ve oldukça sade bir C ile yazılmıştır.
Linux ve diğer UNIX benzeri işletim sistemleri, macOS, Windows, DOS, BeOS,
Amiga, Acorn Risc OS ve OS/2 altında çalışır.

### Ruby kaynak kodunu nereden edinebilirim?

Ruby'nin en son sürümü şu adresten indirilebilir:
[www.ruby-lang.org/tr/downloads/](/tr/downloads/).
Yansı siteleri de bu sayfada listelenmiştir.

Bu sayfada ayrıca geliştirme ağacının gecelik anlık görüntüsüne bir bağlantı
da bulunur.

### Geliştirme kaynak ağacına erişebilir miyim?

{% include warnings/faq-out-of-date.html %}

Bir CVS istemciniz varsa, güncel kaynak ağacını şu şekilde alabilirsiniz:

~~~
$ cvs -d :pserver:anonymous@cvs.netlab.co.jp:/home/cvs login
(Logging in to anonymous@cvs.netlab.co.jp)
CVS password: guest
$ cvs -d :pserver:anonymous@cvs.netlab.co.jp:/home/cvs co ruby
~~~

CVS'niz yoksa, geliştirme kaynağının gecelik anlık görüntüsünü
[https://cache.ruby-lang.org/pub/ruby/snapshot.tar.gz](https://cache.ruby-lang.org/pub/ruby/snapshot.tar.gz)
adresinden edinebilirsiniz.

### Ruby'yi nasıl derlerim?

Unix altında Ruby, derleme ortamını yapılandırmak için `autoconf` sistemini
kullanır. Ruby'yi bir dağıtım paketinden derlemek için makinenizde `autoconf`
komutunun olmasına gerek yoktur; şu komutları kullanmanız yeterlidir:

~~~
$ ./configure [configure options]
$ make
$ make test
$ make install
~~~

Varsayılan kurulum konumunu (`/usr/local`) değiştirmezseniz Ruby'yi kurmak
için süper kullanıcı yetkilerine ihtiyacınız olabilir. `configure`
seçeneklerinin tam listesini şu komutla alabilirsiniz:

~~~
$ ./configure --help
~~~

Kaynak deposu üzerinden çalışıyorsanız, `configure`'ı çalıştırmadan önce
`autoconf`'u çalıştırmanız gerekebilir.

### Kütüphanelerimin nerede olduğunu Ruby'ye nasıl söylerim?

{% include warnings/faq-out-of-date.html %}

Bazı sistemlerde derleme süreci, eklenti modüllerinin kullandığı
kütüphaneleri (örneğin `dbm` kütüphanelerini) bulamayabilir.

`configure` seçeneklerini kullanarak Ruby'ye kütüphaneleri nerede bulacağını
söyleyebilirsiniz.
[\[ruby-talk:5041\]][ruby-talk:5041] iletisinden:

~~~
$ ./configure --with-xxx-yyy=DIR
~~~

burada xxx şunlardan biridir

~~~
opt           extra software path in general
dbm           path for dbm library
gdbm          path for gdbm library
x11           ...for X11..
tk            ...for Tk...
tcl           ...for Tcl...
~~~

ve yyy şunlardan biridir

~~~
dir           specifies -I DIR/include -L DIR/lib
include       specifies -I DIR
lib           specifies -L DIR
~~~

HP-UX'te `gcc` ile derlerken sorunlar yaşanabilir. Bunun yerine sistemin
kendi derleyicisini kullanmayı deneyin. WATANABE Tetsuya şunu önerir:

~~~
$ CC="cc -Ae" CFLAGS=-O ./configure --prefix=/opt/gnu
~~~

HP'nin kendi `sed`'iyle de sorunlar olabilir.
GNU muadilini kurmanızı önerir.

[ruby-talk:5041]: https://blade.ruby-lang.org/ruby-talk/5041

### Önceden derlenmiş ikili dosyalar mevcut mu?

Çeşitli Windows işletim sistemlerinde Ruby'yi çalıştırmak için ihtiyacınız
olan her şeyi içeren tek bir indirme paketi
[RubyInstaller](https://rubyinstaller.org/) adresinde mevcuttur.

[Reuben Thomas](mailto:Reuben.Thomas@cl.cam.ac.uk) şöyle yazıyor:

> Acorn RISC OS için bir port olduğundan bahsedebilirsiniz, şu anda v1.4.3
> sürümü için. Portu ben yaptım ve bakımını yapma planım yok, ancak yamaları
> matz'a gönderdim, dolayısıyla yeni sürümler de pekâlâ derlenebilir.

### Şu “cygwin”, “mingw” ve “djgpp” meselesi nedir?

{% include warnings/faq-out-of-date.html %}

Ruby, bir Unix ortamının zengin özelliklerinden yararlanacak şekilde
yazılmıştır. Ne yazık ki Windows'ta bu fonksiyonların bazıları eksiktir,
bazıları da farklı biçimde gerçeklenmiştir. Sonuç olarak Ruby'yi (ve Unix
tabanlı diğer programları) Windows altında çalıştırmak için bir tür eşleme
katmanı gerekir.

Farklı sarmalayıcı eşleme katmanları kullanan farklı Ruby çalıştırılabilir
sürümleriyle karşılaşabilirsiniz.

rbdj sürümü, Ruby'nin Windows ikilisinin bağımsız bir sürümüdür.
DJ Delorie araçlarını kullanır
([http://www.delorie.com](http://www.delorie.com)).

rbcw sürümü, cygwin kütüphanesini gerektiren bir Windows Ruby ikilisidir;
bu kütüphane [http://www.cygwin.com](http://www.cygwin.com) adresinden ya da
Ruby indirme sayfalarından edinilebilir. Cygwin, başlangıçta Cygnus
Solutions (şimdi Redhat'in parçası) tarafından üretilmiş hem bir öykünme
katmanı hem de bir araçlar setidir. Ruby'nin cygwin sürümü muhtemelen Windows
altında en eksiksiz özellik setine sahiptir, bu yüzden çoğu programcı onu
kullanmak isteyecektir.

rbcw sürümünü kullanmak için cygwin .dll'ini ayrıca kurmanız gerekir.
Bilgisayarınıza cygwin'i kurduktan sonra `cygwin1.dll` dosyasını (cygwin
dağıtımının `bin` alt dizininde bulunur) `Windows\System32` klasörünüze (ya
da yolunuzdaki başka bir yere) kopyalayın.

Bu açıklamanın temeli için Anders Schneiderman'a teşekkürler.

### Tk grafikleri Windows altında neden çalışmıyor?

{% include warnings/faq-out-of-date.html %}

Tk, Windows makinenize doğru şekilde kurulu mu? Makineniz için önceden
derlenmiş bir Tcl/Tk ikili dağıtımı bulmak için
[https://wiki.tcl-lang.org/page/Binary+Distributions](https://wiki.tcl-lang.org/page/Binary+Distributions#85b8647b1ec80c2fa1698c3c7e76204a944a95db2487347c51773f26b9dad6ae)
adresine gidin.

`TCL_LIBRARY` ve `TK_LIBRARY` ortam değişkenleri tcl ve tk'yı içeren
dizinleri gösteriyor mu?

tk kütüphanesi yolunuzda (path) mı?
