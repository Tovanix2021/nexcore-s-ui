# NexCore s-ui

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md)<br>
[Português (Brasil)](README.pt-BR.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Русский](README.ru.md) · [Bahasa Indonesia](README.id.md) · [العربية](README.ar.md)<br>
[Türkçe](README.tr.md) · [Tiếng Việt](README.vi.md) · **Українська** · [فارسی](README.fa.md) · [ภาษาไทย](README.th.md) · [Polski](README.pl.md)

NexCore s-ui — панель керування ядром sing-box на основі проєкту [alireza0/s-ui](https://github.com/alireza0/s-ui). Основний спосіб керування — через API. Запустіть панель на одному сервері або автоматизуйте розгортання й керуйте вузлами з єдиного сервісу.

> Інтерфейс на Vue 3 та Element Plus містить документацію API й журнали запитів. Встановлення й оновлення відбуваються без участі користувача. Інсталятор вибирає випадковий порт і генерує випадкові дані для входу. REST API сумісний з API панелі [nexcore-x-ui](https://github.com/Tovanix2021/nexcore-x-ui). Перевірка DNS-01 через Cloudflare автоматизує випуск і поновлення сертифікатів TLS.

## Tovanix (Реклама)

- **[Підписка на проксі](https://tovanix.com/product/proxyhost)** — Підключайтеся до різних регіонів без власних вузлів. Скористайтеся застосунком Tovanix або імпортуйте посилання на підписку в sing-box чи Clash.
- **[Хмарні послуги](https://tovanix.com/product/cloud)** — Розміщуєте власні вузли? Виберіть для NexCore s-ui легкий хмарний сервер, VPS або виділений сервер з огляду на потрібний регіон і вимоги до ресурсів.

| Тип IP-адреси VPS | Доступні регіони (грудень 2026 року) |
| --- | --- |
| Резидентна IP | Гонконг, Китай; Тайвань, Китай; Японія; Південна Корея; Вʼєтнам; Сполучені Штати; Велика Британія; Німеччина |
| Нативна IP | Гонконг, Китай; Тайвань, Китай; Японія; Південна Корея; Сінгапур; Вʼєтнам; Сполучені Штати; Велика Британія; Німеччина |
| Dual-ISP | Гонконг, Китай; Тайвань, Китай; Японія; Південна Корея; Малайзія; Філіппіни; Вʼєтнам; Сполучені Штати; Велика Британія; Німеччина; Франція; Іспанія |
| Динамічна резидентна IP | Тайвань, Китай |

[Порівняти тарифи VPS і ціни за місяць →](https://tovanix.com/product/cloud/vps) Відфільтруйте пропозиції за регіоном і типом IP-адреси, щоб дізнатися, які сервери зараз доступні.

---

## Системні вимоги

- **Рекомендовані й перевірені системи** — Ubuntu 24.04 LTS
- **Сумісні системи** — Ubuntu 20.04+ / Debian 11+ / CentOS Stream 8+ / OpenCloudOS / Linux + systemd
- **Архітектури** — `amd64` / `arm64` / `386` / `armv5` / `armv6` / `armv7` / `s390x`
- Для роботи з портами 80/443, сертифікатами ACME і пристроями TUN запускайте панель від імені root. Статичні збірки з musl не залежать від версії glibc на хості.

---

## Встановлення

**Останній випуск**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh)
```

**Конкретна версія**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh) v1.0.0
```

**Примусове перевстановлення без видалення бази даних**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh) --force
```

> Під час першого встановлення одразу збережіть випадково згенеровані ім’я користувача й пароль, а також URL панелі. Пароль відображається лише один раз. Якщо втратите його, скиньте пароль у меню `nexcore-s-ui`.

**Приклад виводу**

```
NexCore s-ui
Порт панелі: 3095
Шлях до панелі: /app/
Адреса панелі: http://1.2.3.4:3095/app/
Ім’я користувача: admin_a3f9k2
Пароль: 9KqL4mPzN2vR
```

---

## Команди керування (`nexcore-s-ui` CLI)

### Служба

```text
nexcore-s-ui                      Відкрити інтерактивне меню
nexcore-s-ui start|stop|restart   Запустити, зупинити або перезапустити
nexcore-s-ui status               Показати стан
nexcore-s-ui enable|disable       Увімкнути або вимкнути автозапуск під час завантаження системи
nexcore-s-ui log                  Показати журнали
```

### Встановлення й видалення

```text
nexcore-s-ui install [tag]   Встановити або оновити
nexcore-s-ui update [tag]    Те саме, що й встановлення, зі збереженням бази даних
nexcore-s-ui uninstall       Видалити програму й дані
```

### Облікові дані й порти

```text
sui admin -show                         Показати поточного адміністратора
sui admin -username <u> -password <p>   Змінити ім’я користувача й пароль
sui setting -port <N>                   Змінити порт панелі
sui setting -path </app/>               Змінити шлях до панелі
sui setting -subPort <N>                Змінити порт підписки
sui setting -show                       Показати налаштування
sui uri                                 Показати локальні й публічні URL панелі
```

`/usr/local/nexcore-s-ui/sui` — виконуваний файл. `nexcore-s-ui` керує встановленням і службою systemd.

Показати всі команди: `nexcore-s-ui help`

---

## Можливості панелі

- Стан процесора, пам’яті, диска, мережі та ядра · sing-box · goroutines
- **Протоколи вхідних підключень** — VLESS / VMess / Trojan / Shadowsocks / ShadowTLS / Hysteria(2) / Naive / TUIC / AnyTLS / WireGuard / Tailscale / Warp / Tor / SSH / Reality / ECH / XTLS
- **Правила** — Набори правил і готові налаштування для блокування реклами, шкідливого ПЗ й фішингу або для прямого підключення до IP-адрес материкового Китаю та приватних IP-адрес.
- **Підписки** — Посилання у власному форматі протоколу, JSON, Clash і QR-коди з даними про використаний трафік і строк дії.
- **TLS** — Сертифікати / Reality / ECH / ACME (Cloudflare)
- **Трафік** — Обсяг трафіку за вхідними й вихідними підключеннями та користувачами, а також п’ять клієнтів із найбільшим обсягом трафіку.
- **API** — Іменовані токени зі строком дії та можливістю відкликання. Секретне значення відображається лише один раз.
- **Журнали доступу** — Фільтруйте запити до `/apiv2/*` і `/api/v1/*`, переглядайте їх посторінково або очищуйте журнал. Для кожного запиту журнал містить метод, шлях, код стану, час відгуку, IP-адресу й мітку токена.

---

## Сертифікати TLS через Cloudflare

Відкрийте налаштування TLS і виберіть випуск сертифікатів через Cloudflare.

1. Укажіть токен API Cloudflare із правами `Zone:DNS:Edit + Zone:Read` або глобальний ключ API, а також адресу електронної пошти для ACME.
2. Виберіть домен і префікс (випадковий, власний або кореневий домен). Введіть публічну IP-адресу вручну або визначте її автоматично й вирішіть, чи потрібно проксіювати трафік через Cloudflare.
3. Задайте назву конфігурації TLS і надішліть форму. Панель додасть запис A і передасть параметри ACME до sing-box. Під час запуску sing-box виконує перевірку DNS-01 і поновлює сертифікати.

**Приклад інтеграції**

```bash
TOKEN=...  ; CF=...  ; BASE=http://node:3095/app/api/v1

# Вивести список зон
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST -d "{\"token\":\"$CF\"}" $BASE/sui/cloudflare/zones

# Додати запис A із випадковим префіксом
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST $BASE/sui/cloudflare/dns/upsert-a -d "{
    \"token\":\"$CF\",\"zoneId\":\"<zone-id>\",
    \"random\":true,\"prefix\":\"nodeA\",
    \"ip\":\"1.2.3.4\",\"proxied\":false}"

# Створити запис TLS із параметрами ACME
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST $BASE/sui/cloudflare/tls/issue -d "{
    \"name\":\"cf-auto\",\"fqdn\":\"nodeA-x9k3m2.example.com\",
    \"email\":\"a@b.c\",\"token\":\"$CF\"}"
```

---

## REST API

Повний довідник REST API доступний у консолі API панелі.

`/api/v1`

| Префікс | Автентифікація | Відповідь | Призначення |
| --- | --- | --- | --- |
| `/api/*` | session cookie | `{success, msg, obj}` | Інтерфейс панелі |
| `/apiv2/*` | Bearer / X-API-Token / Token | `{success, msg, obj}` | Скрипти |
| `/api/v1/*` | Bearer / X-API-Token | `{data}` / `{error,code,message,details}` | Центральний контролер |

| Ресурс | Кінцеві точки |
| --- | --- |
| Перевірка з’єднання | `GET /api/v1/health` |
| Перевірка автентифікації | `GET /api/v1/me` |
| Сервер | `GET /server/status` |
| sing-box | `GET /xray/status` · `POST /xray/restart` · `GET /xray/config` · `GET /xray/logs` |
| Протоколи вхідних підключень | `GET\|POST /inbounds` · `GET\|PUT\|DELETE /inbounds/:id` |
| Вихідні підключення | `GET\|POST /outbounds` · `GET\|PUT\|DELETE /outbounds/:id` |
| Кінцеві точки сервісів / TLS | `GET /endpoints` · `GET /services` · `GET /tls` |
| Клієнти | `GET /clients` · `GET /clients/:identifier/traffic` · `POST /clients/:identifier/reset-traffic` |
| Користувачі онлайн | `GET /onlines` · `GET /online-ips[/:tag]` · `GET /online-ips-by-email` |
| Трафік | `GET /traffic` · `GET /traffic/live` |
| Tokens | `GET\|POST /tokens` · `DELETE /tokens/:id` |
| Налаштування | `GET\|PATCH /settings` |
| Журнали доступу | `GET\|DELETE /access-logs` |
| Система | `POST /system/restart-panel` |
| Cloudflare (s-ui) | `POST /sui/cloudflare/zones` · `POST /sui/cloudflare/dns/upsert-a` · `POST /sui/cloudflare/tls/issue` |
| sing-box (s-ui) | `GET /sui/singbox/raw-config` · `GET /sui/subscription-uri` |

**Приклад інтеграції**

```bash
TOKEN=...  ; BASE=http://node:3095/app/api/v1

# Стан служби
curl $BASE/health

# Поточний обліковий запис
curl -H "Authorization: Bearer $TOKEN" $BASE/me

# Вивести список вхідних підключень
curl -H "Authorization: Bearer $TOKEN" $BASE/inbounds

# Змінити порт підписки
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X PATCH $BASE/settings -d '{"subPort":3199}'

# Трафік клієнта
curl -H "Authorization: Bearer $TOKEN" $BASE/clients/alice/traffic
```

---

## Сумісність із [nexcore-x-ui](https://github.com/Tovanix2021/nexcore-x-ui)

Шляхи, заголовки, формат відповідей, коди стану HTTP, коди помилок і часові позначки Unix у мілісекундах збігаються. Змініть базовий URL, як показано нижче.

```diff
- HOST=https://x-node.example.com/api/v1     # nexcore-x-ui
+ HOST=https://s-node.example.com/app/api/v1 # nexcore-s-ui
  # Authorization: Bearer <token>
  # {data} / {error,code,message}
  # HTTP
```

Шлях `xray` збережено для сумісності. Налаштування вхідних підключень відповідають формату sing-box, а не Xray. Виберіть потрібну схему за значенням `impl` у відповіді `/health`.

---

## Онлайн-оновлення

**Через встановлену утиліту командного рядка**

```bash
nexcore-s-ui update            # Останній випуск
nexcore-s-ui update v1.0.0     # Конкретний тег
```

**Окремий скрипт**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/update.sh)
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/update.sh) v1.0.0
```

Скрипт завантажує архів, перевіряє його контрольну суму SHA256, зупиняє службу, замінює виконувані файли, виконує міграцію й знову запускає службу. Він зберігає каталог `db/` разом із даними TLS і клієнтів та пропускає встановлення залежностей. Файл юніта systemd замінюється лише за наявності змін, з попереднім створенням резервної копії. Для повного перевстановлення використовуйте `install.sh --force`.

---

## Конфігурація

| Шлях | Вміст |
| --- | --- |
| `/usr/local/nexcore-s-ui/sui` | Основний виконуваний файл |
| `/usr/local/nexcore-s-ui/bin/sing-box` | Дочірній процес · sing-box |
| `/usr/local/nexcore-s-ui/db/nexcore-s-ui.db` | База даних SQLite · Підписки та клієнти / TLS / API |
| `/etc/systemd/system/nexcore-s-ui.service` | systemd |
| `/usr/bin/nexcore-s-ui` | Утиліта керування з командного рядка → `/usr/local/nexcore-s-ui/nexcore-s-ui.sh` |

### Змінні середовища

| Змінна | Типове значення | Опис |
| --- | --- | --- |
| `SUI_DB_FOLDER` | `<binary dir>/db` | Каталог бази даних |
| `SUI_BIN_FOLDER` | `bin` | Каталог виконуваних файлів · sing-box |
| `SUI_LOG_LEVEL` | `info` | `debug` / `info` / `warn` / `error` |
| `SUI_DEBUG` | `false` | Режим налагодження |
| `GH_OWNER` / `GH_REPO` | Див. скрипти: [install.sh](install.sh) / [update.sh](update.sh) | Джерело оновлень (`install.sh` / `update.sh`) |
| `INSTALL_DIR` | `/usr/local/nexcore-s-ui` | Каталог встановлення |

---

## Одночасна робота з [alireza0/s-ui](https://github.com/alireza0/s-ui)

Кожна панель має окремі шляхи, служби, бази даних і команди. Призначте панелям різні порти.

| Компонент | Початковий проєкт `s-ui` | `nexcore-s-ui` |
| --- | --- | --- |
| Каталог встановлення | `/usr/local/s-ui/` | `/usr/local/nexcore-s-ui/` |
| База даних | `db/s-ui.db` | `db/nexcore-s-ui.db` |
| systemd | `s-ui.service` | `nexcore-s-ui.service` |
| Команда | `/usr/bin/s-ui` | `/usr/bin/nexcore-s-ui` |
| Типовий порт панелі | 2095 | **3095** |
| Типовий порт підписки | 2096 | **3096** |
| Файл cookie браузера | `s-ui` | `nexcore-s-ui` |
| `sui -v` | `S-UI Panel 1.4.x` | `nexcore-s-ui 1.0.0` |

Видалення `nexcore-s-ui` не зачіпає каталог `/usr/local/s-ui/`.

---

## Розробка

```bash
git clone https://github.com/Tovanix2021/nexcore-s-ui.git
cd nexcore-s-ui
./build.sh
```

Скрипт збирає фронтенд, копіює його ресурси й компілює програму на Go у виконуваний файл `./sui` (близько 75 МБ для Linux і macOS на arm64).

`cd frontend && npm i && npm run build` → `cp -R frontend/dist/* web/html/` → `go build -tags "with_quic,with_grpc,with_utls,with_acme,with_gvisor,with_naive_outbound,with_musl,badlinkname,tfogo_checklinkname0,with_tailscale" -o sui main.go`

### Лише фронтенд

```bash
cd frontend
npm i
npm run dev    # Vite :3000 · /app/api → :3095
```

### Збирання й випуск

Надсилання тегу до репозиторію запускає в GitHub Actions збирання випуску для семи архітектур Linux і двох архітектур Windows.

```bash
git tag v1.0.1 && git push origin v1.0.1
```

---

## Подяки

[alireza0/s-ui](https://github.com/alireza0/s-ui) · [SagerNet](https://github.com/SagerNet/sing-box) · [Element Plus](https://element-plus.org/) · [Vue 3](https://vuejs.org/) · [Cloudflare API](https://developers.cloudflare.com/api/)

GPL v3
