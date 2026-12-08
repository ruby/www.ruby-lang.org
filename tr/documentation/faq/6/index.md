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
    <strong>6</strong>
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

## Sözdizimi

### Anlık değer ile başvuru arasındaki fark nedir?
{: #immediate}

{% include warnings/faq-out-of-date.html %}

`Fixnum`, `true`, `nil` ve `false` anlık değerler (immediate value) olarak
gerçeklenmiştir. Anlık değerlerde değişkenler nesnelere başvuru değil,
nesnelerin kendisini tutar.

Bu tür nesneler için tekil metotlar (singleton method) tanımlanamaz. Aynı
değere sahip iki `Fixnum` her zaman aynı nesne örneğini temsil eder; bu
yüzden (örneğin) `1` değerine sahip `Fixnum`'un örnek değişkenleri sistemdeki
tüm `1`'ler arasında paylaşılır. Bu da bunlardan yalnızca biri için tekil
metot tanımlamayı imkânsız kılar.

### `nil` ile `false` arasındaki fark nedir?

Önce benzerlik: `nil` ve `false`, mantıksal (boolean) bağlamda `false` olarak
değerlendirilen yegâne iki nesnedir.
(Başka bir deyişle: yalnızca bunlar “yanlışımsı” (falsy) değerlerdir, diğer
tüm nesneler “doğrumsu”dur (truthy).)

Ancak `nil` ve `false` farklı sınıfların (`NilClass` ve `FalseClass`)
örnekleridir ve başka yerlerde farklı davranırlar.

Yüklem metotlarının (adı soru işaretiyle biten metotlar) `true` ya da `false`
döndürmesini öneririz. Başarısızlığı belirtmesi gereken diğer metotlar `nil`
döndürmelidir.

### Boş bir dizge neden `false` değil?

S: Boş bir dizge (`""`) koşullu bir ifadede `true` döndürüyor!
Perl'de `false`'tur.

C: Ama Ruby, Perl değil ;-). Çok basit: Ruby'de koşullu bağlamlarda yalnızca
`nil` ve `false` yanlıştır.

Bir dizgenin boş olup olmadığını anlamak için `empty?` kullanabilir, dizgeyi
`""` ile karşılaştırabilir ya da dizgenin `size` veya `length` değerini `0` ile
karşılaştırabilirsiniz.

### `:name` ne anlama gelir?

İki nokta üst üstenin ardından gelen bir isim, tanımlayıcıyla birebir karşılık
gelen bir Symbol nesnesi üretir. Bir programın çalışması boyunca belirli bir
isim ya da dizge için hep aynı Symbol nesnesi oluşturulur. Semboller
`"name".intern` ya da `"name".to_sym` ile de oluşturulabilir.

Symbol nesneleri metotlar, değişkenler vb. için tanımlayıcıları temsil
edebilir. `define_method`, `method_missing` ya da `trace_var` gibi bazı
metotlar bir sembol gerektirir. `attr_accessor`, `send` ya da `autoload` gibi
diğer metotlar ise bir dizge de kabul eder.

Yalnızca bir kez oluşturuldukları için semboller sıklıkla hash anahtarı
olarak kullanılır. Dizge hash anahtarları her kullanımda yeni bir nesne
oluşturur ve bu da bir miktar bellek yükü getirir.
Sembol hash anahtarları için özel bir sözdizimi bile vardır:

~~~
person_1 = { :name => "John", :age => 42 }
person_2 = { name: "Jane", age: 24 }        # alternate syntax
~~~

Semboller numaralandırma değerleri olarak ya da sabitlere benzersiz değerler
atamak için de kullanılabilir:

~~~
status = :open  # :closed, ...

NORTH = :NORTH
SOUTH = :SOUTH
~~~

### Bir sembolün değerine nasıl erişebilirim?

Bir sembole karşılık gelen değişkenin değerini almak için, değişkenin adını
almak üzere `symbol.to_s` ya da `"#{symbol}"` kullanabilir, ardından
değişkenin içeriğini almak için bunu sembolün kapsamında eval ile
değerlendirebilirsiniz:

~~~
a = "This is the content of `a'"
b = eval("#{:a}")
a.object_id == b.object_id  # => true
~~~

Şunu da kullanabilirsiniz:

~~~
b = binding.local_variable_get(:a)
~~~

Sembolünüz bir metodun adına karşılık geliyorsa `send` kullanabilirsiniz:

~~~
class Demo
  def hello
    "Hello, world"
  end
end

demo = Demo.new
demo.send(:hello)
~~~

Ya da karşılık gelen bir `Method` nesnesi döndürmek için `Object#method`
kullanabilir, ardından onu çağırabilirsiniz:

~~~
m = demo.method(:hello)  # => #<Method: Demo#hello>
m.call                   # => "Hello, world"
~~~

### `loop` bir kontrol yapısı mıdır?

`loop` bir kontrol yapısı gibi görünse de aslında `Kernel` içinde tanımlanmış
bir metottur. Ardından gelen blok, yerel değişkenler için yeni bir kapsam
oluşturur.

