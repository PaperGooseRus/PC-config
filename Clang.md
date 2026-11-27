# Clang, clang-format и clang-tidy в Windows

Команды выполняйте в Bash внутри **MSYS2 UCRT64** (Windows x86-64). Если среда ещё не настроена, см. [инструкцию по MSYS2](MSYS2.md).

## Установка

Обновите пакеты через `pacman -Suy`. Если обновление попросит закрыть терминалы, снова откройте UCRT64 и повторите команду перед установкой инструментов.

```bash
pacman -Suy
pacman -S --needed mingw-w64-ucrt-x86_64-clang \
  mingw-w64-ucrt-x86_64-clang-tools-extra
```

Пакет `clang` содержит компиляторы `clang` для C и `clang++` для C++, а также `clang-format`. Пакет `clang-tools-extra` содержит `clang-tidy`.

```bash
echo "$MSYSTEM"
command -v clang clang++ clang-format clang-tidy
clang --version
clang-format --version
clang-tidy --version
```

Ожидаются среда `UCRT64` и пути к инструментам под `/ucrt64/bin/`.

## Форматирование с clang-format

Если у проекта уже есть `.clang-format`, используйте его. Для нового проекта сохраните такой файл в корне.

```yaml
BasedOnStyle: LLVM
IndentWidth: 4
ColumnLimit: 100
```

Из корня проекта проверьте или отформатируйте файл. Подставьте свои пути к исходникам и заголовкам.

```bash
# Проверить форматирование без записи. Нарушения дадут ненулевой код выхода.
clang-format --style=file --dry-run --Werror src/main.cpp

# Применить форматирование к указанному файлу.
clang-format --style=file -i src/main.cpp
git diff -- src/main.cpp
```

## Статический анализ с clang-tidy

Для отдельного файла можно передать параметры компиляции после `--`. Для C-файла подставьте его путь и замените `-std=c++17` на подходящий стандарт C, например `-std=c17`.

```bash
clang-tidy src/main.cpp -- -std=c++17 -Iinclude
```

Для проекта с CMake используйте базу команд компиляции. В ней есть параметры каждого исходного файла, включая макросы и пути к заголовкам.

```bash
pacman -S --needed mingw-w64-ucrt-x86_64-cmake mingw-w64-ucrt-x86_64-ninja
cmake -S . -B build-tidy -G Ninja -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
clang-tidy -p build-tidy src/main.cpp
```

Аргумент `-p` указывает на каталог с `compile_commands.json`. Если проект создаёт заголовки во время сборки, сначала выполните `cmake --build build-tidy`. Если на этапе настройки не хватает библиотеки, установите зависимости проекта в UCRT64.

В новом проекте можно задать стартовый набор проверок в файле `.clang-tidy` в корне.

```yaml
Checks: '-*,clang-analyzer-*,bugprone-*,performance-*'
```

Посмотрите активные проверки командой `clang-tidy --list-checks -p build-tidy src/main.cpp`. По умолчанию анализ выводит диагностику. Флаг `--fix` применяет доступные исправления к файлам. После него проверьте `git diff` и пересоберите проект.

## Документация

- [Пакет Clang для UCRT64](https://packages.msys2.org/packages/mingw-w64-ucrt-x86_64-clang)
- [Пакет Clang Tools Extra для UCRT64](https://packages.msys2.org/packages/mingw-w64-ucrt-x86_64-clang-tools-extra)
- [clang-format](https://clang.llvm.org/docs/ClangFormat.html)
- [clang-tidy](https://clang.llvm.org/extra/clang-tidy/)
- [Экспорт команд компиляции в CMake](https://cmake.org/cmake/help/latest/variable/CMAKE_EXPORT_COMPILE_COMMANDS.html)
