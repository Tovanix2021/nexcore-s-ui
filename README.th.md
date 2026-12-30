# NexCore s-ui

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md)<br>
[Português (Brasil)](README.pt-BR.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Русский](README.ru.md) · [Bahasa Indonesia](README.id.md) · [العربية](README.ar.md)<br>
[Türkçe](README.tr.md) · [Tiếng Việt](README.vi.md) · [Українська](README.uk.md) · [فارسی](README.fa.md) · **ภาษาไทย** · [Polski](README.pl.md)

NexCore s-ui เป็นแผงควบคุมสำหรับ sing-box ที่พัฒนาต่อยอดจาก [alireza0/s-ui](https://github.com/alireza0/s-ui) โดยออกแบบให้ใช้งานผ่าน API เป็นหลัก จะใช้งานบนเซิร์ฟเวอร์เครื่องเดียว หรือจะติดตั้งอัตโนมัติแล้วจัดการโหนดผ่านบริการส่วนกลางก็ได้

> ส่วนติดต่อผู้ใช้พัฒนาด้วย Vue 3 และ Element Plus มีเอกสาร API และบันทึกคำขอในตัว การติดตั้งและอัปเดตทำงานอัตโนมัติโดยไม่ต้องรอผู้ใช้ป้อนข้อมูล ตัวติดตั้งจะสุ่มพอร์ตและข้อมูลเข้าสู่ระบบ REST API ใช้งานร่วมกับ [nexcore-x-ui](https://github.com/Tovanix2021/nexcore-x-ui) ได้ และ Cloudflare DNS-01 ช่วยออกและต่ออายุใบรับรอง TLS โดยอัตโนมัติ

## Tovanix (โฆษณา)

- **[แพ็กเกจพร็อกซีแบบสมัครสมาชิก](https://tovanix.com/product/proxyhost)** — เชื่อมต่อได้หลายภูมิภาคโดยไม่ต้องดูแลโหนดเอง ใช้แอป Tovanix หรือนำเข้าลิงก์สมัครสมาชิกใน sing-box หรือ Clash
- **[บริการคลาวด์](https://tovanix.com/product/cloud)** — ต้องการดูแลโหนดเองใช่ไหม เลือกเซิร์ฟเวอร์คลาวด์ขนาดเล็ก VPS หรือเซิร์ฟเวอร์แบบใช้ทรัพยากรทั้งเครื่องสำหรับ NexCore s-ui ตามภูมิภาคและทรัพยากรที่ต้องการ

| ประเภท IP ของ VPS | พื้นที่ให้บริการ (ธันวาคม 2026) |
| --- | --- |
| Residential IP (IP ที่พักอาศัย) | ฮ่องกง, จีน; ไต้หวัน, จีน; ญี่ปุ่น; เกาหลีใต้; เวียดนาม; สหรัฐอเมริกา; สหราชอาณาจักร; เยอรมนี |
| Native IP (IP ท้องถิ่น) | ฮ่องกง, จีน; ไต้หวัน, จีน; ญี่ปุ่น; เกาหลีใต้; สิงคโปร์; เวียดนาม; สหรัฐอเมริกา; สหราชอาณาจักร; เยอรมนี |
| Dual-ISP | ฮ่องกง, จีน; ไต้หวัน, จีน; ญี่ปุ่น; เกาหลีใต้; มาเลเซีย; ฟิลิปปินส์; เวียดนาม; สหรัฐอเมริกา; สหราชอาณาจักร; เยอรมนี; ฝรั่งเศส; สเปน |
| Residential IP แบบไดนามิก | ไต้หวัน, จีน |

[เปรียบเทียบแพ็กเกจ VPS และราคารายเดือน →](https://tovanix.com/product/cloud/vps) กรองตามพื้นที่และประเภท IP เพื่อดูว่าขณะนี้มีรายการใดพร้อมให้บริการบ้าง

---

## ความต้องการของระบบ

- **ระบบที่แนะนำและผ่านการทดสอบแล้ว** — Ubuntu 24.04 LTS
- **ระบบที่รองรับ** — Ubuntu 20.04+ / Debian 11+ / CentOS Stream 8+ / OpenCloudOS / Linux + systemd
- **สถาปัตยกรรม** — `amd64` / `arm64` / `386` / `armv5` / `armv6` / `armv7` / `s390x`
- เรียกใช้ด้วยสิทธิ์ root เพื่อใช้งานพอร์ต 80/443 ใบรับรอง ACME และอุปกรณ์ TUN รุ่นที่คอมไพล์แบบสแตติกด้วย musl ไม่ขึ้นกับเวอร์ชัน glibc ของเครื่องโฮสต์

---

## การติดตั้ง

**รุ่นล่าสุด**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh)
```

**ระบุเวอร์ชัน**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh) v1.0.0
```

**บังคับติดตั้งใหม่โดยไม่ลบฐานข้อมูล**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh) --force
```

> เมื่อติดตั้งครั้งแรก ให้บันทึกชื่อผู้ใช้และรหัสผ่านที่ระบบสุ่มให้ รวมถึง URL ของแผงควบคุมไว้ทันที ระบบจะแสดงรหัสผ่านเพียงครั้งเดียว หากทำหาย ให้ตั้งค่าใหม่จากเมนู `nexcore-s-ui`

**ตัวอย่างผลลัพธ์**

```
NexCore s-ui
พอร์ตของแผงควบคุม: 3095
เส้นทางของแผงควบคุม: /app/
URL ของแผงควบคุม: http://1.2.3.4:3095/app/
ชื่อผู้ใช้: admin_a3f9k2
รหัสผ่าน: 9KqL4mPzN2vR
```

---

## คำสั่งจัดการ (`nexcore-s-ui` CLI)

### บริการ

```text
nexcore-s-ui                      เปิดเมนูแบบโต้ตอบ
nexcore-s-ui start|stop|restart   เริ่ม หยุด หรือเริ่มใหม่
nexcore-s-ui status               แสดงสถานะ
nexcore-s-ui enable|disable       เปิดหรือปิดการเริ่มบริการอัตโนมัติเมื่อบูตเครื่อง
nexcore-s-ui log                  ดูบันทึก
```

### การติดตั้งและถอนการติดตั้ง

```text
nexcore-s-ui install [tag]   ติดตั้งหรืออัปเกรด
nexcore-s-ui update [tag]    เหมือนการติดตั้ง แต่เก็บฐานข้อมูลเดิมไว้
nexcore-s-ui uninstall       ถอนการติดตั้งและลบข้อมูล
```

### ข้อมูลเข้าสู่ระบบและพอร์ต

```text
sui admin -show                         แสดงผู้ดูแลระบบปัจจุบัน
sui admin -username <u> -password <p>   เปลี่ยนชื่อผู้ใช้และรหัสผ่าน
sui setting -port <N>                   เปลี่ยนพอร์ตแผงควบคุม
sui setting -path </app/>               เปลี่ยนพาธแผงควบคุม
sui setting -subPort <N>                เปลี่ยนพอร์ตสมัครสมาชิก
sui setting -show                       แสดงการตั้งค่า
sui uri                                 แสดง URL ในเครือข่าย LAN และ URL สาธารณะ
```

`/usr/local/nexcore-s-ui/sui` คือไฟล์ปฏิบัติการ ส่วน `nexcore-s-ui` ใช้จัดการการติดตั้งและ systemd

แสดงคำสั่งทั้งหมด: `nexcore-s-ui help`

---

## ความสามารถของแผงควบคุม

- สถานะ CPU หน่วยความจำ ดิสก์ เครือข่าย และแกนประมวลผลพร็อกซี · sing-box · goroutines
- **โปรโตคอลขาเข้า** — VLESS / VMess / Trojan / Shadowsocks / ShadowTLS / Hysteria(2) / Naive / TUIC / AnyTLS / WireGuard / Tailscale / Warp / Tor / SSH / Reality / ECH / XTLS
- **กฎ** — ชุดกฎและค่าที่ตั้งไว้ล่วงหน้าสำหรับบล็อกโฆษณา มัลแวร์ และฟิชชิง หรือเชื่อมต่อโดยตรงไปยังปลายทางในจีนแผ่นดินใหญ่และที่อยู่ IP ส่วนตัว
- **การสมัครสมาชิก** — ลิงก์รูปแบบดั้งเดิม JSON, Clash และรหัส QR พร้อมรายละเอียดปริมาณการใช้งานและวันหมดอายุ
- **TLS** — ใบรับรอง / Reality / ECH / ACME (Cloudflare)
- **ปริมาณรับส่งข้อมูล** — ปริมาณการใช้งานแยกตามช่องทางขาเข้า ขาออก และผู้ใช้ พร้อมรายชื่อไคลเอนต์ห้าอันดับแรกที่รับส่งข้อมูลมากที่สุด
- **API** — ตั้งชื่อ กำหนดวันหมดอายุ และเพิกถอนโทเค็นได้ ระบบจะแสดงค่าลับเพียงครั้งเดียว
- **บันทึกการเข้าถึง** — กรอง ดูทีละหน้า หรือล้างบันทึกคำขอที่ส่งไปยัง `/apiv2/*` และ `/api/v1/*` แต่ละรายการจะบันทึกเมธอด พาธ สถานะ เวลาตอบสนอง IP และป้ายกำกับโทเค็น

---

## ใบรับรอง TLS ผ่าน Cloudflare

เปิดการตั้งค่า TLS แล้วเลือกออกใบรับรองผ่าน Cloudflare

1. ป้อนโทเค็น API ของ Cloudflare ที่มีสิทธิ์ `Zone:DNS:Edit + Zone:Read` หรือใช้ Global Key แล้วป้อนที่อยู่อีเมลสำหรับ ACME
2. เลือกโดเมนและคำนำหน้า (สุ่ม กำหนดเอง หรือใช้โดเมนราก) ป้อน IP สาธารณะหรือให้ระบบตรวจหา แล้วเลือกว่าจะใช้พร็อกซีของ Cloudflare หรือไม่
3. ตั้งชื่อชุดการตั้งค่า TLS แล้วส่ง แผงควบคุมจะเพิ่มระเบียน A และส่งการตั้งค่า ACME ให้ sing-box ซึ่งจะจัดการการตรวจสอบ DNS-01 และการต่ออายุใบรับรองเมื่อเริ่มทำงาน

**ตัวอย่างการเชื่อมต่อระบบ**

```bash
TOKEN=...  ; CF=...  ; BASE=http://node:3095/app/api/v1

# แสดงรายการโซน DNS
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST -d "{\"token\":\"$CF\"}" $BASE/sui/cloudflare/zones

# เพิ่มระเบียน A โดยสุ่มคำนำหน้า
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST $BASE/sui/cloudflare/dns/upsert-a -d "{
    \"token\":\"$CF\",\"zoneId\":\"<zone-id>\",
    \"random\":true,\"prefix\":\"nodeA\",
    \"ip\":\"1.2.3.4\",\"proxied\":false}"

# สร้างรายการ TLS พร้อมการตั้งค่า ACME
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST $BASE/sui/cloudflare/tls/issue -d "{
    \"name\":\"cf-auto\",\"fqdn\":\"nodeA-x9k3m2.example.com\",
    \"email\":\"a@b.c\",\"token\":\"$CF\"}"
```

---

## REST API

ดูเอกสารอ้างอิง REST ฉบับเต็มได้ในคอนโซล API ของแผงควบคุม

`/api/v1`

| คำนำหน้า | การยืนยันตัวตน | การตอบกลับ | วัตถุประสงค์ |
| --- | --- | --- | --- |
| `/api/*` | session cookie | `{success, msg, obj}` | ส่วนติดต่อผู้ใช้ของแผงควบคุม |
| `/apiv2/*` | Bearer / X-API-Token / Token | `{success, msg, obj}` | สคริปต์ |
| `/api/v1/*` | Bearer / X-API-Token | `{data}` / `{error,code,message,details}` | ตัวควบคุมส่วนกลาง |

| ทรัพยากร | จุดปลาย API |
| --- | --- |
| ตรวจสอบการเชื่อมต่อ | `GET /api/v1/health` |
| ตรวจสอบการยืนยันตัวตน | `GET /api/v1/me` |
| เซิร์ฟเวอร์ | `GET /server/status` |
| sing-box | `GET /xray/status` · `POST /xray/restart` · `GET /xray/config` · `GET /xray/logs` |
| โปรโตคอลขาเข้า | `GET\|POST /inbounds` · `GET\|PUT\|DELETE /inbounds/:id` |
| เส้นทางขาออก | `GET\|POST /outbounds` · `GET\|PUT\|DELETE /outbounds/:id` |
| ปลายทางบริการ / TLS | `GET /endpoints` · `GET /services` · `GET /tls` |
| ไคลเอนต์ | `GET /clients` · `GET /clients/:identifier/traffic` · `POST /clients/:identifier/reset-traffic` |
| ผู้ใช้ที่ออนไลน์ | `GET /onlines` · `GET /online-ips[/:tag]` · `GET /online-ips-by-email` |
| ปริมาณรับส่งข้อมูล | `GET /traffic` · `GET /traffic/live` |
| Tokens | `GET\|POST /tokens` · `DELETE /tokens/:id` |
| การตั้งค่า | `GET\|PATCH /settings` |
| บันทึกการเข้าถึง | `GET\|DELETE /access-logs` |
| ระบบ | `POST /system/restart-panel` |
| Cloudflare (s-ui) | `POST /sui/cloudflare/zones` · `POST /sui/cloudflare/dns/upsert-a` · `POST /sui/cloudflare/tls/issue` |
| sing-box (s-ui) | `GET /sui/singbox/raw-config` · `GET /sui/subscription-uri` |

**ตัวอย่างการเชื่อมต่อระบบ**

```bash
TOKEN=...  ; BASE=http://node:3095/app/api/v1

# สถานะการทำงาน
curl $BASE/health

# ข้อมูลระบุตัวตนปัจจุบัน
curl -H "Authorization: Bearer $TOKEN" $BASE/me

# แสดงรายการช่องทางขาเข้า
curl -H "Authorization: Bearer $TOKEN" $BASE/inbounds

# เปลี่ยนพอร์ตสมัครสมาชิก
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X PATCH $BASE/settings -d '{"subPort":3199}'

# ปริมาณรับส่งข้อมูลของไคลเอนต์
curl -H "Authorization: Bearer $TOKEN" $BASE/clients/alice/traffic
```

---

## การใช้งานร่วมกับ [nexcore-x-ui](https://github.com/Tovanix2021/nexcore-x-ui)

พาธ ส่วนหัว รูปแบบการตอบกลับ รหัสสถานะ HTTP รหัสข้อผิดพลาด และเวลาประทับ Unix ในหน่วยมิลลิวินาทีตรงกัน ให้เปลี่ยน URL หลักตามตัวอย่างด้านล่าง

```diff
- HOST=https://x-node.example.com/api/v1     # nexcore-x-ui
+ HOST=https://s-node.example.com/app/api/v1 # nexcore-s-ui
  # Authorization: Bearer <token>
  # {data} / {error,code,message}
  # HTTP
```

ยังคงใช้พาธ `xray` เพื่อให้ทำงานร่วมกันได้ การตั้งค่าขาเข้าใช้รูปแบบของ sing-box ไม่ใช่ Xray ให้เลือกสคีมาที่ถูกต้องตามค่า `impl` ที่ได้จาก `/health`

---

## การอัปเดตออนไลน์

**ผ่าน CLI ที่ติดตั้งไว้**

```bash
nexcore-s-ui update            # รุ่นล่าสุด
nexcore-s-ui update v1.0.0     # ระบุแท็ก
```

**สคริปต์แบบสแตนด์อโลน**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/update.sh)
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/update.sh) v1.0.0
```

สคริปต์จะดาวน์โหลดไฟล์เก็บถาวร ตรวจสอบด้วย SHA256 หยุดบริการ แทนที่ไฟล์ไบนารี ย้ายข้อมูล แล้วเริ่มบริการใหม่ โดยจะเก็บ `db/` รวมถึงข้อมูล TLS และไคลเอนต์ไว้ และข้ามการติดตั้งแพ็กเกจที่จำเป็น สคริปต์จะสำรองยูนิต systemd ก่อนแทนที่เฉพาะเมื่อมีการเปลี่ยนแปลงเท่านั้น หากต้องการติดตั้งใหม่ทั้งหมด ให้ใช้ `install.sh --force`

---

## การกำหนดค่า

| พาธ | เนื้อหา |
| --- | --- |
| `/usr/local/nexcore-s-ui/sui` | ไฟล์ปฏิบัติการหลัก |
| `/usr/local/nexcore-s-ui/bin/sing-box` | โพรเซสลูก · sing-box |
| `/usr/local/nexcore-s-ui/db/nexcore-s-ui.db` | ฐานข้อมูล SQLite · การสมัครสมาชิกและไคลเอนต์ / TLS / API |
| `/etc/systemd/system/nexcore-s-ui.service` | systemd |
| `/usr/bin/nexcore-s-ui` | CLI สำหรับจัดการระบบ → `/usr/local/nexcore-s-ui/nexcore-s-ui.sh` |

### ตัวแปรสภาพแวดล้อม

| ตัวแปร | ค่าเริ่มต้น | คำอธิบาย |
| --- | --- | --- |
| `SUI_DB_FOLDER` | `<binary dir>/db` | ไดเรกทอรีฐานข้อมูล |
| `SUI_BIN_FOLDER` | `bin` | ไดเรกทอรีไฟล์ปฏิบัติการ · sing-box |
| `SUI_LOG_LEVEL` | `info` | `debug` / `info` / `warn` / `error` |
| `SUI_DEBUG` | `false` | โหมดดีบัก |
| `GH_OWNER` / `GH_REPO` | ดูสคริปต์: [install.sh](install.sh) / [update.sh](update.sh) | แหล่งอัปเดต (`install.sh` / `update.sh`) |
| `INSTALL_DIR` | `/usr/local/nexcore-s-ui` | ไดเรกทอรีติดตั้ง |

---

## การใช้งานควบคู่กับ [alireza0/s-ui](https://github.com/alireza0/s-ui)

แผงควบคุมทั้งสองใช้พาธ บริการ ฐานข้อมูล และคำสั่งแยกกัน ให้กำหนดพอร์ตของแต่ละแผงไม่ให้ซ้ำกัน

| องค์ประกอบ | โครงการต้นทาง `s-ui` | `nexcore-s-ui` |
| --- | --- | --- |
| ไดเรกทอรีติดตั้ง | `/usr/local/s-ui/` | `/usr/local/nexcore-s-ui/` |
| ฐานข้อมูล | `db/s-ui.db` | `db/nexcore-s-ui.db` |
| systemd | `s-ui.service` | `nexcore-s-ui.service` |
| คำสั่ง | `/usr/bin/s-ui` | `/usr/bin/nexcore-s-ui` |
| พอร์ตเริ่มต้นของแผงควบคุม | 2095 | **3095** |
| พอร์ตเริ่มต้นสำหรับสมัครสมาชิก | 2096 | **3096** |
| คุกกี้ของเบราว์เซอร์ | `s-ui` | `nexcore-s-ui` |
| `sui -v` | `S-UI Panel 1.4.x` | `nexcore-s-ui 1.0.0` |

การถอนการติดตั้ง `nexcore-s-ui` จะไม่กระทบกับ `/usr/local/s-ui/`

---

## การพัฒนา

```bash
git clone https://github.com/Tovanix2021/nexcore-s-ui.git
cd nexcore-s-ui
./build.sh
```

สคริปต์จะบิลด์ส่วนหน้า คัดลอกไฟล์ทรัพยากร แล้วคอมไพล์โปรแกรม Go เป็นไฟล์ไบนารี `./sui` (ประมาณ 75 MB บน Linux และ macOS arm64)

`cd frontend && npm i && npm run build` → `cp -R frontend/dist/* web/html/` → `go build -tags "with_quic,with_grpc,with_utls,with_acme,with_gvisor,with_naive_outbound,with_musl,badlinkname,tfogo_checklinkname0,with_tailscale" -o sui main.go`

### เฉพาะส่วนหน้า

```bash
cd frontend
npm i
npm run dev    # Vite :3000 · /app/api → :3095
```

### การสร้างและเผยแพร่รุ่น

เมื่อพุชแท็ก GitHub Actions จะเริ่มบิลด์รุ่นเผยแพร่สำหรับ Linux เจ็ดสถาปัตยกรรมและ Windows สองสถาปัตยกรรม

```bash
git tag v1.0.1 && git push origin v1.0.1
```

---

## กิตติกรรมประกาศ

[alireza0/s-ui](https://github.com/alireza0/s-ui) · [SagerNet](https://github.com/SagerNet/sing-box) · [Element Plus](https://element-plus.org/) · [Vue 3](https://vuejs.org/) · [Cloudflare API](https://developers.cloudflare.com/api/)

GPL v3
