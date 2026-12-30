# NexCore s-ui

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md)<br>
[Português (Brasil)](README.pt-BR.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Русский](README.ru.md) · [Bahasa Indonesia](README.id.md) · **العربية**<br>
[Türkçe](README.tr.md) · [Tiếng Việt](README.vi.md) · [Українська](README.uk.md) · [فارسی](README.fa.md) · [ภาษาไทย](README.th.md) · [Polski](README.pl.md)

<div dir="rtl">

NexCore s-ui لوحة تحكم لإدارة sing-box، مبنية على [alireza0/s-ui](https://github.com/alireza0/s-ui) ومصممة لتكون واجهة API وسيلة التحكم الأساسية. شغّلها على خادم واحد أو أتمت النشر وأدر العُقد من خدمة مركزية.

> تتضمن الواجهة المبنية باستخدام Vue 3 وElement Plus توثيق API وسجلات الطلبات. يجري التثبيت والتحديث دون تدخل يدوي. يختار برنامج التثبيت منفذًا وبيانات دخول عشوائية. تتطابق واجهة REST API مع واجهة [nexcore-x-ui](https://github.com/Tovanix2021/nexcore-x-ui). تتيح آلية DNS-01 من Cloudflare إصدار شهادات TLS وتجديدها تلقائيًا.

## Tovanix (إعلان)

- **[اشتراك البروكسي](https://tovanix.com/product/proxyhost)** — اتصل بمناطق متعددة دون تشغيل عُقد خاصة بك. استخدم تطبيق Tovanix أو استورد رابط الاشتراك في sing-box أو Clash.
- **[الخدمات السحابية](https://tovanix.com/product/cloud)** — هل تستضيف عُقدك بنفسك؟ اختر خادمًا سحابيًا خفيفًا أو خادم VPS أو خادمًا مخصصًا لتشغيل NexCore s-ui حسب المنطقة والموارد التي تحتاج إليها.

| نوع عنوان IP لخادم VPS | المواقع المتاحة (ديسمبر 2026) |
| --- | --- |
| IP سكني | هونغ كونغ، الصين؛ تايوان، الصين؛ اليابان؛ كوريا الجنوبية؛ فيتنام؛ الولايات المتحدة؛ المملكة المتحدة؛ ألمانيا |
| IP أصلي | هونغ كونغ، الصين؛ تايوان، الصين؛ اليابان؛ كوريا الجنوبية؛ سنغافورة؛ فيتنام؛ الولايات المتحدة؛ المملكة المتحدة؛ ألمانيا |
| ISP مزدوج | هونغ كونغ، الصين؛ تايوان، الصين؛ اليابان؛ كوريا الجنوبية؛ ماليزيا؛ الفلبين؛ فيتنام؛ الولايات المتحدة؛ المملكة المتحدة؛ ألمانيا؛ فرنسا؛ إسبانيا |
| IP سكني ديناميكي | تايوان، الصين |

[قارن باقات VPS وأسعارها الشهرية ←](https://tovanix.com/product/cloud/vps) صفِّ النتائج حسب الموقع ونوع عنوان IP للتحقق من التوافر الحالي.

---

## متطلبات النظام

- **الأنظمة الموصى بها والمختبرة** — Ubuntu 24.04 LTS
- **الأنظمة المتوافقة** — Ubuntu 20.04+ / Debian 11+ / CentOS Stream 8+ / OpenCloudOS / Linux + systemd
- **المعماريات** — <span dir="ltr">`amd64`</span> / <span dir="ltr">`arm64`</span> / <span dir="ltr">`386`</span> / <span dir="ltr">`armv5`</span> / <span dir="ltr">`armv6`</span> / <span dir="ltr">`armv7`</span> / <span dir="ltr">`s390x`</span>
- شغّل اللوحة بصلاحيات root لاستخدام المنفذين 80/443 وشهادات ACME وأجهزة TUN. لا تعتمد إصدارات musl ذات الربط الساكن على إصدار glibc في النظام المضيف.

---

## التثبيت

**أحدث إصدار**

<div dir="ltr">

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh)
```

</div>

**إصدار محدد**

<div dir="ltr">

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh) v1.0.0
```

</div>

**فرض إعادة التثبيت دون حذف قاعدة البيانات**

<div dir="ltr">

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh) --force
```

</div>

> عند التثبيت لأول مرة، احفظ فورًا اسم المستخدم وكلمة المرور المولّدين عشوائيًا وعنوان URL للوحة. تظهر كلمة المرور مرة واحدة فقط. إذا فقدتها، فأعد تعيينها من قائمة <span dir="ltr">`nexcore-s-ui`</span>.

**مثال على المخرجات**

<div dir="ltr">

```
NexCore s-ui
منفذ اللوحة: 3095
مسار اللوحة: /app/
رابط اللوحة: http://1.2.3.4:3095/app/
اسم المستخدم: admin_a3f9k2
كلمة المرور: 9KqL4mPzN2vR
```

</div>

---

## أوامر الإدارة (<span dir="ltr">`nexcore-s-ui`</span> CLI)

### الخدمة

<div dir="ltr">

```text
nexcore-s-ui                      فتح القائمة التفاعلية
nexcore-s-ui start|stop|restart   تشغيل الخدمة أو إيقافها أو إعادة تشغيلها
nexcore-s-ui status               عرض الحالة
nexcore-s-ui enable|disable       تفعيل التشغيل عند إقلاع النظام أو تعطيله
nexcore-s-ui log                  عرض السجلات
```

</div>

### التثبيت والإزالة

<div dir="ltr">

```text
nexcore-s-ui install [tag]   تثبيت أو ترقية
nexcore-s-ui update [tag]    مثل التثبيت مع الاحتفاظ بقاعدة البيانات
nexcore-s-ui uninstall       إلغاء التثبيت وحذف البيانات
```

</div>

### بيانات الدخول والمنافذ

<div dir="ltr">

```text
sui admin -show                         عرض حساب المسؤول الحالي
sui admin -username <u> -password <p>   تغيير اسم المستخدم وكلمة المرور
sui setting -port <N>                   تغيير منفذ اللوحة
sui setting -path </app/>               تغيير مسار اللوحة
sui setting -subPort <N>                تغيير منفذ الاشتراك
sui setting -show                       عرض الإعدادات
sui uri                                 عرض روابط الوصول عبر الشبكة المحلية والإنترنت
```

</div>

<span dir="ltr">`/usr/local/nexcore-s-ui/sui`</span> هو الملف التنفيذي. يتولى <span dir="ltr">`nexcore-s-ui`</span> إدارة التثبيت وsystemd.

عرض جميع الأوامر: <span dir="ltr">`nexcore-s-ui help`</span>

---

## ميزات اللوحة

- حالة المعالج والذاكرة والقرص والشبكة والنواة · sing-box · goroutines
- **بروتوكولات الاتصالات الواردة** — VLESS / VMess / Trojan / Shadowsocks / ShadowTLS / Hysteria(2) / Naive / TUIC / AnyTLS / WireGuard / Tailscale / Warp / Tor / SSH / Reality / ECH / XTLS
- **القواعد** — مجموعات قواعد وإعدادات مسبقة لحظر الإعلانات والبرمجيات الخبيثة والتصيد الاحتيالي أو للاتصال المباشر بوجهات في بر الصين الرئيسي وبعناوين IP الخاصة.
- **الاشتراكات** — روابط بصيغ البروتوكولات الأصلية وJSON وClash ورموز QR مع تفاصيل الاستهلاك وانتهاء الصلاحية.
- **TLS** — الشهادات / Reality / ECH / ACME (Cloudflare)
- **حركة البيانات** — الاستهلاك حسب المدخل والمخرج والمستخدم، وأعلى 5 عملاء استهلاكًا.
- **API** — رموز مسمّاة يمكن تحديد مدة صلاحيتها وإلغاؤها. تظهر القيمة السرية مرة واحدة.
- **سجلات الوصول** — تصفية الطلبات الموجّهة إلى <span dir="ltr">`/apiv2/*`</span> و<span dir="ltr">`/api/v1/*`</span> أو تصفحها حسب الصفحة أو مسحها. يتضمن كل سجل طريقة الطلب والمسار والحالة وزمن الاستجابة وعنوان IP وتسمية الرمز.

---

## شهادات TLS عبر Cloudflare

افتح إعدادات TLS واختر إصدار الشهادة عبر Cloudflare.

1. أدخل رمز API من Cloudflare بصلاحيات <span dir="ltr">`Zone:DNS:Edit + Zone:Read`</span> أو مفتاح الحساب الشامل (Global Key)، وأدخل عنوان البريد الإلكتروني الخاص بـ ACME.
2. اختر النطاق والبادئة (عشوائية أو مخصصة أو النطاق الجذر). أدخل عنوان IP العام أو اكتشفه تلقائيًا، وحدد ما إذا كنت تريد تمرير الحركة عبر بروكسي Cloudflare.
3. سمِّ إعداد TLS ثم أرسله. تضيف اللوحة سجل A وتمرر إعدادات ACME إلى sing-box الذي يتولى التحقق عبر DNS-01 والتجديد عند بدء التشغيل.

**مثال على التكامل**

<div dir="ltr">

```bash
TOKEN=...  ; CF=...  ; BASE=http://node:3095/app/api/v1

# عرض مناطق DNS
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST -d "{\"token\":\"$CF\"}" $BASE/sui/cloudflare/zones

# إضافة سجل A ببادئة عشوائية
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST $BASE/sui/cloudflare/dns/upsert-a -d "{
    \"token\":\"$CF\",\"zoneId\":\"<zone-id>\",
    \"random\":true,\"prefix\":\"nodeA\",
    \"ip\":\"1.2.3.4\",\"proxied\":false}"

# إنشاء إدخال TLS بإعدادات ACME
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST $BASE/sui/cloudflare/tls/issue -d "{
    \"name\":\"cf-auto\",\"fqdn\":\"nodeA-x9k3m2.example.com\",
    \"email\":\"a@b.c\",\"token\":\"$CF\"}"
```

</div>

---

## REST API

ستجد مرجع REST الكامل في وحدة تحكم API باللوحة.

<span dir="ltr">`/api/v1`</span>

| البادئة | المصادقة | الاستجابة | الغرض |
| --- | --- | --- | --- |
| <span dir="ltr">`/api/*`</span> | session cookie | <span dir="ltr">`{success, msg, obj}`</span> | واجهة اللوحة |
| <span dir="ltr">`/apiv2/*`</span> | Bearer / X-API-Token / Token | <span dir="ltr">`{success, msg, obj}`</span> | البرامج النصية |
| <span dir="ltr">`/api/v1/*`</span> | Bearer / X-API-Token | <span dir="ltr">`{data}`</span> / <span dir="ltr">`{error,code,message,details}`</span> | وحدة التحكم المركزية |

| المورد | نقاط النهاية |
| --- | --- |
| فحص الاتصال | <span dir="ltr">`GET /api/v1/health`</span> |
| فحص المصادقة | <span dir="ltr">`GET /api/v1/me`</span> |
| الخادم | <span dir="ltr">`GET /server/status`</span> |
| sing-box | <span dir="ltr">`GET /xray/status`</span> · <span dir="ltr">`POST /xray/restart`</span> · <span dir="ltr">`GET /xray/config`</span> · <span dir="ltr">`GET /xray/logs`</span> |
| بروتوكولات الاتصالات الواردة | <span dir="ltr">`GET\|POST /inbounds`</span> · <span dir="ltr">`GET\|PUT\|DELETE /inbounds/:id`</span> |
| المخارج | <span dir="ltr">`GET\|POST /outbounds`</span> · <span dir="ltr">`GET\|PUT\|DELETE /outbounds/:id`</span> |
| نقاط نهاية الخدمات / TLS | <span dir="ltr">`GET /endpoints`</span> · <span dir="ltr">`GET /services`</span> · <span dir="ltr">`GET /tls`</span> |
| العملاء | <span dir="ltr">`GET /clients`</span> · <span dir="ltr">`GET /clients/:identifier/traffic`</span> · <span dir="ltr">`POST /clients/:identifier/reset-traffic`</span> |
| المستخدمون المتصلون | <span dir="ltr">`GET /onlines`</span> · <span dir="ltr">`GET /online-ips[/:tag]`</span> · <span dir="ltr">`GET /online-ips-by-email`</span> |
| حركة البيانات | <span dir="ltr">`GET /traffic`</span> · <span dir="ltr">`GET /traffic/live`</span> |
| Tokens | <span dir="ltr">`GET\|POST /tokens`</span> · <span dir="ltr">`DELETE /tokens/:id`</span> |
| الإعدادات | <span dir="ltr">`GET\|PATCH /settings`</span> |
| سجلات الوصول | <span dir="ltr">`GET\|DELETE /access-logs`</span> |
| النظام | <span dir="ltr">`POST /system/restart-panel`</span> |
| Cloudflare (s-ui) | <span dir="ltr">`POST /sui/cloudflare/zones`</span> · <span dir="ltr">`POST /sui/cloudflare/dns/upsert-a`</span> · <span dir="ltr">`POST /sui/cloudflare/tls/issue`</span> |
| sing-box (s-ui) | <span dir="ltr">`GET /sui/singbox/raw-config`</span> · <span dir="ltr">`GET /sui/subscription-uri`</span> |

**مثال على التكامل**

<div dir="ltr">

```bash
TOKEN=...  ; BASE=http://node:3095/app/api/v1

# حالة الخدمة
curl $BASE/health

# الهوية الحالية
curl -H "Authorization: Bearer $TOKEN" $BASE/me

# عرض المداخل
curl -H "Authorization: Bearer $TOKEN" $BASE/inbounds

# تغيير منفذ الاشتراك
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X PATCH $BASE/settings -d '{"subPort":3199}'

# حركة بيانات العميل
curl -H "Authorization: Bearer $TOKEN" $BASE/clients/alice/traffic
```

</div>

---

## التوافق مع [nexcore-x-ui](https://github.com/Tovanix2021/nexcore-x-ui)

تتطابق المسارات والترويسات وتنسيق الاستجابة ورموز حالة HTTP ورموز الأخطاء والطوابع الزمنية لنظام Unix بالمللي ثانية. غيّر عنوان URL الأساسي كما هو موضح أدناه.

<div dir="ltr">

```diff
- HOST=https://x-node.example.com/api/v1     # nexcore-x-ui
+ HOST=https://s-node.example.com/app/api/v1 # nexcore-s-ui
  # Authorization: Bearer <token>
  # {data} / {error,code,message}
  # HTTP
```

</div>

احتُفظ بمسار <span dir="ltr">`xray`</span> لضمان التوافق. تتبع إعدادات المداخل صيغة sing-box لا Xray. اختر المخطط الصحيح استنادًا إلى قيمة <span dir="ltr">`impl`</span> التي يعيدها <span dir="ltr">`/health`</span>.

---

## التحديث عبر الإنترنت

**من واجهة سطر الأوامر المثبّتة**

<div dir="ltr">

```bash
nexcore-s-ui update            # أحدث إصدار
nexcore-s-ui update v1.0.0     # وسم محدد
```

</div>

**برنامج نصي مستقل**

<div dir="ltr">

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/update.sh)
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/update.sh) v1.0.0
```

</div>

ينزّل البرنامج النصي الأرشيف ويتحقق من سلامته باستخدام SHA256، ثم يوقف الخدمة ويستبدل الملفات التنفيذية ويرحّل البيانات ويعيد تشغيل الخدمة. يحتفظ بالمجلد <span dir="ltr">`db/`</span> بما فيه بيانات TLS والعملاء، ويتخطى تثبيت التبعيات. لا يستبدل وحدة systemd إلا إذا تغيّرت، ويحفظ نسخة احتياطية منها قبل الاستبدال. لإعادة التثبيت بالكامل، استخدم <span dir="ltr">`install.sh --force`</span>.

---

## الإعدادات

| المسار | المحتويات |
| --- | --- |
| <span dir="ltr">`/usr/local/nexcore-s-ui/sui`</span> | الملف التنفيذي الرئيسي |
| <span dir="ltr">`/usr/local/nexcore-s-ui/bin/sing-box`</span> | العملية الفرعية · sing-box |
| <span dir="ltr">`/usr/local/nexcore-s-ui/db/nexcore-s-ui.db`</span> | قاعدة بيانات SQLite · الاشتراكات والعملاء / TLS / API |
| <span dir="ltr">`/etc/systemd/system/nexcore-s-ui.service`</span> | systemd |
| <span dir="ltr">`/usr/bin/nexcore-s-ui`</span> | واجهة سطر الأوامر للإدارة → <span dir="ltr">`/usr/local/nexcore-s-ui/nexcore-s-ui.sh`</span> |

### متغيرات البيئة

| المتغير | القيمة الافتراضية | الوصف |
| --- | --- | --- |
| <span dir="ltr">`SUI_DB_FOLDER`</span> | <span dir="ltr">`<binary dir>/db`</span> | مجلد قاعدة البيانات |
| <span dir="ltr">`SUI_BIN_FOLDER`</span> | <span dir="ltr">`bin`</span> | مجلد الملفات التنفيذية · sing-box |
| <span dir="ltr">`SUI_LOG_LEVEL`</span> | <span dir="ltr">`info`</span> | <span dir="ltr">`debug`</span> / <span dir="ltr">`info`</span> / <span dir="ltr">`warn`</span> / <span dir="ltr">`error`</span> |
| <span dir="ltr">`SUI_DEBUG`</span> | <span dir="ltr">`false`</span> | وضع التصحيح |
| <span dir="ltr">`GH_OWNER`</span> / <span dir="ltr">`GH_REPO`</span> | راجع السكربتات: [install.sh](install.sh) / [update.sh](update.sh) | مصدر التحديث (<span dir="ltr">`install.sh`</span> / <span dir="ltr">`update.sh`</span>) |
| <span dir="ltr">`INSTALL_DIR`</span> | <span dir="ltr">`/usr/local/nexcore-s-ui`</span> | مجلد التثبيت |

---

## التشغيل إلى جانب [alireza0/s-ui](https://github.com/alireza0/s-ui)

لكل لوحة مسارات وخدمات وقواعد بيانات وأوامر مستقلة. خصّص منافذ مختلفة لكل منهما.

| المكوّن | المشروع الأصلي <span dir="ltr">`s-ui`</span> | <span dir="ltr">`nexcore-s-ui`</span> |
| --- | --- | --- |
| مجلد التثبيت | <span dir="ltr">`/usr/local/s-ui/`</span> | <span dir="ltr">`/usr/local/nexcore-s-ui/`</span> |
| قاعدة البيانات | <span dir="ltr">`db/s-ui.db`</span> | <span dir="ltr">`db/nexcore-s-ui.db`</span> |
| systemd | <span dir="ltr">`s-ui.service`</span> | <span dir="ltr">`nexcore-s-ui.service`</span> |
| الأمر | <span dir="ltr">`/usr/bin/s-ui`</span> | <span dir="ltr">`/usr/bin/nexcore-s-ui`</span> |
| منفذ اللوحة الافتراضي | 2095 | **3095** |
| منفذ الاشتراك الافتراضي | 2096 | **3096** |
| ملف تعريف ارتباط المتصفح | <span dir="ltr">`s-ui`</span> | <span dir="ltr">`nexcore-s-ui`</span> |
| <span dir="ltr">`sui -v`</span> | <span dir="ltr">`S-UI Panel 1.4.x`</span> | <span dir="ltr">`nexcore-s-ui 1.0.0`</span> |

لا تؤثر إزالة <span dir="ltr">`nexcore-s-ui`</span> في محتويات <span dir="ltr">`/usr/local/s-ui/`</span>.

---

## التطوير

<div dir="ltr">

```bash
git clone https://github.com/Tovanix2021/nexcore-s-ui.git
cd nexcore-s-ui
./build.sh
```

</div>

يبني البرنامج النصي الواجهة الأمامية وينسخ مواردها ثم يترجم شيفرة Go لإنشاء الملف التنفيذي <span dir="ltr">`./sui`</span> (نحو 75 MB على Linux وmacOS بمعمارية arm64).

<span dir="ltr">`cd frontend && npm i && npm run build`</span> → <span dir="ltr">`cp -R frontend/dist/* web/html/`</span> → <span dir="ltr">`go build -tags "with_quic,with_grpc,with_utls,with_acme,with_gvisor,with_naive_outbound,with_musl,badlinkname,tfogo_checklinkname0,with_tailscale" -o sui main.go`</span>

### الواجهة الأمامية فقط

<div dir="ltr">

```bash
cd frontend
npm i
npm run dev    # Vite :3000 · /app/api → :3095
```

</div>

### البناء والإصدار

عند دفع وسم، يبدأ GitHub Actions ببناء حزم الإصدار لسبع معماريات على Linux ومعماريتين على Windows.

<div dir="ltr">

```bash
git tag v1.0.1 && git push origin v1.0.1
```

</div>

---

## شكر وتقدير

[alireza0/s-ui](https://github.com/alireza0/s-ui) · [SagerNet](https://github.com/SagerNet/sing-box) · [Element Plus](https://element-plus.org/) · [Vue 3](https://vuejs.org/) · [Cloudflare API](https://developers.cloudflare.com/api/)

GPL v3

</div>
