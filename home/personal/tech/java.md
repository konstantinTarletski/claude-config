# JAVA — Java и библиотеки (Jackson, MapStruct, ModelMapper, Drools, JUnit, Testcontainers)

Сборка — `tech/gradle.md`; OpenAPI — `tech/api.md`; Spring (Boot, Data JPA, Hibernate, OpenFeign, springdoc) —
`tech/spring.md`, туда же перенесены `JAVA.TRAP.8`, `11`, `12`, `14`, `15` (→ `SPR.TRAP.1–5`).

- **JAVA.SETUP.1** Версия Java → из проекта: `sourceCompatibility` / `toolchain`, `pom.xml`, образ в `Dockerfile`; версия
  Gradle-wrapper (старый Gradle на новой Java не стартует).
- **JAVA.SETUP.2** JDK в WSL → sdkman: `sdk install java <ver>` / `sdk use java <ver>`, дистрибутив как у команды
  (`-amzn`, `-tem`); нет нужной — поставить и сказать. Windows-JDK через `cmd.exe` (`GRADL.TRAP.1`) — только временно,
  сказав, чего не хватает.
- **JAVA.SETUP.3** Закрепить версию → `.sdkmanrc` (`sdk env init`), автопереключение `sdkman_auto_env=true`; нет в
  проекте → скрыть через `.git/info/exclude`.
- **JAVA.SETUP.4** [sdkman] Первая установленная версия становится `current` (даже с «n» на «set as default?») → во
  всех шеллах другая `java`. Вернуть системную: `sdk install java 25-system /usr/lib/jvm/<jdk>` → `sdk default java
  25-system`.
- **JAVA.RULE.1** [MapStruct] Явный `@Mapping` → только для разных имён или вложенных (`a.b`). «Поле не выставляется» —
  обманка: MapStruct пишет fluent-методом (`target.id( … )`, не `setId`), а warning `Unmapped target property` прячет
  `gradle -q`. Проверять в `build/generated/**/XxxMapperImpl.java` по имени поля; тест — `new XxxMapperImpl()`.
- **JAVA.RULE.2** [MapStruct, OpenAPI] Имя в API отличается от сущности регистром или суффиксом → не `@Mapping`, а
  назвать поле в OpenAPI как в сущности + заготовка правки wiki аналитику.
- **JAVA.RULE.3** [MapStruct] Общий кусок маппинга для нескольких мапперов → `interface` с `@Named default`-методом,
  мапперы наследуют, `qualifiedByName`; `uses` — только для настоящих бинов. Строки — `StringUtils.isNotBlank`. Тест —
  `new XxxMapper() {}`.
- **JAVA.RULE.4** [MapStruct] Копирование полей → методом маппинга (`Target toX(A a, B b)` + `@Mapping` для разных
  имён), не руками; руками — только то, чего MapStruct не выражает (`null`, выбор ветки), коротко. Потом — проверить в
  `*MapperImpl`, откуда какое поле.
- **JAVA.TRAP.1** [Jackson 3] Поля родителя (`id`, `version`) у наследника молча `null` (модели openapi-generator с
  `allOf` → `extends`) → Jackson 3 иначе читает аннотации на полях родителя → такие модели читать Jackson 2
  `ObjectMapper`'ом.
- **JAVA.TRAP.4** [JUnit 5 parallel, Logback] Тест логов через `ListAppender` на общем логгере «иногда» падает в полном
  прогоне → классы идут параллельно, в логгер пишут другие → фильтровать события по текущему потоку. Перехват пустой →
  [Spring Boot] параллельный тест со Spring-контекстом делает `LoggerContext.reset()` и снимает appender'ы → такой тест
  с `@Isolated`.
- **JAVA.TRAP.6** [MapStruct] `@Mapping(target = "x.y")` → у `x` остальные поля пустые, при пустых источниках `{}`
  вместо `null` → вложенные `@Mapping` отключают автомаппинг `x` → для `x` свой метод маппинга, `null` — `default`-
  обёрткой.
