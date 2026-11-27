# Lean 4 в Windows

Lean 4 — язык программирования и система проверки математических доказательств. **elan** выбирает и устанавливает версию Lean, а **Lake** управляет проектами и входит в комплект Lean. Для работы в Windows используйте PowerShell и VS Code.

## Установка

1. Проверьте, что в PowerShell доступны `git --version` и `curl.exe --version`.
2. Скачайте официальный установщик elan и запустите его. В меню установки выберите `1`.

```powershell
$installer = Join-Path $env:TEMP 'elan-init.ps1'
curl.exe -fL https://elan.lean-lang.org/elan-init.ps1 -o $installer
if ($LASTEXITCODE -eq 0) {
    powershell.exe -NoProfile -ExecutionPolicy Bypass -File $installer
}
```

3. Откройте новый PowerShell и проверьте инструменты. При первом вызове `lean` elan скачает выбранную версию, если она ещё отсутствует.

```powershell
elan default leanprover/lean4:stable
lean --version
lake --version
elan show
```

Если команды не найдены, проверьте, что пользовательский `PATH` содержит папку `%USERPROFILE%\.elan\bin`, и перезапустите терминал. Для уже открытого окна можно временно выполнить `$env:Path = "$env:USERPROFILE\.elan\bin;$env:Path"`.

## Настройка VS Code

Установите [официальное расширение Lean 4](https://marketplace.visualstudio.com/items?itemName=leanprover.lean4) через панель Extensions или следующей командой.

```powershell
code --install-extension leanprover.lean4
```

Если VS Code был открыт во время установки elan, перезапустите редактор, чтобы он получил обновлённый `PATH`.

## Первый проект

В PowerShell перейдите в папку, где хотите создать проект, и выполните следующие команды.

```powershell
lake new HelloLean
Set-Location HelloLean
lake build
code .
```

Создайте в корне проекта файл `ProofCheck.lean`.

```lean
#eval 2 + 2

example (n : Nat) : n + 0 = n := by
  simp
```

В VS Code откройте этот файл. В Lean Infoview рядом с `#eval` должно отображаться `4`. Из терминала можно проверить файл командой `lake env lean ProofCheck.lean`. Она выводит `4` и завершается без ошибок, если доказательство принято.

Файл `lean-toolchain` задаёт версию Lean для проекта. Храните его вместе с проектом в Git. При открытии чужого проекта elan использует указанную там версию и при необходимости скачивает её.

## Документация

- [Установка Lean 4](https://lean-lang.org/install/)
- [Установка Lean 4 вручную](https://lean-lang.org/install/manual/)
- [Первый проект и доказательство](https://lean-lang.org/getting-started/)
