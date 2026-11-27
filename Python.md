# Python, pip, venv и Anaconda в Windows

Для обычных Python-проектов используйте CPython с `venv`. Для проекта с `environment.yml` или набора инструментов для анализа данных можно использовать Anaconda и среды `conda`. Если Python нужен для пакетов из MSYS2 UCRT64, см. отдельный раздел ниже.

## Установка Python для Windows

Установите Python Install Manager с [официальной страницы загрузки Python](https://www.python.org/downloads/windows/). В новом PowerShell выполните команды ниже. Версия 3.14 приведена для примера. Для существующего проекта выберите требуемую им версию.

```powershell
py install 3.14
py -3.14 --version
```

Если нужный Python уже установлен и доступен через `py`, переходите к созданию среды. [Документация Python для Windows](https://docs.python.org/3/using/windows.html)

## Создание виртуальной среды venv

Из папки проекта выполните в PowerShell следующие команды.

```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -c "import sys; print(sys.executable)"
python -m pip --version
```

Пути в выводе должны вести в `.venv`. Активируйте среду в каждом новом терминале. Для выхода выполните `deactivate`. Добавьте `.venv/` в `.gitignore`, чтобы среда не попала в репозиторий.

Если PowerShell блокирует скрипт активации, можно вызвать интерпретатор среды напрямую. Активация нужна для того, чтобы команда `python` находила этот интерпретатор через `PATH`.

```powershell
.\.venv\Scripts\python.exe -m pip --version
.\.venv\Scripts\python.exe -m pip install requests
```

## Установка зависимостей через pip

Запускайте `python -m pip` после активации среды. Так pip будет работать с тем интерпретатором, который запускает проект.

```powershell
python -m pip install --upgrade pip
python -m pip install requests
python -c "import requests; print(requests.__version__)"
python -m pip check
```

Если проект уже содержит `requirements.txt`, установите зависимости командой `python -m pip install -r requirements.txt`. Для сохранения текущего набора пакетов в новом проекте можно выполнить `python -m pip freeze > requirements.txt`. Если файл уже существует, сначала проверьте его содержимое, поскольку перенаправление `>` перезапишет файл.

## Anaconda и среды conda

Скачайте [Anaconda Distribution для Windows](https://www.anaconda.com/download), установите её для текущего пользователя и откройте **Anaconda Prompt** из меню «Пуск». Для каждого проекта создавайте отдельную среду. В примере среда `data-demo` содержит Python 3.13, NumPy, pandas, JupyterLab и pip.

```bat
conda --version
conda create --name data-demo python=3.13 numpy pandas jupyterlab pip
conda activate data-demo
python -c "import sys, pandas; print(sys.executable); print(pandas.__version__)"
conda env list
jupyter lab
```

Команда `jupyter lab` запускает JupyterLab. Чтобы вернуться к приглашению, остановите сервер через Ctrl+C. Затем можно выполнить `conda deactivate`. Для следующих сеансов достаточно снова открыть Anaconda Prompt и выполнить `conda activate data-demo`.

Устанавливайте доступные зависимости через `conda` в активную среду, например `conda install matplotlib`. Для пакетов, которые нужны из PyPI, используйте `python -m pip install имя-пакета` после установки зависимостей через `conda`. В такой среде отдельный `venv` не требуется.

Если проект уже содержит `environment.yml`, создайте среду командой `conda env create -f environment.yml`. Для активации возьмите имя из поля `name` файла. Для своего проекта можно сохранить список явно запрошенных через conda зависимостей командой `conda env export --from-history > environment.yml`. Перед публикацией проверьте файл и удалите строку `prefix:`, если она содержит локальный путь. Зависимости из pip добавьте вручную в секцию `pip:`, поскольку экспорт истории их не фиксирует.

## Python из MSYS2 UCRT64

Этот вариант подходит, если проекту нужны Python-пакеты, собранные для MSYS2. Следующие команды выполняйте в Bash из **MSYS2 UCRT64**. Если обновление попросит закрыть терминалы, снова откройте UCRT64 и повторите `pacman -Suy` перед установкой.

```bash
pacman -Suy
pacman -S --needed mingw-w64-ucrt-x86_64-python mingw-w64-ucrt-x86_64-python-pip
command -v python
python -m pip --version
```

Путь Python должен начинаться с `/ucrt64/bin/`. Сборка Python из MSYS2 несовместима с готовыми бинарными пакетами PyPI для обычного CPython под Windows. Для библиотек с нативными расширениями сначала проверьте, есть ли пакет UCRT64, например `pacman -Ss mingw-w64-ucrt-x86_64-python-numpy`. Если проект зависит от готовых Windows wheels из PyPI, используйте CPython в PowerShell с отдельной средой `venv`.

## Документация

- [Виртуальные среды venv](https://docs.python.org/3/library/venv.html)
- [Установка пакетов через pip](https://packaging.python.org/en/latest/guides/installing-using-pip-and-virtual-environments/)
- [Управление средами conda](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html)
- [Особенности Python в MSYS2](https://www.msys2.org/docs/python/)
