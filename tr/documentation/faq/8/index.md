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
    <strong>8</strong>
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

## Sınıflar ve modüller

### Bir sınıf tanımı tekrarlanabilir mi?

Bir sınıf tekrar tekrar tanımlanabilir. Her tanım bir öncekine eklenir. Bir
metot yeniden tanımlanırsa öncekinin yerini alır ve önceki kaybolur.

### Sınıf değişkenleri var mı?

Var. Önüne iki @ işareti (`@@`) eklenmiş bir değişken, sınıfın hem örnek
hem de sınıf metotları içinden erişilebilen bir sınıf değişkenidir.

~~~
class Entity

  @@instances = 0

  def initialize
    @@instances += 1
    @number = @@instances
  end

  def who_am_i
   "I'm #{@number} of #{@@instances}"
  end

  def self.total
    @@instances
  end
end

entities = Array.new(9) { Entity.new }

entities[6].who_am_i  # => "I'm 7 of 9"
Entity.total          # => 9
~~~

Ancak muhtemelen bunun yerine _sınıf örnek değişkenleri_ kullanmalısınız.

### Sınıf örnek değişkeni nedir?

İşte önceki bölümdeki örneğin bir sınıf örnek değişkeni kullanılarak
yeniden yazılmış hali:

~~~
class Entity

  @instances = 0

  class << self
    attr_accessor :instances  # provide class methods for reading/writing
  end

  def initialize
    self.class.instances += 1
    @number = self.class.instances
  end

  def who_am_i
   "I'm #{@number} of #{self.class.instances}"
  end

  def self.total
    @instances
  end
end

entities = Array.new(9) { Entity.new }

entities[6].who_am_i  # => "I'm 7 of 9"
Entity.instances      # => 9
Entity.total          # => 9
~~~

Burada `@instances` bir _sınıf_ örnek değişkenidir. `Entity` sınıfının bir
örneğine değil, `Class` sınıfının bir örneği olan `Entity` sınıf nesnesine
aittir.

Sınıf örnek değişkenlerine yalnızca sınıfın sınıf metotları içinden doğrudan
erişilebilir.

### Sınıf değişkenleri ile sınıf örnek değişkenleri arasındaki fark nedir?

Temel fark kalıtımla ilgili davranıştır: sınıf değişkenleri bir sınıf ve
tüm alt sınıfları arasında paylaşılırken, sınıf örnek değişkenleri yalnızca
belirli bir sınıfa aittir.

Sınıf değişkenleri bir bakıma, bir kalıtım hiyerarşisi bağlamındaki global
değişkenler olarak görülebilir ve global değişkenlerin getirdiği tüm sorunlara
sahiptir. Örneğin bir sınıf değişkenine alt sınıflarından herhangi biri
tarafından (yanlışlıkla) yeniden atama yapılabilir ve bu da diğer tüm
sınıfları etkiler:

~~~
class Woof

  @@sound = "woof"

  def self.sound
    @@sound
  end
end

Woof.sound  # => "woof"

class LoudWoof < Woof
  @@sound = "WOOF"
end

LoudWoof.sound  # => "WOOF"
Woof.sound      # => "WOOF" (!)
~~~

Ya da bir ata sınıf daha sonra yeniden açılıp değiştirilebilir ve bunun
şaşırtıcı etkileri olabilir:

~~~
class Foo

  @@var = "foo"

  def self.var
    @@var
  end
end

Foo.var  # => "foo" (as expected)

class Object
  @@var = "object"
end

Foo.var  # => "object" (!)
~~~

Bu yüzden ne yaptığınızı tam olarak bilmiyorsanız ve açıkça bu tür bir
davranışa ihtiyacınız yoksa, sınıf örnek değişkenlerini kullanmanız daha iyi
olur.

