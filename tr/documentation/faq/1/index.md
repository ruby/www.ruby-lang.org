---
layout: page
title: "Resmi Ruby SSS"
lang: tr

header: |
  <div class="multi-page">
    <a href="../" title="İçerik">İçerik</a>
    <span class="separator"> | </span>
    <strong>1</strong>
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
    <a href="../10/" title="Bölüm 10">10</a>
    <span class="separator"> | </span>
    <a href="../11/" title="Bölüm 11">11</a>
  </div>
  <h1>Resmi Ruby SSS</h1>

---

{% include faq-notice.md %}

## Genel sorular

### Ruby nedir?

Ruby, Yukihiro Matsumoto (bu belgede ve e-posta listelerinde "Matz" takma
adıyla anılır) tarafından yaratılmış, basit ve güçlü bir nesne yönelimli
programlama dilidir.

Perl gibi Ruby de metin işlemede iyidir. Smalltalk'ta olduğu gibi Ruby'de de
her şey bir nesnedir; ayrıca Ruby'de bloklar, yineleyiciler, meta sınıflar ve
başka güzel şeyler vardır.

Ruby'yi sunucu yazmak, prototiplerle deney yapmak ve günlük programlama
işleri için kullanabilirsiniz. Tamamen bütünleşik bir nesne yönelimli dil
olarak Ruby iyi ölçeklenir.

Ruby'nin özellikleri:

* Basit sözdizimi,
* Temel nesne yönelimli özellikler (sınıflar, metotlar, nesneler vb.),
* Özel nesne yönelimli özellikler (mixin'ler, tekil metotlar, yeniden
  adlandırma vb.),
* Operatör aşırı yükleme,
* İstisna yönetimi,
* Yineleyiciler ve kapanımlar (closure),
* Çöp toplama,
* Dinamik yükleme (mimariye bağlı olarak),
* Yüksek taşınabilirlik (çeşitli Unix'ler, Windows, DOS, macOS, OS/2, Amiga
  vb. üzerinde çalışır).

### Bana biraz Ruby kodu gösterin!

Adı ve yaşı olan `Person` adında bir sınıf tanımlayalım. Kodumuzu birkaç kişi
oluşturup onları inceleyerek test edeceğiz.

~~~
class Person
  attr_accessor :name, :age

  def initialize(name, age)
    @name = name
    @age  = age.to_i
  end

  def inspect
    "#{name} (#{age})"
  end
end

p1 = Person.new("Elmo", 4)
p2 = Person.new("Zoe", 7)

p1  # => Elmo (4)
p2  # => Zoe (7)
~~~

Şimdi de aşağıdaki gibi satırlar içeren `ages` dosyasından isimleri ve
yaşları okuyarak kişilerden oluşan bir dizi dolduralım:

~~~
Bert:    8
Cookie: 11
Elmo:    4
Ernie:   8
Zoe:     7
~~~

Kod, girdi dosyasındaki ardışık satırları ayrıştırmak için düzenli ifadeler
kullanır; her eşleşme için yeni bir `Person` nesnesi oluşturur ve onu
`people` dizisinin sonuna ekler.

~~~
people = Array.new

File.foreach("ages") do |line|
  people << Person.new($1, $2) if line =~ /(.*):\s+(\d+)/
end

people  # => [Bert (8), Cookie (11), Elmo (4), Ernie (8), Zoe (7)]
~~~

Şimdi sonucu kişilerin yaşına göre sıralayalım. Bunu yapmanın birçok yolu
var. Ruby'ye iki kişiyi nasıl karşılaştıracağını söyleyen bir sıralama bloğu
tanımlayabiliriz:

~~~
sorted = people.sort {|a, b| a.age <=> b.age }
sorted  # => [Elmo (4), Zoe (7), Bert (8), Ernie (8), Cookie (11)]
~~~

Başka bir yol da `Person` sınıfının karşılaştırma metodunu değiştirmek
olabilir:

