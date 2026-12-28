---
layout: news_post
title: "Вышел Ruby 4.1.0"
author: "naruse"
translator: "ablzh"
date: 2026-12-25 00:00:00 +0000
lang: ru
---

{% assign release = site.data.releases | where: "version", "4.1.0" | first %}
Мы рады сообщить о выпуске Ruby {{ release.version }}. В Ruby 4.1 мы ускорили ZJIT, снизили расход памяти и расширили поддержку постквантовой криптографии в OpenSSL и RubyGems. Сборка мусора теперь выполняется отдельно для каждого Ractor. Пользователям Windows стали доступны YJIT и официальные сборки Ruby. В этот релиз вошло и много других улучшений.

## ZJIT стал быстрее

ZJIT — JIT-компилятор (just-in-time), который мы представили в Ruby 4.0 как следующее поколение YJIT. В Ruby 4.1 ZJIT готов к использованию в продакшене. Если вы пользуетесь YJIT, рекомендуем попробовать ZJIT и выбрать тот компилятор, с которым ваше приложение работает быстрее.

По данным [rubybench](https://rubybench.github.io/) на 22 декабря ZJIT опережает YJIT в 30 из 49 бенчмарков, если не считать микробенчмарки. Однако в 16 бенчмарках, наиболее близких к реальным приложениям, ZJIT в среднем примерно на 3% медленнее.

ZJIT теперь встраивает код небольших методов и переданных им блоков в месте вызова (inlining). Например, в следующем фрагменте ZJIT может скомпилировать `each` и его блок в один цикл без единого вызова.

```ruby
def sum(numbers)
  total = 0
  numbers.each { |n| total += n }
  total
end
```

Во многих случаях ZJIT теперь вызывает метод напрямую. Это ускоряет вызовы `super` и вызовы с блоками, распаковкой аргументов (splat) или именованными аргументами. При одновременной работе нескольких Ractor больше кода остаётся скомпилированным. Подробнее о производительности ZJIT читайте [в нашем блоге](https://railsatscale.com/2026-12-22-is-zjit-as-fast-as-yjit-yet/).

Чтобы включить ZJIT, запустите Ruby с флагом `--zjit` вместо `--yjit`. В приложениях на Rails рекомендуем задать `config.yjit = false` и вызвать `RubyVM::ZJIT.enable` в инициализаторе. Так ZJIT будет компилировать меньше кода, который нужен только при запуске приложения. ZJIT поддерживает macOS, Linux и BSD на x86-64 и arm64. Для сборки нужен Rust 1.85.0 или новее.

## Ruby потребляет меньше памяти

В railsbench (бенчмарке для Rails) Ruby 4.1 показал самый низкий расход памяти среди всех версий начиная с Ruby 3.2. Ему потребовалось 96 МБ — на 16% меньше, чем Ruby 4.0.

Внутри интерпретатора Ruby код представлен в виде последовательностей инструкций (instruction sequences). Больше всего памяти удалось сэкономить за счёт их более компактного хранения. Теперь сборщик мусора (GC) использует слоты 12 размеров вместо 5, поэтому при размещении объектов меньше места пропадает впустую. Небольшие хеши могут занимать всего 64 байта вместо 160. При включённом JIT веб-серверы, создающие рабочие процессы через fork, могут использовать больше общей памяти. Подробнее о расходе памяти в Ruby 4.1 читайте [в нашем блоге](https://railsatscale.com/2026-12-19-ruby-4-1-is-the-most-memory-efficient-version-of-ruby/).

## Поддержка постквантовой криптографии

Достаточно мощный квантовый компьютер мог бы взломать широко распространённые сегодня
классические криптосистемы с открытым ключом, в том числе RSA и системы на основе
эллиптических кривых. Задача постквантовой криптографии (PQC) — противостоять
таким атакам. NIST стандартизировал постквантовые алгоритмы ML-KEM (FIPS 203),
ML-DSA (FIPS 204) и SLH-DSA (FIPS 205).

В Ruby эти алгоритмы уже доступны через библиотеку openssl
(гем `openssl`). Для этого её нужно собрать с OpenSSL 3.5 или новее
либо с другой библиотекой, совместимой с OpenSSL и поддерживающей эти алгоритмы.
В Ruby 4.1 мы расширили поддержку PQC в стандартной библиотеке, в том числе
в гемах по умолчанию (default gems) и гемах в комплекте Ruby (bundled gems). [[Feature #22068]]

Использовать PQC необязательно. Это относится и к Ruby 4.1, и к более ранним версиям.
Вы по-прежнему можете использовать классические криптографические алгоритмы.
Ruby наследует настройки библиотеки SSL. Если она поддерживает PQC, при обмене ключами в TLS по умолчанию используются и постквантовые алгоритмы.

Вот что изменилось в поддержке PQC в Ruby 4.1.

* В библиотеке openssl появились методы `OpenSSL::PKey::PKey#encapsulate` и
  `#decapsulate` для работы с механизмами инкапсуляции ключей (KEM), такими как ML-KEM
  [[GH-openssl #1062]].
* RubyGems подписывает гемы с помощью ML-DSA. Теперь `gem cert --build` по умолчанию
  создаёт ключ ML-DSA-65. Если OpenSSL не поддерживает ML-DSA, команда создаёт
  ключ RSA. Команда `gem install -P HighSecurity` проверяет такие подписи.
  RubyGems и Bundler также поддерживают клиентские сертификаты ML-DSA
  для подключения к серверам гемов. [[GH-rubygems #9697]] [[GH-rubygems #10174]]
* В dRuby (библиотека `drb`) для работы с PQC по протоколу drbssl
  можно использовать как существующие параметры `:SSL*`, так и новый
  параметр `:SSLContext`, добавленный в Ruby 4.1. Если обе стороны используют
  OpenSSL 3.5 или новее, по умолчанию они обмениваются ключами по гибридной
  схеме с PQC, например X25519MLKEM768. Сертификат с постквантовой подписью,
  например ML-DSA, можно задать через `:SSLCertificate` и `:SSLPrivateKey`. Чтобы
  использовать несколько сертификатов, например ML-DSA и RSA, или указать
  группы обмена ключами (key exchange groups), используйте параметр `:SSLContext`.
  Ему можно передать объект `OpenSSL::SSL::SSLContext` напрямую. [[GH-drb #62]]

## Параллельное выполнение с Ractor стало быстрее

Благодаря локальной сборке мусора стандартный сборщик теперь работает **для каждого Ractor отдельно** ([[Feature #22227]]). Это устранило одно из главных препятствий для масштабирования программ на Ractor. Каждый Ractor собирает мусор в своей куче и в своём потоке, пока остальные продолжают работу. Сборка с остановкой всех потоков (stop-the-world) запускается лишь при необходимости.

Вот простой бенчмарк. Главный Ractor (или родительский процесс) генерирует 20 000 × N JSON-документов и распределяет их между N воркерами для разбора (parsing). Каждый документ отправляют в Ractor через `send(move: true)` — строка перемещается без копирования. Процессы, созданные через fork, получают документы через канал (pipe). Тесты запускали на Linux x86_64 с 16 логическими процессорами. В обеих версиях Ruby использовали гем json 3.3.2. В таблице приведено время в секундах (медиана по 5 запускам). Чем меньше значение, тем лучше.

| | N=1 | N=2 | N=4 | N=8 | N=16 |
|---|---|---|---|---|---|
| Ruby 4.0 Ractor | 0.46 | 0.68 | 1.20 | 2.72 | 8.27 |
| Ruby 4.1 Ractor | 0.49 | 0.53 | 0.53 | 0.60 | 0.96 |
| Ruby 4.0 fork | 0.45 | 0.46 | 0.52 | 0.85 | 1.35 |
| Ruby 4.1 fork | 0.41 | 0.44 | 0.51 | 0.81 | 1.26 |

При 16 воркерах Ractor в Ruby 4.1 работают в 8,6 раза быстрее, чем в Ruby 4.0. Если воркеров 8 или больше, Ractor опережают процессы, созданные через fork.

Мы уточнили спецификацию Ractor, чтобы программы на Ractor было проще писать и понимать. Например, теперь изменить класс может только тот Ractor, который его создал. Блок `Ractor.new` может читать локальные переменные из внешней области видимости, если они ссылаются на разделяемые объекты (shareable objects). При получении сообщений можно указать `timeout:`. Подробности — в [заметках о релизе](https://docs.ruby-lang.org/en/4.1/NEWS_md.html).

Теперь планировщик потоков M:N тоже лучше масштабируется. Благодаря этому и другим улучшениям производительности, а также изменениям в спецификации `Ractor.new` больше не выводит предупреждение «experimental». Ractor пока остаются экспериментальной возможностью, но мы уже гораздо ближе к тому, чтобы снять этот статус.

## Улучшенная поддержка Windows

В версии Ruby для Windows, собранной с помощью Microsoft Visual C++ (mswin), теперь работает YJIT. Мы также начали публиковать официальные сборки для x64 и arm64.

* YJIT теперь поддерживает Windows (mswin) на x64 и arm64. [[Feature #18439]]
* Официальные сборки Ruby для x64 и arm64, подготовленные с помощью MSVC, опубликованы по адресу <https://cache.ruby-lang.org/pub/ruby/binaries/mswin64/>. Там же доступны ежедневные сборки из ветки master. [[Misc #22180]]
* В 64-битных сборках mswin теперь можно работать с объектами String, Array и MatchData размером 2 ГиБ и более. Для этого нужно пересобрать расширения на C. [[Feature #22400]]
* В CI мы теперь собираем и тестируем Ruby для Windows на arm64. Ruby также можно собрать с помощью clang-cl.
* Пути длиннее 260 символов теперь работают и без параметра `LongPathsEnabled` в реестре. [[Bug #18947]]

## Исправления ошибок в Ruby Box

Мы исправили множество ошибок в Ruby Box — экспериментальной возможности, появившейся в Ruby 4.0. Из-за этих ошибок один и тот же код мог вести себя по-разному внутри и вне Ruby Box. Мы постарались сохранить поведение существующего кода при включении Ruby Box. Возможности и методы самого Ruby Box существенно не изменились.

Ruby Box остаётся экспериментальной возможностью и в Ruby 4.1.

## Другие заметные изменения

```ruby
# autoload a file relative to the current file, like require_relative
autoload_relative :Parser, "parser"

class Animal; end
class Dog < Animal; end
class Puppy < Dog; end
Animal.descendants #=> [Dog, Puppy]

# mkdir -p and rm -r without FileUtils
Dir.mkdir("tmp/cache/assets", parents: true)
File.unlink("tmp", recursive: true)

[1, 2, 1, 2].index(1, offset: 1)              #=> 2
(1..10).clamp(3, 5)                           #=> 3..5
0b1011.bit_count                              #=> 3
/(\d+)-(\d+)/.match("2026-12").integer_at(1)  #=> 2026
ENV.fetch_values("HOME", "USER")              #=> ["/home/matz", "matz"]
```

[[Feature #15330]] [[Feature #9779]] [[Feature #22312]] [[Feature #17056]] [[Feature #22175]] [[Feature #20163]] [[Feature #21932]] [[Feature #21781]]

Также добавлены метод `Proc#refined` [[Feature #22097]], побитовые операции над объектами String [[Feature #22118]] и поддержка LEB128 в `pack` и `unpack` [[Feature #21785]].

В отладчике (команда `rdbg`) появились новые возможности для ИИ-агентов, работающих с кодом. Флаг `--batch` запускает отладчик без ввода с консоли, а `--break` позволяет при запуске задать точки останова (breakpoints) или точки логирования (logpoints). Точки логирования (`log:`) выводят значения без остановки программы. Если вы поручаете агенту отладку кода на Ruby, попросите его изучить вывод `rdbg --help`.

## Улучшения производительности

* Стандартный сборщик мусора теперь выделяет память под объекты сдвигом указателя (bump pointer allocator). Раньше он выбирал блоки из списка свободных участков памяти (free list). [[PR #17201]]
* Гемы error_highlight, did_you_mean и syntax_suggest теперь загружаются только при первом выводе сообщения об ошибке. Это ускоряет запуск интерпретатора. [[Feature #21951]]
* Планировщик потоков M:N теперь лучше масштабируется с ростом числа ожидающих потоков и Ractor.
* В Windows вызов `sleep(0.001)` теперь занимает около 1,5 мс вместо 15,6 мс.
* С помощью `RubyVM::YJIT.max_compile_time_ns=` можно ограничить время, которое YJIT тратит на компиляцию. Это позволяет распределить затраты на прогрев (warmup) на более длительный период. [[Feature #22236]]

## Проблемы совместимости

* Теперь все экземпляры `Regexp` заморожены. [[Feature #8948]]
* `Symbol#to_s` теперь возвращает замороженную строку. [[Feature #22137]]
* Метод `ObjectSpace._id2ref` удалён. [[Feature #22135]]
* `Set#to_set`, `Range#to_set` и `Enumerable#to_set` больше не принимают аргументы. [[Feature #21390]]
* `ruby2_keywords` объявлен устаревшим и будет удалён в Ruby 4.4. [[Feature #22205]]
* В некоторых случаях `alias` и `alias_method` теперь предупреждают об устаревшем поведении. В Ruby 4.3 оно изменится. [[Bug #22276]] [[Bug #22273]]
* Ractor больше не может изменять классы, принадлежащие другому Ractor. В любом Ractor, кроме главного, `at_exit` и `END {}` вызывают исключение `Ractor::IsolationError`. [[Feature #22226]] [[Feature #22139]]
* Гемы prism, tsort и win32-registry теперь входят в комплект Ruby (bundled gems). Если вы используете Bundler, добавьте их в Gemfile. Парсер работающего интерпретатора доступен как `Ruby::Prism`. [[Bug #22379]] [[Feature #21442]] [[Bug #21855]]
* Гемы net-ftp и net-pop больше не входят в комплект Ruby. Их по-прежнему можно установить с rubygems.org. [[Feature #21835]]
* Вызов `require "net/http"` больше не загружает resolv.
* Из C API удалены функции, давно объявленные устаревшими. [[Feature #21768]]

Изменения для Windows и другие обновления C API описаны в NEWS.

## Поддерживаемые платформы

* Разработчики 20 платформ, в том числе AmigaOS, IRIX и NeXTSTEP, прекратили их поддержку. Мы удалили из Ruby код для этих платформ, а также для старых версий Cygwin, Solaris и Linux.
* Сборки Ruby на базе MSVC работают в Windows 10 начиная с версии 1809 и в Windows Server начиная с версии 2019. Для сборки нужна Visual Studio 2017 версии 15.8 или новее.
* Для работы Ruby на macOS требуется Mac OS X 10.6 или новее.

## Обновления стандартной библиотеки

В комплект Ruby 4.1 входят RubyGems и Bundler версии 4.1.

* [Что нового в RubyGems/Bundler 4.1 — блог RubyGems](https://blog.rubygems.org/2026/11/16/whats-new-rubygems-bundler-4-1.html)
* [Релиз 4.1.0 — блог RubyGems](https://blog.rubygems.org/2026/11/16/4.1.0-released.html)
* [Релиз 4.1.1 — блог RubyGems](https://blog.rubygems.org/2026/11/25/4.1.1-released.html)
* [Релиз 4.1.2 — блог RubyGems](https://blog.rubygems.org/2026/12/09/4.1.2-released.html)

Мы обновили 31 гем по умолчанию (default gems) и 24 гема в комплекте Ruby (bundled gems). Их версии указаны в NEWS.

Подробности можно найти в [заметках о релизе](https://docs.ruby-lang.org/en/4.1/NEWS_md.html) или в [истории коммитов](https://github.com/ruby/ruby/compare/v4.0.0...{{ release.tag }}).

С момента выхода Ruby 4.0.0 [изменено файлов — {{ release.stats.files_changed }}, добавлено строк (+) — {{ release.stats.insertions }}, удалено строк (-) — {{ release.stats.deletions }}](https://github.com/ruby/ruby/compare/v4.0.0...{{ release.tag }}#file_bucket)!

С Рождеством и Новым годом! Приятного программирования на Ruby 4.1!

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

Также доступны готовые сборки для Windows (mswin). Для них нужен пакет [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist).

* <https://cache.ruby-lang.org/pub/ruby/binaries/mswin64/ruby-4.1.0-x64-mswin64_140.zip>

      SIZE: 22363311
      SHA1: 20038c054819dd4230403c055a59d9fc2d22fb0c
      SHA256: b08ffbb1931dd84302df00c7fd0d519bef256b992b9900529e98f2460bdcb965
      SHA512: e09636ef76b252682c6f97a93140bfaa00e4f7daf2150aadadb54dca81a7f11e40bcb10d35bdb61da02b5930cd52741abfa4a704b1cc4f6128970cecba69ef13

* <https://cache.ruby-lang.org/pub/ruby/binaries/mswin64/ruby-4.1.0-arm64-mswin64_140.zip>

      SIZE: 22281257
      SHA1: 5aab49e7b43c6d58bcbfb38b24e46d21a4e0a24e
      SHA256: 05b34c09eee7616b2a0df1eb27fe7bb139efcfd11d67b88d27ed150f7ff63843
      SHA512: 2148e65f39d12d00bb44d212f54afe43482b22c1ea2659307cd37df3eca6cb1a565877900a78ddd8c3bc4f50200d43081add85d21d18a29cf66c329c051cf471

## Что такое Ruby

Matz (Yukihiro Matsumoto) создал Ruby в 1993 году.
Сегодня Ruby развивается как проект open source. Он работает на разных платформах,
и его используют по всему миру, особенно в веб-разработке.

[Bug #18947]: https://bugs.ruby-lang.org/issues/18947
[Bug #21855]: https://bugs.ruby-lang.org/issues/21855
[Bug #22273]: https://bugs.ruby-lang.org/issues/22273
[Bug #22276]: https://bugs.ruby-lang.org/issues/22276
[Bug #22379]: https://bugs.ruby-lang.org/issues/22379
[Feature #8948]: https://bugs.ruby-lang.org/issues/8948
[Feature #9779]: https://bugs.ruby-lang.org/issues/9779
[Feature #15330]: https://bugs.ruby-lang.org/issues/15330
[Feature #17056]: https://bugs.ruby-lang.org/issues/17056
[Feature #18439]: https://bugs.ruby-lang.org/issues/18439
[Feature #20163]: https://bugs.ruby-lang.org/issues/20163
[Feature #21390]: https://bugs.ruby-lang.org/issues/21390
[Feature #21442]: https://bugs.ruby-lang.org/issues/21442
[Feature #21768]: https://bugs.ruby-lang.org/issues/21768
[Feature #21781]: https://bugs.ruby-lang.org/issues/21781
[Feature #21785]: https://bugs.ruby-lang.org/issues/21785
[Feature #21835]: https://bugs.ruby-lang.org/issues/21835
[Feature #21932]: https://bugs.ruby-lang.org/issues/21932
[Feature #21951]: https://bugs.ruby-lang.org/issues/21951
[Feature #22068]: https://bugs.ruby-lang.org/issues/22068
[Feature #22097]: https://bugs.ruby-lang.org/issues/22097
[Feature #22118]: https://bugs.ruby-lang.org/issues/22118
[Feature #22135]: https://bugs.ruby-lang.org/issues/22135
[Feature #22137]: https://bugs.ruby-lang.org/issues/22137
[Feature #22139]: https://bugs.ruby-lang.org/issues/22139
[Feature #22175]: https://bugs.ruby-lang.org/issues/22175
[Feature #22205]: https://bugs.ruby-lang.org/issues/22205
[Feature #22226]: https://bugs.ruby-lang.org/issues/22226
[Feature #22227]: https://bugs.ruby-lang.org/issues/22227
[Feature #22236]: https://bugs.ruby-lang.org/issues/22236
[Feature #22255]: https://bugs.ruby-lang.org/issues/22255
[Feature #22312]: https://bugs.ruby-lang.org/issues/22312
[Feature #22400]: https://bugs.ruby-lang.org/issues/22400
[Feature #22444]: https://bugs.ruby-lang.org/issues/22444
[Misc #22180]: https://bugs.ruby-lang.org/issues/22180
[PR #17201]: https://github.com/ruby/ruby/pull/17201
[GH-drb #62]: https://github.com/ruby/drb/pull/62
[GH-openssl #1062]: https://github.com/ruby/openssl/pull/1062
[GH-rubygems #9697]: https://github.com/ruby/rubygems/pull/9697
[GH-rubygems #10174]: https://github.com/ruby/rubygems/pull/10174
