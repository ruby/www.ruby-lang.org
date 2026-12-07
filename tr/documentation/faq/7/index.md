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
    <strong>7</strong>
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

## Metotlar

### Ruby hangi metodun çağrılacağını nasıl seçer?

Ruby tüm mesajları metotlara dinamik olarak bağlar. Önce alıcıdaki tekil
metotlara, sonra alıcının kendi sınıfında tanımlanmış metotlara ve son olarak
alıcının üst sınıflarında (karıştırılmış olabilecek modüller dahil)
tanımlanmış metotlara bakar. Arama sırasını, `ClassName`'in ata sınıflarını ve
modüllerini gösteren `ClassName.ancestors` çıktısıyla görebilirsiniz.

Seçenekler arandıktan sonra eşleşen bir metot bulunamazsa Ruby, aynı arama
yöntemini tekrarlayarak `method_missing` adlı bir metodu çağırmaya çalışır.
Bu, bilinmeyen metotlara gelen mesajları ele almanızı sağlar ve sınıflara
dinamik arayüzler sunmak için sıklıkla kullanılır.

~~~
module Emphasizable
  def emphasize
    "**#{self}**"
  end
end

class String
  include Emphasizable
end

String.ancestors
  # => [String, Emphasizable, Comparable, Object, Kernel, BasicObject]

"Wow!".emphasize  # => "**Wow!**"
~~~

`emphasize` metodu arandığında `String` sınıfında bulunamaz, bu yüzden Ruby
sonra `Emphasizable` modülüne bakar.

Alıcının sınıfında zaten var olan bir metodu, örneğin `String#capitalize`'ı,
geçersiz kılmak için `prepend` kullanarak modülü ata zincirine o sınıfın
önüne eklemeniz gerekir:

~~~
module PrettyCapitalize
  def capitalize
    "**#{super}**"
  end
end

class String
  prepend PrettyCapitalize
end

String.ancestors
  # => [PrettyCapitalize, String, Comparable, Object, Kernel, BasicObject]

"hello".capitalize  # => "**Hello**"
~~~

### `+`, `-`, `*`, ... operatör müdür?

`+`, `-` ve benzerleri operatör değil, metot çağrılarıdır.
Bu nedenle yeni tanımlarla aşırı yüklenebilirler.

~~~
class MyString < String
  def -(other)
    self[0...other.size]  # self truncated to other's size
  end
end
~~~

Ancak aşağıdakiler metot değil, geçersiz kılınamayan yerleşik kontrol
yapılarıdır:

~~~
=, .., ..., not, ||, &&, and, or, ::
~~~

Tekli `+` ve `-` operatörlerini aşırı yüklemek ya da tanımlamak için metot
adı olarak `+@` ve `-@` kullanmanız gerekir.

`=`, nesnenin bir niteliğini ayarlayan bir metot tanımlamak için kullanılır:

~~~
class Test
  def attribute=(val)
    @attribute = val
  end
end

t = Test.new
t.attribute = 1
~~~

`+` ve `-` gibi operatörler tanımlanmışsa Ruby, kendine atama biçimlerini
(`+=`, `-=` vb.) otomatik olarak ele alır.

### `++` ve `--` nerede?

Ruby'de otomatik artırma ve otomatik azaltma operatörleri yoktur.
Bunların yerine `+= 1` ve `-= 1` kullanabilirsiniz.

