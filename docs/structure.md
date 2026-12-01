[← README](../README.md)

# Дерево файлов

Размеры — для контроля (`RULES.SIZE`): обновляются при каждой правке файла.

```
~/.claude/                                         # симлинки, все — через claude-config (путь в одном месте)
├── claude-config                                  # ссылка на этот репозиторий — ЕДИНСТВЕННОЕ место с путём к нему
│   └── ai-backend-tests-writer/                   # AI ПИШЕТ БЭКЕНД-ТЕСТЫ: правила, не грузятся; отдаём проекту
│       ├── terms_ru.md                    2.3 КБ  # термины: ключевая часть, важность, основной путь, бизнес-логика
│       ├── key-parts-flow_ru.md           3.2 КБ  # flow: ключевые части системы и основные пути
│       ├── backend-test-rules_ru.md       6.7 КБ  # цель для бэкенд-тестов: 7 групп
│       ├── backend-test-flow_ru.md       16.6 КБ  # flow бэкенд-тестов: анализ, отчёты, шаги 0–5, план
│       └── documents_ru.md                5.8 КБ  # где что лежит, README AI-части и когда его обновлять
├── CLAUDE.md                              6.9 КБ  # RULES (как читать), коды файлов и утилиты, @-импорты
├── user.md       USER                             # симлинк на активный профиль (RULES.USER.1)
├── private/                                       # ЛИЧНОЕ — вне репозитория (папка или ссылка, install.sh --private)
│   ├── users/                                     # ПРОФИЛИ; @ только активный (через user.md)
│   │   ├── <имя>_<фирма>.md            ~28.8 КБ   # я и окружение: ABOUT PREF WORK PERM SYS DEV ACC FOLD EVENT OFF
│   │   └── <имя>_<фирма>.settings.json            # настройки Claude Code — симлинк ~/.claude/settings.json
│   ├── firms/                                     # ФИРМЫ; @ из профиля (RULES.USER.2)
│   │   └── <фирма>/                               # папка на фирму (своя, клиент, бывшая) — всё про неё в одном месте
│   │       ├── <фирма>.md      FIRM     ~4.6 КБ   # шапка + правила фирмы
│   │       └── <документ>.md                      # мои документы по фирме: инструменты (как работать, настройки); НЕ грузится
│   ├── people.md               PPL      ~4.6 КБ   # люди — таблица, один на все фирмы
│   ├── projects.md             PRJ      ~5.3 КБ   # проекты, репозитории, окружения — все связи здесь
│   ├── projects/<проект>/<скилл>.md               # настройки скиллов проекта (timelog.md) — без @, читает скилл
│   ├── integrations.md         INTG    ~11.1 КБ   # интеграции — источник правды: через что, живая, адрес
│   └── archive/                                   # копия старых файлов до переезда на 3.2 (история, не грузится)
├── personal/                                      # ПЕРЕНОСИМОЕ (RULES.PORT)
│   ├── rules/                                     # КАК РАБОТАЕМ — @, всегда
│   │   ├── comm.md       COMM            6.3 КБ   # перевод, форма ответа, учёба, объяснения, вопросы, «пошло не так»
│   │   ├── work.md       WORK            5.5 КБ   # что всегда: ветка, коммит, фоновые прогоны, сборка, тесты, ревью
│   │   ├── safe.md       SAFE            1.7 КБ   # секреты, папки пользователя, удаление, правка файлов
│   │   ├── files.md      FILES           7.0 КБ   # что куда писать, какие грабли записывать, документы задач, утилиты
│   │   └── integ.md      INTEG           3.3 КБ   # токены, VPN, что не видно в тикете и в wiki
│   ├── tech/                                      # ТЕХНОЛОГИИ — @, всегда: SETUP / RULE / TRAP
│   │   ├── code.md       CODE            4.0 КБ   # общее для любого кода + журнал замечаний ревью
│   │   ├── java.md       JAVA            3.4 КБ   # sdkman; MapStruct; Testcontainers и Docker 29 (бэк)
│   │   ├── gradle.md     GRADL           1.3 КБ   # gradlew в WSL, Windows-демон (бэк)
│   │   ├── api.md        API             0.6 КБ   # OpenAPI: map-ключи, тексты ошибок                  (бэк+фронт)
│   │   ├── node.md       NODE            0.8 КБ   # nvm, node_modules той же Node                      (фронт)
│   │   ├── ng.md         NG              0.6 КБ   # effect/untracked                                       (фронт)
│   │   ├── git.md        GIT             1.1 КБ   # CRLF, HTTPS из WSL, коммит из cmd
│   │   ├── wsl.md        WSL             1.0 КБ   # окружение; localhost
│   │   └── sql.md        SQL             0.7 КБ   # PG: пояс JVM (бэк)
│   ├── tools/                                     # УТИЛИТЫ (FILES.TOOLS) — не грузятся, запускаются
│   │   ├── jira.py                                # тикет текстом, --attach, --changelog
│   │   ├── jira-worklog.py                        # журнал часов → worklog Jira один в один, сверка (/timelog)
│   │   ├── wiki.py                                # страница → текст с пометками [+новое+] ~~убрано~~, вложения
│   │   ├── bb-pr.py                               # PR: статус, ревьюеры, сборка, комментарии
│   │   ├── test-count.sh                          # тесты в JUnit-отчётах и их свежесть
│   │   ├── with-token.sh                          # команда с токеном из ~/.bashrc (значение не печатается)
│   │   ├── session-time.py                        # часы по сессии: разбор / реализация (для /estimate)
│   │   ├── flyway-checksum.py                     # контрольная сумма миграции
│   │   └── browser-mark.js                        # кружок / рамка / подпись поверх страницы (Claude in Chrome)
│   ├── skills/<имя>/SKILL.md                      # ПРОЦЕДУРЫ по вызову: rules (ведение правил + переезд версий:
│   │                                              #   v1-to-v2.md … v3.1-to-v3.2.md), ticket (по шагам), estimate,
│   │                                              #   commit-message, review-lessons, timelog (часы: один трекер
│   │                                              #   или два)
│   ├── statusline/                                # скрипт строки состояния
│   └── templates/                                 # user.md — профиль; firm.md — фирма; people.md, projects.md,
│                                                  #   integrations.md — люди, проекты, интеграции; settings.json — настройки
│                                                  #   Claude Code (разрешения, тема); ticket.md — документ задачи;
│                                                  #   timelog.md — часы проекта; tool.md — инструмент; project/ — заготовка
└── projects/<проект>/memory/                      # память ассистента (контекст разговоров, не факты — они в USER)

<repo>/                                            # скрыто через .git/info/exclude
├── CLAUDE.md                                      # метка версии; PROJ.*; @-импорты .claude/*.md (или главного группы)
└── .claude/
    ├── work.md  integ.md  …                       # отличия от общих правил — те же номера (RULES.PROJ)
    ├── tech/<тех>.md                              # проектные SETUP / RULE / TRAP
    ├── review.md                                  # замечания ревью (WORK.REVW)
    ├── <скилл>.md                                 # настройки скилла — если нет private/projects/<проект>/
    ├── tools/  skills/                            # утилиты и процедуры проекта
    └── tickets/                                   # <KEY>.md, <KEY>.in.*, <KEY>.out.* (FILES.DOCS)
```

Всего грузится (`CLAUDE.md` + `user.md` + фирмы, люди, проекты, интеграции + `rules/` + `tech/`): **100.8 КБ** (+ `CLAUDE.md` и `.claude/` текущего проекта).

**Проектного здесь нет.** `CLAUDE.md` проекта (метка версии, `PROJ.*`), `.claude/work.md`, `.claude/integ.md`,
`.claude/tech/*.md`, документы по задачам `.claude/tickets/`, `.sdkmanrc` / `.nvmrc` — лежат обычными файлами в самом
проекте и скрыты от git через `<repo>/.git/info/exclude`. Проект на старой версии — ассистент предложит переезд
(`RULES.MIGR`).
