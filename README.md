<a id="top"></a>

# UIscript — среда разработки и самоучитель / UIscript — IDE and Self-Study Guide
![logotype](uis_1photo.jpg)
<p align="center">
  <b>Язык интерактивных интерфейсов для начинающих: от первой строки до мини-приложений в браузере.</b><br>
  <i>A beginner-friendly language for interactive interfaces: from the first line of code to mini web apps in the browser.</i>
</p>

[**Здесь можно не скачивая проверить онлайн**](https://gromhorse90022110-dot.github.io/uis_uiscript/)

![collage](uis_collage.jpg)

**Версия / Version:** 1.1 · **Редакция самоучителя / Guide edition:** октябрь 2026 / October 2026

**Языки / Languages:** [Русский](#russian) · [English](#english)

---

<a id="russian"></a>

# 🇷🇺 Русский

## Содержание

- [Что это такое](#ru-what-is-it)
- [Состав репозитория](#ru-repo)
- [Быстрый старт](#ru-quick-start)
- [Возможности среды](#ru-features)
- [Краткий обзор языка](#ru-language)
- [Ограничения](#ru-limitations)
- [Учебный маршрут](#ru-learning-path)
- [Структура исходного кода](#ru-source)
- [Совместимость и версии](#ru-compatibility)
- [Безопасность](#ru-security)
- [Как помочь проекту](#ru-contributing)
- [Лицензия](#ru-license)
- [Ссылки](#ru-links)

<a id="ru-what-is-it"></a>

## Что это такое

**UIscript** — небольшой предметно-ориентированный язык (DSL) для создания интерактивных окон и мини-приложений в браузере. Вы описываете элементы интерфейса и их поведение короткими строками, а среда сама строит страницу. Для базовых задач не нужно знать HTML, CSS или JavaScript.

Язык намеренно простой и русскоязычный, но это **отдельный язык со своим синтаксисом**, а не подмножество JavaScript. Поддерживаются английские псевдонимы команд (`window`, `button`, `click:` и т. д.) и разговорные синонимы (`надпись`, `фото`, `цикл` и др.).

Весь проект — **один HTML-файл** без внешних зависимостей и без этапа сборки: откройте его в браузере, и среда готова к работе.

<a id="ru-repo"></a>

## Состав репозитория

| Файл | Назначение |
|------|------------|
| Среда разработки (единственный HTML-файл проекта) | Редактор, консоль, предпросмотр, парсер, исполнитель и экспорт. Открывается в браузере без установки. |
| `README.md` | Этот файл. |
| `LICENSE` | Текст лицензии Apache License 2.0. |

Самоучители (PDF на русском и английском языке: 19 глав, 4 законченных проекта, упражнения с решениями) хранятся отдельно от кода, в других репозиториях, и предназначены только для обучения. Ссылки на них — в разделе [Ссылки](#ru-links).

<a id="ru-quick-start"></a>

## Быстрый старт

1. Скачайте репозиторий или только HTML-файл среды.
2. Откройте HTML-файл в современном браузере (двойной щелчок или меню браузера «Открыть файл»).
3. Вставьте код в редактор и нажмите **«Запустить»** или `Ctrl+Enter` (на macOS — `Cmd+Enter`).

В редакторе уже есть стартовый пример, поэтому первый запуск можно выполнить сразу. Попробуйте и свою первую программу:

```text
окно "Привет"
  заголовок "Привет, мир!"
  текст "Это моя первая программа на UIscript."
  кнопка "Поздороваться"
    нажми:
      сообщение "Привет! Кнопка сработала."
      показать "Это запись в консоли."
```

Отступы задают структуру: строки с отступом вложены в элемент, который стоит выше. Используйте два пробела на уровень. Кнопка «Примеры» открывает готовые программы, а «Справка» — краткую справку по языку.

<a id="ru-features"></a>

## Возможности среды

**Редактор и работа с кодом**
- Нумерация строк, подсветка синтаксиса, строка состояния (позиция курсора и количество символов).
- Панель быстрой вставки над редактором: «+ Окно», «+ Заголовок», «+ Текст», «+ Кнопка», «+ Поле», «+ Строка», «+ Если», «+ Таймер». Вставку можно отменить `Ctrl+Z`.
- Автоматические отступы при Enter, `Tab` / `Shift+Tab`, комментирование `Ctrl+/`.
- Отмена действий `Ctrl+Z`, сохранение `Ctrl+S`.
- Исправление опечатки в первом слове строки (например, `тексит` → `текст`): среда исправляет её сама и показывает жёлтое предупреждение в консоли.
- Режим **автозапуска при вводе** (меню «Вид»).
- Изменение размера шрифта (меню «Вид»).

**Меню и кнопки**
- **«Файл»**: Импорт файла…, Открыть скопированный код…, Сохранить код (.uis), Показать HTML, Скачать приложение (.html), Скопировать ссылку на код, Новая сессия ученика….
- **«Правка»**: Очистить редактор, Очистить консоль.
- **«Вид»**: Окно предпросмотра, Открыть в новой вкладке, Консоль, Автозапуск при вводе, Режим общего ПК, Снять лимиты (осторожно!), Увеличить / Уменьшить шрифт.
- Кнопки в шапке: «Примеры», «Справка», «Скачать HTML», «Запустить».

**Выполнение и предпросмотр**
- Окно предпросмотра: переключение между видом для рабочего стола и мобильного экрана, перезапуск, открытие в новой вкладке и на весь экран.
- Консоль: `показать` пишет только в консоль, `сообщение` дополнительно выводит всплывающее уведомление.
- Звук и сигналы: `бип` (короткий сигнал), `звук` (проигрывание аудио по адресу), `скопировать` (текст в буфер обмена).
- Понятные сообщения об ошибках с переходом к строке, где они возникли.

**Примеры и шаблоны**
- **19 встроенных примеров**: кнопка и сообщение, реактивный счётчик, форма и условия, список покупок, ползунок, таблица умножения, стили и переключение, калькулятор, секундомер, часы, «Угадай число», блокировка кнопки и ссылка, свои функции, живой пересчёт (температура), счётчик символов, отложенное действие, медиа, «Мой IP» (запрос к API), условные свойства.
- **8 шаблонов** для быстрого старта: открытка с поздравлением, визитка, викторина, прайс-лист, обратный отсчёт, форма заявки, калькулятор чаевых, кликер со звуком и рекордом.

**Файлы и обмен**
- «Файл» → «Импорт файла…» (`.uis`, `.txt`).
- «Файл» → «Сохранить код (.uis)».
- «Файл» → «Показать HTML» и «Скачать приложение (.html)» — автономная страница, которая запускается без среды.
- «Файл» → «Скопировать ссылку на код» — ссылка, по которой открывается та же программа. Код в ссылке сжимается (gzip).
- «Файл» → «Открыть скопированный код…» — вставка кода или ссылки, полученной от другого человека.

**Хранение данных**
- Код автоматически сохраняется в `localStorage` браузера под ключом `uis_code_v1`, настройки — под ключом `uis_prefs_v1`.
- Значения, сохранённые командой `загрузить … в память`, хранятся под ключами `uis_mem_<имя>`. Они сохраняются между запусками и открытиями страницы.
- В **режиме общего ПК** (меню «Вид») код и память хранятся в `sessionStorage` и стираются при закрытии вкладки.
- «Файл» → «Новая сессия ученика…» удаляет сохранённый код и всю память и сбрасывает редактор к стартовому примеру.
- Данные остаются только в вашем браузере. Для важных проектов сохраняйте отдельный файл `.uis`.

<a id="ru-language"></a>

## Краткий обзор языка

| Группа | Что входит |
|--------|------------|
| **Элементы** | `окно`, `заголовок`, `подзаголовок`, `текст`, `кнопка`, `ссылка`, `поле`, `область`, `галочка`, `ползунок`, `выбор` / `вариант`, `список`, `картинка`, `видео`, `строка`, `столбец`, `карточка`, `разделитель` |
| **Свойства** | `фон`, `цвет`, `размер`, `жирный`, `курсив`, `центр`, `подсказка`, `ширина`, `высота`, `отступ`, `скругление`, `рамка`, `тень`, `прозрачность`, `невидимый`, `выключен`, `мин`, `макс`, `значение`, `адрес` |
| **События** | `нажми:`, `измени:`, `наведи:`, `уход:` |
| **Действия** | `сообщение`, `показать`, `установить`, `очистить`, `добавить`, `удалить`, `скрыть`, `открыть`, `переключить`, `включить`, `отключить`, `фокус`, `запрос`, `вызвать`, `остановить`, `загрузить … в память`, `выгрузить память в …`, `бип`, `звук`, `скопировать` |
| **Управление** | `пусть`, `если` / `иначе если` / `иначе`, `повторить N раз:` (или `повторить N:`), `остановить внутри повторить`, `функция имя(...):`, `вернуть`, `каждую секунду:`, `каждые 5 сек:`, `через 3 сек:`, `каждую минуту:`, `через 5 минут:`, именованные таймеры (`через 3 сек бомба:`) |
| **Функции** | `число`, `число_ли`, `округлить`, `пол`, `потолок`, `абс`, `мин`, `макс`, `случайное`, `длина`, `верхний`, `нижний`, `обрезать`, `пусто`, `путь`, `память`, `сейчас`, `дата`, `секунд_до` |

Пример реактивного интерфейса: надпись обновляется сама, когда меняется переменная.

```text
пусть счётчик = 0
окно "Счётчик"
  заголовок "{счётчик}"
  кнопка "+1"
    нажми:
      счётчик += 1
```

Пример проверки ввода:

```text
окно "Сумма"
  поле а "Первое число"
  поле б "Второе число"
  кнопка "Сложить"
    нажми:
      если не число_ли(а) или не число_ли(б)
        сообщение "Введите два числа."
      иначе
        пусть сумма = число(а) + число(б)
        сообщение "Сумма: {сумма}"
```

Пример постоянной памяти (счёт сохраняется между открытиями страницы):

```text
пусть счёт = память("счёт", 0)
текст "Очков: {счёт}"
кнопка "+1"
  нажми:
    счёт = счёт + 1
    загрузить счёт в память
```

**Упрощённый синтаксис (1.1)**
- Текст без кавычек, если он из нескольких слов: `заголовок Привет мир`, `показать Готово`. Кавычки нужны, если в тексте есть слова `и`, `или`, `не` или знаки вроде `+` и `(`.
- Минуты: `каждую минуту:`, `каждые 2 мин:`, `через 5 минут:` (также `min`, `minute`).
- Повтор без слова «раз»: `повторить 5:`.
- Установка с предлогами: `установить x на 5`, `установить x в 5`, `установить x = 5`, `установить x 5`.
- Значения из полей сравниваются как числа, если оба являются числами (`"10" > "9"`). Дробную часть можно вводить с запятой: `1,5`.

Полный справочник — в самоучителе (глава 18).

<a id="ru-limitations"></a>

## Ограничения

Ограничения версии 1.1:

- Нет цикла `while`, а также команды `continue`. Для досрочного выхода из цикла используйте `остановить внутри повторить`; для выхода из функции — `вернуть`.
- В одном `повторить` — не более **10 000** повторений.
- За один запуск выполняется не более **1 000 000** внутренних шагов (защита от зависания).
- Вложенных вызовов функций — не более **100**.
- Сетевые запросы (`запрос`): только `http://` и `https://`, тайм-аут **15 с**, не более **10** одновременных запросов. Действуют правила CORS: если сервер не разрешает запрос со страницы среды, обойти это средствами среды нельзя. При ошибке или таймауте переменная получает значение `null`.
- Пункт меню «Вид → Снять лимиты (осторожно!)» отключает защиту от зависания: шаги, повторы, рекурсию, таймеры, запросы и тайм-аут. Бесконечный цикл в этом режиме может зависнуть вкладку, поэтому сохраняйте код заранее.
- Условная форма свойств (`… если условие`) поддерживается только для: `выключен`, `невидимый`, `жирный`, `курсив`, `центр`. Условного `цвет если` нет.
- Таймеры (подробнее в самоучителе, глава 17): минимальный интервал повторяющегося таймера **50 мс**, не более **50** активных таймеров.
- Постоянная память (`загрузить в память`) сохраняет только JSON-значения: числа, строки, логические значения и списки. Объём ограничен хранилищем браузера.
- Ссылка на код (`Скопировать ссылку на код`) работает с кодом не более **2 МБ** после сжатия. Ссылка не шифруется: тот, кто её получит, увидит код.
- Звук (`звук`) принимает адреса `http://`, `https://`, `blob:` и `data:audio/…`. Бип (`бип`) требует поддержки Web Audio API. Воспроизведение звука и сигналов зависит от правил браузера, например от разрешения на звук после действия пользователя.
- Изображения и видео загружаются по URL; если ресурс недоступен, показывается заглушка.
- Экспортированный HTML не делает внешние ресурсы локальными: картинки, звуки и API по-прежнему требуют сети.

<a id="ru-learning-path"></a>

## Учебный маршрут

| Этап | Что освоить | Проверка |
|------|-------------|----------|
| 1. Основы | Строки, отступы, окно, текст, кнопка | Приветствие с кнопкой |
| 2. Данные | Имена элементов, переменные, выражения | Сложение двух чисел |
| 3. Поведение | Условия, события, действия | Проверка формы с ошибкой |
| 4. Повторение | Циклы и функции | Таблица умножения |
| 5. Динамика | Таймеры и реактивность | Счётчик или часы |
| 6. Приложения | Списки, выбор, запросы, постоянная память, экспорт | Законченное мини-приложение |

Самоучитель содержит 4 законченных проекта: **калькулятор четырёх операций**, **список покупок**, **мини-викторину** и **обратный отсчёт**.

Совет: после каждого раздела меняйте хотя бы одну строку и проверяйте, понимаете ли вы причину изменения результата.

<a id="ru-source"></a>

## Структура исходного кода

Среда реализована в одном файле без внешних библиотек:

- **Стили** — блок `<style>` (строки 9–1098).
- **Разметка интерфейса** — меню, редактор, консоль, предпросмотр, модальные окна, справка (строки 1099–1583).
- **Логика** — блок `<script>` (строки 1584–7274).

Основные части логики:

- **Подготовка и парсер** — `preprocess`, `correctFirstWord`, `tokenizeSimple`, `parseProgram`, `parseStatement`, `parseElement`, `parseEvent`, `parseIf`, `parseRepeat`, `parseFunction`, `parseTimer`, `parseRequestClause`, `parseLet`, `parseReturn`, `parseCall`, `parseAction`. Английские псевдонимы переводятся через таблицу `EN_ALIASES`, фрагменты быстрой вставки описаны в `SNIPPETS`.
- **Выражения** — `tokenizeExpression`, `compileExpression`, `evalExpression`, `looseEquals`, `compareValues`.
- **Исполнитель** — `createRuntime`, `executeStatements`, `executeNode`, `executeAction`, `executeIf`, `executeRepeat`, `executeTimer`, `executeRequest`, `callUserFunction`, `callBuiltin`, `stopByName`, `stopAllActivity`, `playBeep`, `playSound`.
- **Рендер и реактивность** — `renderElement`, `interpolate`, `refreshReactive`, `scheduleReactiveRefresh`, `applyConditionalProps`, `registerConditionalProp`.
- **Память и хранение** — `pcStore`, `memRead`, `memWrite`, `moveUserData`, `forgetUserData`.
- **Экспорт и ссылки** — `buildStandaloneHtml`, `prepareHtmlExport`, `dryRunSource`, `verifyExportedScript`, `verifyRuntimeCoverage`, `encodeCodeToString`, `decodeStringToCode`, `shareLink`, `openCopiedCode`, `importCopiedCode`. Функции, которые попадают в экспортированный файл, перечислены в `UIS_RUNTIME` и `EXPORT_HELPERS`.
- **Интерфейс** — `runCode`, `saveSource`, `openPreview`, `renderExamples`, `scheduleAutoRun`, `applySharedPc`, `applyNoLimits`, `startNewStudentSession`, `showWelcomeOnce`.

Перед экспортом среда разбирает исходный код, выполняет «сухой прогон» без таймеров и сетевых запросов, собирает HTML и проверяет результат: встроенный JavaScript должен собираться, а в исполнителе не должно не хватать нужных функций.

<a id="ru-compatibility"></a>

## Совместимость и версии

- Описание языка соответствует **версии 1.1** среды.
- При изменении команд или ограничений сверяйтесь с самой средой: она является источником истины.
- Для запуска нужен современный браузер с поддержкой JavaScript (ES6+) и `localStorage`.
- Дополнительно используются: `sessionStorage` (режим общего ПК), `CompressionStream` и `DecompressionStream` (ссылки на код), Web Audio API (`бип`). Без них основная работа среды сохраняется, но соответствующие функции недоступны.

<a id="ru-security"></a>

## Безопасность

- **Не храните** пароли, секретные ключи API и приватные данные в программе, в постоянной памяти или в экспортированном HTML: это исполняемый код и сохранённые значения, их можно открыть и прочитать.
- Экспортированный HTML и ссылку на код отправляйте только тогда, когда готовы раскрыть содержимое приложения. Ссылка на код не шифруется.
- Автосохранение и постоянная память хранятся только в браузере; при очистке данных сайта они могут пропасть, поэтому сохраняйте `.uis`-файлы.
- На общем компьютере включайте «Режим общего ПК», чтобы код и память стирались при закрытии вкладки, или используйте «Новая сессия ученика…» по окончании работы.
- Сетевые запросы выполняются из браузера и подчиняются его политикам безопасности. Используйте только API, которым доверяете.

<a id="ru-contributing"></a>

## Как помочь проекту

- **Сообщить об ошибке** — создайте issue в [репозитории на GitHub](https://github.com/gromhorse90022110-dot/uis_uiscript) и приложите минимальный пример кода, ожидаемое и фактическое поведение, браузер и устройство.
- **Предложить улучшение** — откройте issue с описанием задачи и примером использования.
- **Предложить изменение кода** — создайте fork и pull request. Перед отправкой проверьте:
  - все 19 встроенных примеров запускаются без ошибок;
  - все 8 шаблонов открываются и работают;
  - экспорт `.html` открывается отдельно и работает;
  - постоянная память, режим общего ПК и ссылка на код работают ожидаемо;
  - самоучитель и README соответствуют новому поведению.
- **Обсудить** — пишите в [Telegram-канал](https://t.me/uis_uiscript).

<a id="ru-license"></a>

## Лицензия

Проект распространяется под лицензией [Apache License 2.0](LICENSE). Полный текст лицензии находится в файле `LICENSE`.

<a id="ru-links"></a>

## Ссылки

- Исходный код и issues: https://github.com/gromhorse90022110-dot/uis_uiscript
- Telegram-канал: https://t.me/uis_uiscript
- Самоучитель (PDF, русский, отдельный проект): https://gromhorse90022110-dot.github.io/uis_pdf_ru/
- Самоучитель (PDF, English, отдельный проект): https://gromhorse90022110-dot.github.io/uis_pdf_en/

[↑ наверх](#top)

---

<a id="english"></a>

# 🇬🇧 English

## Contents

- [What is it](#en-what-is-it)
- [Repository contents](#en-repo)
- [Quick start](#en-quick-start)
- [IDE features](#en-features)
- [Language overview](#en-language)
- [Limitations](#en-limitations)
- [Learning path](#en-learning-path)
- [Source code structure](#en-source)
- [Compatibility and versions](#en-compatibility)
- [Security](#en-security)
- [Contributing](#en-contributing)
- [License](#en-license)
- [Links](#en-links)

<a id="en-what-is-it"></a>

## What is it

**UIscript** is a small domain-specific language (DSL) for building interactive windows and mini web apps in the browser. You describe interface elements and their behavior with short lines of code, and the IDE builds the page for you. Basic tasks do not require HTML, CSS, or JavaScript.

The language uses Russian keywords by default, and **English aliases are supported** (`window`, `button`, `click:`, `if`, `function`, and so on), as well as colloquial synonyms (`надпись`, `фото`, `цикл`, and others). UIscript is **its own language with its own syntax**, not a subset of JavaScript.

The whole project is **a single HTML file** with no external dependencies and no build step. Open it in a browser and start coding.

<a id="en-repo"></a>

## Repository contents

| File | Purpose |
|------|---------|
| The IDE (the single HTML file in the project) | Editor, console, preview, parser, runtime, and export. Opens in a browser with no installation. |
| `README.md` | This file. |
| `LICENSE` | Text of the Apache License 2.0. |

The guides (PDF in Russian and English: 19 chapters, 4 complete projects, exercises with solutions) are stored separately from the code, in other repositories, and are intended for learning only. See [Links](#en-links).

<a id="en-quick-start"></a>

## Quick start

1. Download or clone the repository (or just the IDE HTML file).
2. Open the HTML file in a modern browser.
3. Paste code into the editor and press **Run** or `Ctrl+Enter` (`Cmd+Enter` on macOS).

The editor already contains a starter example, so you can run it right away. Or try your first program:

```text
окно "Привет"
  заголовок "Привет, мир!"
  текст "Это моя первая программа на UIscript."
  кнопка "Поздороваться"
    нажми:
      сообщение "Привет! Кнопка сработала."
      показать "Это запись в консоли."
```

Indentation defines structure: indented lines belong to the element above them. Use two spaces per level. The **Examples** button opens ready-made programs, and **Help** shows a short language reference.

<a id="en-features"></a>

## IDE features

**Editor**
- Line numbers, syntax highlighting, status bar (cursor position and character count).
- Quick-insert bar above the editor: `+ Окно` (window), `+ Заголовок` (heading), `+ Текст` (text), `+ Кнопка` (button), `+ Поле` (field), `+ Строка` (row), `+ Если` (if), `+ Таймер` (timer). Undo an insertion with `Ctrl+Z`.
- Automatic indentation on Enter, `Tab` / `Shift+Tab`, line comments with `Ctrl+/`.
- Undo with `Ctrl+Z`, save with `Ctrl+S`.
- Typo correction in the first word of a line (for example, `тексит` → `текст`): the IDE fixes it and shows a yellow warning in the console.
- **Auto-run on input** (View menu).
- Adjustable font size (View menu).

**Menus and buttons**
- **File**: Import file…, Open copied code…, Save code (`.uis`), Show HTML, Download app (`.html`), Copy link to code, New student session….
- **Edit**: Clear editor, Clear console.
- **View**: Preview window, Open in new tab, Console, Auto-run on input, Shared PC mode, Remove limits (use with care!), Increase / Decrease font size.
- Header buttons: **Examples**, **Help**, **Download HTML**, **Run**.

**Running and preview**
- Preview window with a switch between desktop and mobile layouts, restart, open in a new tab, and fullscreen.
- Console: `показать` (show) writes to the console only; `сообщение` (message) also shows a toast notification.
- Sound and signals: `бип` (beep, a short tone), `звук` (sound, plays audio from a URL), `скопировать` (copy, puts text on the clipboard).
- Error messages with navigation to the offending line.

**Examples and templates**
- **19 built-in examples**: button and message, reactive counter, form and conditions, shopping list, slider, multiplication table, styles and toggles, calculator, stopwatch, clock, "Guess the number", disabled button and link, custom functions, live recalculation (temperature), character counter, delayed action, media, "My IP" (API request), conditional properties.
- **8 templates** to start from: greeting card, business card, quiz, price list, countdown, request form, tip calculator, clicker with sound and high score.

**Files and sharing**
- File → Import (`.uis`, `.txt`).
- File → Save code (`.uis`).
- File → Show HTML, and File → Download app (`.html`) — a standalone page that runs without the IDE.
- File → Copy link to code — a link that opens the same program. The code in the link is compressed (gzip).
- File → Open copied code — paste code or a link received from someone else.

**Storage**
- Code is saved automatically to the browser's `localStorage` under the key `uis_code_v1`; preferences under `uis_prefs_v1`.
- Values saved with `загрузить … в память` (save to memory) are stored under keys `uis_mem_<name>`. They persist across runs and page reloads.
- In **Shared PC mode** (View menu), code and memory are stored in `sessionStorage` and are erased when the tab is closed.
- File → New student session… deletes the saved code and all memory and resets the editor to the starter example.
- Data stays in your browser. Save important projects as `.uis` files.

<a id="en-language"></a>

## Language overview

| Group | Contents |
|-------|----------|
| **Elements** | `окно` (window), `заголовок` (heading), `подзаголовок` (subheading), `текст` (text), `кнопка` (button), `ссылка` (link), `поле` (input), `область` (textarea), `галочка` (checkbox), `ползунок` (slider), `выбор` / `вариант` (select / option), `список` (list), `картинка` (image), `видео` (video), `строка` (row), `столбец` (column), `карточка` (card), `разделитель` (divider) |
| **Properties** | `фон`, `цвет`, `размер`, `жирный`, `курсив`, `центр`, `подсказка`, `ширина`, `высота`, `отступ`, `скругление`, `рамка`, `тень`, `прозрачность`, `невидимый`, `выключен`, `мин`, `макс`, `значение`, `адрес` |
| **Events** | `нажми:` (click), `измени:` (change), `наведи:` (hover), `уход:` (leave) |
| **Actions** | `сообщение`, `показать`, `установить`, `очистить`, `добавить`, `удалить`, `скрыть`, `открыть`, `переключить`, `включить`, `отключить`, `фокус`, `запрос`, `вызвать`, `остановить` (stop), `загрузить … в память` (save_mem), `выгрузить память в …` (load_mem), `бип` (beep), `звук` (sound), `скопировать` (copy) |
| **Control flow** | `пусть` (let), `если` / `иначе если` / `иначе` (if / else if / else), `повторить N раз:` (repeat), `остановить внутри повторить` (stop inside a loop, exits the loop early), `функция` (function), `вернуть` (return), `каждую секунду:` (every second), `каждые 5 сек:`, `через 3 сек:` (after 3 seconds), `каждую минуту:`, `через 5 минут:` (minutes), named timers (`через 3 сек бомба:`) |
| **Built-in functions** | `число`, `число_ли`, `округлить`, `пол`, `потолок`, `абс`, `мин`, `макс`, `случайное`, `длина`, `верхний`, `нижний`, `обрезать`, `пусто`, `путь`, `память` (memory), `сейчас`, `дата`, `секунд_до` |

A reactive interface example: the label updates automatically when the variable changes.

```text
пусть счётчик = 0
окно "Счётчик"
  заголовок "{счётчик}"
  кнопка "+1"
    нажми:
      счётчик += 1
```

Input validation example:

```text
окно "Сумма"
  поле а "Первое число"
  поле б "Второе число"
  кнопка "Сложить"
    нажми:
      если не число_ли(а) или не число_ли(б)
        сообщение "Введите два числа."
      иначе
        пусть сумма = число(а) + число(б)
        сообщение "Сумма: {сумма}"
```

Persistent memory example (the score is kept between page reloads):

```text
пусть счёт = память("счёт", 0)
текст "Очков: {счёт}"
кнопка "+1"
  нажми:
    счёт = счёт + 1
    загрузить счёт в память
```

**Simplified syntax (1.1)**
- Text without quotes if it has several words: `заголовок Привет мир`, `показать Готово`. Quotes are needed if the text contains the words `и`, `или`, `не`, or symbols such as `+` and `(`.
- Minutes: `каждую минуту:`, `каждые 2 мин:`, `через 5 минут:` (also `min`, `minute`).
- Repeat without the word "раз": `повторить 5:`.
- Assignment with prepositions: `установить x на 5`, `установить x в 5`, `установить x = 5`, `установить x 5`.
- Values from fields are compared as numbers when both are numeric (`"10" > "9"`). Fractions can be entered with a comma: `1,5`.

The full reference is in the guide (chapter 18, in Russian).

<a id="en-limitations"></a>

## Limitations

Limitations of version 1.1:

- No `while` loops and no `continue`. To exit a loop early, use `остановить внутри повторить` (stop inside a loop); to exit a function, use `вернуть` (return).
- A `повторить` loop runs at most **10,000** iterations.
- At most **1,000,000** internal execution steps per run (protection against hangs).
- Function calls can nest at most **100** levels deep.
- Network requests (`запрос`) accept only `http://` and `https://`, have a timeout of **15 seconds**, and allow at most **10** concurrent requests. CORS applies: if the server does not allow requests from the IDE's page, the IDE cannot bypass it. On an error or timeout the variable becomes `null`.
- The View → **Remove limits (use with care!)** option disables the protection against hangs: steps, repeats, recursion, timers, requests, and the timeout. An infinite loop in this mode can freeze the tab, so save your code first.
- Conditional property form (`… если condition`) is supported only for: `выключен`, `невидимый`, `жирный`, `курсив`, `центр`. There is no `цвет если`.
- Timers (see chapter 17 of the guide): the minimum interval for a repeating timer is **50 ms**, and at most **50** timers can be active at once.
- Persistent memory (`загрузить … в память`) stores only JSON values: numbers, strings, booleans, and lists. The size is limited by the browser's storage.
- A link to code (Copy link to code) works with code up to **2 MB** after compression. The link is not encrypted: anyone who gets it can read the code.
- Sound (`звук`) accepts `http://`, `https://`, `blob:`, and `data:audio/…` addresses. Beep (`бип`) requires the Web Audio API. Playback of sound and signals depends on browser policies, for example permission to play audio after a user action.
- Images and videos load from URLs; if a resource is unavailable, a placeholder is shown.
- An exported HTML file does not make external resources local: images, sounds, and APIs still require network access.

<a id="en-learning-path"></a>

## Learning path

| Stage | What to learn | Checkpoint |
|-------|---------------|------------|
| 1. Basics | Strings, indentation, window, text, button | Greeting with a button |
| 2. Data | Element names, variables, expressions | Add two numbers |
| 3. Behavior | Conditions, events, actions | Form validation with an error message |
| 4. Repetition | Loops and functions | Multiplication table |
| 5. Dynamics | Timers and reactivity | Counter or clock |
| 6. Apps | Lists, selects, requests, persistent memory, export | A complete mini app |

The guide includes 4 complete projects: a **four-operation calculator**, a **shopping list**, a **mini quiz**, and a **countdown timer**.

Tip: after each section, change at least one line and check whether you understand why the result changed.

<a id="en-source"></a>

## Source code structure

The IDE is implemented as one file with no external libraries:

- **Styles** — the `<style>` block (lines 9–1098).
- **Interface markup** — menus, editor, console, preview, modal dialogs, help (lines 1099–1583).
- **Logic** — the `<script>` block (lines 1584–7274).

Main logic components:

- **Preprocessing and parser** — `preprocess`, `correctFirstWord`, `tokenizeSimple`, `parseProgram`, `parseStatement`, `parseElement`, `parseEvent`, `parseIf`, `parseRepeat`, `parseFunction`, `parseTimer`, `parseRequestClause`, `parseLet`, `parseReturn`, `parseCall`, `parseAction`. English aliases are mapped through the `EN_ALIASES` table; quick-insert fragments are defined in `SNIPPETS`.
- **Expressions** — `tokenizeExpression`, `compileExpression`, `evalExpression`, `looseEquals`, `compareValues`.
- **Runtime** — `createRuntime`, `executeStatements`, `executeNode`, `executeAction`, `executeIf`, `executeRepeat`, `executeTimer`, `executeRequest`, `callUserFunction`, `callBuiltin`, `stopByName`, `stopAllActivity`, `playBeep`, `playSound`.
- **Rendering and reactivity** — `renderElement`, `interpolate`, `refreshReactive`, `scheduleReactiveRefresh`, `applyConditionalProps`, `registerConditionalProp`.
- **Persistent memory and storage** — `pcStore`, `memRead`, `memWrite`, `moveUserData`, `forgetUserData`.
- **Export and sharing** — `buildStandaloneHtml`, `prepareHtmlExport`, `dryRunSource`, `verifyExportedScript`, `verifyRuntimeCoverage`, `encodeCodeToString`, `decodeStringToCode`, `shareLink`, `openCopiedCode`, `importCopiedCode`. The helpers that go into an exported file are listed in `UIS_RUNTIME` and `EXPORT_HELPERS`.
- **UI** — `runCode`, `saveSource`, `openPreview`, `renderExamples`, `scheduleAutoRun`, `applySharedPc`, `applyNoLimits`, `startNewStudentSession`, `showWelcomeOnce`.

Before exporting, the IDE parses the source, performs a dry run without timers or network requests, builds the HTML, and checks the result: the embedded JavaScript must compile, and the exported runtime must include every helper it needs.

<a id="en-compatibility"></a>

## Compatibility and versions

- The language description matches **version 1.1** of the IDE.
- If commands or limits change, check them against the IDE itself, which is the source of truth.
- A modern browser with JavaScript (ES6+) and `localStorage` support is required.
- Additional features use: `sessionStorage` (Shared PC mode), `CompressionStream` and `DecompressionStream` (links to code), and the Web Audio API (`бип`). Without them the core IDE still works, but these features are unavailable.

<a id="en-security"></a>

## Security

- **Do not store** passwords, API secret keys, or private data in a program, in persistent memory, or in an exported HTML file. These are executable code and saved values, and anyone can read them.
- Share exported HTML and links to code only when you are ready to reveal the app's contents. A link to code is not encrypted.
- Auto-save and persistent memory keep data only in the user's browser; clearing site data can erase them, so keep `.uis` backups.
- On a shared computer, turn on **Shared PC mode** so that code and memory are erased when the tab closes, or use **New student session…** when you finish.
- Network requests run from the browser and follow its security policies. Only use APIs you trust.

<a id="en-contributing"></a>

## Contributing

- **Report a bug** — open an issue in the [GitHub repository](https://github.com/gromhorse90022110-dot/uis_uiscript) with a minimal code sample, the expected and actual behavior, your browser, and your device.
- **Suggest an improvement** — open an issue describing the task and a usage example.
- **Submit a code change** — fork the repository and open a pull request. Before submitting, check that:
  - all 19 built-in examples run without errors;
  - all 8 templates open and work;
  - the `.html` export opens and works on its own;
  - persistent memory, Shared PC mode, and links to code behave as expected;
  - the guide and this README match the new behavior.
- **Discuss** — join the [Telegram channel](https://t.me/uis_uiscript).

<a id="en-license"></a>

## License

This project is licensed under the [Apache License 2.0](LICENSE). The full license text is in the `LICENSE` file.

<a id="en-links"></a>

## Links

- Source code and issues: https://github.com/gromhorse90022110-dot/uis_uiscript
- Telegram channel: https://t.me/uis_uiscript
- Self-study guide (PDF, Russian, separate project): https://gromhorse90022110-dot.github.io/uis_pdf_ru/
- Self-study guide (PDF, English, separate project): https://gromhorse90022110-dot.github.io/uis_pdf_en/

[↑ back to top](#top)