### Tekil metot nedir?
{: #singleton-method}

Tekil metot (singleton method), belirli bir nesneyle ilişkilendirilmiş bir
örnek metodudur.

Tekil metodu, nesneyi tanıma dahil ederek oluşturursunuz:

~~~
class Foo; end

foo = Foo.new
bar = Foo.new

def foo.hello
  puts "Hello"
end

foo.hello
bar.hello
~~~

Çıktısı:

~~~
Hello
prog.rb:11:in `<main>': undefined method `hello' for #<Foo:0x000000010f5a40> (NoMethodError)
~~~

Tekil metotlar, bir nesneye bir metot eklemek istediğinizde ve yeni bir alt
sınıf oluşturmanın uygun olmadığı durumlarda kullanışlıdır.

### Bütün bu nesneler güzel, ama Ruby'de basit fonksiyonlar var mı?

Hem evet hem hayır. Ruby'de C ya da Perl gibi dillerdeki fonksiyonlara
benzeyen metotlar vardır:

~~~
def hello(name)
  puts "Hello, #{name}!"
end

hello("World")
~~~

Çıktısı:

~~~
Hello, World!
~~~

Ancak bunlar aslında alıcısı atlanmış metot çağrılarıdır.
Bu durumda Ruby, alıcının self olduğunu varsayar.

Yani `hello` bir fonksiyona benzer, ama aslında `Object` sınıfına ait ve
gizli alıcı self'e mesaj olarak gönderilen bir metottur.
Ruby saf bir nesne yönelimli dildir.

Elbette bu tür metotları fonksiyonlarmış gibi kullanabilirsiniz.

### Peki bütün bu fonksiyon benzeri metotlar nereden geliyor?

Ruby'deki neredeyse tüm sınıflar `Object` sınıfından türetilmiştir. `Object`
sınıfının tanımı, `Kernel` modülünde tanımlanan metotları içerir (mix in).
Bu nedenle bu metotlar sistemdeki her nesnenin içinde kullanılabilir.

Sınıf içermeyen basit bir Ruby programı yazıyor olsanız bile, aslında `Object`
sınıfının içinde çalışıyorsunuz.

### Bir nesnenin örnek değişkenlerine erişebilir miyim?

Bir nesnenin örnek değişkenlerine (`@` ile başlayan değişkenler) nesnenin
dışından doğrudan erişilemez. Bu, iyi bir kapsüllemeyi teşvik eder.
Ancak Ruby, bu örnek değişkenleri için erişimciler tanımlamanızı
kolaylaştırır; böylece sınıfınızın kullanıcıları örnek değişkenlerini tıpkı
nitelikler gibi kullanabilir. `attr_reader`, `attr_writer` ya da
`attr_accessor`'dan birini veya birkaçını kullanmanız yeterlidir.

~~~
class Person
  attr_reader   :name           # read only
  attr_accessor :wearing_a_hat  # read/write

  def initialize(name)
    @name = name
  end
end

p = Person.new("Dave")
p.name           # => "Dave"
p.wearing_a_hat  # => nil
p.wearing_a_hat = true
p.wearing_a_hat  # => true
~~~

Kendi erişimci fonksiyonlarınızı da tanımlayabilirsiniz (belki doğrulama
yapmak ya da türetilmiş nitelikleri ele almak için). Okuma erişimcisi
parametre almayan bir metottur; atama erişimcisi ise tek bir parametre alan
ve adı `=` ile biten bir metottur. Metot tanımında metot adı ile `=` arasında
boşluk olamasa da, metodu çağırırken araya boşluk koyabilirsiniz; böylece
çağrı diğer atamalara benzer. Karşılık gelen `+` ya da `-` metotları
tanımlandığı sürece `+=` ve `-=` gibi kendine atamaları da kullanabilirsiniz.

### `private` ile `protected` arasındaki fark nedir?

`private` görünürlük anahtar sözcüğü, bir metodun yalnızca fonksiyon
biçiminde, açık bir alıcı olmadan çağrılabilmesini sağlar; dolayısıyla
alıcısı yalnızca `self` olabilir. Private bir metot yalnızca tanımlandığı
sınıf içinde ya da alt sınıflarında çağrılabilir.

~~~
class Test
  def foo
    99
  end

  def test(other)
    p foo
    p other.foo
  end
end

t1 = Test.new
t2 = Test.new

t1.test(t2)

# Now make `foo' private

class Test
  private :foo
end

t1.test(t2)
~~~

Çıktısı:

~~~
99
99
99
prog.rb:8:in `test': private method `foo' called for #<Test:0x00000000b57a48> (NoMethodError)
        from prog.rb:23:in `<main>'
~~~

Protected metotlar da yalnızca kendi sınıflarının ya da alt sınıflarının
içinden çağrılabilir, ancak hem fonksiyon biçiminde hem de bir alıcı
kullanılarak çağrılabilirler. Örneğin:

~~~
def <=>(other)
  age <=> other.age
end
~~~

`age` protected bir metotsa derlenir, ancak private ise derlenmez.

Bu özellikler sınıfınızın iç yapısına erişimi kontrol etmenize yardımcı olur.

### Bir metodun görünürlüğünü nasıl değiştirebilirim?

Metotların görünürlüğünü `private`, `protected` ve `public` kullanarak
değiştirirsiniz. Bir sınıf tanımı sırasında parametresiz kullanıldıklarında
kendilerinden sonra gelen metotların görünürlüğünü etkilerler. Parametreyle
kullanıldıklarında adı verilen metotların görünürlüğünü değiştirirler.

~~~
class Foo
  def test
    puts "hello"
  end
  private :test
end

foo = Foo.new
foo.test
~~~

Çıktısı:

~~~
prog.rb:9:in `<main>': private method `test' called for #<Foo:0x0000000284dda0> (NoMethodError)
~~~

Bir sınıf metodunu `private_class_method` kullanarak private yapabilirsiniz.

~~~
class Foo
  def self.test
    puts "hello"
  end
  private_class_method :test
end

Foo.test
~~~

Çıktısı:

~~~
prog.rb:8:in `<main>': private method `test' called for Foo:Class (NoMethodError)
~~~

Bir sınıfta tanımlanan metotların varsayılan görünürlüğü public'tir.
İstisnası, örnek başlatma metodu `initialize`'dır.

En üst düzeyde tanımlanan metotlar da varsayılan olarak public'tir.

### Büyük harfle başlayan bir tanımlayıcı metot adı olabilir mi?

Evet olabilir, ama bunu hafife almıyoruz! Ruby büyük harfle başlayan bir ismin
ardından bir boşluk görürse, muhtemelen (bağlama bağlı olarak) bunun bir metot
adı değil, bir sabit olduğunu varsayar. Bu yüzden büyük harfle başlayan metot
adları kullanıyorsanız, parametre listelerini her zaman parantez içine almayı
ve parantezleri araya boşluk koymadan metot adının hemen yanına yazmayı
unutmayın. (Bu son öneri zaten her durumda iyi bir fikirdir!)

### `super` çağırmak `ArgumentError` veriyor.

Bir metot içinde `super`'i parametresiz çağırmak, o metodun tüm argümanlarını
üst sınıftaki aynı adlı metoda aktarır. Orijinal metodun argüman sayısı üst
düzeydeki metodunkiyle uyuşmazsa bir `ArgumentError` fırlatılır. Bunu aşmak
için `super`'i çağırıp uygun sayıda argüman aktarmanız yeterlidir.

### İki seviye yukarıdaki aynı adlı metodu nasıl çağırabilirim?

`super` bir seviye yukarıdaki aynı adlı metodu çağırır. Daha uzak bir atadaki
bir metodu aşırı yüklüyorsanız, kendi metot tanımınızla gölgelemeden önce
`alias` kullanarak ona yeni bir ad verin. Daha sonra onu bu takma adla
çağırabilirsiniz.

### Yerleşik bir metodu yeniden tanımladıktan sonra orijinalini nasıl çağırabilirim?

Metot tanımı içinde `super` kullanabilirsiniz. Ona alternatif bir ad vermek
için `alias` da kullanabilirsiniz. Son olarak, orijinal metodu `Kernel`'in
bir tekil metodu olarak çağırabilirsiniz.

### Yıkıcı metot nedir?
{: #destructive-method}

Yıkıcı (destructive) metot, bir nesnenin durumunu değiştiren metottur.
`String`, `Array`, `Hash` ve diğerlerinde bu tür metotlar vardır. Çoğu zaman
bir metodun iki sürümü bulunur; biri sade bir ada sahiptir, diğeri ise aynı
adın sonuna `!` eklenmiş halidir. Sade sürüm alıcının bir kopyasını oluşturur,
değişikliği bu kopyada yapar ve kopyayı döndürür. “Ünlem” sürümü (`!` olan)
alıcıyı yerinde değiştirir.

Ancak dikkat edin, atama metotları (`name=`), dizi ataması (`[]=`) ve
`Array.delete` gibi metotlar dahil, `!` içermeyen epeyce yıkıcı metot vardır.

### Yıkıcı metotlar neden tehlikeli olabilir?

Atamanın çoğu durumda yalnızca nesne başvurularını kopyaladığını ve
parametre aktarımının atamaya eşdeğer olduğunu unutmayın. Bu, aynı nesneye
başvuran birden fazla değişkeniniz olabileceği anlamına gelir. Bu
değişkenlerden biri yıkıcı bir metot çağırmak için kullanılırsa, hepsinin
başvurduğu nesne değişir.

~~~
def foo(str)
  str.sub!(/foo/, "baz")
end

obj = "foo"
foo(obj)     # => "baz"
obj          # => "baz"
~~~

Bu durumda gerçek argüman değiştirilmiş olur.

### Bir metottan birden fazla değer döndürebilir miyim?

Hem evet hem hayır.

~~~
def m1
  return 1, 2, 3
end

def m2
  [1, 2, 3]
end

m1  # => [1, 2, 3]
m2  # => [1, 2, 3]
~~~

Yani yalnızca tek bir şey döndürülür, ancak bu şey istenildiği kadar karmaşık
bir nesne olabilir. Diziler söz konusu olduğunda, birden fazla dönüş değeri
etkisi elde etmek için çoklu atama kullanabilirsiniz. Örneğin:

~~~
def foo
  [20, 4, 17]
end

a, b, c = foo
a              # => 20
b              # => 4
c              # => 17
~~~
