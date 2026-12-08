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
    <strong>9</strong>
    <span class="separator"> | </span>
    <a href="../10/" title="Bölüm 10">10</a>
    <span class="separator"> | </span>
    <a href="../11/" title="Bölüm 11">11</a>
  </div>
  <h1>Resmi Ruby SSS</h1>

---

{% include faq-notice.md %}

## Yerleşik kütüphaneler

### `instance_methods(false)` ne döndürür?

`instance_methods` metodu, alıcı sınıf ya da modüldeki örnek metotlarının
adlarını içeren bir dizi döndürür. Buna üst sınıflardaki ve karıştırılmış
modüllerdeki metotlar da dahildir.

`instance_methods(false)` ya da `instance_methods(nil)` yalnızca alıcıda
tanımlanmış metotların adlarını döndürür.

### Rastgele sayı tohumları nasıl çalışır?

`rand`, öncesinde `srand` çağrılmadan çağrılırsa, Ruby'nin sözde rastgele sayı
üreteci rastgele sayılabilecek bir tohum kullanır; bu tohum, mevcutsa işletim
sisteminin sağladığı bir entropi kaynağından da yararlanır.
`srand` kullanmayan bir programın ardışık çalıştırmaları farklı rastgele sayı
dizileri üretir.

Test amacıyla, `srand`'i sabit bir tohumla çağırarak program her
çalıştırıldığında aynı sayı dizisini üreten öngörülebilir bir davranış elde
edebilirsiniz.

### Bir dosyayı okuyup değiştirdim, ama diskteki dosya değişmedi.

~~~
File.open("example", "r+").readlines.each_with_index do |line, i|
  line[0,0] = "#{i+1}: "
end
~~~

Bu program `example` dosyasına satır numaraları _eklemez_. Dosyanın içeriğini
okur ve okunan her satırın başına satır numarasını ekler, ancak veriler asla
dosyaya geri yazılmaz. Aşağıdaki kod ise dosyayı _gerçekten_ günceller (ama
güncellemeye başlamadan önce yedek almadığı için biraz tehlikelidir):

~~~
File.open("example", "r+") do |f|
  lines = f.readlines
  lines.each_with_index {|line, i| line[0,0] = "#{i+1}: " }
  f.rewind
  f.puts lines
end
~~~

### Bir dosyayı işleyip içeriğini nasıl güncelleyebilirim?

`-i` komut satırı seçeneğini ya da yerleşik `$-i` değişkenini kullanarak bir
dosyayı okuyup yerine yenisini yazabilirsiniz.

Önceki sorudaki, bir dosyaya satır numaraları ekleyen kod muhtemelen en iyi
bu teknikle yazılır:

~~~
$ ruby -i -ne 'print "#$.: #$_"' example
~~~

Orijinal dosyayı korumak istiyorsanız, yedek oluşturmak için `-i.bak`
kullanın.

### Bir dosya yazıp kopyaladım, ama kopyanın sonu kaybolmuş gibi görünüyor.

Bu kod doğru çalışmaz:

~~~
require "fileutils"

File.open("file", "w").puts "This is a file."
FileUtils.cp("file", "newfile")
~~~

G/Ç (I/O) arabelleğe alındığı için `file`, içeriği diske yazılmadan önce
kopyalanır. `newfile` büyük olasılıkla boş olacaktır. Ancak program
sonlandığında arabellekler boşaltılır ve file beklenen içeriğe sahip olur.

Kopyalamadan önce `file`'ın kapatıldığından emin olursanız bu sorun ortaya
çıkmaz:

~~~
require "fileutils"

File.open("file", "w") {|f| f.puts "This is a file." }
FileUtils.cp("file", "newfile")
~~~

### Geçerli girdi dosyasındaki satır numarasını nasıl alabilirim?

Bir dosyadan okuma yaptıkça Ruby, `$.` global değişkenindeki satır numarası
sayacını artırır. Bu değer `File` nesnesinin `lineno` niteliği üzerinden de
alınabilir.

`ARGF` özel sabiti, komut satırında belirtilen tüm girdi dosyalarını (dosya
yoksa standart girdiyi) okumak için kullanılabilen, dosya benzeri bir
nesnedir. `ARGF` şu tür kodlarda örtük olarak kullanılır:

~~~
while gets
  print $_
end
~~~

Bu durumda `$.`, tüm girdi dosyalarında okunan satırların toplam sayısı olur.
Geçerli dosyadaki satır numarasını almak için şunu kullanın:

