# TLS — TLS и сертификаты

- **TLS.TRAP.1** Чужой сервис (шлюз, интеграция) отвечает `PKIX path building failed`, «раньше работало» → это ошибка
  TLS внутри того сервиса: в его truststore нет сертификата того, к кому он ходит дальше → не чинить у себя, передать
  сопровождающим (адрес и ошибка); проверить, не маскирует ли наше приложение это под бизнес-ошибку.
- **TLS.TRAP.2** [Java 17, Windows] Своё приложение локально → `PKIX path building failed` к внутреннему `https`-хосту
  фирмы, браузер и `curl` открывают → сертификат внутреннего CA: в хранилище Windows он есть, в `cacerts` JDK нет →
  VM option `-Djavax.net.ssl.trustStoreType=Windows-ROOT` (в конфигурации запуска IDE), JDK и код не трогать. Свой
  CA или нет — `openssl s_client -connect <host>:443 -showcerts` (издатель) и `Cert:\LocalMachine\Root`. (×1, 03.11.2026)
