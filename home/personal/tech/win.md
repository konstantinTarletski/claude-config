# WIN — Windows без WSL: Git Bash, PowerShell, нативные утилиты

WSL и связка WSL ↔ Windows — `tech/wsl.md`.

## WIN.SETUP

- **WIN.SETUP.1** Python для `personal/tools/*.py` → `winget install -e --id Python.Python.3.<x> --scope user`
  (без админа); рядом с `python.exe` — копия `python3.exe` (в Windows-сборке её нет, а shebang `python3` попадает на
  заглушку Store из `WindowsApps`); `PYTHONUTF8=1` в переменных пользователя — иначе не-ASCII в выводе `�`. Терминалы
  и IDE, открытые до установки, новый `PATH` не видят — перезапустить.
- **WIN.SETUP.2** Токен (`INTEG.ALL.1`) → переменная пользователя Windows, не `~/.bashrc`. Кладёт пользователь сам, в
  своём окне PowerShell (не через `!` — попадёт в чат), или `Пуск → «environment» → Edit environment variables for
  your account → New`:
  ```text
  $t = Read-Host '<ИМЯ>' -AsSecureString; [Environment]::SetEnvironmentVariable('<ИМЯ>', [System.Net.NetworkCredential]::new('', $t).Password, 'User'); Remove-Variable t
  ```
  Открытые до этого программы переменную не видят → перезапустить Claude Code и IDE. Утилиты и `curl` берут её из env
  сами, `with-token.sh` не нужен.

## WIN.TRAP

- **WIN.TRAP.1** [curl 8.16 mingw, Git Bash] `curl -o <файл>` → `curl: (3) URL using bad/illegal format or missing
  URL`, хотя URL верный → полный путь файла длиннее 260 символов (MAX_PATH; так у scratchpad сессии ассистента) →
  писать в короткий путь или в pipe (`curl … | jq`). (×1, 29.10.2026)
