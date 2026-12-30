# NexCore s-ui

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md)<br>
[Português (Brasil)](README.pt-BR.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · **Русский** · [Bahasa Indonesia](README.id.md) · [العربية](README.ar.md)<br>
[Türkçe](README.tr.md) · [Tiếng Việt](README.vi.md) · [Українська](README.uk.md) · [فارسی](README.fa.md) · [ภาษาไทย](README.th.md) · [Polski](README.pl.md)

NexCore s-ui — панель управления ядром sing-box на базе проекта [alireza0/s-ui](https://github.com/alireza0/s-ui). Основной способ управления — через API. Запустите панель на одном сервере или автоматизируйте развёртывание и управляйте узлами из единого сервиса.

> В интерфейс на Vue 3 и Element Plus встроены документация API и журналы запросов. Установка и обновления проходят без участия пользователя. Установщик выбирает случайный порт и генерирует случайные данные для входа. REST API совместим с API панели [nexcore-x-ui](https://github.com/Tovanix2021/nexcore-x-ui). Проверка DNS-01 через Cloudflare автоматизирует выпуск и продление сертификатов TLS.

## Tovanix (Реклама)

- **[Подписка на прокси](https://tovanix.com/product/proxyhost)** — Подключайтесь к разным регионам без собственных узлов. Используйте приложение Tovanix или импортируйте ссылку на подписку в sing-box или Clash.
- **[Облачные услуги](https://tovanix.com/product/cloud)** — Размещаете узлы самостоятельно? Выберите для NexCore s-ui лёгкий облачный сервер, VPS или выделенный сервер с учётом нужного региона и требований к ресурсам.

| Тип IP-адреса VPS | Доступные регионы (декабрь 2026 года) |
| --- | --- |
| Резидентный IP | Гонконг, Китай; Тайвань, Китай; Япония; Республика Корея; Вьетнам; Соединенные Штаты; Великобритания; Германия |
| Нативный IP | Гонконг, Китай; Тайвань, Китай; Япония; Республика Корея; Сингапур; Вьетнам; Соединенные Штаты; Великобритания; Германия |
| Двойной ISP | Гонконг, Китай; Тайвань, Китай; Япония; Республика Корея; Малайзия; Филиппины; Вьетнам; Соединенные Штаты; Великобритания; Германия; Франция; Испания |
| Динамический резидентный IP | Тайвань, Китай |

[Сравнить тарифы VPS и цены за месяц →](https://tovanix.com/product/cloud/vps) Отфильтруйте предложения по региону и типу IP-адреса, чтобы узнать, какие серверы сейчас доступны.

---

## Системные требования

- **Рекомендованные и протестированные системы** — Ubuntu 24.04 LTS
- **Совместимые системы** — Ubuntu 20.04+ / Debian 11+ / CentOS Stream 8+ / OpenCloudOS / Linux + systemd
- **Архитектуры** — `amd64` / `arm64` / `386` / `armv5` / `armv6` / `armv7` / `s390x`
- Для работы с портами 80/443, сертификатами ACME и устройствами TUN запускайте панель от имени root. Статические сборки с musl не зависят от версии glibc на хосте.

---

## Установка

**Последний выпуск**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh)
```

**Конкретная версия**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh) v1.0.0
```

**Принудительная переустановка без удаления базы данных**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh) --force
```

> При первой установке сразу сохраните случайно сгенерированные имя пользователя и пароль, а также URL панели. Пароль отображается только один раз. Если потеряете его, сбросьте пароль через меню `nexcore-s-ui`.

**Пример вывода**

```
NexCore s-ui
Порт панели: 3095
Путь к панели: /app/
Адрес панели: http://1.2.3.4:3095/app/
Имя пользователя: admin_a3f9k2
Пароль: 9KqL4mPzN2vR
```

---

## Команды управления (`nexcore-s-ui` CLI)

### Служба

```text
nexcore-s-ui                      Открыть интерактивное меню
nexcore-s-ui start|stop|restart   Запустить, остановить или перезапустить
nexcore-s-ui status               Показать состояние
nexcore-s-ui enable|disable       Включить или отключить автозапуск при загрузке системы
nexcore-s-ui log                  Показать журналы
```

### Установка и удаление

```text
nexcore-s-ui install [tag]   Установить или обновить
nexcore-s-ui update [tag]    То же, что и установка, с сохранением базы данных
nexcore-s-ui uninstall       Удалить программу и данные
```

### Учётные данные и порты

```text
sui admin -show                         Показать текущего администратора
sui admin -username <u> -password <p>   Изменить имя пользователя и пароль
sui setting -port <N>                   Изменить порт панели
sui setting -path </app/>               Изменить путь к панели
sui setting -subPort <N>                Изменить порт подписки
sui setting -show                       Показать настройки
sui uri                                 Показать локальные и публичные URL панели
```

`/usr/local/nexcore-s-ui/sui` — исполняемый файл. `nexcore-s-ui` управляет установкой и службой systemd.

Показать все команды: `nexcore-s-ui help`

---

## Возможности панели

- Состояние процессора, памяти, диска, сети и ядра · sing-box · goroutines
- **Протоколы входящих подключений** — VLESS / VMess / Trojan / Shadowsocks / ShadowTLS / Hysteria(2) / Naive / TUIC / AnyTLS / WireGuard / Tailscale / Warp / Tor / SSH / Reality / ECH / XTLS
- **Правила** — Наборы правил и готовые настройки для блокировки рекламы, вредоносного ПО и фишинга или для прямого подключения к IP-адресам материкового Китая и частным IP-адресам.
- **Подписки** — Ссылки в родном формате протокола, JSON, Clash и QR-коды с данными о расходе трафика и сроке действия.
- **TLS** — Сертификаты / Reality / ECH / ACME (Cloudflare)
- **Трафик** — Расход трафика по входящим и исходящим подключениям и пользователям, а также пять клиентов с наибольшим объёмом трафика.
- **API** — Именованные токены со сроком действия и возможностью отзыва. Секретное значение отображается один раз.
- **Журналы доступа** — Фильтруйте запросы к `/apiv2/*` и `/api/v1/*`, просматривайте их постранично или очищайте журнал. Для каждого запроса в журнал записываются метод, путь, код состояния, время отклика, IP-адрес и метка токена.

---

## Сертификаты TLS через Cloudflare

Откройте настройки TLS и выберите выпуск сертификатов через Cloudflare.

1. Укажите токен API Cloudflare с правами `Zone:DNS:Edit + Zone:Read` или глобальный ключ API, а также адрес электронной почты для ACME.
2. Выберите домен и префикс (случайный, свой или корневой домен). Укажите публичный IP-адрес вручную или определите его автоматически и решите, нужно ли проксировать трафик через Cloudflare.
3. Задайте имя конфигурации TLS и отправьте форму. Панель добавит запись A и передаст параметры ACME в sing-box. При запуске sing-box выполняет проверку DNS-01 и продлевает сертификаты.

**Пример интеграции**

```bash
TOKEN=...  ; CF=...  ; BASE=http://node:3095/app/api/v1

# Вывести список зон
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST -d "{\"token\":\"$CF\"}" $BASE/sui/cloudflare/zones

# Добавить запись A со случайным префиксом
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST $BASE/sui/cloudflare/dns/upsert-a -d "{
    \"token\":\"$CF\",\"zoneId\":\"<zone-id>\",
    \"random\":true,\"prefix\":\"nodeA\",
    \"ip\":\"1.2.3.4\",\"proxied\":false}"

# Создать запись TLS с параметрами ACME
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST $BASE/sui/cloudflare/tls/issue -d "{
    \"name\":\"cf-auto\",\"fqdn\":\"nodeA-x9k3m2.example.com\",
    \"email\":\"a@b.c\",\"token\":\"$CF\"}"
```

---

## REST API

Полный справочник REST API доступен в консоли API панели.

`/api/v1`

| Префикс | Аутентификация | Ответ | Назначение |
| --- | --- | --- | --- |
| `/api/*` | session cookie | `{success, msg, obj}` | Интерфейс панели |
| `/apiv2/*` | Bearer / X-API-Token / Token | `{success, msg, obj}` | Скрипты |
| `/api/v1/*` | Bearer / X-API-Token | `{data}` / `{error,code,message,details}` | Центральный контроллер |

| Ресурс | Конечные точки |
| --- | --- |
| Проверка соединения | `GET /api/v1/health` |
| Проверка аутентификации | `GET /api/v1/me` |
| Сервер | `GET /server/status` |
| sing-box | `GET /xray/status` · `POST /xray/restart` · `GET /xray/config` · `GET /xray/logs` |
| Протоколы входящих подключений | `GET\|POST /inbounds` · `GET\|PUT\|DELETE /inbounds/:id` |
| Исходящие подключения | `GET\|POST /outbounds` · `GET\|PUT\|DELETE /outbounds/:id` |
| Методы сервисов / TLS | `GET /endpoints` · `GET /services` · `GET /tls` |
| Клиенты | `GET /clients` · `GET /clients/:identifier/traffic` · `POST /clients/:identifier/reset-traffic` |
| Пользователи онлайн | `GET /onlines` · `GET /online-ips[/:tag]` · `GET /online-ips-by-email` |
| Трафик | `GET /traffic` · `GET /traffic/live` |
| Tokens | `GET\|POST /tokens` · `DELETE /tokens/:id` |
| Настройки | `GET\|PATCH /settings` |
| Журналы доступа | `GET\|DELETE /access-logs` |
| Система | `POST /system/restart-panel` |
| Cloudflare (s-ui) | `POST /sui/cloudflare/zones` · `POST /sui/cloudflare/dns/upsert-a` · `POST /sui/cloudflare/tls/issue` |
| sing-box (s-ui) | `GET /sui/singbox/raw-config` · `GET /sui/subscription-uri` |

**Пример интеграции**

```bash
TOKEN=...  ; BASE=http://node:3095/app/api/v1

# Состояние службы
curl $BASE/health

# Текущая учётная запись
curl -H "Authorization: Bearer $TOKEN" $BASE/me

# Вывести список входящих подключений
curl -H "Authorization: Bearer $TOKEN" $BASE/inbounds

# Изменить порт подписки
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X PATCH $BASE/settings -d '{"subPort":3199}'

# Трафик клиента
curl -H "Authorization: Bearer $TOKEN" $BASE/clients/alice/traffic
```

---

## Совместимость с [nexcore-x-ui](https://github.com/Tovanix2021/nexcore-x-ui)

Пути, заголовки, формат ответов, коды состояния HTTP, коды ошибок и метки времени Unix в миллисекундах совпадают. Измените базовый URL, как показано ниже.

```diff
- HOST=https://x-node.example.com/api/v1     # nexcore-x-ui
+ HOST=https://s-node.example.com/app/api/v1 # nexcore-s-ui
  # Authorization: Bearer <token>
  # {data} / {error,code,message}
  # HTTP
```

Путь `xray` сохранён для совместимости. Настройки входящих подключений соответствуют формату sing-box, а не Xray. Выберите нужную схему по значению `impl` в ответе `/health`.

---

## Онлайн-обновления

**Через установленную утилиту командной строки**

```bash
nexcore-s-ui update            # Последний выпуск
nexcore-s-ui update v1.0.0     # Конкретный тег
```

**Отдельный скрипт**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/update.sh)
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/update.sh) v1.0.0
```

Скрипт скачивает архив, проверяет его контрольную сумму SHA256, останавливает службу, заменяет исполняемые файлы, выполняет миграцию и снова запускает службу. Он сохраняет каталог `db/` вместе с данными TLS и клиентов и пропускает установку зависимостей. Файл юнита systemd заменяется только при наличии изменений, с предварительным созданием резервной копии. Для полной переустановки используйте `install.sh --force`.

---

## Конфигурация

| Путь | Содержимое |
| --- | --- |
| `/usr/local/nexcore-s-ui/sui` | Основной исполняемый файл |
| `/usr/local/nexcore-s-ui/bin/sing-box` | Дочерний процесс · sing-box |
| `/usr/local/nexcore-s-ui/db/nexcore-s-ui.db` | База данных SQLite · Подписки и клиенты / TLS / API |
| `/etc/systemd/system/nexcore-s-ui.service` | systemd |
| `/usr/bin/nexcore-s-ui` | Утилита управления из командной строки → `/usr/local/nexcore-s-ui/nexcore-s-ui.sh` |

### Переменные окружения

| Переменная | По умолчанию | Описание |
| --- | --- | --- |
| `SUI_DB_FOLDER` | `<binary dir>/db` | Каталог базы данных |
| `SUI_BIN_FOLDER` | `bin` | Каталог исполняемых файлов · sing-box |
| `SUI_LOG_LEVEL` | `info` | `debug` / `info` / `warn` / `error` |
| `SUI_DEBUG` | `false` | Режим отладки |
| `GH_OWNER` / `GH_REPO` | См. скрипты: [install.sh](install.sh) / [update.sh](update.sh) | Источник обновлений (`install.sh` / `update.sh`) |
| `INSTALL_DIR` | `/usr/local/nexcore-s-ui` | Каталог установки |

---

## Совместная работа с [alireza0/s-ui](https://github.com/alireza0/s-ui)

У каждой панели свои пути, службы, базы данных и команды. Назначьте панелям разные порты.

| Компонент | Исходный проект `s-ui` | `nexcore-s-ui` |
| --- | --- | --- |
| Каталог установки | `/usr/local/s-ui/` | `/usr/local/nexcore-s-ui/` |
| База данных | `db/s-ui.db` | `db/nexcore-s-ui.db` |
| systemd | `s-ui.service` | `nexcore-s-ui.service` |
| Команда | `/usr/bin/s-ui` | `/usr/bin/nexcore-s-ui` |
| Порт панели по умолчанию | 2095 | **3095** |
| Порт подписки по умолчанию | 2096 | **3096** |
| Файл cookie браузера | `s-ui` | `nexcore-s-ui` |
| `sui -v` | `S-UI Panel 1.4.x` | `nexcore-s-ui 1.0.0` |

Удаление `nexcore-s-ui` не затрагивает каталог `/usr/local/s-ui/`.

---

## Разработка

```bash
git clone https://github.com/Tovanix2021/nexcore-s-ui.git
cd nexcore-s-ui
./build.sh
```

Скрипт собирает фронтенд, копирует его ресурсы и компилирует программу на Go в исполняемый файл `./sui` (около 75 МБ для Linux и macOS на arm64).

`cd frontend && npm i && npm run build` → `cp -R frontend/dist/* web/html/` → `go build -tags "with_quic,with_grpc,with_utls,with_acme,with_gvisor,with_naive_outbound,with_musl,badlinkname,tfogo_checklinkname0,with_tailscale" -o sui main.go`

### Только фронтенд

```bash
cd frontend
npm i
npm run dev    # Vite :3000 · /app/api → :3095
```

### Сборка и выпуск

Отправка тега в репозиторий запускает в GitHub Actions сборку релиза для семи архитектур Linux и двух архитектур Windows.

```bash
git tag v1.0.1 && git push origin v1.0.1
```

---

## Благодарности

[alireza0/s-ui](https://github.com/alireza0/s-ui) · [SagerNet](https://github.com/SagerNet/sing-box) · [Element Plus](https://element-plus.org/) · [Vue 3](https://vuejs.org/) · [Cloudflare API](https://developers.cloudflare.com/api/)

GPL v3
