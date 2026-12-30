# NexCore s-ui

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md)<br>
[Português (Brasil)](README.pt-BR.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Русский](README.ru.md) · **Bahasa Indonesia** · [العربية](README.ar.md)<br>
[Türkçe](README.tr.md) · [Tiếng Việt](README.vi.md) · [Українська](README.uk.md) · [فارسی](README.fa.md) · [ภาษาไทย](README.th.md) · [Polski](README.pl.md)

NexCore s-ui adalah panel kontrol untuk sing-box berbasis [alireza0/s-ui](https://github.com/alireza0/s-ui) yang mengutamakan API. Jalankan di satu server atau otomatisasikan penerapan dan kelola node dari satu layanan terpusat.

> Antarmuka berbasis Vue 3 dan Element Plus dilengkapi dokumentasi API dan log permintaan. Instalasi dan pembaruan berjalan tanpa interaksi pengguna. Penginstal memilih port serta membuat kredensial secara acak. REST API-nya sesuai dengan [nexcore-x-ui](https://github.com/Tovanix2021/nexcore-x-ui). Cloudflare DNS-01 mengotomatiskan penerbitan dan perpanjangan sertifikat TLS.

## Tovanix (Iklan)

- **[Langganan proksi](https://tovanix.com/product/proxyhost)** — Terhubung ke berbagai wilayah tanpa mengelola node sendiri. Gunakan aplikasi Tovanix atau impor tautan langganan ke sing-box atau Clash.
- **[Layanan cloud](https://tovanix.com/product/cloud)** — Ingin menjalankan node sendiri? Pilih server cloud ringan, VPS, atau server khusus untuk NexCore s-ui sesuai wilayah dan sumber daya yang Anda butuhkan.

| Jenis IP VPS | Lokasi yang tersedia (Desember 2026) |
| --- | --- |
| IP residensial | Hong Kong, Tiongkok; Taiwan, Tiongkok; Jepang; Korea Selatan; Vietnam; Amerika Serikat; Inggris Raya; Jerman |
| IP asli | Hong Kong, Tiongkok; Taiwan, Tiongkok; Jepang; Korea Selatan; Singapura; Vietnam; Amerika Serikat; Inggris Raya; Jerman |
| ISP ganda | Hong Kong, Tiongkok; Taiwan, Tiongkok; Jepang; Korea Selatan; Malaysia; Filipina; Vietnam; Amerika Serikat; Inggris Raya; Jerman; Prancis; Spanyol |
| IP residensial dinamis | Taiwan, Tiongkok |

[Bandingkan paket VPS dan harga bulanan →](https://tovanix.com/product/cloud/vps) Filter berdasarkan lokasi dan jenis IP untuk melihat ketersediaan terkini.

---

## Persyaratan sistem

- **Direkomendasikan dan sudah diuji** — Ubuntu 24.04 LTS
- **Sistem yang kompatibel** — Ubuntu 20.04+ / Debian 11+ / CentOS Stream 8+ / OpenCloudOS / Linux + systemd
- **Arsitektur** — `amd64` / `arm64` / `386` / `armv5` / `armv6` / `armv7` / `s390x`
- Jalankan sebagai root untuk menggunakan port 80/443, sertifikat ACME, dan perangkat TUN. Hasil kompilasi statis dengan musl tidak bergantung pada versi glibc di host.

---

## Instalasi

**Rilis terbaru**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh)
```

**Versi tertentu**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh) v1.0.0
```

**Paksa instalasi ulang tanpa menghapus basis data**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh) --force
```

> Saat pertama kali menginstal, segera simpan nama pengguna dan kata sandi yang dibuat secara acak beserta URL panel. Kata sandi hanya ditampilkan sekali. Jika hilang, atur ulang melalui menu `nexcore-s-ui`.

**Contoh keluaran**

```
NexCore s-ui
Port panel: 3095
Jalur panel: /app/
URL panel: http://1.2.3.4:3095/app/
Nama pengguna: admin_a3f9k2
Kata sandi: 9KqL4mPzN2vR
```

---

## Perintah pengelolaan (`nexcore-s-ui` CLI)

### Layanan

```text
nexcore-s-ui                      Buka menu interaktif
nexcore-s-ui start|stop|restart   Mulai, hentikan, atau mulai ulang
nexcore-s-ui status               Tampilkan status
nexcore-s-ui enable|disable       Aktifkan atau nonaktifkan mulai otomatis saat sistem dinyalakan
nexcore-s-ui log                  Tampilkan log
```

### Instalasi dan penghapusan

```text
nexcore-s-ui install [tag]   Instal atau tingkatkan versi
nexcore-s-ui update [tag]    Sama seperti instalasi, dengan tetap menyimpan basis data
nexcore-s-ui uninstall       Copot pemasangan dan hapus data
```

### Kredensial dan port

```text
sui admin -show                         Tampilkan administrator saat ini
sui admin -username <u> -password <p>   Ubah nama pengguna dan kata sandi
sui setting -port <N>                   Ubah port panel
sui setting -path </app/>               Ubah jalur panel
sui setting -subPort <N>                Ubah port langganan
sui setting -show                       Tampilkan pengaturan
sui uri                                 Tampilkan URL LAN dan publik
```

`/usr/local/nexcore-s-ui/sui` adalah berkas yang dapat dieksekusi. `nexcore-s-ui` mengelola instalasi dan systemd.

Tampilkan semua perintah: `nexcore-s-ui help`

---

## Fitur panel

- Status CPU, memori, disk, jaringan, dan inti proksi · sing-box · goroutines
- **Protokol masuk** — VLESS / VMess / Trojan / Shadowsocks / ShadowTLS / Hysteria(2) / Naive / TUIC / AnyTLS / WireGuard / Tailscale / Warp / Tor / SSH / Reality / ECH / XTLS
- **Aturan** — Kumpulan aturan dan prasetel untuk memblokir iklan, malware, dan phishing atau terhubung langsung ke tujuan di Tiongkok daratan dan alamat IP privat.
- **Langganan** — Tautan asli, JSON, Clash, dan kode QR beserta detail pemakaian dan masa berlaku.
- **TLS** — Sertifikat / Reality / ECH / ACME (Cloudflare)
- **Lalu lintas** — Pemakaian per koneksi masuk, koneksi keluar, dan pengguna, serta lima klien dengan lalu lintas tertinggi.
- **API** — Beri nama token, atur masa berlakunya, atau cabut token. Nilai rahasia hanya ditampilkan sekali.
- **Log akses** — Filter, telusuri per halaman, atau hapus catatan permintaan ke `/apiv2/*` dan `/api/v1/*`. Setiap entri mencatat metode, jalur, status, latensi, IP, dan label token.

---

## Sertifikat TLS Cloudflare

Buka pengaturan TLS dan pilih penerbitan melalui Cloudflare.

1. Masukkan token API Cloudflare dengan izin `Zone:DNS:Edit + Zone:Read` atau Global Key, lalu masukkan alamat email ACME.
2. Pilih domain dan prefiks (acak, kustom, atau domain induk). Masukkan atau deteksi IP publik, lalu tentukan apakah lalu lintas akan melewati proksi Cloudflare.
3. Beri nama konfigurasi TLS lalu kirim. Panel menambahkan rekaman A dan meneruskan pengaturan ACME ke sing-box. Saat dijalankan, sing-box menangani validasi DNS-01 dan perpanjangan sertifikat.

**Contoh integrasi**

```bash
TOKEN=...  ; CF=...  ; BASE=http://node:3095/app/api/v1

# Tampilkan daftar zona
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST -d "{\"token\":\"$CF\"}" $BASE/sui/cloudflare/zones

# Tambahkan rekaman A dengan prefiks acak
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST $BASE/sui/cloudflare/dns/upsert-a -d "{
    \"token\":\"$CF\",\"zoneId\":\"<zone-id>\",
    \"random\":true,\"prefix\":\"nodeA\",
    \"ip\":\"1.2.3.4\",\"proxied\":false}"

# Buat entri TLS dengan pengaturan ACME
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST $BASE/sui/cloudflare/tls/issue -d "{
    \"name\":\"cf-auto\",\"fqdn\":\"nodeA-x9k3m2.example.com\",
    \"email\":\"a@b.c\",\"token\":\"$CF\"}"
```

---

## REST API

Lihat referensi REST lengkap di konsol API panel.

`/api/v1`

| Prefiks | Autentikasi | Respons | Kegunaan |
| --- | --- | --- | --- |
| `/api/*` | session cookie | `{success, msg, obj}` | Antarmuka panel |
| `/apiv2/*` | Bearer / X-API-Token / Token | `{success, msg, obj}` | Skrip |
| `/api/v1/*` | Bearer / X-API-Token | `{data}` / `{error,code,message,details}` | Pengendali pusat |

| Sumber daya | Endpoint |
| --- | --- |
| Pemeriksaan koneksi | `GET /api/v1/health` |
| Pemeriksaan autentikasi | `GET /api/v1/me` |
| Server | `GET /server/status` |
| sing-box | `GET /xray/status` · `POST /xray/restart` · `GET /xray/config` · `GET /xray/logs` |
| Protokol masuk | `GET\|POST /inbounds` · `GET\|PUT\|DELETE /inbounds/:id` |
| Koneksi keluar | `GET\|POST /outbounds` · `GET\|PUT\|DELETE /outbounds/:id` |
| Endpoint layanan / TLS | `GET /endpoints` · `GET /services` · `GET /tls` |
| Klien | `GET /clients` · `GET /clients/:identifier/traffic` · `POST /clients/:identifier/reset-traffic` |
| Pengguna daring | `GET /onlines` · `GET /online-ips[/:tag]` · `GET /online-ips-by-email` |
| Lalu lintas | `GET /traffic` · `GET /traffic/live` |
| Tokens | `GET\|POST /tokens` · `DELETE /tokens/:id` |
| Pengaturan | `GET\|PATCH /settings` |
| Log akses | `GET\|DELETE /access-logs` |
| Sistem | `POST /system/restart-panel` |
| Cloudflare (s-ui) | `POST /sui/cloudflare/zones` · `POST /sui/cloudflare/dns/upsert-a` · `POST /sui/cloudflare/tls/issue` |
| sing-box (s-ui) | `GET /sui/singbox/raw-config` · `GET /sui/subscription-uri` |

**Contoh integrasi**

```bash
TOKEN=...  ; BASE=http://node:3095/app/api/v1

# Status kesehatan layanan
curl $BASE/health

# Identitas saat ini
curl -H "Authorization: Bearer $TOKEN" $BASE/me

# Tampilkan daftar koneksi masuk
curl -H "Authorization: Bearer $TOKEN" $BASE/inbounds

# Ubah port langganan
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X PATCH $BASE/settings -d '{"subPort":3199}'

# Lalu lintas klien
curl -H "Authorization: Bearer $TOKEN" $BASE/clients/alice/traffic
```

---

## Kompatibilitas dengan [nexcore-x-ui](https://github.com/Tovanix2021/nexcore-x-ui)

Jalur, header, format respons, kode status HTTP, kode kesalahan, dan stempel waktu Unix dalam milidetik sama. Ubah URL dasar seperti di bawah ini.

```diff
- HOST=https://x-node.example.com/api/v1     # nexcore-x-ui
+ HOST=https://s-node.example.com/app/api/v1 # nexcore-s-ui
  # Authorization: Bearer <token>
  # {data} / {error,code,message}
  # HTTP
```

Jalur `xray` dipertahankan demi kompatibilitas. Pengaturan koneksi masuk mengikuti sing-box, bukan Xray. Pilih skema yang sesuai berdasarkan nilai `impl` dari `/health`.

---

## Pembaruan daring

**Melalui CLI yang sudah terinstal**

```bash
nexcore-s-ui update            # Rilis terbaru
nexcore-s-ui update v1.0.0     # Tag tertentu
```

**Skrip mandiri**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/update.sh)
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/update.sh) v1.0.0
```

Skrip mengunduh arsip dan memverifikasinya dengan SHA256, menghentikan layanan, mengganti berkas biner, menjalankan migrasi, lalu memulai ulang layanan. Skrip mempertahankan `db/` beserta data TLS dan klien serta melewati instalasi dependensi. Hanya jika ada perubahan, skrip mencadangkan unit systemd sebelum menggantinya. Untuk instalasi ulang penuh, gunakan `install.sh --force`.

---

## Konfigurasi

| Jalur | Isi |
| --- | --- |
| `/usr/local/nexcore-s-ui/sui` | Program utama |
| `/usr/local/nexcore-s-ui/bin/sing-box` | Proses anak · sing-box |
| `/usr/local/nexcore-s-ui/db/nexcore-s-ui.db` | Basis data SQLite · Langganan dan klien / TLS / API |
| `/etc/systemd/system/nexcore-s-ui.service` | systemd |
| `/usr/bin/nexcore-s-ui` | CLI pengelolaan → `/usr/local/nexcore-s-ui/nexcore-s-ui.sh` |

### Variabel lingkungan

| Variabel | Nilai bawaan | Deskripsi |
| --- | --- | --- |
| `SUI_DB_FOLDER` | `<binary dir>/db` | Direktori basis data |
| `SUI_BIN_FOLDER` | `bin` | Direktori program · sing-box |
| `SUI_LOG_LEVEL` | `info` | `debug` / `info` / `warn` / `error` |
| `SUI_DEBUG` | `false` | Mode debug |
| `GH_OWNER` / `GH_REPO` | Lihat skrip: [install.sh](install.sh) / [update.sh](update.sh) | Sumber pembaruan (`install.sh` / `update.sh`) |
| `INSTALL_DIR` | `/usr/local/nexcore-s-ui` | Direktori instalasi |

---

## Menjalankan panel berdampingan dengan [alireza0/s-ui](https://github.com/alireza0/s-ui)

Kedua panel menggunakan jalur, layanan, basis data, dan perintah terpisah. Tetapkan port yang berbeda untuk tiap panel.

| Komponen | Proyek asal `s-ui` | `nexcore-s-ui` |
| --- | --- | --- |
| Direktori instalasi | `/usr/local/s-ui/` | `/usr/local/nexcore-s-ui/` |
| Basis data | `db/s-ui.db` | `db/nexcore-s-ui.db` |
| systemd | `s-ui.service` | `nexcore-s-ui.service` |
| Perintah | `/usr/bin/s-ui` | `/usr/bin/nexcore-s-ui` |
| Port bawaan panel | 2095 | **3095** |
| Port bawaan langganan | 2096 | **3096** |
| Cookie peramban | `s-ui` | `nexcore-s-ui` |
| `sui -v` | `S-UI Panel 1.4.x` | `nexcore-s-ui 1.0.0` |

Menghapus instalasi `nexcore-s-ui` tidak mengubah isi `/usr/local/s-ui/`.

---

## Pengembangan

```bash
git clone https://github.com/Tovanix2021/nexcore-s-ui.git
cd nexcore-s-ui
./build.sh
```

Skrip membangun frontend, menyalin asetnya, lalu mengompilasi berkas biner Go `./sui` (sekitar 75 MB di Linux dan macOS arm64).

`cd frontend && npm i && npm run build` → `cp -R frontend/dist/* web/html/` → `go build -tags "with_quic,with_grpc,with_utls,with_acme,with_gvisor,with_naive_outbound,with_musl,badlinkname,tfogo_checklinkname0,with_tailscale" -o sui main.go`

### Frontend saja

```bash
cd frontend
npm i
npm run dev    # Vite :3000 · /app/api → :3095
```

### Kompilasi dan rilis

Mengirim tag ke repositori memicu proses kompilasi rilis di GitHub Actions untuk tujuh arsitektur Linux dan dua arsitektur Windows.

```bash
git tag v1.0.1 && git push origin v1.0.1
```

---

## Ucapan terima kasih

[alireza0/s-ui](https://github.com/alireza0/s-ui) · [SagerNet](https://github.com/SagerNet/sing-box) · [Element Plus](https://element-plus.org/) · [Vue 3](https://vuejs.org/) · [Cloudflare API](https://developers.cloudflare.com/api/)

GPL v3
