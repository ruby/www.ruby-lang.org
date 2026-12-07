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
    <strong>4</strong>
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

## Değişkenler, sabitler ve argümanlar

### Atama, bir nesnenin yeni bir kopyasını oluşturur mu?
{: #assignment}

Tüm değişkenler ve sabitler bir nesneye başvurur (onu işaret eder).
(Hiçbir şeye başvurmayan, ilk değer atanmamış yerel değişkenler hariç.
Bunlar kullanılırsa bir `NameError` istisnası fırlatır.) Bir değişkene atama
yaptığınızda ya da bir sabite ilk değer verdiğinizde, o değişkenin ya da
sabitin başvurduğu nesneyi belirlemiş olursunuz.

Dolayısıyla atama tek başına hiçbir zaman bir nesnenin yeni bir kopyasını
oluşturmaz.

Bazı özel durumlarda biraz daha derin bir açıklama vardır. `Fixnum`,
`NilClass`, `TrueClass` ve `FalseClass` örnekleri doğrudan değişkenlerin ya da
sabitlerin içinde tutulur---arada bir başvuru yoktur. `42` sayısını ya da
`true` sabitini tutan bir değişken, ona bir başvuru değil, değerin kendisini
tutar. Bu nedenle atama, bu türlerdeki nesnelerin fiziksel olarak bir
kopyasını oluşturur. Bunu [Anlık ve Başvuru Nesneleri](../6/#immediate)
bölümünde daha ayrıntılı ele alıyoruz.

### Bir yerel değişkenin kapsamı nedir?

Bir yerel değişken için yeni bir kapsam (1) en üst düzeyde (main), (2) bir
sınıf (ya da modül) tanımında veya (3) bir metot tanımında oluşur.

~~~
var = 1         # (1)
class Demo
  var = 2       # (2)
  def method
    var = 3     # (3)
    puts "in method: var = #{var}"
  end
  puts "in class: var = #{var}"
end
puts "at top level: var = #{var}"
Demo.new.method
~~~

Çıktısı:

~~~
in class: var = 2
at top level: var = 1
in method: var = 3
~~~

(Sınıf tanımının çalıştırılabilir kod olduğuna dikkat edin: içerdiği izleme
mesajı sınıf tanımlanırken yazdırılır.)

Bir blok (`{ ... }` ya da `do ... end`) neredeyse yeni bir kapsam oluşturur ;-)
Bir blok içinde oluşturulan yerel değişkenlere blok dışından erişilemez.
Ancak blok içindeki bir yerel değişken, çağıranın kapsamında var olan bir
yerel değişkenle aynı ada sahipse yeni bir yerel değişken oluşturulmaz ve bu
değişkene daha sonra blok dışından erişebilirsiniz.

~~~
a = 0
1.upto(3) do |i|
  a += i
  b = i*i
end
a  # => 6
# b is not defined here
~~~

Bu durum iş parçacıkları (thread) kullandığınızda önem kazanır---her iş
parçacığı, kendi bloğuna yerel değişkenlerin kendi kopyasını alır:

~~~
threads = []

["one", "two"].each do |name|
  threads << Thread.new do
    local_name = name
    a = 0
    3.times do |i|
      Thread.pass
      a += i
      puts "#{local_name}: #{a}"
    end
  end
end

threads.each {|t| t.join }
~~~

Şu çıktıyı üretebilir (zamanlayıcının `Thread.pass` ile ima edildiği gibi iş
parçacıkları arasında geçiş yapması durumunda; bu, işletim sistemine ve
işlemciye bağlıdır):

~~~
one: 0
two: 0
one: 1
two: 1
one: 3
two: 3
~~~

`while`, `until` ve `for` blok değil kontrol yapılarıdır; bu yüzden içlerindeki
yerel değişkenlere çevreleyen ortamdan erişilebilir. Ancak `loop` bir metottur
ve ilişkili blok yeni bir kapsam oluşturur.

### Bir yerel değişken ne zaman erişilebilir olur?

Aslında soru şöyle sorulsa daha iyi olabilir: “Ruby, bir şeyin değişken
olduğunu hangi noktada anlar?” Sorun, basit bir `a` ifadesinin hem bir
değişken hem de parametresiz bir metot çağrısı olabilmesinden kaynaklanır.
Hangisi olduğuna karar vermek için Ruby atama ifadelerine bakar. Kaynakta
`a`'nın kullanımından önceki bir noktada ona atama yapıldığını görürse, `a`'yı
bir değişken olarak ayrıştırır; aksi takdirde bir metot olarak ele alır. Bunun
biraz aşırı bir örneği olarak, ilk olarak Clemens Hintze tarafından gönderilen
şu kod parçasına bakın:

~~~
def a
  puts "method `a' called"

  99
end

[1, 2].each do |i|
  if i == 2
    puts "a = #{a}"
  else
    a = 1
    puts "a = #{a}"
  end
end
~~~

Çıktısı:

~~~
a = 1
method `a' called
a = 99
~~~

Ayrıştırma sırasında Ruby, ilk `puts` ifadesinde `a`'nın kullanıldığını görür
ve henüz `a`'ya yapılmış bir atama görmediği için bunun bir metot çağrısı
olduğunu varsayar. Ancak ikinci `puts` ifadesine geldiğinde bir atama görmüş
olur ve bu yüzden `a`'yı bir değişken olarak ele alır.

Atamanın çalıştırılması gerekmediğine dikkat edin---Ruby'nin onu görmüş olması
yeterlidir. Bu program hata vermez:

~~~
a = 1 if false; a  # => nil
~~~

Değişkenlerle ilgili bu durum normalde bir sorun oluşturmaz. Eğer bununla
karşılaşırsanız, değişkene ilk erişimden önce `a = nil` gibi bir atama koymayı
deneyin. Bunun ek bir faydası da daha sonra döngülerde kullanılan yerel
değişkenlere erişim süresini hızlandırmasıdır.

### Bir sabitin kapsamı nedir?

Bir sınıf ya da modül tanımında tanımlanan bir sabite, o sınıfın ya da
modülün tanımı içinden doğrudan erişilebilir.

İç içe geçmiş sınıf ve modüllerin içinden dıştaki sınıf ve modüllerin
sabitlerine doğrudan erişebilirsiniz.

Üst sınıflardaki ve dahil edilmiş (include) modüllerdeki sabitlere de doğrudan
erişebilirsiniz.

Bu durumlar dışında, sınıf ve modül sabitlerine `::` operatörünü kullanarak,
`ModuleName::CONST1` ya da `ClassName::CONST2` şeklinde erişebilirsiniz.

### Argümanlar nasıl aktarılır?

Metot çağrıldığında gerçek argüman biçimsel (formal) argümana atanır.
(Atamanın anlamı hakkında daha fazlası için [atama](#assignment) bölümüne
bakın.)

~~~
def add_one(number)
  number += 1
end

a = 1
add_one(a)  # => 2
a           # => 1
~~~

Nesne başvurularını aktardığınız için, bir metodun kendisine aktarılan
değiştirilebilir bir nesnenin içeriğini değiştirmesi mümkündür.

~~~
def downer(string)
  string.downcase!
end

a = "HELLO"  # => "HELLO"
downer(a)    # => "hello"
a            # => "hello"
~~~

Diğer dillerdeki başvuruyla aktarma (pass-by-reference) anlamının bir
karşılığı yoktur.

### Biçimsel bir argümana atama yapmak gerçek argümanı etkiler mi?

Biçimsel argüman bir yerel değişkendir. Bir metot içinde biçimsel bir
argümana atama yapmak, yalnızca argümanın başka bir nesneye başvurmasını
sağlar.

### Biçimsel bir argüman üzerinden bir metot çağırdığımda ne olur?

Tüm Ruby değişkenleri (metot argümanları dahil) nesnelere başvuru olarak
davranır. Nesnenin durumunu almak ya da değiştirmek ve nesnenin bir şey
yapmasını sağlamak için bu nesneler üzerinde metot çağırabilirsiniz. Bunu
metotlara aktarılan nesnelerle de yapabilirsiniz. Bunu yaparken dikkatli
olmalısınız, çünkü bu tür yan etkiler programların takip edilmesini
zorlaştırabilir.

### Bir argümanın önüne eklenen `*` ne anlama gelir?

Biçimsel parametre listesinin bir parçası olarak kullanıldığında yıldız
işareti, argümanları bir dizide toplayıp bu diziyi yıldızlı parametreye atayarak
bir metoda istenen sayıda argüman aktarılmasını sağlar.

~~~
def foo(prefix, *all)
  all.each do |element|
    puts "#{prefix}#{element}"
  end
end

foo("val = ", 1, 2, 3)
~~~

Çıktısı:

~~~
val = 1
val = 2
val = 3
~~~

Bir metot çağrısında kullanıldığında `*` bir diziyi açar ve dizinin
elemanlarını tek tek argüman olarak aktarır.

~~~
a = [1, 2, 3]
foo(*a)
~~~

`*` işaretini şunların son argümanının önüne ekleyebilirsiniz:

1. Çoklu atamanın sol tarafı.
2. Çoklu atamanın sağ tarafı.
3. Metodun biçimsel argümanlarının tanımı.
4. Bir metot çağrısındaki gerçek argümanlar.
5. `case` yapısının `when` ifadesi.

Örneğin:

~~~
x, *y = [7, 8, 9]
x                  # => 7
y                  # => [8, 9]
x,    = [7, 8, 9]
x                  # => 7
x     = [7, 8, 9]
x                  # => [7, 8, 9]
~~~

### Bir argümanın önüne eklenen `&` ne anlama gelir?

Bir metodun son biçimsel argümanının önünde ve (`&`) işareti varsa, metot
çağrısını izleyen blok bir `Proc` nesnesine dönüştürülür ve biçimsel
parametreye atanır.

Bir metot çağrısındaki son gerçek argüman bir `Proc` nesnesiyse, onu bir bloğa
dönüştürmek için adının önüne ve işareti koyabilirsiniz. Metot daha sonra onu
çağırmak için `yield` kullanabilir.

~~~
def meth1(&b)
  puts b.call(9)
end

meth1 {|i| i + i }

def meth2
  puts yield(8)
end

square = proc {|i| i * i }

meth2 {|i| i + i }
meth2 &square
~~~

Çıktısı:

~~~
18
16
64
~~~

### Biçimsel bir argüman için varsayılan değeri nasıl belirtebilirim?

~~~
def greet(p1="hello", p2="world")
  puts "#{p1} #{p2}"
end

greet
greet("hi")
greet("morning", "mom")
~~~

Çıktısı:

~~~
hello world
hi world
morning mom
~~~

Varsayılan değer (herhangi bir ifade olabilir) metot çağrıldığında
değerlendirilir. Metodun kapsamı kullanılarak değerlendirilir.

### Bir bloğa argümanları nasıl aktarırım?

Argümanlar bir bloğa genellikle `yield` (ya da `yield` çağıran bir
yineleyici) kullanılarak veya `Proc.call` metoduyla aktarılır.

Bir bloğun biçimsel parametreleri, bloğun başında dikey çizgiler arasında
yer alır:

~~~
proc {|a, b| a <=> b }
~~~

Bu parametreler aslında kapsamı o blokla sınırlı yerel değişkenlerdir. Blok
tanımlandığında bir blok parametresiyle aynı ada sahip bir yerel değişken
varsa, o dıştaki değişken blok içinde blok parametresi tarafından
"gölgelenir" (gizlenir). Bu iyi bir şey olabilir de olmayabilir de.

### Nesnem neden beklenmedik şekilde değişti?

~~~
A = a = b = "abc"
b.concat("d")  # => "abcd"
a              # => "abcd"
A              # => "abcd"
~~~

Değişkenler nesnelere başvuru tutar. `A = a = b = "abc"` ataması `"abc"`
dizgesine bir başvuruyu `A`, `a` ve `b`'ye koyar.

`b.concat("d")` çağırdığınızda o nesne üzerinde concat metodunu çağırırsınız
ve nesneyi `"abc"`'den `"abcd"`'ye değiştirirsiniz. `a` ve `A` da aynı nesneye
başvurduğu için onların görünen değerleri de değişir.

Bu, pratikte göründüğünden daha az sorun yaratır.

Ayrıca tüm nesneler dondurulabilir (freeze), böylece değişikliğe karşı
korunurlar.

### Bir sabitin değeri hiç değişir mi?

Sabit, adı büyük harfle başlayan bir değişkendir. Sabitlere örnek
metotlarının (instance method) içinden yeniden atama yapılamaz, ancak bunun
dışında istenildiği gibi değiştirilebilirler. Bir sabite yeni bir değer
atandığında bir uyarı verilir.

### Değişkenleri neden ayrı bir dosyadan yükleyemiyorum?

Diyelim ki `file1.rb` şunu içeriyor:

~~~
var1 = 99
~~~

ve başka bir dosya onu yüklüyor:

~~~
require_relative "file1"
puts var1
~~~

Çıktısı:

~~~
prog.rb:2:in `<main>': undefined local variable or method `var1' for main:Object (NameError)
~~~

Hata alırsınız, çünkü `load` ve `require` yerel değişkenlerin ayrı, anonim
bir isim alanında saklanmasını sağlar; bu da onları fiilen yok sayar. Bu,
kodunuzun kirlenmesini önlemek için tasarlanmıştır.
