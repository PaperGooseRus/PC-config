# Инструменты для разработки на Qt 6 в Windows

Инструкция рассчитана на C++, CMake и **MSYS2 UCRT64** (Windows x86-64). Базовый набор подходит для Qt Widgets, а для Qt Quick и QML нужен дополнительный пакет. Если MSYS2 ещё не установлен, начните с [инструкции по MSYS2](MSYS2.md). Все команды выполняйте в терминале **MSYS2 UCRT64**.

## Пакеты для Qt Widgets

| Пакет | Для чего нужен |
| --- | --- |
| `mingw-w64-ucrt-x86_64-gcc` | Компилятор `g++` для сборки приложений на C++. |
| `mingw-w64-ucrt-x86_64-qt6-base` | Модули Qt Core, GUI и Widgets, файлы конфигурации для CMake и инструменты сборки Qt. |
| `mingw-w64-ucrt-x86_64-cmake` | Настраивает проект и находит модули Qt. |
| `mingw-w64-ucrt-x86_64-ninja` | Выполняет сборку по правилам, сгенерированным CMake. |

Сначала обновите MSYS2. Если обновление попросит закрыть терминалы, откройте UCRT64 заново и повторите `pacman -Suy` перед установкой пакетов.

```bash
pacman -Suy
pacman -S --needed mingw-w64-ucrt-x86_64-gcc \
  mingw-w64-ucrt-x86_64-qt6-base \
  mingw-w64-ucrt-x86_64-cmake mingw-w64-ucrt-x86_64-ninja
```

## Дополнительные инструменты

| Когда нужны | Что установить через `pacman -S --needed` |
| --- | --- |
| Проект использует Qt Quick, QML или Qt Quick Controls | `mingw-w64-ucrt-x86_64-qt6-declarative`. Для проекта Qt Quick добавьте компонент `Quick` в `find_package(Qt6 ...)` и подключите `Qt6::Quick`. |
| Нужен Qt Widgets Designer для визуального редактирования файлов `.ui` | `mingw-w64-ucrt-x86_64-qt6-tools`. Запуск из UCRT64 командой `designer`. |
| Нужна отладка с точками останова | `mingw-w64-ucrt-x86_64-gdb`. |

## Проверка установки

```bash
echo "$MSYSTEM"
command -v g++ cmake ninja qtpaths6
qtpaths6 --qt-version
```

Ожидаются среда `UCRT64`, пути к инструментам под `/ucrt64/bin/` и версия Qt 6. Используйте Qt и компилятор из одной среды UCRT64.

## Проверка сборки Qt Widgets

В пустой папке проекта сохраните `main.cpp`.

```cpp
#include <QApplication>
#include <QLabel>

int main(int argc, char *argv[])
{
    QApplication app(argc, argv);
    QLabel window("Hello, Qt 6");
    window.resize(320, 160);
    window.show();
    return app.exec();
}
```

Рядом сохраните `CMakeLists.txt`.

```cmake
cmake_minimum_required(VERSION 3.21)
project(QtHello LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(Qt6 REQUIRED COMPONENTS Widgets)
qt_standard_project_setup()
qt_add_executable(qt-hello main.cpp)
target_link_libraries(qt-hello PRIVATE Qt6::Widgets)
```

Из папки проекта настройте сборку и запустите программу. Должно открыться окно с надписью «Hello, Qt 6».

```bash
cmake -S . -B build-ucrt64 -G Ninja &&
  cmake --build build-ucrt64 &&
  ./build-ucrt64/qt-hello.exe
```

Если CMake не находит `Qt6Config.cmake`, проверьте, что `cmake` запускается из `/ucrt64/bin/` и установлен пакет `mingw-w64-ucrt-x86_64-qt6-base`. Если папка сборки создавалась с другим компилятором или SDK, укажите новую папку через `-B`.

## Документация

- [Базовый пакет Qt 6 для UCRT64](https://packages.msys2.org/packages/mingw-w64-ucrt-x86_64-qt6-base)
- [Пакет Qt Quick и QML для UCRT64](https://packages.msys2.org/packages/mingw-w64-ucrt-x86_64-qt6-declarative)
- [Пакет Qt 6 Tools для UCRT64](https://packages.msys2.org/packages/mingw-w64-ucrt-x86_64-qt6-tools)
- [Сборка приложений Qt 6 с CMake](https://doc.qt.io/qt-6/cmake-get-started.html)