~~~
ARGF.file.lineno
~~~

Geçerli dosyanın adını da `ARGF.file.path` ile alabilirsiniz.

### Programımın çıktısını göstermek için `less`'i nasıl kullanabilirim?

Şunu denedim ama hiçbir şey çıkmadı:

~~~
open("|less", "w").puts "abc"
~~~

Bunun nedeni programın hemen sonlanmasıdır; `less`, ona yazdıklarınızı
göstermek bir yana, görme fırsatı bile bulamaz.
G/Ç'nin düzgün şekilde kapatıldığından emin olun; böylece program `less`
sonlanana kadar bekler.

~~~
open("|less", "w") {|f| f.puts "abc" }
~~~

### Artık başvurulmayan bir `File` nesnesine ne olur?

Artık başvurulmayan bir `File` nesnesi çöp toplamaya uygun hale gelir.
`File` nesnesi çöp toplayıcı tarafından toplandığında dosya otomatik olarak
kapatılır.

### Bir dosyayı kapatmazsam içim rahat etmiyor.

Bir dosyayı kapattığınızdan emin olmanın en az dört iyi yolu vardır:

~~~
# (1)
f = File.open("file")
begin
  f.each {|line| print line }
ensure
  f.close
end

# (2)
File.open("file") do |f|
  f.each {|line| print line }
end

# (3)
File.foreach("file") {|line| print line }

# (4)
File.readlines("file").each {|line| print line }
~~~

### Dosyaları değiştirilme zamanlarına göre nasıl sıralayabilirim?

~~~
Dir.glob("*").sort {|a, b| File.mtime(b) <=> File.mtime(a) }
~~~

Bu çalışsa da (ters kronolojik sırada bir liste döndürür) pek verimli
değildir, çünkü her karşılaştırmada dosyaların değiştirilme zamanlarını
işletim sisteminden alır.

Biraz ek karmaşıklık karşılığında daha fazla verimlilik elde edilebilir:

~~~
Dir.glob("*").map {|f| [File.mtime(f), f] }.
  sort {|a, b| b[0] <=> a[0] }.map(&:last)
~~~

### Bir dosyadaki kelimelerin sıklığını nasıl sayabilirim?

~~~
freq = Hash.new(0)
File.read("example").scan(/\w+/) {|word| freq[word] += 1 }
freq.keys.sort.each {|word| puts "#{word}: #{freq[word]}" }
~~~

Çıktısı:

~~~
and: 1
is: 3
line: 3
one: 1
this: 3
three: 1
two: 1
~~~

### Dizgeleri alfabetik sıraya nasıl dizebilirim?

Dizgelerinizin 'AAA', 'BBB', ..., 'ZZZ', 'aaa', 'bbb' şeklinde sıralanmasını
istiyorsanız yerleşik karşılaştırma gayet iyi çalışır.

Büyük/küçük harf farkını yok sayarak sıralamak istiyorsanız, sıralama
bloğunda dizgelerin küçük harfe çevrilmiş hallerini karşılaştırın:

~~~
array = %w( z bB Bb bb Aa BB aA AA aa a A )
array.sort {|a, b| a.downcase <=> b.downcase }
  # => ["a", "A", "Aa", "aA", "AA", "aa", "bB", "Bb", "bb", "BB", "z"]
~~~

'A'ların ve 'a'ların bir arada gelmesini, ancak 'a'nın 'A'dan büyük kabul
edilmesini ('Aa' 'AA'dan sonra ama 'AB'den önce gelecek şekilde) istiyorsanız
şunu kullanın:

~~~
array.sort {|a, b| (a.downcase <=> b.downcase).nonzero? || a <=> b }
  # => ["A", "a", "AA", "Aa", "aA", "aa", "BB", "Bb", "bB", "bb", "z"]
~~~

