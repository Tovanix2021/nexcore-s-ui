# NexCore s-ui

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md)<br>
[Português (Brasil)](README.pt-BR.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Русский](README.ru.md) · [Bahasa Indonesia](README.id.md) · [العربية](README.ar.md)<br>
[Türkçe](README.tr.md) · [Tiếng Việt](README.vi.md) · [Українська](README.uk.md) · **فارسی** · [ภาษาไทย](README.th.md) · [Polski](README.pl.md)

<div dir="rtl">

NexCore s-ui پنل مدیریتی API‌محور برای sing-box است که بر پایهٔ [alireza0/s-ui](https://github.com/alireza0/s-ui) ساخته شده است. آن را روی یک سرور اجرا کنید یا استقرار را خودکار کنید و گره‌ها را از طریق یک سرویس مرکزی مدیریت کنید.

> رابط کاربری مبتنی بر Vue 3 و Element Plus شامل مستندات API و گزارش درخواست‌هاست. نصب و به‌روزرسانی بدون دخالت کاربر انجام می‌شود. برنامهٔ نصب پورت و مشخصات ورود را به‌صورت تصادفی انتخاب می‌کند. رابط REST API با رابط [nexcore-x-ui](https://github.com/Tovanix2021/nexcore-x-ui) سازگار است. صدور و تمدید گواهی‌های TLS با استفاده از DNS-01 در Cloudflare به‌صورت خودکار انجام می‌شود.

## Tovanix (تبلیغ)

- **[اشتراک پروکسی](https://tovanix.com/product/proxyhost)** — بدون راه‌اندازی گره‌های شخصی به چندین منطقه متصل شوید. از برنامهٔ Tovanix استفاده کنید یا لینک اشتراک را در sing-box یا Clash وارد کنید.
- **[خدمات ابری](https://tovanix.com/product/cloud)** — میزبانی گره‌ها را خودتان بر عهده دارید؟ با توجه به منطقه و منابع موردنیاز، یک سرور ابری سبک، VPS یا سرور اختصاصی برای اجرای NexCore s-ui انتخاب کنید.

| نوع IP سرور مجازی (VPS) | موقعیت‌های موجود (دسامبر 2026) |
| --- | --- |
| IP مسکونی | هنگ‌کنگ، چین؛ تایوان، چین؛ ژاپن؛ کرهٔ جنوبی؛ ویتنام؛ ایالات متحده؛ بریتانیا؛ آلمان |
| IP بومی | هنگ‌کنگ، چین؛ تایوان، چین؛ ژاپن؛ کرهٔ جنوبی؛ سنگاپور؛ ویتنام؛ ایالات متحده؛ بریتانیا؛ آلمان |
| Dual-ISP | هنگ‌کنگ، چین؛ تایوان، چین؛ ژاپن؛ کرهٔ جنوبی؛ مالزی؛ فیلیپین؛ ویتنام؛ ایالات متحده؛ بریتانیا؛ آلمان؛ فرانسه؛ اسپانیا |
| IP مسکونی پویا | تایوان، چین |

[مقایسهٔ طرح‌های VPS و قیمت‌های ماهانه ←](https://tovanix.com/product/cloud/vps) برای بررسی موجودی فعلی، نتایج را بر اساس موقعیت و نوع IP فیلتر کنید.

---

## پیش‌نیازهای سیستم

- **سیستم‌های پیشنهادی و آزمایش‌شده** — Ubuntu 24.04 LTS
- **سیستم‌های سازگار** — Ubuntu 20.04+ / Debian 11+ / CentOS Stream 8+ / OpenCloudOS / Linux + systemd
- **معماری‌ها** — <span dir="ltr">`amd64`</span> / <span dir="ltr">`arm64`</span> / <span dir="ltr">`386`</span> / <span dir="ltr">`armv5`</span> / <span dir="ltr">`armv6`</span> / <span dir="ltr">`armv7`</span> / <span dir="ltr">`s390x`</span>
- برای استفاده از پورت‌های 80/443، گواهی‌های ACME و دستگاه‌های TUN، پنل را با دسترسی root اجرا کنید. نسخه‌های ساخته‌شده با پیوند ایستای musl به نسخهٔ glibc میزبان وابسته نیستند.

---

## نصب

**آخرین نسخهٔ منتشرشده**

<div dir="ltr">

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh)
```

</div>

**نسخهٔ مشخص**

<div dir="ltr">

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh) v1.0.0
```

</div>

**نصب مجدد اجباری بدون حذف پایگاه داده**

<div dir="ltr">

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh) --force
```

</div>

> در اولین نصب، نام کاربری و گذرواژهٔ تصادفی و نشانی پنل را بلافاصله ذخیره کنید. گذرواژه فقط یک بار نمایش داده می‌شود. اگر آن را گم کردید، از منوی <span dir="ltr">`nexcore-s-ui`</span> بازنشانی‌اش کنید.

**نمونهٔ خروجی**

<div dir="ltr">

```
NexCore s-ui
درگاه پنل: 3095
مسیر پنل: /app/
نشانی پنل: http://1.2.3.4:3095/app/
نام کاربری: admin_a3f9k2
گذرواژه: 9KqL4mPzN2vR
```

</div>

---

## فرمان‌های مدیریت (<span dir="ltr">`nexcore-s-ui`</span> CLI)

### سرویس

<div dir="ltr">

```text
nexcore-s-ui                      باز کردن منوی تعاملی
nexcore-s-ui start|stop|restart   شروع، توقف یا راه‌اندازی مجدد
nexcore-s-ui status               نمایش وضعیت
nexcore-s-ui enable|disable       فعال یا غیرفعال کردن اجرای خودکار هنگام بوت
nexcore-s-ui log                  نمایش لاگ‌ها
```

</div>

### نصب و حذف

<div dir="ltr">

```text
nexcore-s-ui install [tag]   نصب یا ارتقا
nexcore-s-ui update [tag]    مانند نصب، با حفظ پایگاه داده
nexcore-s-ui uninstall       حذف برنامه و داده‌ها
```

</div>

### مشخصات ورود و پورت‌ها

<div dir="ltr">

```text
sui admin -show                         نمایش مدیر فعلی
sui admin -username <u> -password <p>   تغییر نام کاربری و گذرواژه
sui setting -port <N>                   تغییر پورت پنل
sui setting -path </app/>               تغییر مسیر پنل
sui setting -subPort <N>                تغییر پورت اشتراک
sui setting -show                       نمایش تنظیمات
sui uri                                 نمایش نشانی‌های شبکهٔ محلی و عمومی
```

</div>

<span dir="ltr">`/usr/local/nexcore-s-ui/sui`</span> فایل اجرایی است. مدیریت نصب و systemd بر عهدهٔ <span dir="ltr">`nexcore-s-ui`</span> است.

نمایش همهٔ فرمان‌ها: <span dir="ltr">`nexcore-s-ui help`</span>

---

## امکانات پنل

- وضعیت پردازنده، حافظه، دیسک، شبکه و هسته · sing-box · goroutines
- **پروتکل‌های ورودی** — VLESS / VMess / Trojan / Shadowsocks / ShadowTLS / Hysteria(2) / Naive / TUIC / AnyTLS / WireGuard / Tailscale / Warp / Tor / SSH / Reality / ECH / XTLS
- **قواعد** — مجموعه‌قواعد و تنظیمات ازپیش‌تعریف‌شده برای مسدود کردن تبلیغات، بدافزار و فیشینگ یا اتصال مستقیم به مقصدهای سرزمین اصلی چین و IPهای خصوصی.
- **اشتراک‌ها** — لینک‌های بومی پروتکل‌ها، JSON، Clash و کدهای QR همراه با جزئیات مصرف و انقضا.
- **TLS** — گواهی‌ها / Reality / ECH / ACME (Cloudflare)
- **ترافیک** — مصرف به تفکیک ورودی، خروجی و کاربر، به‌همراه 5 کلاینت پرمصرف.
- **API** — توکن‌های نام‌دار با امکان تعیین زمان انقضا و لغو اعتبار. مقدار محرمانه فقط یک بار نمایش داده می‌شود.
- **لاگ‌های دسترسی** — فیلتر کردن، مرور صفحه‌به‌صفحه یا پاک کردن درخواست‌های <span dir="ltr">`/apiv2/*`</span> و <span dir="ltr">`/api/v1/*`</span>. برای هر درخواست، متد، مسیر، وضعیت، زمان پاسخ، IP و برچسب توکن ثبت می‌شود.

---

## گواهی‌های TLS با Cloudflare

تنظیمات TLS را باز کنید و صدور گواهی از طریق Cloudflare را انتخاب کنید.

1. توکن API سرویس Cloudflare با مجوزهای <span dir="ltr">`Zone:DNS:Edit + Zone:Read`</span> یا کلید سراسری (Global Key) را همراه با نشانی ایمیل ACME وارد کنید.
2. دامنه و پیشوند (تصادفی، سفارشی یا دامنهٔ ریشه) را انتخاب کنید. IP عمومی را وارد کنید یا از تشخیص خودکار استفاده کنید و مشخص کنید که ترافیک از پروکسی Cloudflare عبور کند یا نه.
3. برای پیکربندی TLS نامی انتخاب کنید و آن را ثبت کنید. پنل یک رکورد A اضافه می‌کند و تنظیمات ACME را به sing-box می‌دهد. هنگام راه‌اندازی، sing-box اعتبارسنجی DNS-01 و تمدید گواهی را انجام می‌دهد.

**نمونهٔ یکپارچه‌سازی**

<div dir="ltr">

```bash
TOKEN=...  ; CF=...  ; BASE=http://node:3095/app/api/v1

# فهرست ناحیه‌های DNS
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST -d "{\"token\":\"$CF\"}" $BASE/sui/cloudflare/zones

# افزودن رکورد A با پیشوند تصادفی
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST $BASE/sui/cloudflare/dns/upsert-a -d "{
    \"token\":\"$CF\",\"zoneId\":\"<zone-id>\",
    \"random\":true,\"prefix\":\"nodeA\",
    \"ip\":\"1.2.3.4\",\"proxied\":false}"

# ایجاد ورودی TLS با تنظیمات ACME
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST $BASE/sui/cloudflare/tls/issue -d "{
    \"name\":\"cf-auto\",\"fqdn\":\"nodeA-x9k3m2.example.com\",
    \"email\":\"a@b.c\",\"token\":\"$CF\"}"
```

</div>

---

## REST API

مرجع کامل REST در کنسول API پنل در دسترس است.

<span dir="ltr">`/api/v1`</span>

| پیشوند | احراز هویت | پاسخ | کاربرد |
| --- | --- | --- | --- |
| <span dir="ltr">`/api/*`</span> | session cookie | <span dir="ltr">`{success, msg, obj}`</span> | رابط کاربری پنل |
| <span dir="ltr">`/apiv2/*`</span> | Bearer / X-API-Token / Token | <span dir="ltr">`{success, msg, obj}`</span> | اسکریپت‌ها |
| <span dir="ltr">`/api/v1/*`</span> | Bearer / X-API-Token | <span dir="ltr">`{data}`</span> / <span dir="ltr">`{error,code,message,details}`</span> | کنترل‌کنندهٔ مرکزی |

| منبع | نقاط پایانی |
| --- | --- |
| بررسی اتصال | <span dir="ltr">`GET /api/v1/health`</span> |
| بررسی احراز هویت | <span dir="ltr">`GET /api/v1/me`</span> |
| سرور | <span dir="ltr">`GET /server/status`</span> |
| sing-box | <span dir="ltr">`GET /xray/status`</span> · <span dir="ltr">`POST /xray/restart`</span> · <span dir="ltr">`GET /xray/config`</span> · <span dir="ltr">`GET /xray/logs`</span> |
| پروتکل‌های ورودی | <span dir="ltr">`GET\|POST /inbounds`</span> · <span dir="ltr">`GET\|PUT\|DELETE /inbounds/:id`</span> |
| خروجی‌ها | <span dir="ltr">`GET\|POST /outbounds`</span> · <span dir="ltr">`GET\|PUT\|DELETE /outbounds/:id`</span> |
| نقاط پایانی سرویس / TLS | <span dir="ltr">`GET /endpoints`</span> · <span dir="ltr">`GET /services`</span> · <span dir="ltr">`GET /tls`</span> |
| کلاینت‌ها | <span dir="ltr">`GET /clients`</span> · <span dir="ltr">`GET /clients/:identifier/traffic`</span> · <span dir="ltr">`POST /clients/:identifier/reset-traffic`</span> |
| کاربران آنلاین | <span dir="ltr">`GET /onlines`</span> · <span dir="ltr">`GET /online-ips[/:tag]`</span> · <span dir="ltr">`GET /online-ips-by-email`</span> |
| ترافیک | <span dir="ltr">`GET /traffic`</span> · <span dir="ltr">`GET /traffic/live`</span> |
| Tokens | <span dir="ltr">`GET\|POST /tokens`</span> · <span dir="ltr">`DELETE /tokens/:id`</span> |
| تنظیمات | <span dir="ltr">`GET\|PATCH /settings`</span> |
| لاگ‌های دسترسی | <span dir="ltr">`GET\|DELETE /access-logs`</span> |
| سیستم | <span dir="ltr">`POST /system/restart-panel`</span> |
| Cloudflare (s-ui) | <span dir="ltr">`POST /sui/cloudflare/zones`</span> · <span dir="ltr">`POST /sui/cloudflare/dns/upsert-a`</span> · <span dir="ltr">`POST /sui/cloudflare/tls/issue`</span> |
| sing-box (s-ui) | <span dir="ltr">`GET /sui/singbox/raw-config`</span> · <span dir="ltr">`GET /sui/subscription-uri`</span> |

**نمونهٔ یکپارچه‌سازی**

<div dir="ltr">

```bash
TOKEN=...  ; BASE=http://node:3095/app/api/v1

# وضعیت سلامت
curl $BASE/health

# هویت فعلی
curl -H "Authorization: Bearer $TOKEN" $BASE/me

# فهرست ورودی‌ها
curl -H "Authorization: Bearer $TOKEN" $BASE/inbounds

# تغییر پورت اشتراک
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X PATCH $BASE/settings -d '{"subPort":3199}'

# ترافیک کلاینت
curl -H "Authorization: Bearer $TOKEN" $BASE/clients/alice/traffic
```

</div>

---

## سازگاری با [nexcore-x-ui](https://github.com/Tovanix2021/nexcore-x-ui)

مسیرها، هدرها، قالب پاسخ، کدهای وضعیت HTTP، کدهای خطا و برچسب‌های زمانی Unix بر حسب میلی‌ثانیه یکسان‌اند. نشانی پایه را مطابق نمونهٔ زیر تغییر دهید.

<div dir="ltr">

```diff
- HOST=https://x-node.example.com/api/v1     # nexcore-x-ui
+ HOST=https://s-node.example.com/app/api/v1 # nexcore-s-ui
  # Authorization: Bearer <token>
  # {data} / {error,code,message}
  # HTTP
```

</div>

مسیر <span dir="ltr">`xray`</span> برای حفظ سازگاری باقی مانده است. تنظیمات ورودی از قالب sing-box پیروی می‌کند، نه Xray. بر اساس مقدار <span dir="ltr">`impl`</span> در پاسخ <span dir="ltr">`/health`</span>، طرح‌وارهٔ درست را انتخاب کنید.

---

## به‌روزرسانی آنلاین

**از طریق رابط خط فرمان نصب‌شده**

<div dir="ltr">

```bash
nexcore-s-ui update            # آخرین نسخهٔ منتشرشده
nexcore-s-ui update v1.0.0     # تگ مشخص
```

</div>

**اسکریپت مستقل**

<div dir="ltr">

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/update.sh)
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/update.sh) v1.0.0
```

</div>

اسکریپت بایگانی را دانلود و با SHA256 صحت آن را بررسی می‌کند، سپس سرویس را متوقف می‌کند، فایل‌های اجرایی را جایگزین می‌کند، داده‌ها را مهاجرت می‌دهد و سرویس را دوباره راه می‌اندازد. پوشهٔ <span dir="ltr">`db/`</span> شامل داده‌های TLS و کلاینت‌ها حفظ می‌شود و نصب وابستگی‌ها انجام نمی‌شود. واحد systemd فقط در صورت تغییر و پس از تهیهٔ نسخهٔ پشتیبان جایگزین می‌شود. برای نصب مجدد کامل از <span dir="ltr">`install.sh --force`</span> استفاده کنید.

---

## پیکربندی

| مسیر | محتویات |
| --- | --- |
| <span dir="ltr">`/usr/local/nexcore-s-ui/sui`</span> | فایل اجرایی اصلی |
| <span dir="ltr">`/usr/local/nexcore-s-ui/bin/sing-box`</span> | فرایند فرزند · sing-box |
| <span dir="ltr">`/usr/local/nexcore-s-ui/db/nexcore-s-ui.db`</span> | پایگاه دادهٔ SQLite · اشتراک‌ها و کلاینت‌ها / TLS / API |
| <span dir="ltr">`/etc/systemd/system/nexcore-s-ui.service`</span> | systemd |
| <span dir="ltr">`/usr/bin/nexcore-s-ui`</span> | رابط خط فرمان مدیریت → <span dir="ltr">`/usr/local/nexcore-s-ui/nexcore-s-ui.sh`</span> |

### متغیرهای محیطی

| متغیر | پیش‌فرض | توضیحات |
| --- | --- | --- |
| <span dir="ltr">`SUI_DB_FOLDER`</span> | <span dir="ltr">`<binary dir>/db`</span> | پوشهٔ پایگاه داده |
| <span dir="ltr">`SUI_BIN_FOLDER`</span> | <span dir="ltr">`bin`</span> | پوشهٔ فایل‌های اجرایی · sing-box |
| <span dir="ltr">`SUI_LOG_LEVEL`</span> | <span dir="ltr">`info`</span> | <span dir="ltr">`debug`</span> / <span dir="ltr">`info`</span> / <span dir="ltr">`warn`</span> / <span dir="ltr">`error`</span> |
| <span dir="ltr">`SUI_DEBUG`</span> | <span dir="ltr">`false`</span> | حالت اشکال‌زدایی |
| <span dir="ltr">`GH_OWNER`</span> / <span dir="ltr">`GH_REPO`</span> | اسکریپت‌ها را ببینید: [install.sh](install.sh) / [update.sh](update.sh) | منبع به‌روزرسانی (<span dir="ltr">`install.sh`</span> / <span dir="ltr">`update.sh`</span>) |
| <span dir="ltr">`INSTALL_DIR`</span> | <span dir="ltr">`/usr/local/nexcore-s-ui`</span> | پوشهٔ نصب |

---

## اجرای هم‌زمان با [alireza0/s-ui](https://github.com/alireza0/s-ui)

مسیرها، سرویس‌ها، پایگاه‌های داده و فرمان‌های دو پنل از هم جدا هستند. برای هر پنل پورت‌های متفاوتی تعیین کنید.

| مؤلفه | پروژهٔ اصلی <span dir="ltr">`s-ui`</span> | <span dir="ltr">`nexcore-s-ui`</span> |
| --- | --- | --- |
| پوشهٔ نصب | <span dir="ltr">`/usr/local/s-ui/`</span> | <span dir="ltr">`/usr/local/nexcore-s-ui/`</span> |
| پایگاه داده | <span dir="ltr">`db/s-ui.db`</span> | <span dir="ltr">`db/nexcore-s-ui.db`</span> |
| systemd | <span dir="ltr">`s-ui.service`</span> | <span dir="ltr">`nexcore-s-ui.service`</span> |
| فرمان | <span dir="ltr">`/usr/bin/s-ui`</span> | <span dir="ltr">`/usr/bin/nexcore-s-ui`</span> |
| پورت پیش‌فرض پنل | 2095 | **3095** |
| پورت پیش‌فرض اشتراک | 2096 | **3096** |
| کوکی مرورگر | <span dir="ltr">`s-ui`</span> | <span dir="ltr">`nexcore-s-ui`</span> |
| <span dir="ltr">`sui -v`</span> | <span dir="ltr">`S-UI Panel 1.4.x`</span> | <span dir="ltr">`nexcore-s-ui 1.0.0`</span> |

با حذف <span dir="ltr">`nexcore-s-ui`</span>، پوشهٔ <span dir="ltr">`/usr/local/s-ui/`</span> دست‌نخورده باقی می‌ماند.

---

## توسعه

<div dir="ltr">

```bash
git clone https://github.com/Tovanix2021/nexcore-s-ui.git
cd nexcore-s-ui
./build.sh
```

</div>

اسکریپت فرانت‌اند را می‌سازد، فایل‌های آن را کپی می‌کند و با کامپایل کد Go، فایل اجرایی <span dir="ltr">`./sui`</span> را تولید می‌کند (حدود 75 MB روی Linux و macOS با معماری arm64).

<span dir="ltr">`cd frontend && npm i && npm run build`</span> → <span dir="ltr">`cp -R frontend/dist/* web/html/`</span> → <span dir="ltr">`go build -tags "with_quic,with_grpc,with_utls,with_acme,with_gvisor,with_naive_outbound,with_musl,badlinkname,tfogo_checklinkname0,with_tailscale" -o sui main.go`</span>

### فقط فرانت‌اند

<div dir="ltr">

```bash
cd frontend
npm i
npm run dev    # Vite :3000 · /app/api → :3095
```

</div>

### ساخت و انتشار

با پوش کردن تگ، GitHub Actions ساخت نسخهٔ انتشار را برای 7 معماری Linux و 2 معماری Windows آغاز می‌کند.

<div dir="ltr">

```bash
git tag v1.0.1 && git push origin v1.0.1
```

</div>

---

## قدردانی

[alireza0/s-ui](https://github.com/alireza0/s-ui) · [SagerNet](https://github.com/SagerNet/sing-box) · [Element Plus](https://element-plus.org/) · [Vue 3](https://vuejs.org/) · [Cloudflare API](https://developers.cloudflare.com/api/)

GPL v3

</div>
