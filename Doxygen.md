# Установка и настройка Doxygen в Windows

Doxygen создаёт документацию из исходного кода и комментариев. Ниже показана настройка HTML-документации для проекта на C или C++ в **MSYS2 UCRT64**. Перед началом см. [инструкцию по MSYS2](MSYS2.md).

## Установка

Откройте терминал **MSYS2 UCRT64**. Обновите пакеты командой `pacman -Suy`. Если обновление попросит закрыть терминалы, откройте UCRT64 заново и повторите обновление перед установкой.

```bash
pacman -Suy
pacman -S --needed mingw-w64-ucrt-x86_64-doxygen
command -v doxygen
doxygen --version
```

Путь к `doxygen` должен начинаться с `/ucrt64/bin/`.

## Настройка Doxyfile

Перейдите в корень проекта. Если в проекте ещё нет `Doxyfile`, создайте шаблон.

```bash
doxygen -g Doxyfile
```

Найдите параметры ниже в `Doxyfile` и измените их значения. Пример предполагает, что код лежит в `src` и `include`. Укажите только те каталоги, которые существуют в вашем проекте. Относительные пути в примере рассчитаны на запуск из корня проекта.

```ini
PROJECT_NAME        = "My Project"
OUTPUT_DIRECTORY    = build/doxygen
INPUT               = include src
FILE_PATTERNS       = *.h *.hpp *.c *.cpp
RECURSIVE           = YES

EXTRACT_ALL         = NO
WARN_IF_UNDOCUMENTED = YES

GENERATE_HTML       = YES
HTML_OUTPUT         = html
GENERATE_LATEX      = NO
HAVE_DOT            = NO
```

- `INPUT` задаёт файлы и каталоги, которые Doxygen читает. `RECURSIVE` включает вложенные каталоги.
- `EXTRACT_ALL = NO` оставляет комментарии главным источником документации. Для первого обзора незадокументированного проекта можно временно поставить `YES`. В этом режиме предупреждения о недокументированных элементах отключаются.
- `GENERATE_LATEX = NO` оставляет включённой только нужную здесь генерацию HTML.

Если проект использует `README.md` как вводную страницу, добавьте его к значению `INPUT` и задайте `USE_MDFILE_AS_MAINPAGE = README.md`. Если вам нужна документация для проекта на C, можно установить `OPTIMIZE_OUTPUT_FOR_C = YES`.

## Комментарии в коде

Разместите комментарий рядом с объявлением публичной функции в заголовочном файле. В примере используется файл `include/geometry.h`.

```c
/**
 * @brief Вычисляет площадь прямоугольника.
 * @param width Ширина прямоугольника.
 * @param height Высота прямоугольника.
 * @return Площадь прямоугольника.
 */
double rectangle_area(double width, double height);
```

Если документация строится только по заголовочным файлам и функция не появляется в HTML, добавьте в начало заголовка комментарий `/** @file geometry.h */`. При `EXTRACT_ALL = NO` документация файла нужна, в частности, для глобальных функций C.

## Генерация HTML

Выполните следующую команду из корня проекта.

```bash
doxygen Doxyfile && explorer.exe "$(cygpath -w build/doxygen/html/index.html)"
```

В браузере откроется `build/doxygen/html/index.html`. Для проверки найдите в документации функцию, которую описали. Если страница пуста, проверьте пути в `INPUT`, расширения в `FILE_PATTERNS` и сообщения Doxygen в терминале.

Если храните проект в Git, добавьте `Doxyfile` в репозиторий и укажите `/build/doxygen/` в `.gitignore`, чтобы исключить сгенерированные файлы.

## Диаграммы с Graphviz

Для графов зависимостей `#include` и диаграмм классов установите Graphviz и проверьте доступность команды `dot`.

```bash
pacman -S --needed mingw-w64-ucrt-x86_64-graphviz
dot -V
```

Измените параметры в `Doxyfile` и снова выполните `doxygen Doxyfile`.

```ini
HAVE_DOT        = YES
DOT_IMAGE_FORMAT = svg
INCLUDE_GRAPH   = YES
INCLUDED_BY_GRAPH = YES
```

Графы появятся на страницах файлов, для которых есть соответствующие зависимости. Если Doxygen не находит `dot`, проверьте `command -v dot` в UCRT64 и оставьте `DOT_PATH` пустым, чтобы Doxygen использовал `PATH`.

## Документация

- [Пакет Doxygen для UCRT64](https://packages.msys2.org/packages/mingw-w64-ucrt-x86_64-doxygen)
- [Пакет Graphviz для UCRT64](https://packages.msys2.org/packages/mingw-w64-ucrt-x86_64-graphviz)
- [Быстрый старт Doxygen](https://www.doxygen.nl/manual/starting.html)
- [Параметры Doxyfile](https://www.doxygen.nl/manual/config.html)
