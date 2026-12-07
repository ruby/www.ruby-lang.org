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
    <a href="../10/" title="Bölüm 10">10</a>
    <span class="separator"> | </span>
    <strong>11</strong>
  </div>
  <h1>Resmi Ruby SSS</h1>

---

{% include faq-notice.md %}

## Diğer özellikler

### `a ? b : c` ne anlama gelir?

Bu, “üçlü operatör” (ternary operator) olarak adlandırılır ve
`if a then b else c end` demekle aynıdır.

### Bir dosyadaki satır sayısını nasıl sayabilirim?

Aşağıdaki kod en hızlı sonucu verebilir.

~~~
File.readlines("example").size  # => 3
~~~

### `MatchData#begin` ve `MatchData#end` ne döndürür?

`$~` ile birlikte çalışırlar ve eşleşen verinin orijinal dizgedeki başlangıç
ve bitiş indeksini döndürürler. Bir örneği
[sekme genişletme](../9/#tab-expansion) bölümünde görebilirsiniz.

### Bir dizideki elemanları nasıl toplayabilirim?

{% include warnings/faq-out-of-date.html %}

Bu özel sorunu çözmek yerine genel durumu çözelim. İlk olarak bir
`Enumerable` nesnesi üzerinde dolaşıp tek bir sonuç toplayan bir metot
yazacağız. Smalltalk bu metoda inject der, biz de öyle diyeceğiz:

~~~
module Enumerable

  # inject(n) {|n, i| ...}
  def inject(n)
    each {|i| n = yield(n, i) }

    n
  end
end
~~~

Metodu `Enumerable`'a nasıl eklediğimize dikkat edin. Bu, Enumerable'ı dahil
eden her şeyin artık `inject` kullanabileceği anlamına gelir. Peki nasıl
kullanırız? Tek bir `n` argümanı ve bir blok alır. Dolaşılan şeydeki her eleman
için bloğu çağırır ve ona `n`'yi ve elemanın kendisini aktarır. Bloğun sonucu
tekrar `n`'ye atanır. Yani `sum`'ı tanımlamak için şunu yazabiliriz:

~~~
module Enumerable
  def sum
    inject(0) {|n, i| n + i }
  end
end

[1,3,5,7,9].sum  # => 25
(1..100).sum     # => 5050
~~~

### Devamlılıkları (continuation) nasıl kullanabilirim?

{% include warnings/faq-out-of-date.html %}

Ruby'nin devamlılıkları, bir Ruby programındaki bir yeri temsil eden bir nesne
oluşturmanıza ve daha sonra istediğiniz zaman o yere geri dönmenize (görünüşte
kapsam dışına çıkmış olsa bile) olanak tanır. Devamlılıklar karmaşık kontrol
yapıları gerçeklemek için kullanılabilir, ancak genellikle insanların kafasını
karıştırmanın bir yolu olarak daha kullanışlıdır.

[\[ruby-talk:4482\]][ruby-talk:4482] iletisinde Jim Weirich aşağıdaki
devamlılık örneklerini paylaşmıştır:

~~~
# --------------------------------------------------------------------
# Simple Producer/Consumer
# --------------------------------------------------------------------
# Connect a simple counting task and a printing task together using
# continuations.
#
# Usage:  count(limit)

def count_task(count, consumer)
  (1..count).each do |i|
    callcc {|cc| consumer.call cc, i }
  end
  nil
end

def print_task()
  producer, i = callcc { |cc| return cc }
  print "#{i} "
  callcc { |cc| producer.call }
end

def count(limit)
  count_task(limit, print_task())
  print "\n"
end
~~~


~~~
# --------------------------------------------------------------------
# Filtering Out Multiples of a Given Number
# --------------------------------------------------------------------
# Create a filter that is both a consumer and producer. Insert it
# between the counting task and the printing task.
#
# Usage:  omit(2, limit)

def filter_task(factor, consumer)
  producer, i = callcc { |cc| return cc }
  if (i%factor) != 0 then
    callcc { |cc| consumer.call cc, i }
  end
  producer.call
end

def omit(factor, limit)
  printer = print_task()
  filter = filter_task(factor, printer)
  count_task(limit, filter)
  print "\n"
end
~~~


~~~
# --------------------------------------------------------------------
# Prime Number Generator
# --------------------------------------------------------------------
# Create a prime number generator. When a new prime number is
# discovered, dynamically add a new multiple filter to the chain of
# producers and consumers.
#
# Usage:  primes(limit)

def prime_task(consumer)
  producer, i = callcc { |cc| return cc }
  if i >= 2 then
    callcc { |cc| consumer.call cc, i }
    consumer = filter_task(i, consumer)
  end
  producer.call
end

def primes(limit)
  printer = print_task()
  primes = prime_task(printer)
  count_task(limit, primes)
  print "\n"
end
~~~

[ruby-talk:4482]: https://blade.ruby-lang.org/ruby-talk/4482
