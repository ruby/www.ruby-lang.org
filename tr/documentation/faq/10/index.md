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
    <a href="../3/" title="Bölüm 3">3</a>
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
    <strong>10</strong>
    <span class="separator"> | </span>
    <a href="../11/" title="Bölüm 11">11</a>
  </div>
  <h1>Resmi Ruby SSS</h1>

---

{% include faq-notice.md %}

## Eklenti kütüphanesi

### Ruby'yi etkileşimli olarak nasıl kullanabilirim?
{: #irb}

{% include warnings/faq-out-of-date.html %}

`irb` kullanmayı deneyebilirsiniz. Aşağıdaki metin Kentaro Goto'nun (Gotoken)
yazdıklarından uyarlanmıştır ve ilk olarak
[\[ruby-talk:444\]][ruby-talk:444] iletisinde yayınlanmıştır.

1. Ruby arşivindeki
   [contrib dizininden](ftp://ftp.netlab.co.jp/pub/lang/ruby/contrib/)
   `irb`'nin en son tar arşivini indirin.
2. `irb` dizin ağacını açın.
3. `irb/` dizininin konumunu `$RUBYLIB` ortam değişkenine ekleyin.
4. `$RUBYLIB/irb/irb.rb` dosyasından, yolunuzda (path) bulunan bir yerdeki
   `irb` adlı bir dosyaya sembolik bağlantı oluşturun.
5. `chmod +x $RUBYLIB/irb/irb.rb`
6. Gerekirse oturum kabuğunuza yeni komutu bildirmek için `rehash` kullanın.
7. `irb` yazın.

readline eklenti modülü yorumlayıcınızla çalışıyorsa, `irb`'yi kullanmak çok
daha keyifli hale gelir.

Ruby dağıtımının `samples/` dizininde basit bir program olan `eval` da
bulunur. İfadeler girmenize ve değerlerini görmenize olanak tanır. `eval`'ı
Ruby ağacındaki `site_ruby` dizinine kopyalayıp şu şekilde
çalıştırabilirsiniz:

~~~
ruby -r eval -e0
~~~

[ruby-talk:444]: https://blade.ruby-lang.org/ruby-talk/444

### Ruby için bir hata ayıklayıcı var mı?

Ruby için gdb benzeri bir hata ayıklayıcı vardır.

~~~
ruby -r debug your_program
~~~

### C ile yazılmış bir kütüphaneyi Ruby'den nasıl kullanabilirim?

Tüm betik dilleri arasında Ruby muhtemelen genişletilmesi en kolay olanıdır.
Başvuru sayımı ve değişken türleriyle ilgili sorunlar yoktur ve öğrenilmesi
gereken çok az arayüz vardır. Hatta Ruby'yi genişletmek için kullanılan C kodu
çoğu zaman şaşırtıcı biçimde Ruby kodunun kendisine benzer.

Önce Ruby kaynağındaki `doc/extension.rdoc` dosyasını ya da
[docs.ruby-lang.org'daki extension.rdoc][extension-rdoc] belgesini okuyun.
Bu, yalnızca bir eklenti kütüphanesi yazıyorsanız değil, Ruby'yi daha derinden
anlamak istiyorsanız da iyi bir belgedir.

Ardından RubyGems sitesi
[eklentili gem oluşturma üzerine bir kılavuz][rubygems-guide] sunar.
Kılavuz, kurulum sırasında derlenen C eklentilerine sahip bir gem'in nasıl
hazırlanacağını gösterir. Ayrıca C kütüphanelerini sarmalayan bazı mevcut
gem'lere ve ek okumalara bağlantılar içerir.

Yorumlayıcının kendi kaynak koduna ve `ext/` dizininde sağlanan çeşitli
eklentilere de göz atmak isteyebilirsiniz
([GitHub'daki Ruby deposunu][ruby-github] inceleyebilirsiniz).

[extension-rdoc]: https://docs.ruby-lang.org/en/master/extension_rdoc.html
[rubygems-guide]: http://guides.rubygems.org/gems-with-extensions/
[ruby-github]:    https://github.com/ruby/ruby

### Ruby'de Tcl/Tk kullanabilir miyim?

{% include warnings/faq-out-of-date.html %}

Standart dağıtımda Tcl/Tk için iki arayüz bulunur. Biri `ext/tcltk/`
altındadır ve `require "tcltk"` ile yüklenir. Sözdizimi, Tcl yorumlayıcısına
aktarılan Tcl'e çok yakındır. Ne yazık ki bu kütüphanenin açıklaması
Japonca yazılmıştır.

Diğeri `ext/tk/` altındadır ve `require "tk"` ile yüklenir. Sözdizimi, Perl ve
Python arayüzlerinin sunduğu Tk arayüzü tarzına daha yakındır.

### Tk çalışmıyor. Neden?

{% include warnings/faq-out-of-date.html %}

Tk sürümünüz eski olabilir; daha yeni bir sürüm deneyin.

### Ruby'de gtk+ ya da xforms arayüzlerini kullanabilir miyim?

{% include warnings/faq-out-of-date.html %}

`ruby-gtk-x.xx.tar.gz` ve `ruby-forms-x.x.tar.gz` dosyalarını Ruby ftp
sitelerinde `contrib/` altında bulabilirsiniz.

### Tarih aritmetiğini nasıl yapabilirim?

{% include warnings/faq-out-of-date.html %}

Bir `Time` nesnesi yalnızca 1 Ocak 1970 ile 19 Ocak 2038 arasındaki tarihleri
ifade edebilir.

İki standart eklenti kütüphanesi modülü sağlanmıştır: basit olan ve İngiliz
takvimini kullanan `require "date"` ile daha genel amaçlı olan
`require "date2"`.

`sample/cal.rb` dosyasına da bakın.