### Ruby'de sonda koşul sınayan döngü yok

S: Ruby'de `do { ... } while` yapısı yok; koşulu sonda sınayan döngüleri nasıl
gerçekleyebilirim?

Clemens Hintze diyor ki: Aynı etkiyi elde etmek için Ruby'nin
`begin ... end` yapısını `while` ya da `until` ifade belirleyicileriyle
birlikte kullanabilirsiniz:

~~~
i = 0
begin
  puts "i = #{i}"
  i += 1
end until i > 4
~~~

Çıktısı:

~~~
i = 0
i = 1
i = 2
i = 3
i = 4
~~~

### Bir metoda neden hash değişmezi aktaramıyorum: `p {}`?

`{}` bir `Hash` oluşturucusu olarak değil, bir blok olarak ayrıştırılır.
Bunun bir parametre olduğunu açıkça belirterek `{}`'nin bir ifade olarak ele
alınmasını sağlayabilirsiniz: `p({})`.

### `def pos=(val)` çalışmıyor!

Aşağıdaki koda sahibim ama `pos = 1` metodunu kullanamıyorum.

~~~
def pos=(val)
  @pos = val
  puts @pos
end
~~~

Sonuna `=` eklenmiş metotlar açık bir alıcıyla çağrılmalıdır
(alıcı olmadan yalnızca bir yerel değişkene atama yapmış olursunuz).
Metodu `self.pos = 1` şeklinde çağırın.

### `'\1'` ile `'\\1'` arasındaki fark nedir?

İkisi aynı anlama gelir. Tek tırnaklı bir dizgede yalnızca `\'` ve `\\`
dönüştürülür, diğer birleşimler olduğu gibi kalır.

Ancak çift tırnaklı bir dizgede `"\1"`, `\001` baytıdır (sekizlik bir bit
deseni), `"\\1"` ise bir ters eğik çizgi ve `"1"` karakterini içeren iki
karakterlik bir dizgedir.

### `..` ile `...` arasındaki fark nedir?

`..` sağ taraftaki değeri aralığa dahil eder, `...` etmez:

~~~
(5..8).to_a   # => [5, 6, 7, 8]
(5...8).to_a  # => [5, 6, 7]
~~~

### `or` ile `||` arasındaki fark nedir?

S: `p(nil || "Hello")` `"Hello"` yazdırırken `p(nil or "Hello")` bir
ayrıştırma hatası veriyor. Neden?

C: `or` çok düşük bir önceliğe sahiptir; `p( (nil or "Hello") )` çalışır.

Örneğin `or`'un önceliği `=`'den de düşüktür, `||`'nin önceliği ise daha
yüksektir:

~~~
foo = nil || "Hello"  # parsed as: foo = (nil || "Hello")
foo  # => "Hello"

# but perhaps surprisingly:

foo = nil or "Hello"  # parsed as: (foo = nil) or "Hello"
foo  # => nil
~~~

`or` (ve benzer şekilde `and`) en iyi şekilde mantıksal ifadeleri birleştirmek
için **değil**, akış kontrolü için kullanılır; örneğin

~~~
do_something  or raise "some error!"
~~~

ifadesinde, bir hata oluştuğunda `do_something` `false` ya da `nil` döndürür.

### Ruby'de fonksiyon işaretçileri var mı?

`Proc.new`, `proc` ya da `lambda` ile üretilen bir `Proc` nesnesine bir
değişkenden başvurulabilir; dolayısıyla o değişkenin bir fonksiyon işaretçisi
olduğu söylenebilir. `object.method` kullanarak belirli bir nesne örneğindeki
metotlara da başvuru alabilirsiniz.

### `load` ile `require` arasındaki fark nedir?

`load` bir Ruby programını (`*.rb`) yükler ve çalıştırır.

`require` da Ruby programlarını yükler, ancak ikili Ruby eklenti modüllerini
(paylaşımlı kütüphaneler ya da DLL'ler) de yükler. Ayrıca `require`, bir
özelliğin hiçbir zaman birden fazla kez yüklenmemesini garanti eder.

### Ruby'de istisna yönetimi var mı?

Ruby esnek bir istisna yönetimi yapısını destekler:

~~~
begin
  statements which may raise exceptions
rescue [exception class names]
  statements when an exception occurred
rescue [exception class names]
  statements when an exception occurred
ensure
  statements that will always run
end
~~~

`begin` bölümünde bir istisna oluşursa, eşleşen istisna adına sahip `rescue`
bölümü çalıştırılır. `ensure` bölümü, bir istisna oluşsa da oluşmasa da
çalıştırılır. `rescue` ve `ensure` bölümleri atlanabilir.

Bir `rescue` bölümü için herhangi bir istisna sınıfı belirtilmemişse
`StandardError` istisnası varsayılır ve `StandardError` ile `is_a?` ilişkisi
içindeki istisnalar yakalanır.

Bu ifade `begin` bölümünün değerini döndürür.

En son istisnaya `$!` global değişkeniyle erişilir
(ve dolayısıyla türü `$!.type` kullanılarak belirlenebilir).
