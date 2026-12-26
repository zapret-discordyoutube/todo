---
date: 2026-12-26
tags:
  - xray
  - xray-core
  - changelog
  - миграция
  - xhttp
  - vless
aliases:
  - Что нового в Xray-core 26.12.22
  - Xray 26.12.22 изменения
  - Xray-core 26.12.22 что сломалось
  - Xray не запускается после обновления vnext
  - settings.vnext has been removed
  - The legacy mux setting is ignored
  - Стоит ли обновлять Xray до 26.12.22
  - Xray DNS не работает после обновления
description: "Xray-core 26.12.22: что сломает старый конфиг, ошибка с DNS, XHTTP под Chrome, защита сервера, новый Mux, firewall, TURN и порядок обновления."
image: xray-core/attachments/xray-26-12-22-cover.jpg
---

> [!mirror] Резервное зеркало
> Актуальная версия этой страницы — на основной вики: [nadllqvkhj.zapret.moe/xray-core/changes-26-12-22](https://nadllqvkhj.zapret.moe/xray-core/changes-26-12-22)

# 🆕 Что нового в Xray-core 26.12.22: что сломается, что починили и как обновиться

![[xray-26-12-22-cover.jpg]]

> [!info] О чём заметка
> [Xray-core](https://github.com/XTLS/Xray-core) — программа, на которой работает большинство серверов и приложений с VLESS и REALITY. 22 декабря 2026 года вышла стабильная версия 26.12.22. Здесь она сравнивается с предыдущей стабильной, 26.11.9 от 9 ноября: что перестанет работать после обновления, что изменится молча, что исправили и что добавили. Предыдущий выпуск разобран в статье [[xray-core/changes-26-11-9|Что нового в Xray-core 26.11.9]].

> [!warning] Откуда взяты данные
> В [официальных заметках к релизу](https://github.com/XTLS/Xray-core/releases/tag/v26.12.22) нет списка изменений: только спонсоры и адреса для пожертвований. Поэтому список восстановлен по всем 97 коммитам между двумя версиями и по коду. Обе версии собраны из исходников и запущены рядом; то, что касается конфигов, ошибок и совместимости, проверено запуском, если не сказано иначе. Пометка **«по коду»** значит, что изменение прочитано в исходниках, но не запускалось; **«по словам автора»** — что цифру назвал автор изменения. Не проверялись Windows, macOS, Android, настоящие Google Drive и Cloudflare.

## Коротко

- **Обновляться стоит, особенно если сервер принимает XHTTP.** В 26.11.9 посторонний мог уронить такой сервер целиком, не зная ни UUID, ни ключа. В 26.12.22 это исправлено.
- **Но сначала проверьте конфиг.** Старая запись сервера через `vnext` или `servers` теперь не «устарела», а запрещена: Xray с ней не запустится.
- **В самой 26.12.22 есть опасная ошибка с DNS.** Если в конфиге есть блок `dns`, но в нём не указан ни один сервер, правила маршрутизации по IP-адресам перестают срабатывать для сайтов. Лечится одной строкой: `"servers": ["localhost"]`.
- **Mux переехал.** Старый блок `mux` не действует. У VLESS и VMess он теперь внутри `settings`, а у Trojan и Shadowsocks его больше нет совсем, и клиенты с включённым Mux отвалятся после обновления сервера.
- **XHTTP стал заметно больше похож на браузер.** Клиент говорит по HTTP/2 как Chrome, а при скачивании 20 МБ отправляет 12 записей вместо 2445. Достаточно обновить клиент.
- **XHTTP вместе с Vision по-прежнему работает только с шифрованием VLESS.** В этой версии ничего не поменялось, но спорят об этом часто, поэтому ниже есть отдельный раздел.
- **Старые и новые версии понимают друг друга** почти везде. Исключения — маски XMC, транспорт XDRIVE и Mux у Trojan и Shadowsocks.

![[xray-26-12-22-config-before-after.png]]

## Прежде чем обновлять: проверьте шесть вещей

Обновление ядра — это замена одного файла, а вот старый конфиг может с ним не подружиться. Встроенная проверка `xray run -test -c config.json` поймает только первую проблему из списка: про остальные она скажет `Configuration OK`, и узнаете вы о них уже в работе.

| Что проверить | Что будет, если пропустить | Что сделать |
|---|---|---|
| В исходящих есть `vnext` или `servers` | Xray не запустится | Перенести поля прямо в `settings` |
| Блок `dns` есть, а `servers` в нём нет | Сайты могут не открываться, а запреты по IP перестанут действовать | Добавить `"servers": ["localhost"]` или убрать блок |
| У клиентов Trojan или Shadowsocks включён Mux | После обновления сервера у них ничего не откроется | Выключить Mux у клиентов до обновления сервера |
| Блок `mux` у VLESS или VMess | Mux молча выключится, в журнале будет предупреждение | Перенести в `settings.multiplex` |
| Панель или бот управляет ядром через API | Часть входов и выходов перестанет добавляться | Обновить панель вместе с ядром |
| Используются маска XMC или транспорт XDRIVE | Старый клиент не подключится к новому серверу | Обновить обе стороны одновременно |

> [!tip] Порядок, который меньше всего ломает
> Сначала выключите Mux у клиентов Trojan и Shadowsocks. Затем перепишите `vnext` и `servers` и допишите `servers` в `dns`: такой конфиг работает и на 26.11.9, поэтому сделать это можно заранее. Потом обновите один сервер и посмотрите журнал. Если всё хорошо, обновляйте остальные серверы, а за ними клиенты. И только после этого переименовывайте `finalRules` в `firewall` — почему именно в таком порядке, сказано ниже.

## Что ломается

### Старая запись сервера: vnext и servers

В конфиге клиента описан сервер, к которому он подключается. Раньше это описание было вложенным: внутри `settings` лежал список `vnext` (у VLESS и VMess) или `servers` (у Trojan, Shadowsocks, SOCKS и HTTP), а в нём — адрес, порт и пользователи. С сентября 2025 года можно писать проще, сразу в `settings` ([PR #5124](https://github.com/XTLS/Xray-core/pull/5124)). Версия 26.11.9 понимала обе записи и ни о чём не предупреждала. Версия 26.12.22 вложенную не принимает и останавливается при запуске ([PR #7505](https://github.com/XTLS/Xray-core/pull/7505), [PR #7599](https://github.com/XTLS/Xray-core/pull/7599)):

```text
The feature VLESS outbound "settings.vnext" has been removed and migrated to flat "settings"
("address", "port", ... directly in "settings").
```

Так было:

```json
{
  "protocol": "vless",
  "settings": {
    "vnext": [{
      "address": "203.0.113.10", "port": 443,
      "users": [{ "id": "<UUID>", "encryption": "none", "flow": "xtls-rprx-vision" }]
    }]
  }
}
```

Так нужно:

```json
{
  "protocol": "vless",
  "settings": {
    "address": "203.0.113.10", "port": 443,
    "id": "<UUID>", "encryption": "none", "flow": "xtls-rprx-vision"
  }
}
```

Для остальных протоколов поля в `settings` такие (проверено на обеих версиях):

| Протокол | Поля |
|---|---|
| `vmess` | `address`, `port`, `id`, `security` |
| `trojan` | `address`, `port`, `password` |
| `shadowsocks` | `address`, `port`, `method`, `password` |
| `socks`, `http` | `address`, `port`, `user`, `pass` |

Три тонкости. Ошибкой считается само присутствие старого ключа: даже пустой `"vnext": []` рядом с правильной записью не даст запуститься. Один исходящий теперь описывает ровно один сервер; если серверов несколько, заведите несколько исходящих и балансировщик ([[xray/routing|маршрутизация в Xray]]). И на сервере ничего менять не надо: списки `clients` и `users` у входящих остались.

Касается это не только тех, кто пишет конфиги руками. Если приложение, панель или бот сами составляют JSON для Xray, им тоже нужно обновление.

### Mux: новое место, а у Trojan и Shadowsocks его больше нет

**Mux** (полное имя Mux.Cool) складывает несколько подключений приложений в одно соединение с сервером. Его включают, чтобы соединений было меньше. Не путайте его с XMUX: это настройка транспорта XHTTP, и она не менялась.

Раньше блок `mux` стоял рядом с `protocol` и работал с любым протоколом. Теперь он — часть протоколов VLESS и VMess и лежит внутри их `settings` ([PR #7364](https://github.com/XTLS/Xray-core/pull/7364), [PR #4231](https://github.com/XTLS/Xray-core/pull/4231)). Старый блок ядро не читает и пишет в журнал:

```text
The legacy "mux" setting is ignored. To enable Multiplex for VLESS or VMess outbounds, use "settings.multiplex".
```

Подключение при этом работает, просто каждое приложение снова открывает своё соединение. Вот как перенести настройки:

| Было: `mux` рядом с `protocol` | Стало: `settings.multiplex` | По умолчанию |
|---|---|---|
| `enabled` | нет такого поля | Включается, когда число больше нуля |
| `concurrency` | `maxInnerConns` — сколько подключений одновременно класть в одно соединение | 0, то есть выключено |
| `xudpConcurrency` | `xudpMaxInnerConns` — то же отдельно для UDP | 0 |
| `xudpProxyUDP443` | `xudpProxyUDP443` | `reject` |
| — | `maxReuseTimes` и `xudpMaxReuseTimes` — сколько подключений соединение обслужит за всю жизнь | 1024 |

```json
{
  "protocol": "vless",
  "settings": {
    "address": "203.0.113.10", "port": 443, "id": "<UUID>", "encryption": "none",
    "multiplex": { "maxInnerConns": 8 }
  }
}
```

**Старые имена внутри нового блока не работают, и об этом никто не скажет.** Конфиг с `"multiplex": {"concurrency": 8}` проходит проверку, но Mux остаётся выключенным. Отрицательные числа, которыми раньше Mux отключали, теперь вызывают ошибку: просто не пишите это поле.

**Число снова значит то, что написано.** В 26.11.9 любое значение от 0 до 128 молча превращалось в 128, поэтому «8» на деле означало «до 128 подключений в одном соединении». Теперь восемь — это восемь ([PR #7375](https://github.com/XTLS/Xray-core/pull/7375)).

> [!danger] Trojan и Shadowsocks: сначала клиенты, потом сервер
> Убрали не только настройку на клиенте. Сервер 26.12.22 перестал понимать Mux от клиентов Trojan и Shadowsocks: на стенде у старого клиента с включённым Mux не прошёл ни один запрос из двенадцати. В описании изменения этого нет. Если вы держите такой сервер, сначала попросите всех выключить Mux: это работает и со старым сервером, — и только потом обновляйте.

**С Vision включайте Mux только для UDP.** От пользователя с `flow: xtls-rprx-vision` сервер принимает внутри Mux лишь UDP, а обычные подключения рвёт с сообщением `unexpected network TCP`. Так было и раньше. Правильная запись — `"multiplex": {"xudpMaxInnerConns": 16}`, без `maxInnerConns`.

**Через XHTTP Mux теперь проходит, но смысла в нём мало.** С декабря 2024 года сервер такие соединения обрывал, теперь пропускает, а клиент предупреждает: `ATTENTION: Using VLESS Multiplex over XHTTP XMUX` ([коммит 35805f93](https://github.com/XTLS/Xray-core/commit/35805f93)). У XHTTP есть собственный XMUX, который делает то же самое. Со старым сервером связка не работает.

### Ошибка с DNS: правила по IP перестают действовать

Это не задуманное изменение, а ошибка самой версии 26.12.22 ([issue #7739](https://github.com/XTLS/Xray-core/issues/7739)). На 26 декабря исправление предложено, но не выпущено ([PR #7752](https://github.com/XTLS/Xray-core/pull/7752)).

Что происходит. В Xray есть встроенный DNS: он нужен, когда правило маршрутизации говорит об IP-адресах, а программа просит сайт по имени. Чтобы понять, подходит ли сайт под правило, ядро должно узнать его адрес. Если в конфиге есть блок `dns`, но серверы в нём не перечислены (блок пустой, или в нём только `queryStrategy`, или только `hosts`), ядро должно спрашивать систему. В 26.12.22 такой запрос обрывается мгновенно: по ошибке ему отведено ноль секунд.

Чем это заканчивается:

- правило по IP не срабатывает, и трафик идёт дальше, как будто правила нет. На стенде запрос, который 26.11.9 блокировала по адресу, в 26.12.22 спокойно ушёл наружу. То же случится с правилами `geoip` и с запретом на частные адреса;
- если исходящий обязан использовать только IPv4 (`ForceIPv4`), сайты не открываются;
- при мягкой настройке (`UseIPv4v6`) адрес выбирает система. Поэтому пользователи и заметили, что после обновления трафик «сам перешёл на IPv6» ([#7741](https://github.com/XTLS/Xray-core/issues/7741)).

В журнале обычного уровня про это ничего нет. Лечение — назвать сервер явно, остальные настройки блока сохраняются:

```json
{ "dns": { "servers": ["localhost"], "queryStrategy": "UseIPv4" } }
```

Если блока `dns` в конфиге нет вообще или серверы в нём указаны, вас это не касается. Обе проверки сделаны на стенде.

### Панели и боты: API

Программы, которые управляют ядром на ходу через API, разговаривают с ним на внутреннем языке, и пара слов в нём изменилась: тип транспорта `tcp.Config` стал `raw.Config`, а `blackhole.Config` исчез ([PR #7612](https://github.com/XTLS/Xray-core/pull/7612), [PR #7281](https://github.com/XTLS/Xray-core/pull/7281)). Старая панель с новым ядром сможет добавить обычный вход VLESS, но споткнётся на входе с явными `rawSettings` и на исходящем `blackhole`. Обновляйте панель и ядро вместе. Если у вас просто файл с настройками, ничего делать не нужно.

Тем, кто встраивает Xray в свою программу на Go: пакет `features` удалён, сторонний код с ним не соберётся (по коду).

### XMC и XDRIVE: обновлять обе стороны сразу

**XMC** — маска, под которой соединение выглядит как игра на сервере Minecraft. Её переписали почти целиком, чтобы она походила на настоящий сервер версии 26.3 ([PR #7402](https://github.com/XTLS/Xray-core/pull/7402), [PR #7456](https://github.com/XTLS/Xray-core/pull/7456), [PR #7593](https://github.com/XTLS/Xray-core/pull/7593)). Старый клиент с новым сервером не соединяется, новый со старым — тоже, хотя сам конфиг менять не нужно. Заодно исправлена странная ошибка: с паролями некоторых длин маска не работала. На стенде 26.11.9 не подключилась с паролем в 36 символов, а это длина обычного UUID; 26.12.22 подключается.

**XDRIVE** — транспорт, который передаёт данные через облачное хранилище. Формат обмена поменялся ([PR #7548](https://github.com/XTLS/Xray-core/pull/7548)). Для Google Drive и шаблонного хранилища обновлять нужно обе стороны; локальная папка работает и вперемешку. Mux для XDRIVE теперь включается сам.

## XHTTP: больше похож на браузер

[[xray-core/xhttp|XHTTP]] прячет трафик внутри обычных запросов HTTP. Снаружи это соединение TLS, и приветствие у него давно подделано под Chrome. А вот дальше программа вела себя по-своему, и по этому поведению её можно было узнать. В 26.12.22 больше всего работы вложили именно сюда.

### Клиент перестал отвечать на каждый кусочек

Когда браузер качает файл, он время от времени сообщает серверу: «место есть, присылай ещё». Chrome делает это редко, когда израсходует половину запаса. Библиотека Go, на которой был построен XHTTP, — почти после каждой порции в 8 КБ. Содержимое зашифровано, но размеры видны, и получался узнаваемый рисунок: одна большая запись вниз, одна крошечная вверх, и так тысячи раз.

![[xray-26-12-22-xhttp-acks.png]]

Теперь у ядра своя библиотека HTTP/2, которая ведёт себя как Chromium ([PR #7613](https://github.com/XTLS/Xray-core/pull/7613), [PR #7674](https://github.com/XTLS/Xray-core/pull/7674)). На стенде при скачивании 20 МБ число записей от клиента упало с 2445 до 12. Для этого достаточно обновить **клиент**, сервер может быть старым.

### Внутри HTTP/2 — тоже Chrome

Ещё одна примета видна тому, кто снимает шифрование TLS: сети доставки (CDN) вроде Cloudflare или чужому прокси. В начале соединения HTTP/2 стороны обмениваются настройками, и у каждой программы их набор свой, как почерк. Раньше почерк был от Go, теперь — от Chrome 159, вместе с порядком заголовков и приоритетами:

| | Настройки HTTP/2 в начале соединения |
|---|---|
| Клиент 26.11.9 | `2:0;4:4194304;5:1048576;6:10485760`, порядок заголовков каждый раз случайный |
| Клиент 26.12.22 | `1:65536;2:0;4:6291456;6:262144`, порядок постоянный |
| Chrome (опубликованный профиль) | `1:65536;2:0;4:6291456;6:262144` |

Так теперь при любом значении `fingerprint`. Поэтому с `firefox` приветствие TLS будет от Firefox, а HTTP/2 — от Chrome; меньше всего расхождений со значением по умолчанию, `chrome`. Тот же механизм используют и другие запросы ядра: к серверам DNS по HTTPS, к Google Drive, за списками geoip.

Версия браузера в заголовке `User-Agent` тоже догнала календарь: Chrome и Firefox с сентября обновляются раз в две недели, и старая формула отставала. Теперь это Chrome 156–159 ([PR #7725](https://github.com/XTLS/Xray-core/pull/7725)). Число выбирается при запуске, поэтому долго работающий клиент иногда полезно перезапускать.

### Что осталось заметным

- **Сервер не изменился.** Данные вниз по-прежнему идут записями по 8218 байт, ответы на проверочные запросы те же.
- **Отправка в режимах `stream-one` и `stream-up`** — тоже по 8218 байт. В `packet-up` записи полные, как у браузера.
- **Рукопожатие сайта внутри туннеля** видно по размеру, если не включены шифрование VLESS и Vision.

Подробный разбор всех примет с настройками — в статье [[xray-core/xhttp-detection|Как распознают XHTTP]].

### Скорость и память

Процессору стало легче. Скачивание 500 МБ по HTTPS через XHTTP + REALITY на одной машине: клиент 0,78 с вместо 0,99, сервер 0,85 с вместо 1,29. По словам участника разработки, при 128 одновременных отправках клиент занимает 44 МБ памяти вместо 120 ([PR #7613](https://github.com/XTLS/Xray-core/pull/7613)).

Есть и обратная сторона. Редкие подтверждения означают, что в пути одновременно меньше данных. На очень быстром и далёком канале (1 Гбит/с, задержка 150 мс) восемь загрузок в одном соединении шли на 577 Мбит/с вместо примерно 950, по словам автора изменения ([PR #7674](https://github.com/XTLS/Xray-core/pull/7674)). На канале 80 Мбит/с с задержкой 164 мс разницы нет: обе версии качали на 9–10 МБ/с (проверено между двумя серверами в разных дата-центрах).

> [!warning] Осторожно с h2Params
> Это поле в `xhttpSettings` раньше читал только сервер, а клиент пропускал. Теперь читает и клиент. Забытая в нём ошибка не даст подключиться, а параметр `MaxReceiveBufferPerConnection` возвращает те самые частые подтверждения: 3667 записей вместо 17 на 30 МБ. На клиенте это поле лучше не задавать.

### Мелочи, которые чинят подключение

- **Сервер, который говорит только на HTTP/1.1.** Раньше XHTTP с ним не соединялся, теперь договаривается сам ([PR #7613](https://github.com/XTLS/Xray-core/pull/7613)).
- **`"alpn": ["http/1.1"]` на клиенте с отпечатком Chrome** больше не ломает подключение. Но и HTTP/1.1 не включает: приветствие всё равно предлагает HTTP/2, и сервер выберет его.
- **Зависший сервер.** Если он принял соединение и молчит, клиент XHTTP поверх TLS сдаётся через 10 секунд, а RAW и WebSocket — через 30. Раньше ожидание не ограничивалось ([PR #7661](https://github.com/XTLS/Xray-core/pull/7661)).
- **`stream-up`.** Сервер теперь отвечает на запрос отправки не сразу, а через первый интервал `scStreamUpServerSecs`, по умолчанию 20–80 секунд. Клиентам Xray это не мешает. Если после обновления такой режим стал рваться через CDN, попробуйте уменьшить интервал ([PR #7470](https://github.com/XTLS/Xray-core/pull/7470); через CDN не проверялось).

## XHTTP и Vision: что изменилось

Ничего, и это тоже ответ на частый вопрос. **Vision** — режим VLESS, который прячет «матрёшку», то есть рукопожатие сайта внутри туннеля. Про него говорят то «с XHTTP несовместим», то «у меня работает». Верно и то и другое, смотря включено ли **шифрование VLESS** — собственное шифрование протокола, отдельное от TLS и REALITY.

| Связка | 26.11.9 и 26.12.22 |
|---|---|
| XHTTP + Vision без шифрования VLESS | ❌ `XTLS only supports TLS and REALITY directly for now.` |
| XHTTP + Vision + шифрование VLESS, с любым XMUX | ✅ |

Поднять сервер «XHTTP + XMUX + Vision без лишнего слоя шифрования» нельзя: такое сочетание ядро не принимает, и предложение снять запрет разработчики отклонили ([PR #6629](https://github.com/XTLS/Xray-core/pull/6629)). Но и слой не совсем лишний. Когда сайт сам шифрует данные современным TLS 1.3, Vision отключает шифрование VLESS сразу после рукопожатия. На стенде процессор тратил на такую связку столько же, сколько на XHTTP вовсе без шифрования VLESS:

![[xray-26-12-22-vision-cpu.png]]

Платите вы одним лишним обменом с сервером при первом подключении: при задержке 164 мс это плюс 0,15 с. Автор VLESS сам советует эту тройку, «VLESS Encryption + XTLS Vision + XHTTP XMUX» ([PR #5067](https://github.com/XTLS/Xray-core/pull/5067)). Полный разбор с замерами и готовой настройкой — в статье [[xray-core/xhttp-detection#Совместимы ли XHTTP, XMUX и Vision|Как распознают XHTTP]].

Сам Vision стал надёжнее. Чтобы переключиться на прямую передачу, ему нужно попасть на границу записи TLS, а старый код искал её только внутри одной порции данных. Если порции всё время резали записи посередине, переключения не случалось, и двойное шифрование тянулось до конца загрузки. Теперь граница отслеживается между порциями ([PR #7452](https://github.com/XTLS/Xray-core/pull/7452)). В проверке на настоящем сайте, по словам участника обсуждения, переключение раньше срабатывало в 4 загрузках из 20, а теперь во всех 20. Выигрывает та сторона, которая отправляет: для скачивания обновите сервер, для отправки — клиент.

## Безопасность

- **XHTTP-сервер больше нельзя уронить снаружи.** Если на одну сессию приходило несколько одновременных запросов на получение, Xray 26.11.9 мог аварийно завершиться. Сессия привязывается до проверки UUID, поэтому секрет для этого не требовался. Теперь второй запрос получает ответ `403` ([PR #7579](https://github.com/XTLS/Xray-core/pull/7579), [#7578](https://github.com/XTLS/Xray-core/issues/7578)). С REALITY до этого места доходит только тот, у кого есть ключ, а сервер с обычным TLS или за CDN был открыт любому, кто узнал путь. На стенде старая версия упала меньше чем за секунду, новая выдержала.
- **Приметы TLS.** Клиент с отпечатком браузера больше не «прощается» при закрытии: Chrome этого не делает. Кроме того, у клиента и у REALITY с обеих сторон пропала «лесенка» из записей растущего размера в начале передачи ([PR #7661](https://github.com/XTLS/Xray-core/pull/7661)).
- **`fingerprint: "random"`** теперь выбирает только из отпечатков с постквантовым ключом. Раньше в наборе было 7 вариантов из 12, которые сервер REALITY новых версий отвергает, и после части запусков клиент не подключался ([PR #7432](https://github.com/XTLS/Xray-core/pull/7432)).
- **Аварии из-за больших пакетов и пустых данных** закрыты в Shadowsocks, Hysteria, mKCP и gRPC ([PR #7600](https://github.com/XTLS/Xray-core/pull/7600), [PR #7591](https://github.com/XTLS/Xray-core/pull/7591), [PR #7727](https://github.com/XTLS/Xray-core/pull/7727), [PR #7449](https://github.com/XTLS/Xray-core/pull/7449); по коду).
- **Определение сайта по HTTP.** Строка `Host` в теле запроса могла подменить настоящий адрес и увести трафик по чужому правилу. Теперь ядро читает только заголовки ([PR #7609](https://github.com/XTLS/Xray-core/pull/7609)).
- **Утечка в TUN на Windows.** Служебные рассылки в локальную сеть могли открыть прямой поток, которым потом пользовалась другая программа в обход правил. Теперь такие пакеты отбрасываются ([PR #7618](https://github.com/XTLS/Xray-core/pull/7618); по коду). Побочный эффект: поиск устройств в домашней сети через туннель не пройдёт.

## Firewall вместо finalRules, а blackhole стал частью freedom

Исходящий **freedom** (он же `direct`) выпускает трафик в интернет напрямую. В нём можно перечислить, куда ходить нельзя: например, чтобы пользователь VPN не попал в локальную сеть сервера. Этот список назывался `finalRules`, а теперь называется `firewall` ([PR #7281](https://github.com/XTLS/Xray-core/pull/7281)). Старое имя работает, но с предупреждением, что скоро его удалят.

```json
{
  "protocol": "direct",
  "settings": {
    "firewall": [
      { "action": "allow", "network": "tcp", "ip": ["10.0.0.5/32"], "port": "443" },
      { "action": "block", "ip": ["10.0.0.0/8"], "logLevel": "warning" }
    ]
  }
}
```

Правила читаются сверху вниз, действует первое подходящее. Здесь важно не поспешить:

> [!danger] Не пишите firewall, пока стоит 26.11.9
> Старая версия не знает этого слова, но и не ругается: проверка проходит, а правила не действуют. То же случится, если вы переименуете поле, а потом откатитесь назад. И не держите оба списка сразу: 26.12.22 читает только `firewall`, даже пустой, а `finalRules` отбрасывает.

Отдельный исходящий **blackhole** («чёрная дыра», куда отправляют рекламу и запрещённое) тоже объявлен устаревшим: его заменяет freedom с правилом `block`. Старый пока работает. Если переписываете, добавьте `"delay": 0`: без него новый вариант держит соединение открытым 30–90 секунд, а blackhole закрывал сразу.

```json
{ "tag": "block", "protocol": "direct",
  "settings": { "firewall": [{ "action": "block", "delay": 0, "logLevel": "none" }] } }
```

Правило может и ответить: `"reply": {"type": "http"}` отдаёт страницу с кодом 403. Это полезно только для сайтов без шифрования. Настройка `proxyProtocol` из freedom переехала в маску `proxy-protocol`; старая запись пока действует.

## Что изменится молча

- **Удалённый пользователь отключается сразу.** Раньше команда на удаление запрещала только новые подключения, а начатая загрузка шла дальше. Теперь живые соединения рвутся примерно через секунду ([PR #7545](https://github.com/XTLS/Xray-core/pull/7545)). Если панель меняет настройки пользователя способом «удалить и добавить», у него на мгновение оборвётся связь.
- **Лимиты скорости в Hysteria заработали.** Параметры `brutalUp` и `brutalDown` на клиенте раньше не действовали, если сервер не объявил свои. Теперь действуют: на стенде загрузка с лимитом 40 Мбит/с шла на 39, а на старой версии — на 3882 ([PR #7356](https://github.com/XTLS/Xray-core/pull/7356)). Проверьте, что числа похожи на ваш настоящий канал, или уберите их.
- **Забытый адрес сервера больше не ошибка.** Если в исходящем VMess, Shadowsocks, SOCKS или HTTP не указан `address`, 26.12.22 скажет `Configuration OK` и будет стучаться на саму машину. Опечатку в имени поля теперь можно не заметить ([PR #7564](https://github.com/XTLS/Xray-core/pull/7564)).
- **`flow` у Trojan** раньше вызывал ошибку, теперь просто пропускается. Vision у Trojan от этого не появился.
- **QUIC при Vision.** Браузер, которому запретили UDP на порт 443, раньше создавал на каждую попытку новое соединение с сервером. Теперь клиент тихо отбрасывает такие пакеты и не нагружает сервер ([PR #7467](https://github.com/XTLS/Xray-core/pull/7467)).
- **Правила после `loopback`.** Трафик, прошедший через этот исходящий, теперь снова проверяется по правилам IP. Если вы им пользуетесь, перепроверьте маршруты ([PR #7425](https://github.com/XTLS/Xray-core/pull/7425)).
- **DNS отвечает ошибкой, а не молчит.** Если вышестоящий сервер не ответил, приложение получит `SERVFAIL` и не будет ждать ([PR #7639](https://github.com/XTLS/Xray-core/pull/7639)).
- **В журнале появились имена.** Для входов SOCKS и HTTP с паролем в журнал доступа пишется имя пользователя ([PR #7437](https://github.com/XTLS/Xray-core/pull/7437)). Имена внутренних модулей `transport/internet/tcp` сменились на `transport/internet/raw`: поправьте фильтры.
- **Переменная `XRAY_CONE_DISABLED` удалена** и молча пропускается ([PR #6110](https://github.com/XTLS/Xray-core/pull/6110)).
- **Старые компьютеры.** Официальные сборки для Windows и macOS теперь рассчитаны на процессоры поновее (уровень x86-64-v2, примерно с 2009 года). На совсем древней машине обычная сборка может не запуститься; сборки для Windows 7 это не затронуло ([PR #5824](https://github.com/XTLS/Xray-core/pull/5824); вывод по файлу сборки, не проверено).

## Новые возможности

### TURN: UDP через сервер для видеозвонков

Когда два человека звонят друг другу по видео, а напрямую соединиться не могут, трафик идёт через посредника — сервер **TURN**. Новая маска отправляет через такой сервер UDP-трафик Xray, и снаружи видно соединение с посредником, а не с вашим сервером ([PR #7532](https://github.com/XTLS/Xray-core/pull/7532)).

```json
{
  "streamSettings": {
    "finalmask": {
      "udp": [{
        "type": "turn",
        "settings": {
          "servers": [{ "server": "turn.example.com:3478", "username": "<имя>", "password": "<пароль>" }]
        }
      }]
    }
  }
}
```

Ограничений много. Маска работает только на клиенте и только для UDP: обычные подключения TCP пойдут мимо посредника, напрямую. Сервера TURN в комплекте нет, нужен свой или арендованный. Шифрования она не добавляет, и адрес назначения посредник видит. Если масок несколько, TURN ставьте **последней** в списке: в описании сказано «первой», но на деле с таким порядком ядро отвечает `incorrect index` (стенд).

### Остальное

- **DNS по UDP явным адресом.** В списке серверов можно писать `udp+local://1.1.1.1:53` (запрос идёт прямо с этой машины, мимо правил) и `udp://1.1.1.1` (по правилам). Обычный DNS не зашифрован, провайдер его видит. Версия 26.11.9 такие адреса принимает, но не работает с ними, поэтому сначала обновитесь ([PR #7420](https://github.com/XTLS/Xray-core/pull/7420)).
- **Свой алфавит в маске XDNS**, которая прячет трафик в запросы DNS. Нужен там, где режут имена, похожие на случайный набор букв; автор делал это для Ирана. Алфавит из 32 символов должен совпадать на обеих сторонах ([PR #7457](https://github.com/XTLS/Xray-core/pull/7457)).
- **Постоянный идентификатор адаптера TUN на Windows** — поле `guid`, чтобы другие программы узнавали адаптер после перезапуска ([PR #7460](https://github.com/XTLS/Xray-core/pull/7460)).
- **Больше видов обмена ключами в TLS на сервере**, в том числе `mlkem1024` ([PR #7583](https://github.com/XTLS/Xray-core/pull/7583)). Большинству это не нужно.

## Что починили

Эти исправления ничего не требуют, просто обновитесь.

- **Статистика при большой загрузке.** Счётчик трафика на Linux стоял на нуле, пока файл не скачается, и только потом прыгал. Теперь он растёт по ходу. Это важно панелям с лимитами ([PR #7637](https://github.com/XTLS/Xray-core/pull/7637)).
- **Шифрование VLESS после сна.** Телефон, долго лежавший в кармане, пытался войти по просроченному пропуску, и первый запрос срывался с ошибкой `new handshake needed` ([PR #7692](https://github.com/XTLS/Xray-core/pull/7692); по словам автора).
- **Зависшие загрузки.** Если сайт резко обрывал соединение, загрузка могла висеть до десяти минут, пока не истечёт время простоя. На стенде старая версия висела дольше 20 секунд, новая закончила через 2 ([PR #7649](https://github.com/XTLS/Xray-core/pull/7649)).
- **HTTPUpgrade и WebSocket с `?ed=`.** Первые байты могли потеряться, и подключение зависало ([PR #7511](https://github.com/XTLS/Xray-core/pull/7511), [PR #7535](https://github.com/XTLS/Xray-core/pull/7535)).
- **Правила по программам на Linux.** Часть приложений ядро не узнавало, и правило `process` их пропускало ([PR #7414](https://github.com/XTLS/Xray-core/pull/7414), [PR #7492](https://github.com/XTLS/Xray-core/pull/7492)).
- **Определение сайта при маленьких пакетах.** Если приветствие TLS приходило тремя-четырьмя кусками, ядро не видело имени сайта, и доменные правила не срабатывали ([PR #7544](https://github.com/XTLS/Xray-core/pull/7544)).
- **WARP через MASQUE.** Вместо одной попытки подключения теперь до пяти ([PR #7705](https://github.com/XTLS/Xray-core/pull/7705); по коду).
- **Shadowsocks 2022.** UDP-сессия создаётся только после проверки пакета и не зависит от одного соединения ([PR #7488](https://github.com/XTLS/Xray-core/pull/7488); по коду).
- **Утечки сокетов** при неудачных подключениях XHTTP по HTTP/3 и HTTPUpgrade ([PR #7413](https://github.com/XTLS/Xray-core/pull/7413), [PR #7395](https://github.com/XTLS/Xray-core/pull/7395); по коду).

## Совместимость старых и новых версий

Проверено запуском, если не сказано иначе. «Да» значит, что работают обе смешанные пары: старый клиент с новым сервером и новый клиент со старым.

| Что | Работает вперемешку? |
|---|---|
| VLESS + RAW + TLS + Vision; VLESS + RAW + REALITY | Да |
| VLESS + XHTTP + REALITY + шифрование VLESS + Vision | Да (между двумя серверами) |
| XHTTP + TLS, все три режима | Да |
| VLESS и VMess с Mux | Да |
| Mux через XHTTP | Только если сервер — 26.12.22 |
| Trojan и Shadowsocks без Mux | Да |
| Trojan и Shadowsocks с Mux на старом клиенте | С новым сервером — нет |
| Маска XMC | Нет |
| XDRIVE: локальная папка | Да |
| XDRIVE: шаблонное хранилище, Google Drive | Нет (Google Drive — по коду) |

## Частые сообщения после обновления

| Сообщение | Что значит и что делать |
|---|---|
| `"settings.vnext" has been removed`, `"settings.servers" has been removed` | Старая запись сервера; перенесите поля в `settings` |
| `The legacy "mux" setting is ignored` | Уберите блок `mux` или перенесите в `settings.multiplex` (только VLESS и VMess) |
| `This feature finalRules is deprecated` | Всё работает; когда все серверы на 26.12.22, переименуйте в `firewall` |
| `unexpected network TCP` на сервере | Mux вместе с Vision или Mux через XHTTP на старом сервере |
| `lookup v1.mux.cool: no such host` на сервере | Клиент Trojan или Shadowsocks со включённым Mux; выключите его |
| `XTLS only supports TLS and REALITY directly for now.` | Vision через XHTTP без шифрования VLESS |
| `failed to resolve ip for: …` | Возможно, блок `dns` без `servers`; добавьте `"servers": ["localhost"]` |
| `failed to parse HTTP2Config` | Ошибка в `h2Params`; на клиенте поле лучше убрать |

## Что не проверено

Настоящие Google Drive, S3, Cloudflare WARP и сервера TURN сторонних программ; работа на Windows, macOS, iOS и Android; поведение `stream-up` через CDN; размер кадров и признаки глазами настоящего оборудования ТСПУ. Скорость XHTTP и смешанные пары версий проверены по настоящей сети между двумя серверами, остальные опыты — на одной машине. Ошибка с DNS на 26 декабря открыта; когда выйдет исправление, эта часть статьи устареет первой.

## Стоит ли обновляться

**Серверу с XHTTP — да, и поскорее**, из-за возможности уронить его снаружи. **Клиенту с XHTTP — да**: он станет менее заметным. **Сервер с VLESS + RAW + REALITY + Vision** может не торопиться, но выиграет от исправлений Vision и честной статистики. **Сервер Trojan или Shadowsocks с Mux** обновляйте только после того, как Mux выключат клиенты. А если конфиг держится на правилах по IP, сначала проверьте блок `dns`.

Если приложение приносит ядро с собой, обновлять его вручную не надо: дождитесь новой версии приложения. Сам файл ядра берите только со [страницы релизов](https://github.com/XTLS/Xray-core/releases/tag/v26.12.22).

## Источники

- [Xray-core v26.12.22, страница релиза на GitHub](https://github.com/XTLS/Xray-core/releases/tag/v26.12.22)
- [Исходный код Xray-core](https://github.com/XTLS/Xray-core)
- [Issue #7739 — встроенный DNS без списка серверов сразу завершается ошибкой](https://github.com/XTLS/Xray-core/issues/7739)
- [Issue #7741 — после обновления трафик пошёл через IPv6](https://github.com/XTLS/Xray-core/issues/7741)
- [Issue #7578 — сервер XHTTP падает от повторного запроса](https://github.com/XTLS/Xray-core/issues/7578)
- [Коммит 35805f93 — Mux через XHTTP: предупреждение вместо запрета](https://github.com/XTLS/Xray-core/commit/35805f93)
- [PR #5124 — Outbound proxy config no need to be nested](https://github.com/XTLS/Xray-core/pull/5124)
- [PR #7505 — Remove legacy nested format in every proxy outbound](https://github.com/XTLS/Xray-core/pull/7505)
- [PR #7599 — Return a clear error for the removed nested vnext / servers](https://github.com/XTLS/Xray-core/pull/7599)
- [PR #7364 — VLESS Multiplex, Reverse Proxy: move code into VLESS](https://github.com/XTLS/Xray-core/pull/7364)
- [PR #4231 — VLESS Multiplex: maxInnerConns, maxReuseTimes](https://github.com/XTLS/Xray-core/pull/4231)
- [PR #7375 — Raise maxConcurrency to 128 only for XDRIVE](https://github.com/XTLS/Xray-core/pull/7375)
- [PR #7752 — Fix default local dns init (на рассмотрении)](https://github.com/XTLS/Xray-core/pull/7752)
- [PR #7612 — Refactor: Remove features folder](https://github.com/XTLS/Xray-core/pull/7612)
- [PR #7281 — Rename finalRules to firewall; reply; merge Blackhole; proxy-protocol](https://github.com/XTLS/Xray-core/pull/7281)
- [PR #7402 — XMC: native frame padding](https://github.com/XTLS/Xray-core/pull/7402)
- [PR #7456 — XMC: Vanilla 26.3 login](https://github.com/XTLS/Xray-core/pull/7456)
- [PR #7593 — XMC: Match vanilla servers in the login phase](https://github.com/XTLS/Xray-core/pull/7593)
- [PR #7548 — XDRIVE: Google Drive backend with selective acknowledgments](https://github.com/XTLS/Xray-core/pull/7548)
- [PR #7613 — XHTTP/2 client: custom common/http2 library](https://github.com/XTLS/Xray-core/pull/7613)
- [PR #7674 — common/http2: Chromium imitation](https://github.com/XTLS/Xray-core/pull/7674)
- [PR #7725 — Browser headers: two-week releases of Chrome and Firefox](https://github.com/XTLS/Xray-core/pull/7725)
- [PR #7661 — uTLS, REALITY: DynamicRecordSizing, CloseNotify, handshake timeout](https://github.com/XTLS/Xray-core/pull/7661)
- [PR #7470 — WebSocket, XHTTP server: reduce goroutines](https://github.com/XTLS/Xray-core/pull/7470)
- [PR #6629 — Support XTLS Vision on non-RAW transports (закрыт)](https://github.com/XTLS/Xray-core/pull/6629)
- [PR #5067 — VLESS Encryption](https://github.com/XTLS/Xray-core/pull/5067)
- [PR #7452 — XTLS Vision: Track TLS record boundaries across writes](https://github.com/XTLS/Xray-core/pull/7452)
- [PR #7579 — XHTTP server: Reject duplicated GET](https://github.com/XTLS/Xray-core/pull/7579)
- [PR #7432 — uTLS: random only with X25519MLKEM768](https://github.com/XTLS/Xray-core/pull/7432)
- [PR #7600 — Shadowsocks: oversized UDP packet](https://github.com/XTLS/Xray-core/pull/7600)
- [PR #7591 — Hysteria: fragment count](https://github.com/XTLS/Xray-core/pull/7591)
- [PR #7727 — mKCP: empty data segments](https://github.com/XTLS/Xray-core/pull/7727)
- [PR #7449 — gRPC transport: standard size buffer](https://github.com/XTLS/Xray-core/pull/7449)
- [PR #7609 — HTTP sniffer: stop at the end of headers](https://github.com/XTLS/Xray-core/pull/7609)
- [PR #7618 — TUN: drop multicast and broadcast](https://github.com/XTLS/Xray-core/pull/7618)
- [PR #7545 — API: Close connections after removing user or inbound](https://github.com/XTLS/Xray-core/pull/7545)
- [PR #7356 — Hysteria: Proper Brutal behavior](https://github.com/XTLS/Xray-core/pull/7356)
- [PR #7564 — Config: Fix some panic](https://github.com/XTLS/Xray-core/pull/7564)
- [PR #7467 — VLESS outbound: Better UDP/443 dropping](https://github.com/XTLS/Xray-core/pull/7467)
- [PR #7425 — Outbounds: Avoid circular dependencies with the built-in DNS](https://github.com/XTLS/Xray-core/pull/7425)
- [PR #7639 — DNS: Fix mergeQueryErrors()](https://github.com/XTLS/Xray-core/pull/7639)
- [PR #7437 — Socks & HTTP inbounds: email in access log](https://github.com/XTLS/Xray-core/pull/7437)
- [PR #6110 — Env: Remove XRAY_CONE_DISABLED](https://github.com/XTLS/Xray-core/pull/6110)
- [PR #5824 — Build list optimization](https://github.com/XTLS/Xray-core/pull/5824)
- [PR #7532 — Finalmask: Add TURN](https://github.com/XTLS/Xray-core/pull/7532)
- [PR #7420 — DNS: udp+local:// and udp://](https://github.com/XTLS/Xray-core/pull/7420)
- [PR #7457 — XDNS: alphabet](https://github.com/XTLS/Xray-core/pull/7457)
- [PR #7460 — TUN: Wintun adapter guid](https://github.com/XTLS/Xray-core/pull/7460)
- [PR #7583 — TLS: curvePreferences](https://github.com/XTLS/Xray-core/pull/7583)
- [PR #7637 — Update traffic stats during Linux Splice copy](https://github.com/XTLS/Xray-core/pull/7637)
- [PR #7692 — VLESS Encryption: ticket expiry on the wall clock](https://github.com/XTLS/Xray-core/pull/7692)
- [PR #7649 — ReadVReader: return the error of readv](https://github.com/XTLS/Xray-core/pull/7649)
- [PR #7511 — HTTPUpgrade: Fix data loss](https://github.com/XTLS/Xray-core/pull/7511)
- [PR #7535 — WebSocket client: Fix delayDialConn](https://github.com/XTLS/Xray-core/pull/7535)
- [PR #7414 — Routing: process for IPv4-mapped sockets](https://github.com/XTLS/Xray-core/pull/7414)
- [PR #7492 — Routing: process via netlink](https://github.com/XTLS/Xray-core/pull/7492)
- [PR #7544 — Sniffing: incomplete TLS Client Hello](https://github.com/XTLS/Xray-core/pull/7544)
- [PR #7705 — MASQUE: Retry transient dial errors](https://github.com/XTLS/Xray-core/pull/7705)
- [PR #7488 — SS2022: Refinements & fixes](https://github.com/XTLS/Xray-core/pull/7488)
- [PR #7413 — XHTTP/3 client: Close the UDP socket](https://github.com/XTLS/Xray-core/pull/7413)
- [PR #7395 — HTTPUpgrade client: Close when the upgrade fails](https://github.com/XTLS/Xray-core/pull/7395)

## 📚 См. также

- [[xray-core/changes-26-11-9|Что нового в Xray-core 26.11.9]] — предыдущий большой выпуск; если обновляетесь с версии старше, начните с него
- [[xray-core/xhttp-detection|Как распознают XHTTP]] — все приметы транспорта, спор о Vision и готовые настройки
- [[xray-core/xhttp|XHTTP в ядре]] — режимы, XMUX, nginx, CDN и примеры конфигураций
- [[xray/xtls-vision|XTLS Vision]] и [[xray/vless-encryption|VLESS Encryption]] — режим и шифрование, о которых шла речь
- [[xray-core/trojan-protocol|Протокол Trojan]] — что делать без Mux и как перейти на VLESS
- [[xray/routing|Маршрутизация в Xray]] — правила по IP, DNS и firewall
- [[xray-core/components|Компоненты Xray-core]] и [[xray-core/xray-core|документация раздела]]

---

> [!quote] 🤖 Эти статьи открыты — можно обучать на них ИИ
> При желании вы можете натренировать ИИ на наших статьях. Исходное форматирование и скачивание всего репозитория одним zip-архивом доступны в Forgejo: [исходник этой заметки](https://eiigrmmmtv.zapret.moe/zapretdiscordyoutube/todo/src/branch/main/xray-core/changes-26-12-22.md) · [весь репозиторий](https://eiigrmmmtv.zapret.moe/zapretdiscordyoutube/todo/src/branch/main).