~~~
class Person
  def <=>(other)
    age <=> other.age
  end
end
people.sort  # => [Elmo (4), Zoe (7), Bert (8), Ernie (8), Cookie (11)]
~~~

### Neden “Ruby” adı?

Perl'den etkilenen Matz, yeni dili için bir mücevher adı kullanmak istedi ve
dile bir iş arkadaşının doğum taşının adını verdi.

Daha sonra Ruby'nin birçok durumda Perl'den hemen sonra geldiğini fark etti.
Doğum taşlarında inci (pearl) Haziran'ı, yakut (ruby) Temmuz'u temsil eder.
Yazı tipi boyutlarında pearl 5pt, ruby ise 5.5pt'dir. Perl'den daha yeni (ve
umarız daha iyi) bir programlama dili için Ruby'nin iyi bir isim olduğunu
düşündü.

(Matz'ın 11 Haziran 1999'da [\[ruby-talk:00394\]][ruby-talk:00394]
iletisindeki açıklamasına dayanmaktadır.)

[ruby-talk:00394]: https://blade.ruby-lang.org/ruby-talk/394

### Ruby'nin tarihçesi nedir?

Aşağıdaki metin, Matz'ın 4 Haziran 1999'da
[\[ruby-talk:00382\]][ruby-talk:00382] iletisinde yaptığı paylaşımın bir
özetidir. (Ruby'nin doğum günü [\[ruby-list:15977\]][ruby-list:15977]
iletisinde düzeltilmiştir.)

> Ruby 24 Şubat 1993'te doğdu. Bir iş arkadaşımla nesne yönelimli bir betik
> dili olasılığı üzerine konuşuyordum. Perl'ü biliyordum (Perl5 değil, Perl4),
> ama pek sevmiyordum, çünkü bir oyuncak dil kokusu vardı (hâlâ da var). Nesne
> yönelimli bir betik dili çok umut verici görünüyordu.

> O zamanlar Python'ı biliyordum. Ama onu da sevmiyordum, çünkü gerçek bir
> nesne yönelimli dil olduğunu düşünmüyordum---nesne yönelimli özellikler dile
> sonradan eklenmiş gibi görünüyordu. 15 yıldır dil meraklısı ve nesne
> yönelimli programlama hayranı biri olarak, gerçekten nesne yönelimli,
> kullanımı kolay bir betik dili istiyordum. Aradım ama bulamadım.

> Ben de yapmaya karar verdim. Yorumlayıcıyı çalıştırmak birkaç ay sürdü.
> İçine dilimde olmasını çok istediğim yineleyiciler, istisna yönetimi, çöp
> toplama gibi özellikleri koydum.

> Sonra Perl'ün özelliklerini bir sınıf kütüphanesi olarak yeniden düzenleyip
> gerçekledim. Aralık 1995'te Ruby 0.95'i Japonya'daki yerel haber gruplarına
> gönderdim.

> O zamandan beri çok aktif e-posta listeleri kuruldu ve web sayfaları
> oluşturuldu.

[ruby-talk:00382]: https://blade.ruby-lang.org/ruby-talk/382
[ruby-list:15977]: https://blade.ruby-lang.org/ruby-list/15977

### Ruby'nin ana sayfası nerede?