### Sekmeleri boşluklara nasıl genişletebilirim?
{: #tab-expansion}

Genişletilecek dizge `a` içindeyse şunlardan birini kullanabilirsiniz:

~~~
1 while a.sub!(/(^[^\t]*)\t(\t*)/){$1+" "*(8-$1.size%8+8*$2.size)}
# or
1 while a.sub!(/\t(\t*)/){" "*(8-$~.begin(0)%8+8*$1.size)}
# or
a.gsub!(/([^\t]{8})|([^\t]*)\t/n){[$+].pack("A8")}
~~~

### Düzenli ifadede ters eğik çizgiyi nasıl kaçırabilirim?

`Regexp.quote('\\')` bir ters eğik çizgiyi kaçırır.

`sub` ve `gsub` kullanıyorsanız iş biraz daha karışır. Her ters eğik çizgiyi
iki tane ile değiştirmeyi umarak `gsub(/\\/, '\\\\')` yazdığınızı varsayalım.
İkinci argüman sözdizimi analizinde `'\\'`'e dönüştürülür. Değiştirme
yapılırken düzenli ifade motoru bunu `'\'`'e dönüştürür; böylece sonuçta her
tek ters eğik çizgi yine tek bir ters eğik çizgiyle değiştirilmiş olur.
`gsub(/\\/, '\\\\\\')` yazmanız gerekir!

Ancak `\&`'nin eşleşen dizgeyi içerdiği gerçeğinden yararlanarak
`gsub(/\\/, '\&\&')` da yazabilirsiniz.

`gsub`'ın blok biçimini, yani `gsub(/\\/) { '\\\\' }` kullanırsanız,
değiştirme dizgesi yalnızca bir kez (sözdizimi aşamasında) analiz edilir ve
sonuç amaçladığınız gibi olur.

### `sub` ile `sub!` arasındaki fark nedir?

`sub`'da alıcının bir kopyası oluşturulur, değiştirilir ve döndürülür.

`sub!`'da herhangi bir eşleşme bulunursa alıcı değiştirilir ve döndürülür.
Aksi takdirde `nil` döndürülür.

Alıcının niteliğini değiştiren `sub!` gibi metotlara
[yıkıcı metotlar](../7/#destructive-method) denir.
Genellikle iki benzer metot varsa ve biri yıkıcıysa, yıkıcı olanın sonunda
`!` eki bulunur.

~~~
def foo(str)
  str.sub(/foo/, "baz")
end

obj = "foo"
foo(obj)  # => "baz"
obj       # => "foo"

def foo(str)
  str.sub!(/foo/, "baz")
end

foo(obj)  # => "baz"
obj       # => "baz"
~~~

### `\Z` nerede eşleşir?

`\Z`, dizge bir `\n` (yeni satır) ile bitiyorsa son `\n`'den hemen önce,
aksi takdirde dizgenin sonunda eşleşir.

### `thread` ile `fork` arasındaki fark nedir?

{% include warnings/faq-out-of-date.html %}

Ruby iş parçacıkları yorumlayıcının içinde gerçeklenir; `fork` ise ayrı
çalışan bir alt süreç oluşturmak için işletim sistemini çağırır.

Thread ve fork aşağıdaki özelliklere sahiptir:

* `fork` yavaştır, `thread` değildir.
* `fork` bellek alanını paylaşmaz.
* `thread` aşırı sayfalamaya (thrashing) neden olmaz.
* `thread` DOS üzerinde çalışır.
* `thread` bir kilitlenmeye (deadlock) girdiğinde tüm süreç durur.
* `fork`, G/Ç'nin tamamlanmasını beklerken oluşan duraklamalardan
  yararlanabilir; `thread` yararlanamaz (en azından biraz yardım almadan).

`fork` ve `thread`'i muhtemelen bir arada kullanmamalısınız.

### `Marshal`'ı nasıl kullanabilirim?

`Marshal`, bir nesneyi bir dosyada ya da dizgede saklamak ve daha sonra
yeniden oluşturmak için kullanılır. Nesneler şu şekilde saklanabilir:

~~~
Marshal.dump( obj [, io ] [, lev] )
~~~

`io` yazılabilir bir `IO` nesnesidir, `lev` ise nesnelerin hangi düzeye kadar
başvurularından çözülüp saklanacağını belirtir. `lev` düzeyde başvuru çözme
yapıldıktan sonra hâlâ nesne başvuruları varsa, `dump` başvurulan nesneyi
değil, yalnızca başvuruyu saklar. Bu iyi değildir, çünkü başvurulan bu
nesneler daha sonra yeniden oluşturulamaz.

`io` atlanırsa, serileştirilen nesneler bir dizge olarak döndürülür.

Nesneleri şu şekilde geri yükleyebilirsiniz:

~~~
obj = Marshal.load(io)
# or
obj = Marshal.load(str)
~~~

burada `io` okunabilir bir `IO` nesnesi, `str` ise dökülmüş (dump) dizgedir.

### `trap`'i nasıl kullanabilirim?

`trap`, kod bloklarını dış olaylarla (sinyallerle) ilişkilendirir.

~~~
trap("PIPE") { raise "SIGPIPE" }
~~~
