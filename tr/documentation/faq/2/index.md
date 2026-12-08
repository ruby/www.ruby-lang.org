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
    <strong>2</strong>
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

## Ruby, ... ile karşılaştırıldığında nasıl?

### Ruby, Python ile karşılaştırıldığında nasıl?

Python ve Ruby, yordamsal programlamadan nesne yönelimli programlamaya
yumuşak bir geçiş sunan nesne yönelimli dillerdir. Buna karşılık Smalltalk
yalnızca nesnelerden ibarettir---nesneleri, kalıtımı ve Smalltalk'ın oldukça
büyük sınıf hiyerarşisini anlayana kadar hiçbir şey yapamazsınız. Python ve
Ruby, yordamsal "yardımcı tekerlekler" sunarak Smalltalk'ı ana akımın dışında
tutmuş olabilecek özelliklerden birini “düzeltir”. İki dil bu çözüme zıt
yönlerden yaklaşarak birbirinden ayrılır.

Python melez bir dildir. Yordamsal programlama için fonksiyonlara, nesne
yönelimli programlama için nesnelere sahiptir. Python, her metot tanımındaki
açık `self` parametresi sayesinde fonksiyonların ve metotların birbirine
dönüşebilmesine izin vererek bu iki dünya arasında köprü kurar. Bir fonksiyon
bir nesneye eklendiğinde, ilk argüman otomatik olarak alıcıya (receiver) bir
başvuru haline gelir.

Ruby, yordamsal bir dil kılığına girebilen saf bir nesne yönelimli dildir.
Fonksiyonları yoktur, yalnızca metot çağrıları vardır. Bir Ruby metodunda,
`self` olarak da adlandırılan alıcı, C++'taki `this` gibi gizli bir
argümandır. Python'da bir fonksiyon tanımlayan, sınıf tanımı dışındaki bir
`def` ifadesi, Ruby'de aslında bir metot tanımlar. Bu sahte fonksiyonlar,
Ruby sınıf hiyerarşisinin kökü olan Object sınıfının private metotları olur.
Yordamsal programlama sorunu diğer yönden zarifçe çözülür---her şey bir
nesnedir. Kullanıcı henüz nesneleri kavramadıysa, `def`'in bir fonksiyon
tanımı olduğunu varsayıp yine de işe yarar şeyler yapabilir.

Ruby'nin nesne yönelimli saflığı, Python'da bulunmayan ya da Python'ın hâlâ
üzerinde çalıştığı birçok özellik sunar: birleşik bir tip/sınıf hiyerarşisi,
meta sınıflar, her şeyden alt sınıf türetebilme ve tutarlı metot çağırma
(`len()` bir fonksiyon ama `items()` bir metot gibi saçmalıklar yok). Ruby,
Smalltalk gibi yalnızca tekli kalıtımı destekler, ancak çok güçlü bir mixin
kavramına sahiptir: bir sınıf tanımı bir modülü içerebilir (include) ve bu da
o modülün metotlarını, sabitlerini vb. sınıfa ekler.

Ruby, yine Smalltalk gibi, kapanımlar (closure) ve kod blokları sunar ve
bunları aynı başarıyla kullanır. Ruby'nin koleksiyon sınıfları ve
yineleyicileri olağanüstüdür; Python'da filizlenen geçici çözümlerden
(lambda'lar ve liste üreteçleri) çok daha güçlü ve zariftir.

Ruby'nin sözdizimi ve tasarım felsefesi büyük ölçüde Perl'den etkilenmiştir.
Sözdiziminde pek çok esneklik vardır. İfade belirleyicileri (`if`, `unless`,
`while`, `until` vb.) herhangi bir ifadenin sonunda yer alabilir. Bazı anahtar
sözcükler isteğe bağlıdır (örneğin bir `if` ifadesindeki `then`). Metot
çağrılarında parantezler bazen atlanabilir. Bir metodun alıcısı genellikle
atlanabilir.
Pek çok, pek çok şey doğrudan Perl'den alınmıştır.
Yerleşik düzenli ifadeler, `$_` ve benzerleri, here document'lar, tek tırnaklı
/ çift tırnaklı dizge ayrımı, farklı türdeki isimleri ayırt etmek için `$` ve
`@` önekleri vb.

Perl'ü seviyorsanız Ruby'yi de seversiniz ve sözdizimine hemen alışırsınız.
Smalltalk'ı seviyorsanız Ruby'yi de seversiniz ve anlambilimine hemen
alışırsınız. Python'ı seviyorsanız, Python ile Ruby/Perl arasındaki büyük
tasarım felsefesi farkı sizi soğutabilir de soğutmayabilir de.

Ruby, Python'dan çok daha karmaşıktır, ancak özellikleri büyük ölçüde
birbiriyle uyumludur. Ruby iyi tasarlanmıştır ve P3K için yararlanılabilecek
güzel fikirlerle doludur. Yine de kaç Python programcısının ona ilgi
duyacağından emin değilim---beni (henüz) kazanamadı. Ama ciddi bir şekilde
incelenmeye değer ve Perl için gerçek bir tehdit olabilir.

[John Dell'Aquila](mailto:jbd@alum.mit.edu) tarafından comp.lang.python'da,
17/11/2000 tarihinde yayınlanmıştır. İzinle yeniden yayınlanmıştır.
