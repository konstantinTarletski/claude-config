# GRADL — Gradle

Java и установка — `tech/java.md`; WSL и окончания строк — `tech/wsl.md`.

- **GRADL.TRAP.1** `./gradlew` в WSL: `/usr/bin/env: 'sh\r'` или «No such file or directory» → выкачан Windows-git'ом с
  CRLF (`GIT.TRAP.1`) → `gradlew text eol=lf` в `.git/info/attributes` + `cmd.exe /c "del gradlew && git checkout --
  gradlew"` (просто `checkout` не перепишет). То же для `mvnw`, `*.sh`.
  Запасной вариант (JDK или доступы только в Windows) → `cmd.exe /c "set JAVA_HOME=C:\Users\<user>\.jdks\<jdk>&&
  gradlew.bat …"` — без пробела перед `&&`. (×1, 28.10.2026)
- **GRADL.TRAP.7** [Gradle 8.11, WSL 3.0] Сборка в WSL: `Input/output error` из `DefaultFileLockManager`, потом модуль
  «не видит» соседний (`package … does not exist`) → проект на `/mnt/c`, жив Windows-демон (IntelliJ, `gradlew.bat`) и
  держит замки в `<repo>/.gradle/` → `cmd.exe /c "set JAVA_HOME=<Windows-JDK>&& gradlew.bat --stop"`; демоны другой Java
  `--stop` не видит → `Stop-Process` по `GradleDaemon` в `Get-CimInstance Win32_Process`. Одну папку из Windows и WSL
  одновременно не собирать. (×2, 27.10.2026)