- **JAVA.TRAP.7** [Testcontainers 1.20, Docker Engine 29, Windows] IT падают «Could not find a valid Docker
  environment», хотя `docker info` работает; в логе `NpipeSocketClientProviderStrategy … BadRequestException (Status
  400)` с пустым JSON → docker-java шлёт старую версию API, ниже `MinAPIVersion` движка (`docker version`) → запуск
  с `-Dapi.version=1.44` (Maven передаёт в failsafe), проект не менять; насовсем — Testcontainers новее (решает
  команда). (×1, 20.11.2026)
- **JAVA.TRAP.9** [JDK 25, Maven] Компиляция — сотни `cannot find symbol` на `log`, геттерах, билдерах, код верный →
  javac новых JDK не запускает annotation processors с classpath (Lombok не работает) → в `maven-compiler-plugin`
  `annotationProcessorPaths` с Lombok (или `<proc>full</proc>`). (×1, 23.11.2026)
  [JDK 21] тот же симптом — каскад от других ошибок (нет пакета, неоднозначный импорт): javac не дошёл до Lombok →
  чинить первые ошибки не про `symbol`, процессоры не трогать.
- **JAVA.TRAP.10** [Drools 7.73, JDK 21; нет: JDK 11] `KieBuilder.buildAll()` падает `ClassNotFoundException:
  java.lang.Compiler` из `org.mvel2…AbstractParser` → `mvel2` 2.4.x (в Drools 7, и в 7.74.1 — 2.4.15) обращается к
  классу, удалённому в JDK 21 → `org.mvel:mvel2` 2.5.2.Final в `dependencyManagement`, Drools 8 не нужен; проверка —
  собрать все DRL и сравнить срабатывание правил с эталоном до перехода. (×1, 24.11.2026)
- **JAVA.TRAP.13** [ModelMapper 3.2; нет: Orika 1.5] После замены Orika на ModelMapper `map(entity, SameClass.class)`
  («скопировать и поменять поле») молча возвращает тот же объект, а не копию; тесты зелёные → для одинаковых или
  совместимых типов ModelMapper без `TypeMap` отдаёт исходный экземпляр → `createTypeMap(X.class, X.class)` для
  каждого такого класса (тогда создаётся новый объект); не `setDeepCopyEnabled` — глубокое копирование ломает поля без
  сеттеров. До сдачи — `grep` вызовов `map(` с тем же классом и снимок вывода маппера до/после. (×1, 27.11.2026)
- **JAVA.TRAP.16** [Testcontainers 1.21, Spock 2.4, Spring Boot 3.5] IT с базой падают `Communications link failure`
  (`Could not open JPA EntityManager`) только в CI или только при другом порядке классов, по одному — зелёные → общие
  `static` контейнеры базового класса останавливаются в `cleanupSpec`, следующий класс поднимает их на новом порту, а
  закешированный Spring-контекст держит старый URL → контейнеры не останавливать (`start()` у запущенного ничего не
  делает, в конце убирает Ryuk); проверка — `-Dfailsafe.runOrder=reversealphabetical` и `alphabetical`. (×1,
  02.12.2026)
- **JAVA.TRAP.17** [Thymeleaf 3.1.5, OGNL 3.4; нет: Thymeleaf 3.1.7] CVE-отчёт просит `ognl` ≥ 3.4.x; подняли — сборка,
  старт и тесты зелёные, а первый рендер шаблона падает `NoSuchMethodError: ognl.OgnlContext.<init>` (это `Error`, мимо
  `catch (Exception)`) → Thymeleaf до 3.1.5 собран под OGNL 3.3, в 3.4 другие сигнатуры → поднимать вместе с
  Thymeleaf ≥ 3.1.6 (`thymeleaf` и `thymeleaf-spring6` в `dependencyManagement`), `ognl` — версия из его pom; проверка
  — тест рендера через `TemplateEngine` с выражениями из реальных шаблонов. (×1, 16.12.2026)