Resmi Ruby ana sayfası [www.ruby-lang.org](https://www.ruby-lang.org)
adresindedir. İngilizce ve Japonca sürümlerin yanı sıra çeşitli başka dillere
çevirileri de bulunmaktadır.

Ruby hakkında bilgi bulmak için iyi başlangıç noktaları
[Belgeler](/tr/documentation/) ve [Topluluk](/tr/community/) sayfalarıdır.

### Bir Ruby haber grubu var mı?

comp.lang.ruby, Mayıs 2000'de kuruldu
([Conrad Schneiker](mailto:schneiker@jump.net)'ın çabaları sayesinde).

### Bir Ruby e-posta listesi var mı?

Ruby hakkında konuşulan birkaç e-posta listesi vardır. Daha fazla bilgi için
[E-posta Listeleri](/tr/community/mailing-lists/) sayfasına bakın.

E-posta listesi arşivlerinde
[https://ml.ruby-lang.org/archives/list/ruby-talk@ml.ruby-lang.org/](https://ml.ruby-lang.org/archives/list/ruby-talk@ml.ruby-lang.org/)
adresini kullanarak arama yapabilirsiniz.
(Bu, ruby-talk listesinin adresidir; diğerleri için gerektiği gibi
değiştirin.)

### mutt'ta e-posta listesini nasıl konu dizisi (thread) olarak gösterebilirim?

{% include warnings/faq-out-of-date.html %}

Bazı Ruby e-posta listelerinde, liste yazılımı konu satırlarına bir önek
ekler, örneğin `ruby-core:1234`. Bu durum bazı e-posta istemcilerinde konu
dizilerinin karışmasına yol açabilir.

mutt'ta aşağıdaki değişken ayarını kullanarak konu dizilerinin çalışmasını
sağlayabilirsiniz.

~~~
# reply regexp, to support MLs like ruby-talk.
set reply_regexp="^(\[[a-z0-9:-]+\][[:space:]]*)?(re([\[0-9\]+])*|aw):[[:space:]]*"
~~~

### Hangisi doğru, “Ruby” mi “ruby” mi?

Resmi olarak dilin adı “Ruby”dir. Çoğu sistemde `ruby` komutuyla
çalıştırılır. “Ruby” yerine “ruby” kullanmanızda bir sakınca yoktur.

Lütfen dilin adı olarak “RUBY” kullanmayın.

Başlangıçta, ya da tarihsel olarak, adı “ruby” idi.

### Ruby kitapları var mı?

{% include warnings/faq-out-of-date.html %}

* Programming Ruby: The Pragmatic Programmer's Guide,
  (Kazma Kitabı - the Pickaxe Book), David Thomas ve Andrew Hunt:
  ISBN 0-20171-089-7, Addison-Wesley, Ekim 2000.

* Matz ve diğerleri tarafından yazılıp ASCII tarafından yayınlanan Japonca
  bir Ruby başvuru kitabı Japonya'da mevcuttur (ISBN 4-7561-3254-5).
  İngilizce çevirisi “The Ruby Programming Language”, O'Reilly & Associates
  tarafından yayınlanmıştır (ISBN 978-0596516178).

* Japonca bir “Ruby Pocket Reference” O'Reilly Japan tarafından
  yayınlanmıştır (ISBN 4-87311-023-8). Çevirisini görmek isterseniz
  ABD'deki O'Reilly'ye bildirin.

* Ayrıca Jeffrey Friedl'in “Mastering Regular Expressions” kitabı
  (Baykuş Kitabı - the Hip Owl Book): ISBN 1-56592-257-3, O'Reilly &
  Associates, çeşitli programlama dillerinde düzenli ifadelerin inceliklerini
  ve gerçeklenişini ele alan bir başvuru eseridir. Büyük kısmı Ruby düzenli
  ifadeleriyle doğrudan ilgilidir.

### Hangi editörler Ruby desteği sunar?

{% include warnings/faq-out-of-date.html %}

* [Emacs](http://www.gnu.org/software/emacs/emacs.html)
  ya da [XEmacs](http://www.xemacs.org/): `ruby-mode.el` Ruby dağıtımıyla
  birlikte gelir. XEmacs'in bazı sürümlerinde, `ruby-mode.el`'in
  kullandığınız sözdizimi vurgulama paketini algılayabilmesi için `.emacs`
  dosyanıza `(load "font-lock")` eklemeniz gerekebilir.
* [Vim](http://www.vim.org/): Vim 5.7 ve sonrası, çalışma zamanı paketinde
  standart olarak Ruby sözdizimi dosyalarına sahiptir. Önceki sürümler için
  bir Ruby sözdizimi dosyası
  [http://www.xs4all.nl/~hipster/lib/ruby/ruby.vim](http://www.xs4all.nl/~hipster/lib/ruby/ruby.vim)
  adresinde mevcuttur.
* [Jedit](http://jedit.sourceforge.net/): Java ile yazılmış taşınabilir bir
  editördür ve Ruby desteğiyle gelir.
* Barry Shultz, TextPad için bir Ruby tanım dosyası yazmıştır:
  [https://www.textpad.com/add-ons/synn2t.html](https://www.textpad.com/add-ons/synn2t.html).

### Ruby kodunu sonuçlarıyla nasıl açıklayabilirim?

{% include warnings/faq-out-of-date.html %}

İnsanlar Ruby kodunu genellikle her ifadenin çalıştırılma sonucunu o ifadeye
eklenmiş bir yorum olarak göstererek açıklar. Örneğin aşağıdaki kodda, atamanın
"Billy Bob" dizgesini ürettiğini ve ardından bazı alt dizgelerin çıkarılmasının
sonucunu gösteriyoruz.

~~~
str = "Billy" + " Bob"           # => "Billy Bob"
str[0,1] + str[2,1] + str[-2,2]  # => "Blob"
~~~

Emacs ve vim kullanıcıları bunu düzenleme ortamlarıyla bütünleştirebilir; bu,
insanlara açıklamalı Ruby kodu içeren e-postalar göndermek istediğinizde
kullanışlıdır. `xmp`'yi kurduktan sonra Emacs kullanıcıları `.emacs`
dosyalarına şunu ekleyebilir:

~~~
(defun ruby-xmp-region (reg-start reg-end)
  "Pipe the region through Ruby's xmp utility and replace the region with
   the result."
  (interactive "r")
  (shell-command-on-region reg-start reg-end
                           "ruby -r xmp -n -e 'xmp($_, \"%l\t\t# %r\n\")'"
                           t))
(global-set-key [(meta f10)] 'ruby-xmp-region)
~~~

Vim kullanıcıları şu eşlemeyi kullanabilir (hipster'a teşekkürler):

~~~
map <M-F10> :!ruby -r xmp -n -e 'xmp($_, "\%l\t\t\# \%r\n")'<CR>
~~~

Her iki durumda da bir kod bölgesini seçip açıklamak için Meta-F10'a basın.

### Kılavuzu okuduktan sonra bile Ruby'yi anlayamıyorum!

{% include warnings/faq-out-of-date.html %}

Ruby'nin sözdizimi Ruby 1.0'dan beri oldukça kararlıdır, ancak zaman zaman
yeni özellikler eklenir. Bu nedenle kitaplar ve çevrimiçi belgeler geride
kalabilir.

Bir sorununuz varsa e-posta listesinde sormaktan çekinmeyin
([E-posta Listeleri sayfasına](/tr/community/mailing-lists/) bakın).
Genellikle dilin yazarı Matz'ın kendisinden, diğer ustalardan ve sizinkine
benzer sorunları çözmüş kişilerden zamanında yanıt alırsınız.

Lütfen sorunlu kaynak kodla birlikte `ruby -v` çıktısını da ekleyin.

[`irb`](../10/#irb) kullanırken bir sorun yaşıyorsanız, bazı sınırlamaları
olduğunu unutmayın. Betiği `irb --single-irb` ile ya da doğrudan `ruby`
komutuyla çalıştırmayı deneyin.

E-posta listesinde benzer sorular olabilir ve sormadan önce son e-postaları
okumak iyi bir görgü kuralıdır (RFC1855:3.1.1, 3.1.2). Ama yine de listede
sorun; doğru bir yanıt mutlaka gelecektir.
