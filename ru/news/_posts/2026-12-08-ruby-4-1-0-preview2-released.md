---
layout: news_post
title: "Вышел Ruby 4.1.0-preview2"
author: "naruse"
translator: "ablzh"
date: 2026-12-08 00:00:00 +0000
lang: ru
---

{% assign release = site.data.releases | where: "version", "4.1.0-preview2" | first %}
Мы рады сообщить о выпуске Ruby {{ release.version }}.
В Ruby 4.1 появились локальная сборка мусора (GC) для каждого Ractor, поддержка Windows в YJIT
и метод autoload_relative. В эту версию вошло и много других улучшений.

## Улучшения Ractor

Мы много работали над тем, чтобы Ractor стали стабильнее, быстрее и удобнее. Эти улучшения приближают момент, когда Ractor выйдут из экспериментального статуса.

* По умолчанию сборщик мусора теперь работает **для каждого Ractor отдельно**. Каждый Ractor собирает мусор в
  своей куче и в своём потоке, пока остальные продолжают работу. Сборка с остановкой всех потоков
  (stop-the-world) нужна лишь при явном запросе полной сборки через `GC.start`, росте числа разделяемых объектов
  или освобождении куч завершившихся Ractor. Программы на Ractor, которые интенсивно выделяют память, теперь
  масштабируются так же, как отдельные процессы, созданные через fork.

* Когда работают несколько Ractor, `GC.start(global: false)` принудительно запускает локальную
   сборку мусора в текущем Ractor. По умолчанию `GC.start` по-прежнему запускает глобальную
   сборку для всех Ractor. Её также можно явно запросить через `GC.start(global: true)`. Если
   работает один Ractor, именованный аргумент `global` ни на что не влияет.

  Изменилось и поведение некоторых методов.

  * `Ractor#value` возвращает значение только один раз. Повторный вызов приводит
    к `Ractor::Error`.
  * Через `GC.disable`/`GC.enable` каждый Ractor управляет своей блокировкой общего для
    процесса переключателя. Вызов `GC.enable` в одном Ractor больше не отменяет действие
    `GC.disable` в другом.
  * `ObjectSpace.each_object` перечисляет собственные объекты вызывающего Ractor и
    разделяемые объекты других Ractor (`ObjectSpace.dump_all` по-прежнему
    охватывает все объекты).
  * Вызов `ObjectSpace.define_finalizer` для объекта другого Ractor приводит
    к `Ractor::IsolationError`.

* `Ractor#monitor` теперь отправляет массив с самим Ractor и причиной завершения его
  работы — `[ractor, :exited]` или `[ractor, :aborted]`. Раньше приходил только символ
  `:exited` или `:aborted`. Теперь несколько Ractor могут отправлять сообщения в один
  порт, а получатель видит, какой из них завершился. Массив создаётся для принимающего
  Ractor, поэтому даже при наблюдении за множеством Ractor разделяемые объекты не
  накапливаются.

      r = Ractor.new { :ok }
      r.monitor(port = Ractor::Port.new)
      port.receive #=> [r, :exited]

  Одного порта достаточно, чтобы супервизор мог следить
  за всей группой Ractor.

      workers.each { |r| r.monitor port }

      until workers.empty?
        r, status = port.receive
        workers.delete(r)
        workers << restart(r) if status == :aborted
      end

## Изменения в языке

