# Инструменты для разработки на GTK 4 в Windows

Инструкция рассчитана на C и **MSYS2 UCRT64** (Windows x86-64). Если MSYS2 ещё не установлен, начните с [инструкции по MSYS2](MSYS2.md). Все команды выполняйте в терминале **MSYS2 UCRT64**.

## Обязательные пакеты

| Пакет | Для чего нужен |
| --- | --- |
| `mingw-w64-ucrt-x86_64-gcc` | Компилятор GCC для сборки C-программ под Windows. |
| `mingw-w64-ucrt-x86_64-gtk4` | Библиотека GTK 4, заголовочные файлы и демонстрационные приложения. |
| `mingw-w64-ucrt-x86_64-pkgconf` | Команда `pkg-config`, которая передаёт компилятору пути к заголовкам и параметры линковки. |

Сначала обновите MSYS2. Если обновление попросит закрыть терминалы, откройте UCRT64 заново и повторите `pacman -Suy` перед установкой пакетов.

```bash
pacman -Suy
pacman -S --needed mingw-w64-ucrt-x86_64-gcc \
  mingw-w64-ucrt-x86_64-gtk4 mingw-w64-ucrt-x86_64-pkgconf
```

`pacman` установит зависимости GTK 4 автоматически.

## Дополнительные инструменты

| Когда нужны | Что установить через `pacman -S --needed` |
| --- | --- |
| В проекте есть `meson.build` | `mingw-w64-ucrt-x86_64-meson` и `mingw-w64-ucrt-x86_64-ninja`. |
| Проект использует CMake с генератором Ninja | `mingw-w64-ucrt-x86_64-cmake` и `mingw-w64-ucrt-x86_64-ninja`. |
| Нужна отладка с точками останова | `mingw-w64-ucrt-x86_64-gdb`. |

## Проверка установки

```bash
echo "$MSYSTEM"
command -v gcc pkg-config
pkg-config --modversion gtk4
gtk4-demo
```

Первая команда должна вывести `UCRT64`. Пути к инструментам должны начинаться с `/ucrt64/bin/`. Затем вы увидите версию GTK 4, и откроется окно демонстрации. Если `pkg-config` не находит `gtk4`, проверьте терминал и наличие пакета командой `pacman -Q mingw-w64-ucrt-x86_64-gtk4`.

## Проверка сборки

Сохраните этот код как `main.c` в папке проекта.

```c
#include <gtk/gtk.h>

static void activate(GtkApplication *app, gpointer user_data)
{
    (void)user_data;
    GtkWidget *window = gtk_application_window_new(app);
    gtk_window_set_title(GTK_WINDOW(window), "Hello, GTK 4");
    gtk_window_set_default_size(GTK_WINDOW(window), 320, 160);
    gtk_window_present(GTK_WINDOW(window));
}

int main(int argc, char **argv)
{
    GtkApplication *app = gtk_application_new("org.example.GtkHello",
                                              G_APPLICATION_DEFAULT_FLAGS);
    g_signal_connect(app, "activate", G_CALLBACK(activate), NULL);
    int status = g_application_run(G_APPLICATION(app), argc, argv);
    g_object_unref(app);
    return status;
}
```

Из папки проекта соберите и запустите программу. Должно открыться окно «Hello, GTK 4».

```bash
gcc -Wall -Wextra $(pkg-config --cflags gtk4) main.c -o gtk-hello.exe \
  $(pkg-config --libs gtk4) && ./gtk-hello.exe
```

## Документация

- [Пакет GTK 4 для UCRT64](https://packages.msys2.org/packages/mingw-w64-ucrt-x86_64-gtk4)
- [GTK 4 в Windows](https://docs.gtk.org/gtk4/windows.html)
- [Сборка приложений GTK с pkg-config](https://docs.gtk.org/gtk4/compiling.html)