### Ruby'de sınıf metotları var mı?
{: #class-method}

Bir sınıf nesnesinin [tekil metoduna](../7/#singleton-method) sınıf metodu
denir. (Aslında sınıf metodu meta sınıfta tanımlanır, ancak bu büyük ölçüde
şeffaftır.) Başka bir bakış açısıyla, sınıf metodu alıcısı bir sınıf olan
metottur.

Hepsi, sınıf metotlarını alıcı olarak o sınıfın örneklerine (nesnelere)
ihtiyaç duymadan çağırabilmenize dayanır.

`Foo` sınıfının bir tekil metodunu oluşturalım:

~~~
class Foo
  def self.test
    "this is foo"
  end
end

# It is invoked this way.

Foo.test  # => "this is foo"
~~~

Bu örnekte `Foo.test` bir sınıf metodudur.

`Class` sınıfında tanımlanan örnek metotları, her(!) sınıf için sınıf metodu
olarak kullanılabilir.

### Tekil sınıf nedir?

Tekil sınıf (singleton class), belirli bir nesneyle ilişkili sınıftan alt
sınıf türetilerek oluşturulan anonim bir sınıftır. Tekil sınıflar, yalnızca
tek bir nesneyle ilişkili işlevselliği genişletmenin başka bir yoludur.

Mütevazı `Foo`'yu ele alalım:

~~~
class Foo
  def hello
    "hello"
  end
end

foo = Foo.new
foo.hello  # => "hello"
~~~

Şimdi de yalnızca bu tek örneğe sınıf düzeyinde işlevsellik eklememiz
gerektiğini varsayalım:

~~~
class << foo
  attr_accessor :name

  def hello
    "hello, I'm #{name}"
  end
end

foo.name = "Tom"
foo.hello         # => "hello, I'm Tom"
Foo.new.hello     # => "hello"
~~~

`Foo`'nun özelliklerini değiştirmeden `foo`'yu özelleştirdik.

### Modül fonksiyonu nedir?

{% include warnings/faq-out-of-date.html %}

Modül fonksiyonu, bir modülde tanımlanmış private bir tekil metottur.
Aslında `Module.method` gösterimiyle çağrılabilmesi bakımından bir
[sınıf metoduna](#class-method) benzer:

~~~
Math.sqrt(2)  # => 1.414213562
~~~

Ancak modüller sınıflara karıştırılabildiği (mix in) için modül
fonksiyonları önek olmadan da kullanılabilir (tüm o `Kernel` fonksiyonları
nesnelere bu şekilde sunulur):

~~~
include Math
sqrt(2)  # => 1.414213562
~~~

Bir metodu modül fonksiyonu yapmak için `module_function` kullanın.

~~~
module Test
  def thing
    # ...
  end
  module_function :thing
end
~~~

### Sınıf ile modül arasındaki fark nedir?

Modüller metot ve sabit koleksiyonlarıdır. Örnek oluşturamazlar. Sınıflar
örnek (nesne) oluşturabilir ve her örneğe özgü duruma (örnek değişkenleri)
sahiptir.

Modüller sınıflara ve başka modüllere karıştırılabilir. Karıştırılan modülün
sabitleri ve metotları o sınıfınkilerle harmanlanarak sınıfın işlevselliğini
artırır. Ancak sınıflar hiçbir şeye karıştırılamaz.

Bir sınıf başka bir sınıftan kalıtım alabilir, ama bir modülden alamaz.

Bir modül hiçbir şeyden kalıtım alamaz.

### Modüllerden alt sınıf türetilebilir mi?

Hayır. Ancak çoklu kalıtımı taklit etmek için bir modül bir sınıfa ya da
başka bir modüle dahil edilebilir (mixin olanağı).

Bu bir alt sınıf oluşturmaz (bu kalıtım gerektirirdi), ancak sınıf ile modül
arasında bir `is_a?` ilişkisi oluşturur.

### Bana bir mixin örneği verin

`Comparable` modülü çeşitli karşılaştırma operatörleri sunar
(`<`, `<=`, `==`, `>=`, `>`, `between?`). Bunları genel karşılaştırma metodu
`<=>`'ya yapılan çağrılar üzerinden tanımlar. Ancak `<=>`'yı kendisi
tanımlamaz.

Karşılaştırmaların bir hayvanın bacak sayısına dayandığı bir sınıf
oluşturmak istediğinizi varsayalım:

~~~
class Animal
  include Comparable

  attr_reader :legs

  def initialize(name, legs)
    @name, @legs = name, legs
  end

  def <=>(other)
    legs <=> other.legs
  end

  def inspect
    @name
  end
end

c = Animal.new("cat", 4)
s = Animal.new("snake", 0)
p = Animal.new("parrot", 2)

c < s             # => false
s < c             # => true
p >= s            # => true
p.between?(s, c)  # => true
[p, s, c].sort    # => [snake, parrot, cat]
~~~

`Animal`'ın yapması gereken tek şey `<=>` operatörü için kendi anlamını
tanımlamak ve `Comparable` modülünü karıştırmaktır. `Comparable`'ın metotları
artık `Animal`'ınkilerden ayırt edilemez hale gelir ve sınıfınız birdenbire
yeni işlevler kazanır. Aynı `Comparable` modülü birçok sınıf tarafından
kullanıldığı için yeni sınıfınız tutarlı ve iyi anlaşılmış bir anlambilimi
paylaşır.

### Sınıf metotlarını tanımlamanın neden iki yolu var?

Bir sınıf metodunu sınıf tanımı içinde tanımlayabileceğiniz gibi en üst
düzeyde de tanımlayabilirsiniz.

~~~
class Demo
  def self.class_method
  end
end

def Demo.another_class_method
end
~~~

İkisi arasında yalnızca tek bir önemli fark vardır. Sınıf tanımı içinde,
sabitler kapsam içinde olduğu için sınıfın sabitlerine doğrudan
başvurabilirsiniz. En üst düzeyde ise `Class::CONST` gösterimini kullanmanız
gerekir.

### `include` ile `extend` arasındaki fark nedir?

{% include warnings/faq-out-of-date.html %}

`include` bir modülü bir sınıfa ya da başka bir modüle karıştırır. O modülün
metotları fonksiyon tarzında (alıcı olmadan) çağrılır.

`extend` bir modülü bir nesneye (örneğe) dahil etmek için kullanılır.
Modüldeki metotlar nesnenin metotları haline gelir.

### `self` ne anlama gelir?

`self`, o anda çalışan alıcıdır, yani bir metodun uygulandığı nesnedir.
Fonksiyon tarzı bir metot çağrısı, alıcı olarak `self`'i ima eder.
