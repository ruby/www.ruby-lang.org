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
    <strong>5</strong>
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

## Yineleyiciler

### Yineleyici nedir?

Yineleyici (iterator), bir blok ya da bir `Proc` nesnesi kabul eden bir
metottur. Kaynak dosyada blok, metot çağrısından hemen sonra yer alır.
Yineleyiciler kullanıcı tanımlı kontrol yapıları---özellikle de döngüler---
oluşturmak için kullanılır.

Bunun nasıl çalıştığını görmek için bir örneğe bakalım. Yineleyiciler genellikle
bir koleksiyonun her elemanı üzerinde aynı işlemi tekrarlamak için şu şekilde
kullanılır:

~~~
data = [1, 2, 3]
data.each do |i|
  puts i
end
~~~

Çıktısı:

~~~
1
2
3
~~~

`data` dizisinin each metoduna `do ... end` bloğu aktarılır ve metot bu bloğu
tekrar tekrar çalıştırır. Her çağrıda bloğa dizinin sıradaki elemanı aktarılır.

Blokları `do ... end` yerine `{ ... }` ile de tanımlayabilirsiniz.

~~~
data = [1, 2, 3]
data.each { |i|
  puts i
}
~~~

Çıktısı:

~~~
1
2
3
~~~

Bu kod bir önceki örnekle aynı anlama gelir. Ancak bazı durumlarda öncelik
sorunları nedeniyle `do ... end` ve `{ ... }` farklı davranır.

~~~
foobar a, b do ... end  # foobar is the iterator.
foobar a, b { ... }     # b is the iterator.
~~~

Bunun nedeni, `{ ... }` bloğunun önündeki ifadeye `do ... end` bloğundan daha
sıkı bağlanmasıdır. İlk örnek `foobar(a, b) do ... end` ile eşdeğerken, ikincisi
`foobar(a, b { ... })` ile eşdeğerdir.

### Bir yineleyiciye nasıl blok aktarabilirim?

Bloğu yineleyici çağrısının ardından yerleştirmeniz yeterlidir. Ayrıca
`Proc` nesnesine başvuran değişken ya da sabit adının önüne `&` ekleyerek bir
`Proc` nesnesi de aktarabilirsiniz.

### Bir yineleyicide blok nasıl kullanılır?

{% include warnings/faq-out-of-date.html %}

Bir yineleyici metottan bir bloğu çalıştırmanın üç yolu vardır:
(1) `yield` kontrol yapısı; (2) (bir bloktan oluşturulmuş) bir `Proc`
argümanını `call` ile çağırmak; ve (3) `Proc.new` ve ardından bir çağrı
kullanmak.

`yield` ifadesi bloğu çağırır ve isteğe bağlı olarak ona bir ya da daha fazla
argüman aktarır.

~~~
def my_iterator
  yield 1, 2
end

my_iterator {|a, b| puts a, b }
~~~

Çıktısı:

~~~
1
2
~~~

Bir metot tanımında blok argümanı varsa (son biçimsel parametrenin önünde
ve (`&`) işareti varsa), metot ekli bloğu bir `Proc` nesnesine dönüştürülmüş
olarak alır. Bu, `prc.call(args)` kullanılarak çağrılabilir.

~~~
def my_iterator(&b)
  b.call(1, 2)
end

my_iterator {|a, b| puts a, b }
~~~

Çıktısı:

~~~
1
2
~~~

`Proc.new` (ya da eşdeğeri olan `proc` veya `lambda` çağrıları), bir
yineleyici tanımı içinde kullanıldığında, metoda argüman olarak verilen
bloğu alır ve ondan bir prosedür nesnesi üretir.
(`proc` ve `lambda` fiilen eş anlamlıdır.)

_[Güncelleme gerekiyor: `lambda` biraz farklı davranır ve
`tried to create Proc object without a block` uyarısı üretir.]_

~~~
def my_iterator
  Proc.new.call(3, 4)
  proc.call(5, 6)
  lambda.call(7, 8)
end

my_iterator {|a, b| puts a, b }
~~~

Çıktısı:

~~~
3
4
5
6
7
8
~~~

Belki şaşırtıcı bir şekilde, `Proc.new` ve benzerleri metoda ekli bloğu hiçbir
anlamda tüketmez---`Proc.new`'e yapılan her çağrı aynı bloktan yeni bir
prosedür nesnesi üretir.

Bir metotla ilişkili bir blok olup olmadığını `block_given?` çağırarak
anlayabilirsiniz.

### Blok olmadan `Proc.new` ne yapar?

Blok olmadan `Proc.new` bir prosedür nesnesi üretemez ve hata oluşur. Ancak
bir metot tanımı içinde bloksuz `Proc.new`, metot çağrıldığı sırada bir bloğun
var olduğunu ima eder; bu nedenle hata oluşmaz.

### Yineleyicileri nasıl paralel çalıştırabilirim?

İşte Matz'ın [\[ruby-talk:5252\]][ruby-talk:5252] iletisindeki, iş
parçacıkları kullanan bir çözümün uyarlaması:

~~~
require "thread"

def combine(*iterators)
  queues = []
  threads = []

  iterators.each do |it|
    queue = SizedQueue.new(1)
    th = Thread.new(it, queue) do |i, q|
           send(i) {|x| q << x }
         end
    queues  << queue
    threads << th
  end

  loop do
    ary = []
    queues.each {|q| ary << q.pop }
    yield ary

    iterators.size.times do |i|
      return if !threads[i].status && queues[i].empty?
    end
  end
end

def it1
  yield 1; yield 2; yield 3
end

def it2
  yield 4; yield 5; yield 6
end

combine(:it1, :it2) do |x|
  # x is [1, 4], then [2, 5], then [3, 6]
end
~~~

[ruby-talk:5252]: https://blade.ruby-lang.org/ruby-talk/5252
