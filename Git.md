# Настройка Git в MSYS2

Команды выполняйте в Bash внутри **MSYS2 UCRT64**, как в [инструкции по MSYS2](MSYS2.md).

## Установка

```bash
pacman -Suy
pacman -S --needed git
command -v git
git --version
```

Если при обновлении `pacman` попросит закрыть терминалы, откройте UCRT64 заново и повторите `pacman -Suy` перед установкой Git. Команда `command -v git` должна показать путь из `/usr/bin/`.

## Имя и почта для коммитов

Подставьте свои данные. Если вы хотите, чтобы GitHub связывал коммиты с вашим профилем, используйте адрес, добавленный в аккаунт, или адрес `noreply` из настроек GitHub.

```bash
git config --global user.name "Ваше имя"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
```

Настройка `init.defaultBranch` задаёт имя начальной ветки для новых репозиториев, созданных через `git init`. Чтобы задать другую почту для конкретного проекта, выполните следующую команду из папки его репозитория.

```bash
git config --local user.email "work@example.com"
```

Проверьте значения и файлы, из которых Git их читает. Внутри репозитория локальные настройки имеют приоритет над глобальными.

```bash
git config --show-origin --get user.name
git config --show-origin --get user.email
git config --show-origin --get init.defaultBranch
```

Если вы также используете Git из PowerShell или Git Bash, проверьте эти значения в каждом терминале. Глобальный файл настроек может отличаться из-за разных домашних каталогов.

## Подключение к GitHub по SSH

Установите OpenSSH и проверьте, есть ли у вас ключи в домашней папке MSYS2.

```bash
pacman -S --needed openssh
ls -la ~/.ssh
```

Если подходящий ключ уже есть, используйте его публичную часть. Если папки или ключа ещё нет, создайте ключ Ed25519 и задайте парольную фразу. Если предложенное имя файла уже занято, выберите другое имя и подставьте его в следующих командах.

```bash
ssh-keygen -t ed25519 -C "you@example.com"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub
```

Добавьте содержимое файла `id_ed25519.pub` в GitHub через **Settings → SSH and GPG keys → New SSH key**. Закрытый ключ `id_ed25519` храните у себя. В новом сеансе Bash при необходимости снова запустите агент и добавьте ключ.

```bash
ssh -T git@github.com
```

При первом подключении сверяйте показанный отпечаток с опубликованным GitHub, прежде чем подтвердить его. Успешная проверка выводит приветствие с вашим именем пользователя. [Отпечатки ключей GitHub](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints)

Если существующий репозиторий подключён по HTTPS и вы хотите перейти на SSH, проверьте текущий адрес и замените его, подставив владельца и имя репозитория.

```bash
git remote -v
git remote set-url origin git@github.com:OWNER/REPO.git
git remote -v
```

## Первые команды в проекте

Скопируйте SSH-адрес со страницы репозитория на GitHub и подставьте его вместо адреса ниже. Для публичного репозитория можно использовать HTTPS-адрес для клонирования без SSH.

```bash
git clone git@github.com:OWNER/REPO.git
cd REPO
git status
```

После изменения файла проверьте изменения, добавьте нужный файл в коммит и отправьте ветку на сервер, если у вас есть право записи. Замените `README.md` именем изменённого файла.

```bash
git diff
git add -- README.md
git diff --cached
git commit -m "Обновить README"
git push -u origin HEAD
```

## Документация

- [Git в MSYS2](https://www.msys2.org/docs/git/)
- [Первоначальная настройка Git](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup)
- [Настройка SSH-ключа для GitHub](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
- [Проверка SSH-подключения к GitHub](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/testing-your-ssh-connection)
