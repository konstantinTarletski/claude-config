# SPR — Spring: Boot, Data JPA, Hibernate, OpenFeign, springdoc

Java, сборка, библиотеки вне Spring, Testcontainers — `tech/java.md`. Номера `SPR.TRAP.1–5` — бывшие `JAVA.TRAP.8`,
`11`, `12`, `14`, `15` (перенесены 03.12.2026).

- **SPR.RULE.1** [Spring 6, Spring Boot 3] Запрос со `/` в конце (`/api/v1/items/`) → 404 → на сервере слэш не
  настраивать (`UrlHandlerFilter`, `setUseTrailingSlashMatch`, `@GetMapping({"", "/"})`), а исправить URL у клиентов:
  найти вызовы в соседних репозиториях по `origin/master` (`GIT.RULE.1`; фронт, nginx `proxy_pass`, Feign) и дать мне
  список `<репозиторий> <файл>:<строка>`. До сдачи миграции — проверить клиентов так же.
- **SPR.RULE.2** [Spring 6.1+, Spring Boot 3.2+] `@RequestParam` / `@PathVariable` / `@RequestHeader` без имени →
  500 `Name for argument … not specified … '-parameters'` (Spring больше не читает имена из debug-информации, а
  `-parameters` включает только `spring-boot-starter-parent`) → флаг компилятору не включать, а дать имя в аннотации,
  как у соседних параметров (`name = "…"` / `value = "…"`); то же — `@Param` у `:param` в `@Query`. До сдачи миграции
  → `grep` аннотаций без `name`/`value` и тест MockMvc на запрос с такими параметрами.

- **SPR.TRAP.1** [Spring Boot 3.5, Maven, log4j2] После перехода на Boot 3 молча нет логов через SLF4J (Logbook,
  Hikari), при старте `SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder"` и `NOP logger`, тесты зелёные
  → `slf4j-api` 1.7 закреплён в `dependencyManagement` корпоративного parent (он сильнее импортированного BOM Boot), а
  `log4j-slf4j2-impl` — провайдер для SLF4J 2 → переопределить свойство версии из parent на версию BOM Boot; проверка
  — `dependency:list` (`slf4j-api` 2.x) и нет строк `SLF4J:` в логе старта. (×2, 24.11.2026)
- **SPR.TRAP.2** [Hibernate 6.6; нет: Hibernate 5] После перехода на Boot 3 запрос падает только в работе
  (`NonUniqueDiscoveredSqlAliasException: duplicated sql alias [<колонка>]`), старт и тесты зелёные → нативный
  `SELECT * FROM a JOIN b` в сущность: Hibernate 5 молча брал первую колонку с этим именем, 6 запрещает → `SELECT a.*`
  (поведение то же, если все поля сущности из `a`); до сдачи миграции — проверить все `nativeQuery` с `JOIN`.
  [Spring Data JPA 3.5] Метод возвращает `Page` → count-запрос Spring Data выводит из `SELECT a.*` как
  `count(a.*)` (в MySQL — синтаксическая ошибка) → общий `FROM … WHERE` в константу, `countQuery = "SELECT COUNT(*) "
  + …` явно. (×2, 02.12.2026)
- **SPR.TRAP.3** [Spring Cloud OpenFeign 4.3; нет: 3.1] После перехода на Boot 3 Feign-клиенты с `@PatchMapping`
  ломаются только в работе, тесты зелёные (клиенты замоканы) → OpenFeign 4 больше не автонастраивает Apache
  HttpClient 4 (`feign-httpclient` лежит без дела), Feign молча берёт `HttpURLConnection`, а он не умеет PATCH →
  `feign-httpclient` заменить на `feign-hc5` (включается сам); проверка — запуск с `--debug`, в отчёте условий
  `HttpClient5FeignConfiguration matched`. До сдачи миграции — `grep PatchMapping` по Feign-клиентам. (×1, 25.11.2026)
- **SPR.TRAP.4** [Hibernate 6.6; нет: Hibernate 5] После перехода на Boot 3 время из БД в JSON сдвинулось на пояс
  JVM (было `12:20`, стало `10:20`), в БД то же → при заданном `hibernate.jdbc.time_zone` Hibernate 6 отдаёт
  `ZonedDateTime` в этом поясе, Hibernate 5 переводил в пояс JVM; `@JsonFormat` без зоны печатает локальное время →
  на окружениях с JVM в том же поясе (`TZ=UTC` в контейнере) разницы нет — проверить `TZ` в деплое; иначе сравнить ответы
  старой и новой версии на одной БД с `-Duser.timezone=<пояс окружения>`.
  [Hibernate 6.6, MySQL] `hibernate.jdbc.time_zone` не задан → `ZonedDateTime` пишется в БД в UTC (у Hibernate 5 — по
  часам пояса JVM), читается с зоной `Z`; тесты «записал — прочитал» зелёные, а новые строки сдвинуты против старых →
  `hibernate.timezone.default_storage=NORMALIZE` (как Hibernate 5); проверка — IT читает сырое значение колонки
  (`DATE_FORMAT`) и сверяет с часами пояса JVM, прогнать на старой и новой версии. (×2, 02.12.2026)
- **SPR.TRAP.5** [springdoc 2.10, Spring Boot 3.5; нет: springdoc 1.5] После перехода на Boot 3 в `dependency:list`
  появился `hibernate-validator`, хотя в `pom.xml` валидации нет; тесты зелёные →
  `springdoc-openapi-starter-common` тянет `spring-boot-starter-validation`: `@Valid` и `@NotNull` на DTO и сущностях
  начнут проверяться (400 на запросы, которые проходили), а раньше провайдера не было → исключить
  `spring-boot-starter-validation` из springdoc, если проверку не включаем сознательно; до миграции — `dependency:list`
  (`hibernate-validator` был?). (×1, 02.12.2026)
- **SPR.TRAP.6** [Spring Data JPA 3.5; нет: Spring Data JPA 2.3] После перехода на Boot 3 запрос по несуществующему id
  — 500 (`EntityNotFoundException: Unable to find … with id`, или ошибка маппера на прокси) вместо `null`; по
  существующему работает, тесты зелёные → свой метод `X getById(Long id)` в репозитории: с Spring Data JPA 2.5 такой
  же есть в `SimpleJpaRepository` (= `getReferenceById`, ленивая ссылка без запроса), Spring Data берёт его вместо
  derived-запроса → метод убрать, звать `findById(id).orElse(null)`; до сдачи миграции — `grep` `getById` / `getOne`
  в репозиториях. (×1, 16.12.2026)
- **SPR.TRAP.7** [Spring Data JPA 3.5; нет: Spring Data JPA 3.2] Нативный запрос с `Page` падает `No argument for named
  parameter ':dateRangeselect'`, но только когда страница полная или не первая (иначе count не вызывается); тесты
  зелёные → таблица в обратных кавычках (``FROM `ORDER` ``) и параметр на `…From` перед `AND`: регулярка Spring Data
  принимает `From AND` в имени параметра за `FROM` и вставляет туда `select count(…)` → явный `countQuery`
  (`COUNT(DISTINCT a.<id>)`, если в запросе `DISTINCT`); до сдачи миграции — `grep` `nativeQuery` + `Page<` без
  `countQuery` и тест на вторую страницу. (×1, 16.12.2026)