* Вызов `super` в методе модуля теперь работает корректно, даже если сам метод вызван через `super`
  из метода уточнения (refinement).
  [[Feature #22309]]

* `Module#clone` и `Module#dup` теперь сохраняют лексическую область видимости
  скопированных методов. Поиск констант и переменных класса идёт через исходный
  класс, как при наследовании и использовании примесей (mixins).
  [[Feature #21981]]

* `alias` и `Module#alias_method` в модуле выдают предупреждение об устаревшем
  поведении, если исходный метод удалось найти только в `Object` после
  поиска в самом модуле и его предках. В Ruby 4.3 этот дополнительный поиск
  уберут, и попытка создать такой псевдоним вызовет `NameError`.
  [[Bug #22276]]

* `alias` и `Module#alias_method` выдают предупреждение об устаревшем поведении,
  если исходный метод определён в модуле, подключённом через prepend. В Ruby
  4.3 поиск метода для псевдонима начнётся с самого класса, с позиции после
  таких модулей в цепочке предков.
  [[Bug #22273]]

## Обновления основных классов

Здесь перечислены самые заметные изменения в классах.

* C API

    * Для `rb_nogvl` добавлен флаг `RB_NOGVL_PENDING_INTR_FAIL`. С этим флагом
      `rb_nogvl` возвращает `0`, если в текущем потоке есть ожидающие прерывания,
      в том числе замаскированные через `Thread.handle_interrupt`. В этом случае
      функция пропускает вход в блокирующую область и вызов переданной функции.
      Как и в других случаях пропуска вызова, `errno` равно `0`,
      поскольку функция не выполнялась.
    * `RHASH_TBL` объявлен устаревшим.  [[Feature #22232]]

* Array

    * `Array#pack` поддерживает новые форматы `R` и `r` для беззнаковых и знаковых
      целых чисел в кодировке LEB128. [[Feature #21785]]
    * `Array#pack` поддерживает новые форматы `x!` и `@!`. Они выравнивают текущее
      смещение по заданной границе в байтах или по требованиям ABI для другой
      директивы. [[Feature #22185]]

* Dir

    * `Dir.glob` поддерживает шаблон `***/` для рекурсивного поиска с переходом по
      символическим ссылкам на каталоги. Обход останавливается на ссылках, ведущих к каталогам-предкам.
      [[Feature #17548]]

* ENV

    * Новый метод `ENV.fetch_values` возвращает массив значений для указанных
      имён. Если имя отсутствует и блок не передан, метод вызывает `KeyError`.
      [[Feature #21781]]

* Fiber::Scheduler

    * Хук `fiber_interrupt` теперь обязателен. Через `Fiber.set_scheduler`
      можно установить только планировщик, в котором он реализован.

* GC

    * `GC.stat` принимает `scope: :ractor` (по умолчанию), `scope: :local` (синоним
      `:ractor`) и `scope: :global`. В глобальном режиме
      стандартный сборщик возвращает суммарное число сборок и процессорное время, затраченное
      на маркировку и очистку по всем Ractor. Статистика включает уже уничтоженные
      пространства объектов. Для её получения не требуется останавливать все потоки. Вызовы
      `GC.stat`, `GC.count` и `GC.total_time` без указания области по-прежнему возвращают
      данные текущего Ractor.
    * `GC.stat` возвращает новый ключ `:global_gc_count` — число глобальных
      сборок с остановкой всех потоков, запущенных текущим Ractor. Каждая
      такая сборка учитывается ровно у одного Ractor, поэтому счётчики можно
      суммировать. `GC.stat(:global_gc_count, scope: :global)`
      возвращает общее число по процессу, включая сборки, запущенные уже
      завершившимися Ractor.
    * Глобальная сборка мусора учитывается отдельно от `:major_gc_count`. И в
      локальной, и в глобальной статистике `:count` равен сумме `:minor_gc_count`,
      `:major_gc_count` и `:global_gc_count`. По умолчанию `GC.start` запускает
      глобальную сборку, если существует пространство объектов другого Ractor
      (в том числе уже завершившегося) или если такое пространство было
      присоединено после предыдущей глобальной сборки. При этом растёт
      `:global_gc_count`, а `:major_gc_count` сохраняет своё значение. Для локальной полной
      сборки передайте `global: false`.
    * При глобальном уплотнении памяти (compaction) перекрывающиеся интервалы процессорного времени учитываются в суммарной статистике
      GC только один раз. Профилировщик по-прежнему показывает интервалы фактически прошедшего времени (wall time).

* Hash

    * Методы `Hash.ruby2_keywords_hash?` и `Hash.ruby2_keywords_hash`
      объявлены устаревшими и будут удалены в Ruby 4.5. [[Feature #22205]]

* Integer

    * Новый метод `Integer#bit_count` возвращает число битов со значением `1` в
      двоичном представлении неотрицательного целого числа (population count).
      [[Feature #20163]]

* IO::Buffer

    * Методы `read`, `write`, `pread` и `pwrite` теперь выполняют ровно одну операцию ввода-вывода с
      аргументами `(offset, length)`, где `length` — максимальный объём данных. Если удалось передать
      меньше, метод сразу возвращает результат.

    * Соответствующие хуки планировщика файберов вышли из экспериментального статуса. Они
      принимают аргументы в том же порядке `(offset, length)` и тоже выполняют одну операцию
      за вызов.

* Kernel

    * Добавлены `Kernel#autoload_relative` и `Module#autoload_relative`.
      Они работают как `autoload`, но определяют путь относительно файла,
      из которого вызван метод, как это делает `require_relative`. Так
      можно автоматически загружать константы из файлов в том же
      каталоге, не прописывая абсолютные пути и не меняя `$LOAD_PATH`.
      [[Feature #15330]]

* MatchData

    * Добавлен метод `MatchData#integer_at`. Он преобразует найденную подстроку в
      целое число и возвращает результат. [[Feature #21932]]

* Module

    * Новый метод `Module#descendants` возвращает массив классов и модулей,
      в цепочку предков которых входит получатель вызова. [[Feature #9779]]
    * Метод `Module#ruby2_keywords` и метод верхнего уровня `ruby2_keywords`
      объявлены устаревшими и будут удалены в Ruby 4.4. [[Feature #22205]]
    * Третий необязательный аргумент `Module#method_defined?` позволяет включить
      в поиск приватные методы. [[Feature #22297]]

* ObjectSpace

    * Метод `ObjectSpace._id2ref` удалён. [[Feature #22135]]

* Proc

    * Добавлен метод `Proc#refined`. Он возвращает новый `Proc`, который ведёт себя так же,
      как получатель вызова, но в его теле действуют уточнения (refinements),
      активированные указанными модулями. Исходный `Proc` сохраняет прежнее поведение.
      [[Feature #22097]]
    * Метод `Proc#ruby2_keywords` объявлен устаревшим и будет удалён в Ruby 4.4.
      [[Feature #22205]]

* Range

    * Добавлен метод `Range#clamp`. Он возвращает новый `Range`, у которого
      начало и конец ограничены заданными пределами. [[Feature #22175]]

* Regexp

    * Теперь замораживаются все экземпляры `Regexp`, включая созданные из литералов. Для
      совместимости экземпляры подклассов `Regexp` по-прежнему можно изменять.
      [[Feature #8948]]

* Set

    * `Set#to_set`, `Range#to_set` и `Enumerable#to_set` больше не
      принимают аргументы. Эта возможность ранее была объявлена устаревшей. [[Feature #21390]]

* String

    * `String#unpack` и `String#unpack1` поддерживают новые форматы `R` и `r` для
      беззнаковых и знаковых целых чисел в кодировке LEB128. [[Feature #21785]]
    * `String#unpack` и `String#unpack1` поддерживают новый формат `^`,
      который возвращает текущее смещение. Это удобно для форматов переменной
      длины, например LEB128. [[Feature #21796]]
    * `String#unpack` и `String#unpack1` поддерживают новые форматы `x!` и `@!`.
      Они выравнивают текущее смещение по заданной границе в байтах или по
      требованиям ABI для другой директивы. [[Feature #22185]]
    * Добавлены базовые битовые операции. `String#bit_get`, `String#bit_set?`,
      `String#bit_set`, `String#bit_clear`, `String#bit_flip` и
      `String#bit_count` работают с отдельными битами, а `String#bitwise_not`,
      `String#bitwise_and`, `String#bitwise_or`, `String#bitwise_xor`
      (вместе с их вариантами с `!`) — со всей строкой. [[Feature #22118]]
    * `String#tr` теперь принимает хеш для замены одного символа на несколько.
      [[Feature #22238]]

* Symbol

    * `Symbol#to_s` теперь возвращает замороженную строку. [[Feature #22137]]

* Thread

    * Присваивание `nil` с помощью `Thread#thread_variable_set` теперь удаляет
      локальную переменную потока. [[Feature #19333]]

* Thread::Backtrace::Location

    * Новый метод `Thread::Backtrace::Location#source_range` возвращает
      `Ruby::SourceRange` для выражения Ruby, соответствующего этому кадру стека.

## Обновления стандартной библиотеки

* Psych

    * Появился экспериментальный бэкенд libfyaml. Он включается
      только при сборке psych с флагом `--enable-libfyaml`. По
      умолчанию используется libyaml. Бэкенд libfyaml не
      поддерживается в Windows. [[GH-psych #805]]

* Ruby::Prism

    * Добавлен `Ruby::Prism` — встроенный в интерпретатор парсер prism,
      который разобрал выполняемую программу. Он загружается автоматически и
      работает независимо от гема prism. `Method#syntax_tree`
      и другие методы возвращают узлы его синтаксического дерева. API может меняться
      между минорными версиями Ruby. Если вам не нужен парсер именно этого
      интерпретатора, используйте гем `prism`. [[Bug #22379]]

### Новые гемы в комплекте Ruby (bundled gems)


Здесь перечислены наиболее заметные изменения в возможностях стандартной библиотеки.

Остальные изменения перечислены ниже. Если релизы гема публикуются на GitHub,
приведена и их история начиная с версии гема,
входившей в Ruby 4.0.0.

### Гемы, перешедшие из категории «по умолчанию» (default gems) в категорию «в комплекте» (bundled gems)

* prism 1.9.0
* tsort 0.2.0
* win32-registry 0.1.2

### Гемы, исключённые из комплекта Ruby

* net-ftp 0.3.9
* net-pop 0.1.2

Эти гемы по-прежнему доступны на rubygems.org. Их можно установить командой
`gem install`. [[Feature #21835]]

### Новый гем по умолчанию

### Обновлённые гемы по умолчанию

* RubyGems 4.1.0.beta2
  * После 4.0.3 — [v4.0.4][RubyGems-v4.0.4], [v4.0.5][RubyGems-v4.0.5], [v4.0.6][RubyGems-v4.0.6], [v4.0.7][RubyGems-v4.0.7], [v4.0.8][RubyGems-v4.0.8], [v4.0.9][RubyGems-v4.0.9], [v4.0.10][RubyGems-v4.0.10], [v4.0.11][RubyGems-v4.0.11], [v4.0.12][RubyGems-v4.0.12], [v4.0.13][RubyGems-v4.0.13], [v4.0.14][RubyGems-v4.0.14], [v4.0.15][RubyGems-v4.0.15], [v4.0.16][RubyGems-v4.0.16], [v4.0.17][RubyGems-v4.0.17], [v4.0.18][RubyGems-v4.0.18], [v4.0.19][RubyGems-v4.0.19], [v4.0.20][RubyGems-v4.0.20], [v4.0.21][RubyGems-v4.0.21], [v4.0.22][RubyGems-v4.0.22], [v4.1.0.beta1][RubyGems-v4.1.0.beta1], [v4.1.0.beta2][RubyGems-v4.1.0.beta2]
* bundler 4.1.0.beta2
  * После 4.0.3 — [v4.0.4][bundler-v4.0.4], [v4.0.5][bundler-v4.0.5], [v4.0.6][bundler-v4.0.6], [v4.0.7][bundler-v4.0.7], [v4.0.8][bundler-v4.0.8], [v4.0.9][bundler-v4.0.9], [v4.0.10][bundler-v4.0.10], [v4.0.11][bundler-v4.0.11], [v4.0.12][bundler-v4.0.12], [v4.0.13][bundler-v4.0.13], [v4.0.14][bundler-v4.0.14], [v4.0.15][bundler-v4.0.15], [v4.0.16][bundler-v4.0.16], [v4.0.17][bundler-v4.0.17]
* date 3.6.0
  * После 3.5.1 — [v3.6.0][date-v3.6.0]
* delegate 0.7.0
  * После 0.6.1 — [v0.7.0][delegate-v0.7.0]
* digest 3.3.0
  * После 3.2.1 — [v3.3.0][digest-v3.3.0]
* erb 6.1.0
  * После 6.0.1 — [v6.0.1.1][erb-v6.0.1.1], [v6.0.2][erb-v6.0.2], [v6.0.3][erb-v6.0.3], [v6.0.4][erb-v6.0.4], [v6.0.5][erb-v6.0.5], [v6.0.6][erb-v6.0.6], [v6.0.7][erb-v6.0.7]
* error_highlight 0.7.2
* etc 1.5.0
  * После 1.4.6 — [v1.5.0][etc-v1.5.0]
* fileutils 1.8.1
  * После 1.8.0 — [v1.8.1][fileutils-v1.8.1]
* io-console 0.9.4
  * После 0.8.2 — [v0.9.0][io-console-v0.9.0], [v0.9.1][io-console-v0.9.1], [v0.9.2][io-console-v0.9.2], [v0.9.3][io-console-v0.9.3], [v0.9.4][io-console-v0.9.4]
* io-wait 999.999.999
* ipaddr 1.2.9
  * После 1.2.8 — [v1.2.9][ipaddr-v1.2.9]
* json 3.0.2
  * После 2.18.0 — [v2.18.1][json-v2.18.1], [v2.19.0][json-v2.19.0], [v2.19.1][json-v2.19.1], [v2.19.2][json-v2.19.2], [v2.19.3][json-v2.19.3], [v2.19.4][json-v2.19.4], [v2.19.5][json-v2.19.5], [v2.19.6][json-v2.19.6], [v2.19.7][json-v2.19.7], [v2.19.8][json-v2.19.8], [v2.19.9][json-v2.19.9], [v2.20.0][json-v2.20.0], [v2.21.0][json-v2.21.0], [v2.21.2][json-v2.21.2], [v3.0.0.rc1][json-v3.0.0.rc1], [v3.0.0][json-v3.0.0]
* net-http 0.10.0
  * После 0.9.1 — [v0.10.0][net-http-v0.10.0]
* net-protocol 0.4.0
  * После 0.2.2 — [v0.3.0][net-protocol-v0.3.0], [v0.4.0][net-protocol-v0.4.0]
* open3 0.3.0
  * После 0.2.1 — [v0.3.0][open3-v0.3.0]
* openssl 4.0.2
  * После 4.0.0 — [v4.0.1][openssl-v4.0.1], [v4.0.2][openssl-v4.0.2]
* pp 0.6.4
  * После 0.6.3 — [v0.6.4][pp-v0.6.4]
* prettyprint 0.2.1
  * После 0.2.0 — [v0.2.1][prettyprint-v0.2.1]
* psych 5.5.0
  * После 5.3.1 — [v5.4.0][psych-v5.4.0], [v5.5.0][psych-v5.5.0]
* resolv 0.8.1
  * После 0.7.0 — [v0.7.1][resolv-v0.7.1], [v0.7.2][resolv-v0.7.2], [v0.8.0][resolv-v0.8.0], [v0.8.1][resolv-v0.8.1]
* stringio 3.2.1.dev
* strscan 3.1.9.dev
  * После 3.1.6 — [v3.1.7][strscan-v3.1.7], [v3.1.8][strscan-v3.1.8]
* syntax_suggest 3.0.0
* tempfile 0.3.2
  * После 0.3.1 — [v0.3.2][tempfile-v0.3.2]
* time 0.5.0
  * После 0.4.2 — [v0.5.0][time-v0.5.0]
* timeout 0.6.1
  * После 0.6.0 — [v0.6.1][timeout-v0.6.1]
* tmpdir 0.3.2
  * После 0.3.1 — [v0.3.2][tmpdir-v0.3.2]
* uri 1.1.2
  * После 1.1.1 — [v1.1.2][uri-v1.1.2]
* zlib 3.2.4
  * После 3.2.2 — [v3.2.3][zlib-v3.2.3], [v3.2.4][zlib-v3.2.4]

### Обновлённые гемы в комплекте Ruby

* minitest 6.0.6
* power_assert 3.1.0
  * После 3.0.1 — [v3.1.0][power_assert-v3.1.0]
* rake 13.4.2
  * После 13.3.1 — [v13.4.0][rake-v13.4.0], [v13.4.1][rake-v13.4.1], [v13.4.2][rake-v13.4.2]
* test-unit 3.7.8
  * После 3.7.5 — [3.7.6][test-unit-3.7.6], [3.7.7][test-unit-3.7.7], [3.7.8][test-unit-3.7.8]
* rss 0.3.3
  * После 0.3.2 — [0.3.3][rss-0.3.3]
* net-imap 0.6.7
  * После 0.6.2 — [v0.6.3][net-imap-v0.6.3], [v0.6.4][net-imap-v0.6.4], [v0.6.4.1][net-imap-v0.6.4.1], [v0.6.5][net-imap-v0.6.5], [v0.6.6][net-imap-v0.6.6], [v0.6.7][net-imap-v0.6.7]
* net-smtp 0.5.2
  * После 0.5.1 — [v0.5.2][net-smtp-v0.5.2]
* rbs 4.2.0
  * После 3.10.0 — [v3.10.1][rbs-v3.10.1], [v3.10.2][rbs-v3.10.2], [v3.10.3][rbs-v3.10.3], [v3.10.4][rbs-v3.10.4], [v4.0.0.dev.1][rbs-v4.0.0.dev.1], [v4.0.0.dev.2][rbs-v4.0.0.dev.2], [v4.0.0.dev.3][rbs-v4.0.0.dev.3], [v4.0.0.dev.4][rbs-v4.0.0.dev.4], [v4.0.0.dev.5][rbs-v4.0.0.dev.5], [v4.0.0][rbs-v4.0.0], [v4.0.1.dev.1][rbs-v4.0.1.dev.1], [v4.0.1.dev.2][rbs-v4.0.1.dev.2], [v4.0.1][rbs-v4.0.1], [v4.0.2][rbs-v4.0.2], [v4.0.3][rbs-v4.0.3], [v4.1.0.pre.1][rbs-v4.1.0.pre.1], [v4.1.0.pre.2][rbs-v4.1.0.pre.2], [v4.1.0][rbs-v4.1.0], [v4.1.1.pre.1][rbs-v4.1.1.pre.1], [v4.1.1][rbs-v4.1.1], [v4.1.2][rbs-v4.1.2], [v4.1.3][rbs-v4.1.3], [v4.2.0.pre.1][rbs-v4.2.0.pre.1], [v4.2.0][rbs-v4.2.0]
* typeprof 0.33.2
* mutex_m 0.3.0
* bigdecimal 4.1.3
  * После 4.0.1 — [v4.1.0][bigdecimal-v4.1.0], [v4.1.1][bigdecimal-v4.1.1], [v4.1.2][bigdecimal-v4.1.2], [v4.1.3][bigdecimal-v4.1.3]
* resolv-replace 0.2.0
  * После 0.1.1 — [v0.2.0][resolv-replace-v0.2.0]
* nkf 0.3.0
  * После 0.2.0 — [v0.3.0][nkf-v0.3.0]
* syslog 0.4.0
  * После 0.3.0 — [v0.4.0][syslog-v0.4.0]
* csv 3.3.6
  * После 3.3.5 — [v3.3.6][csv-v3.3.6]
* repl_type_completor 0.1.16
  * После 0.1.12 — [v0.1.13][repl_type_completor-v0.1.13], [v0.1.14][repl_type_completor-v0.1.14], [v0.1.15][repl_type_completor-v0.1.15], [v0.1.16][repl_type_completor-v0.1.16]
* pstore 0.2.1
  * После 0.2.0 — [v0.2.1][pstore-v0.2.1]
* rdoc 8.1.0
  * После 7.0.3 — [v7.0.4][rdoc-v7.0.4], [v7.1.0][rdoc-v7.1.0], [v7.2.0][rdoc-v7.2.0], [v8.0.0][rdoc-v8.0.0], [v8.1.0][rdoc-v8.1.0]
* win32ole 1.9.3
  * После 1.9.2 — [v1.9.3][win32ole-v1.9.3]
* irb 1.18.0
  * После 1.16.0 — [v1.17.0][irb-v1.17.0], [v1.18.0][irb-v1.18.0]
* reline 0.7.0
  * После 0.6.3 — [v0.7.0][reline-v0.7.0]

### RubyGems и Bundler

В Ruby 4.1 входят RubyGems и Bundler версии 4. Подробности можно найти по ссылкам ниже.

## Поддерживаемые платформы

* Удалён код поддержки перечисленных ниже платформ. Их поставщики или
  дистрибьюторы прекратили поддержку. Для этих платформ нет ни среды для
  тестирования Ruby, ни разработчиков, которые бы их сопровождали.

    * AmigaOS
    * AtheOS
    * BSD/OS (BSDi)
    * ESIX
    * EWS-UX (NEC EWS4800)
    * FreeBSD, NetBSD и OpenBSD с исполняемыми файлами в формате a.out
    * GNU/kFreeBSD
    * GNU/kOpenSolaris
    * HI-UX/MPP
    * HP-UX на HP 9000 Series 300
    * Interix (Windows Services for UNIX)
    * IRIX
    * MirOS BSD
    * NeXTSTEP, OpenStep и Rhapsody
    * OSF/1 (Tru64 UNIX)
    * QNX Neutrino
    * SunOS 4 (поддержка Solaris, то есть SunOS 5, сохраняется)
    * System V Release 4
    * UNICOS/mp (Cray X1)
    * UX/PDS

* Удалён код поддержки следующих устаревших версий.

    * Cygwin 1.3 и более ранние версии
    * Solaris 9 и более ранние версии
    * Linux 2.6.23 и более ранние версии (RHEL 5)

* В Windows 10 версии 1703 и новее пути длиннее 260 символов работают без параметра
  реестра `LongPathsEnabled`. Это касается всех процессов, запускающих интерпретатор,
  в том числе программ со встроенной libruby. Длина каждого компонента пути по-прежнему
  ограничена 255 символами. При запуске дочернего процесса на длину пути к текущему
  каталогу по-прежнему действует ограничение `MAX_PATH`. [[Bug #18947]]

* Для сборки Ruby с помощью MSVC теперь требуется Visual Studio 2017 версии 15.8
  (`_MSC_VER` 1915) или новее.

* Для запуска Ruby, собранного с помощью MSVC, теперь требуется Windows 10 версии 1809 (сборка
  17763), Windows Server 2019 или более новая версия соответствующей системы. Поддержка предыдущих
  версий Windows 10 и Windows Server 2016 прекращена.

* Для запуска Ruby на macOS теперь требуется Mac OS X 10.6 или новее. Поддержка Mac OS X 10.5
  и компьютеров Mac на базе PowerPC прекращена.

## Проблемы совместимости

* Изменять класс или модуль теперь может только создавший его Ractor — его *владелец*
  (owner). В любом другом Ractor исключение `Ractor::IsolationError` возникает при
  определении, удалении или отмене определения методов, создании псевдонима через
  `alias`, изменении видимости, вызовах `include`/`prepend` или `Module#refine`,
  определении или удалении констант, регистрации `autoload`,
  записи в собственные переменные экземпляра класса и в переменные класса, а также при
  вызовах `Module#freeze` и `Module#set_temporary_name`. Правила чтения прежние. Всё, что
  определено при запуске или в главном Ractor, включая библиотеки, загруженные через
  `require`, принадлежит главному Ractor. Другие Ractor больше не могут менять эти определения
  на лету (monkey-patch). Они также не могут объявить класс или модуль верхнего уровня,
  поскольку для этого пришлось бы определить константу в чужом классе. Зато в собственных
  классах Ractor может хранить неразделяемые объекты в константах, переменных экземпляра
  и переменных класса. Раньше этого не мог даже главный Ractor. Подробнее см.
  doc/language/ractor.md. [[Feature #22226]]

* Вызов `Kernel#at_exit` или `END {}` за пределами главного Ractor теперь приводит к
  `Ractor::IsolationError`. Раньше такой обработчик выполнялся в главном Ractor
  при завершении процесса, что могло сбить с толку. [[Feature #22139]]

* `Ractor.make_shareable` теперь вызывает `Ractor::Error` для объекта `IO`, а
  `Ractor.shareable?` возвращает для него `false`. Раньше замороженный `IO`
  считался разделяемым, хотя почти все его методы вызывают `FrozenError`, а поля
  структуры `rb_io_t` по-прежнему могут ссылаться на неразделяемые объекты.

* `Random.urandom` теперь вызывает `RangeError`, если запрошенный размер не помещается
  в `long`, как и `Random#bytes`. Раньше, если такой размер ещё помещался в `unsigned long`,
  возникало исключение `ArgumentError`. [[Feature #22400]]

* `Struct#[]` и `Struct#[]=` теперь вызывают `IndexError` для любого целочисленного индекса за
  границами структуры, если индекс помещается в `long`. Раньше индекс за пределами диапазона
  `int` вызывал `RangeError`. [[Feature #22400]]

## Проблемы совместимости стандартной библиотеки

* Гем prism теперь входит в комплект Ruby (bundled gem). Если вы используете Bundler, добавьте prism в Gemfile,
  чтобы работал вызов `require "prism"`. Для доступа к парсеру работающего интерпретатора
  используйте `Ruby::Prism`. [[Bug #22379]]

* В Windows `Etc.getlogin` теперь возвращает имя пользователя, определённое при запуске
  процесса по переменной окружения `USER` или `USERNAME` либо вызовом `GetUserName()`.
  Раньше результат менялся при последующих изменениях `ENV['USER']`.

* Socket

    * В Windows, если соединение отклонено или адрес недоступен, исключение соответствующего
      класса `Errno` возникает сразу, как только Winsock сообщит об ошибке. Раньше
      `Errno::ETIMEDOUT` возникало по истечении `connect_timeout`. Код, который перехватывал
      здесь `Errno::ETIMEDOUT`, теперь должен перехватывать исключение для конкретной ошибки.

    * В Windows `BasicSocket#getsockopt(:SOCKET, :ERROR)` теперь возвращает номер ошибки
      errno, как и на других платформах. Раньше возвращался исходный код ошибки
      Winsock. Если код сравнивал результат со значением `WSAE*`, используйте для
      сравнения соответствующее значение `Errno::*::Errno`.

    [[Bug #18661]]

## Обновления C API

### Встроенные TypedData (Embedded TypedData)

* Флаг `RUBY_TYPED_EMBEDDABLE` теперь документирован и доступен расширениям на C. Он позволяет размещать
  структуры C прямо в слотах объектов Ruby. Это сокращает число переходов по указателям (pointer chasing)
  и иногда уменьшает расход памяти.
  Подробнее см. в документации по расширениям на C. [[Feature #21853]]

* Добавлены функции управления памятью по образцу C23. Они принимают прежний размер блока.
  Благодаря этому сборщик мусора Ruby точнее отслеживает расход памяти, что улучшает его эвристики.
  Это также повышает производительность системных аллокаторов с поддержкой `free_sized` из C23.

  Если передать этим функциям неверный размер, поведение не определено (undefined behavior). Возможны
  аварийное завершение программы или утечка памяти.

  - `ruby_xfree_sized(void *ptr, size_t size)`
  - `ruby_xrealloc_sized(void *ptr, size_t newsiz, size_t oldsiz)`
  - `ruby_xrealloc2_sized(void *ptr, size_t newelems, size_t newsiz, size_t oldelems)`

  [[Feature #21861]]

### Регистрация адресов для сборки мусора в отдельном Ractor

* `rb_gc_register_address` и `rb_global_variable` теперь регистрируют адрес в вызывающем Ractor.
  Только сборщик мусора этого Ractor помечает объект, хранящийся по зарегистрированному адресу.

  Зарегистрировать адрес может любой Ractor. По этому адресу можно хранить специальную
  константу, разделяемый объект или неразделяемый объект, принадлежащий этому
  Ractor. Если сохранить неразделяемый объект другого Ractor, сборщик мусора
  может освободить его, пока адрес ещё ссылается на объект (use-after-free).

  Если адрес существует всё время работы процесса (статическая переменная типа VALUE), регистрируйте его
  из главного Ractor или храните по нему только разделяемые значения.

  При вызове `Ractor#value` для Ractor, зарегистрировавшего адреса, оставшиеся регистрации
  переходят к вызывающему Ractor. В остальных случаях их получит главный Ractor,
  когда сборщик мусора освободит завершившийся Ractor.

  [[Feature #22277]]

### Типы для длин и индексов

* Добавлены типы `rb_len_t` и `rb_ulen_t` для длин и индексов в String, Array и MatchData.
  Вместе с ними появились `LEN2NUM`, `NUM2LEN`, `ULEN2NUM`, `rb_len2int`,
  спецификатор формата `PRIdLEN` и его аналоги, а также `RB_LEN_MAX`, `RB_LEN_MIN`,
  `RB_ULEN_MAX`, `SIZEOF_RB_LEN_T` и `HAVE_RB_LEN_T`. В extconf.rb размер типа можно узнать
  через `RbConfig::SIZEOF["rb_len_t"]`. Пока на всех платформах эти типы имеют ширину
  `long`. Их уже использует C API для работы с длинами, в том числе
  `RSTRING_LEN` и `rb_range_beg_len`. В будущем на mswin эти типы станут 64-битными,
  поэтому расширениям следует хранить такие длины в `rb_len_t`. [[Feature #22400]]

* Для расширений, хранящих длину в `long`, добавлена функция `rb_len2long`. Она
  преобразует `rb_len_t` в `long` и вызывает `RangeError` через новую функцию
  `rb_out_of_long`, если значение не помещается в этот тип. [[Feature #22400]]

### Удалённые API

Удалены следующие API, объявленные устаревшими много лет назад.
[[Feature #21768]]

* старые функции отложенных задач (postponed jobs),
* тип и функции для нетипизированных объектов данных (untyped data objects),
* старые API для выделения объектов данных,
* перечисления и макросы для признаков taintedness и trustedness (меток недоверенных и доверенных данных),
* функция `rb_gc_force_recycle`,
* функция `rb_iterate`,
* а также некоторые функции и константы для внутреннего использования.

## Улучшения реализации

- Стандартный сборщик мусора теперь выделяет память сдвигом указателя (bump pointer allocator). Раньше он выбирал блоки из списка свободных участков памяти (freelist allocator). [[PR #17201]]

- Гемы error_highlight, did_you_mean и syntax_suggest теперь загружаются по
  требованию, при первом выводе ошибки. Это ускоряет запуск интерпретатора.
  `Process.warmup` загружает их заранее, чтобы серверы, создающие рабочие
  процессы через fork, могли держать код этих гемов в общей памяти с
  копированием при записи (copy-on-write). [[Feature #21951]]

### Планировщик потоков M:N

* Планировщик теперь лучше масштабируется с ростом числа ожидающих потоков и Ractor. Раньше ему
  приходилось обходить список или захватывать одну общую блокировку.

  * Ожидания с тайм-аутом теперь хранятся в иерархическом колесе таймеров (hierarchical timer wheel). Раньше
    для вставки требовался линейный поиск по списку, отсортированному по времени срабатывания.
  * Между ожиданиями файловый дескриптор остаётся зарегистрированным для уведомлений. Раньше его добавляли
    перед каждым ожиданием и удаляли после каждого пробуждения.
  * Учёт ожиданий ввода-вывода теперь ведётся отдельно для разных групп файловых дескрипторов. Раньше все дескрипторы
    использовали одну блокировку.
  * Ожидание файлового дескриптора с тайм-аутом теперь обслуживает планировщик. Раньше каждое такое ожидание
    требовало входа в блокирующую область и передачи управления потоку ОС.
  * При переключении контекста, выходе из общего пула и возвращении в него больше не требуется
    глобальная блокировка планировщика.

* Переменная окружения `RUBY_MN_THREADS` теперь позволяет как полностью отключить планирование M:N, так и
  включить его для всех потоков. Новое значение `-1` отключает его даже для потоков Ractor, где до сих
  пор планирование M:N было обязательным с момента появления планировщика. Значения `0` и `1` работают
  по-прежнему.

  | | главный поток | другие потоки главного Ractor | потоки Ractor |
  |---|---|---|---|
  | `-1` | 1:1 | 1:1 | 1:1 |
  | `0` или переменная не задана | 1:1 | 1:1 | M:N |
  | `1` | 1:1 | M:N | M:N |
  | `2` | M:N | M:N | M:N |

* При новом значении `RUBY_MN_THREADS=2` главный поток возобновляет работу так же, как
  любой другой поток M:N. Раньше для него приходилось пробуждать отдельный поток ОС, что
  обходится на порядок дороже. Выигрыш заметен, когда главный поток сам выполняет
  работу. Если он только запускает другие потоки и ждёт, выигрыша нет.

  В этом режиме главный поток может выполняться в разных потоках ОС, как и
  остальные потоки под управлением планировщика M:N.

  * C-расширения, хранящие состояние отдельно для каждого потока ОС, должны
    вызывать `rb_thread_lock_native_thread()`.
  * Код, которому нужен поток, в котором запустился процесс, в этом режиме не работает даже при
    привязке к потоку ОС (pinning). Это касается AppKit и CFRunLoop в macOS, а также программ,
    которые встраивают Ruby и возвращаются в собственный главный цикл.

* В режиме M:N один поток ОС за время работы выполняет множество потоков Ruby, поэтому
  ему больше не присваивается имя текущего потока Ruby. По той же причине `Thread#name=`
  и раньше не менял имя потока ОС.

## JIT

### YJIT

* YJIT теперь поддерживает Windows (mswin) на процессорах x64. Для настройки
  сборки используйте `win32\configure.bat --enable-yjit`. Понадобится `rustc` с
  целевой платформой `x86_64-pc-windows-msvc`. Поддерживается только релизная сборка.
  Поддержки MinGW пока нет. [[Feature #18439]]

Подробности можно найти
в [заметках о релизе](https://docs.ruby-lang.org/en/{{ release.tag }}/NEWS_md.html)
или в [истории коммитов](https://github.com/ruby/ruby/compare/v4_0_0...{{ release.tag }}).

С момента выхода Ruby 4.0.0
[изменено файлов — {{ release.stats.files_changed }}, добавлено строк (+) — {{ release.stats.insertions }}, удалено строк (-) — {{ release.stats.deletions }}](https://github.com/ruby/ruby/compare/v4_0_0...{{ release.tag }}#file_bucket)!

## Скачать

* <{{ release.url.gz }}>

      SIZE: {{ release.size.gz }}
      SHA1: {{ release.sha1.gz }}
      SHA256: {{ release.sha256.gz }}
      SHA512: {{ release.sha512.gz }}

* <{{ release.url.xz }}>

      SIZE: {{ release.size.xz }}
      SHA1: {{ release.sha1.xz }}
      SHA256: {{ release.sha256.xz }}
      SHA512: {{ release.sha512.xz }}

* <{{ release.url.zip }}>

      SIZE: {{ release.size.zip }}
      SHA1: {{ release.sha1.zip }}
      SHA256: {{ release.sha256.zip }}
      SHA512: {{ release.sha512.zip }}

## Что такое Ruby

Matz (Yukihiro Matsumoto) создал Ruby в 1993 году.
Сегодня Ruby развивается как проект open source. Он работает на разных платформах,
и его используют по всему миру, особенно в веб-разработке.

[Bug #18661]: https://bugs.ruby-lang.org/issues/18661
[Bug #18947]: https://bugs.ruby-lang.org/issues/18947
[Bug #22273]: https://bugs.ruby-lang.org/issues/22273
[Bug #22276]: https://bugs.ruby-lang.org/issues/22276
[Bug #22379]: https://bugs.ruby-lang.org/issues/22379
[Feature #8948]: https://bugs.ruby-lang.org/issues/8948
[Feature #9779]: https://bugs.ruby-lang.org/issues/9779
[Feature #15330]: https://bugs.ruby-lang.org/issues/15330
[Feature #17548]: https://bugs.ruby-lang.org/issues/17548
[Feature #18439]: https://bugs.ruby-lang.org/issues/18439
[Feature #20163]: https://bugs.ruby-lang.org/issues/20163
[Feature #21390]: https://bugs.ruby-lang.org/issues/21390
[Feature #21768]: https://bugs.ruby-lang.org/issues/21768
[Feature #21781]: https://bugs.ruby-lang.org/issues/21781
[Feature #21785]: https://bugs.ruby-lang.org/issues/21785
[Feature #21796]: https://bugs.ruby-lang.org/issues/21796
[Feature #21835]: https://bugs.ruby-lang.org/issues/21835
[Feature #21853]: https://bugs.ruby-lang.org/issues/21853
[Feature #21861]: https://bugs.ruby-lang.org/issues/21861
[Feature #21932]: https://bugs.ruby-lang.org/issues/21932
[Feature #21951]: https://bugs.ruby-lang.org/issues/21951
[Feature #21981]: https://bugs.ruby-lang.org/issues/21981
[Feature #22097]: https://bugs.ruby-lang.org/issues/22097
[Feature #22118]: https://bugs.ruby-lang.org/issues/22118
[Feature #22135]: https://bugs.ruby-lang.org/issues/22135
[Feature #22137]: https://bugs.ruby-lang.org/issues/22137
[Feature #22139]: https://bugs.ruby-lang.org/issues/22139
[Feature #22175]: https://bugs.ruby-lang.org/issues/22175
[Feature #22185]: https://bugs.ruby-lang.org/issues/22185
[Feature #22205]: https://bugs.ruby-lang.org/issues/22205
[Feature #22226]: https://bugs.ruby-lang.org/issues/22226
[Feature #22232]: https://bugs.ruby-lang.org/issues/22232
[Feature #22238]: https://bugs.ruby-lang.org/issues/22238
[Feature #22297]: https://bugs.ruby-lang.org/issues/22297
[Feature #22309]: https://bugs.ruby-lang.org/issues/22309
[Feature #22400]: https://bugs.ruby-lang.org/issues/22400
[PR #17201]: https://github.com/ruby/ruby/pull/17201
[GH-psych #805]: https://github.com/ruby/psych/pull/805
[RubyGems-v4.0.4]: https://github.com/rubygems/rubygems/releases/tag/v4.0.4
[RubyGems-v4.0.5]: https://github.com/rubygems/rubygems/releases/tag/v4.0.5
[RubyGems-v4.0.6]: https://github.com/rubygems/rubygems/releases/tag/v4.0.6
[RubyGems-v4.0.7]: https://github.com/rubygems/rubygems/releases/tag/v4.0.7
[RubyGems-v4.0.8]: https://github.com/rubygems/rubygems/releases/tag/v4.0.8
[RubyGems-v4.0.9]: https://github.com/rubygems/rubygems/releases/tag/v4.0.9
[RubyGems-v4.0.10]: https://github.com/rubygems/rubygems/releases/tag/v4.0.10
[RubyGems-v4.0.11]: https://github.com/rubygems/rubygems/releases/tag/v4.0.11
[RubyGems-v4.0.12]: https://github.com/rubygems/rubygems/releases/tag/v4.0.12
[RubyGems-v4.0.13]: https://github.com/rubygems/rubygems/releases/tag/v4.0.13
[RubyGems-v4.0.14]: https://github.com/rubygems/rubygems/releases/tag/v4.0.14
[RubyGems-v4.0.15]: https://github.com/rubygems/rubygems/releases/tag/v4.0.15
[RubyGems-v4.0.16]: https://github.com/rubygems/rubygems/releases/tag/v4.0.16
[RubyGems-v4.0.17]: https://github.com/rubygems/rubygems/releases/tag/v4.0.17
[RubyGems-v4.0.18]: https://github.com/rubygems/rubygems/releases/tag/v4.0.18
[RubyGems-v4.0.19]: https://github.com/rubygems/rubygems/releases/tag/v4.0.19
[RubyGems-v4.0.20]: https://github.com/rubygems/rubygems/releases/tag/v4.0.20
[RubyGems-v4.0.21]: https://github.com/rubygems/rubygems/releases/tag/v4.0.21
[RubyGems-v4.0.22]: https://github.com/rubygems/rubygems/releases/tag/v4.0.22
[RubyGems-v4.1.0.beta1]: https://github.com/rubygems/rubygems/releases/tag/v4.1.0.beta1
[RubyGems-v4.1.0.beta2]: https://github.com/rubygems/rubygems/releases/tag/v4.1.0.beta2
[bundler-v4.0.4]: https://github.com/rubygems/rubygems/releases/tag/bundler-v4.0.4
[bundler-v4.0.5]: https://github.com/rubygems/rubygems/releases/tag/bundler-v4.0.5
[bundler-v4.0.6]: https://github.com/rubygems/rubygems/releases/tag/bundler-v4.0.6
[bundler-v4.0.7]: https://github.com/rubygems/rubygems/releases/tag/bundler-v4.0.7
[bundler-v4.0.8]: https://github.com/rubygems/rubygems/releases/tag/bundler-v4.0.8
[bundler-v4.0.9]: https://github.com/rubygems/rubygems/releases/tag/bundler-v4.0.9
[bundler-v4.0.10]: https://github.com/rubygems/rubygems/releases/tag/bundler-v4.0.10
[bundler-v4.0.11]: https://github.com/rubygems/rubygems/releases/tag/bundler-v4.0.11
[bundler-v4.0.12]: https://github.com/rubygems/rubygems/releases/tag/bundler-v4.0.12
[bundler-v4.0.13]: https://github.com/rubygems/rubygems/releases/tag/bundler-v4.0.13
[bundler-v4.0.14]: https://github.com/rubygems/rubygems/releases/tag/bundler-v4.0.14
[bundler-v4.0.15]: https://github.com/rubygems/rubygems/releases/tag/bundler-v4.0.15
[bundler-v4.0.16]: https://github.com/rubygems/rubygems/releases/tag/bundler-v4.0.16
[bundler-v4.0.17]: https://github.com/rubygems/rubygems/releases/tag/bundler-v4.0.17
[date-v3.6.0]: https://github.com/ruby/date/releases/tag/v3.6.0
[delegate-v0.7.0]: https://github.com/ruby/delegate/releases/tag/v0.7.0
[digest-v3.3.0]: https://github.com/ruby/digest/releases/tag/v3.3.0
[erb-v6.0.1.1]: https://github.com/ruby/erb/releases/tag/v6.0.1.1
[erb-v6.0.2]: https://github.com/ruby/erb/releases/tag/v6.0.2
[erb-v6.0.3]: https://github.com/ruby/erb/releases/tag/v6.0.3
[erb-v6.0.4]: https://github.com/ruby/erb/releases/tag/v6.0.4
[erb-v6.0.5]: https://github.com/ruby/erb/releases/tag/v6.0.5
[erb-v6.0.6]: https://github.com/ruby/erb/releases/tag/v6.0.6
[erb-v6.0.7]: https://github.com/ruby/erb/releases/tag/v6.0.7
[etc-v1.5.0]: https://github.com/ruby/etc/releases/tag/v1.5.0
[fileutils-v1.8.1]: https://github.com/ruby/fileutils/releases/tag/v1.8.1
[io-console-v0.9.0]: https://github.com/ruby/io-console/releases/tag/v0.9.0
[io-console-v0.9.1]: https://github.com/ruby/io-console/releases/tag/v0.9.1
[io-console-v0.9.2]: https://github.com/ruby/io-console/releases/tag/v0.9.2
[io-console-v0.9.3]: https://github.com/ruby/io-console/releases/tag/v0.9.3
[io-console-v0.9.4]: https://github.com/ruby/io-console/releases/tag/v0.9.4
[ipaddr-v1.2.9]: https://github.com/ruby/ipaddr/releases/tag/v1.2.9
[json-v2.18.1]: https://github.com/ruby/json/releases/tag/v2.18.1
[json-v2.19.0]: https://github.com/ruby/json/releases/tag/v2.19.0
[json-v2.19.1]: https://github.com/ruby/json/releases/tag/v2.19.1
[json-v2.19.2]: https://github.com/ruby/json/releases/tag/v2.19.2
[json-v2.19.3]: https://github.com/ruby/json/releases/tag/v2.19.3
[json-v2.19.4]: https://github.com/ruby/json/releases/tag/v2.19.4
[json-v2.19.5]: https://github.com/ruby/json/releases/tag/v2.19.5
[json-v2.19.6]: https://github.com/ruby/json/releases/tag/v2.19.6
[json-v2.19.7]: https://github.com/ruby/json/releases/tag/v2.19.7
[json-v2.19.8]: https://github.com/ruby/json/releases/tag/v2.19.8
[json-v2.19.9]: https://github.com/ruby/json/releases/tag/v2.19.9
[json-v2.20.0]: https://github.com/ruby/json/releases/tag/v2.20.0
[json-v2.21.0]: https://github.com/ruby/json/releases/tag/v2.21.0
[json-v2.21.2]: https://github.com/ruby/json/releases/tag/v2.21.2
[json-v3.0.0.rc1]: https://github.com/ruby/json/releases/tag/v3.0.0.rc1
[json-v3.0.0]: https://github.com/ruby/json/releases/tag/v3.0.0
[net-http-v0.10.0]: https://github.com/ruby/net-http/releases/tag/v0.10.0
[net-protocol-v0.3.0]: https://github.com/ruby/net-protocol/releases/tag/v0.3.0
[net-protocol-v0.4.0]: https://github.com/ruby/net-protocol/releases/tag/v0.4.0
[open3-v0.3.0]: https://github.com/ruby/open3/releases/tag/v0.3.0
[openssl-v4.0.1]: https://github.com/ruby/openssl/releases/tag/v4.0.1
[openssl-v4.0.2]: https://github.com/ruby/openssl/releases/tag/v4.0.2
[pp-v0.6.4]: https://github.com/ruby/pp/releases/tag/v0.6.4
[prettyprint-v0.2.1]: https://github.com/ruby/prettyprint/releases/tag/v0.2.1
[psych-v5.4.0]: https://github.com/ruby/psych/releases/tag/v5.4.0
[psych-v5.5.0]: https://github.com/ruby/psych/releases/tag/v5.5.0
[resolv-v0.7.1]: https://github.com/ruby/resolv/releases/tag/v0.7.1
[resolv-v0.7.2]: https://github.com/ruby/resolv/releases/tag/v0.7.2
[resolv-v0.8.0]: https://github.com/ruby/resolv/releases/tag/v0.8.0
[resolv-v0.8.1]: https://github.com/ruby/resolv/releases/tag/v0.8.1
[strscan-v3.1.7]: https://github.com/ruby/strscan/releases/tag/v3.1.7
[strscan-v3.1.8]: https://github.com/ruby/strscan/releases/tag/v3.1.8
[tempfile-v0.3.2]: https://github.com/ruby/tempfile/releases/tag/v0.3.2
[time-v0.5.0]: https://github.com/ruby/time/releases/tag/v0.5.0
[timeout-v0.6.1]: https://github.com/ruby/timeout/releases/tag/v0.6.1
[tmpdir-v0.3.2]: https://github.com/ruby/tmpdir/releases/tag/v0.3.2
[uri-v1.1.2]: https://github.com/ruby/uri/releases/tag/v1.1.2
[zlib-v3.2.3]: https://github.com/ruby/zlib/releases/tag/v3.2.3
[zlib-v3.2.4]: https://github.com/ruby/zlib/releases/tag/v3.2.4
[power_assert-v3.1.0]: https://github.com/ruby/power_assert/releases/tag/v3.1.0
[rake-v13.4.0]: https://github.com/ruby/rake/releases/tag/v13.4.0
[rake-v13.4.1]: https://github.com/ruby/rake/releases/tag/v13.4.1
[rake-v13.4.2]: https://github.com/ruby/rake/releases/tag/v13.4.2
[test-unit-3.7.6]: https://github.com/test-unit/test-unit/releases/tag/3.7.6
[test-unit-3.7.7]: https://github.com/test-unit/test-unit/releases/tag/3.7.7
[test-unit-3.7.8]: https://github.com/test-unit/test-unit/releases/tag/3.7.8
[rss-0.3.3]: https://github.com/ruby/rss/releases/tag/0.3.3
[net-imap-v0.6.3]: https://github.com/ruby/net-imap/releases/tag/v0.6.3
[net-imap-v0.6.4]: https://github.com/ruby/net-imap/releases/tag/v0.6.4
[net-imap-v0.6.4.1]: https://github.com/ruby/net-imap/releases/tag/v0.6.4.1
[net-imap-v0.6.5]: https://github.com/ruby/net-imap/releases/tag/v0.6.5
[net-imap-v0.6.6]: https://github.com/ruby/net-imap/releases/tag/v0.6.6
[net-imap-v0.6.7]: https://github.com/ruby/net-imap/releases/tag/v0.6.7
[net-smtp-v0.5.2]: https://github.com/ruby/net-smtp/releases/tag/v0.5.2
[rbs-v3.10.1]: https://github.com/ruby/rbs/releases/tag/v3.10.1
[rbs-v3.10.2]: https://github.com/ruby/rbs/releases/tag/v3.10.2
[rbs-v3.10.3]: https://github.com/ruby/rbs/releases/tag/v3.10.3
[rbs-v3.10.4]: https://github.com/ruby/rbs/releases/tag/v3.10.4
[rbs-v4.0.0.dev.1]: https://github.com/ruby/rbs/releases/tag/v4.0.0.dev.1
[rbs-v4.0.0.dev.2]: https://github.com/ruby/rbs/releases/tag/v4.0.0.dev.2
[rbs-v4.0.0.dev.3]: https://github.com/ruby/rbs/releases/tag/v4.0.0.dev.3
[rbs-v4.0.0.dev.4]: https://github.com/ruby/rbs/releases/tag/v4.0.0.dev.4
[rbs-v4.0.0.dev.5]: https://github.com/ruby/rbs/releases/tag/v4.0.0.dev.5
[rbs-v4.0.0]: https://github.com/ruby/rbs/releases/tag/v4.0.0
[rbs-v4.0.1.dev.1]: https://github.com/ruby/rbs/releases/tag/v4.0.1.dev.1
[rbs-v4.0.1.dev.2]: https://github.com/ruby/rbs/releases/tag/v4.0.1.dev.2
[rbs-v4.0.1]: https://github.com/ruby/rbs/releases/tag/v4.0.1
[rbs-v4.0.2]: https://github.com/ruby/rbs/releases/tag/v4.0.2
[rbs-v4.0.3]: https://github.com/ruby/rbs/releases/tag/v4.0.3
[rbs-v4.1.0.pre.1]: https://github.com/ruby/rbs/releases/tag/v4.1.0.pre.1
[rbs-v4.1.0.pre.2]: https://github.com/ruby/rbs/releases/tag/v4.1.0.pre.2
[rbs-v4.1.0]: https://github.com/ruby/rbs/releases/tag/v4.1.0
[rbs-v4.1.1.pre.1]: https://github.com/ruby/rbs/releases/tag/v4.1.1.pre.1
[rbs-v4.1.1]: https://github.com/ruby/rbs/releases/tag/v4.1.1
[rbs-v4.1.2]: https://github.com/ruby/rbs/releases/tag/v4.1.2
[rbs-v4.1.3]: https://github.com/ruby/rbs/releases/tag/v4.1.3
[rbs-v4.2.0.pre.1]: https://github.com/ruby/rbs/releases/tag/v4.2.0.pre.1
[rbs-v4.2.0]: https://github.com/ruby/rbs/releases/tag/v4.2.0
[bigdecimal-v4.1.0]: https://github.com/ruby/bigdecimal/releases/tag/v4.1.0
[bigdecimal-v4.1.1]: https://github.com/ruby/bigdecimal/releases/tag/v4.1.1
[bigdecimal-v4.1.2]: https://github.com/ruby/bigdecimal/releases/tag/v4.1.2
[bigdecimal-v4.1.3]: https://github.com/ruby/bigdecimal/releases/tag/v4.1.3
[resolv-replace-v0.2.0]: https://github.com/ruby/resolv-replace/releases/tag/v0.2.0
[nkf-v0.3.0]: https://github.com/ruby/nkf/releases/tag/v0.3.0
[syslog-v0.4.0]: https://github.com/ruby/syslog/releases/tag/v0.4.0
[csv-v3.3.6]: https://github.com/ruby/csv/releases/tag/v3.3.6
[repl_type_completor-v0.1.13]: https://github.com/ruby/repl_type_completor/releases/tag/v0.1.13
[repl_type_completor-v0.1.14]: https://github.com/ruby/repl_type_completor/releases/tag/v0.1.14
[repl_type_completor-v0.1.15]: https://github.com/ruby/repl_type_completor/releases/tag/v0.1.15
[repl_type_completor-v0.1.16]: https://github.com/ruby/repl_type_completor/releases/tag/v0.1.16
[pstore-v0.2.1]: https://github.com/ruby/pstore/releases/tag/v0.2.1
[rdoc-v7.0.4]: https://github.com/ruby/rdoc/releases/tag/v7.0.4
[rdoc-v7.1.0]: https://github.com/ruby/rdoc/releases/tag/v7.1.0
[rdoc-v7.2.0]: https://github.com/ruby/rdoc/releases/tag/v7.2.0
[rdoc-v8.0.0]: https://github.com/ruby/rdoc/releases/tag/v8.0.0
[rdoc-v8.1.0]: https://github.com/ruby/rdoc/releases/tag/v8.1.0
[win32ole-v1.9.3]: https://github.com/ruby/win32ole/releases/tag/v1.9.3
[irb-v1.17.0]: https://github.com/ruby/irb/releases/tag/v1.17.0
[irb-v1.18.0]: https://github.com/ruby/irb/releases/tag/v1.18.0
[reline-v0.7.0]: https://github.com/ruby/reline/releases/tag/v0.7.0
