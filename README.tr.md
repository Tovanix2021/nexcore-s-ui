# NexCore s-ui

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md)<br>
[Português (Brasil)](README.pt-BR.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Русский](README.ru.md) · [Bahasa Indonesia](README.id.md) · [العربية](README.ar.md)<br>
**Türkçe** · [Tiếng Việt](README.vi.md) · [Українська](README.uk.md) · [فارسی](README.fa.md) · [ภาษาไทย](README.th.md) · [Polski](README.pl.md)

NexCore s-ui, sing-box için geliştirilmiş, [alireza0/s-ui](https://github.com/alireza0/s-ui) tabanlı ve API öncelikli bir kontrol panelidir. Tek bir sunucuda çalıştırabilir veya dağıtımı otomatikleştirip düğümleri merkezi bir hizmetten yönetebilirsiniz.

> Vue 3 ve Element Plus ile geliştirilen arayüzde API belgeleri ve istek günlükleri bulunur. Kurulum ve güncellemeler kullanıcı müdahalesi gerektirmez. Kurulum betiği portu ve oturum açma bilgilerini rastgele seçer. REST API, [nexcore-x-ui](https://github.com/Tovanix2021/nexcore-x-ui) ile aynı arayüzü sunar. Cloudflare DNS-01 ile TLS sertifikaları otomatik olarak alınır ve yenilenir.

## Tovanix (Reklam)

- **[Proxy aboneliği](https://tovanix.com/product/proxyhost)** — Kendi düğümlerinizi çalıştırmadan birden fazla bölgeye bağlanın. Tovanix uygulamasını kullanın veya abonelik bağlantısını sing-box ya da Clash uygulamasına aktarın.
- **[Bulut hizmetleri](https://tovanix.com/product/cloud)** — Düğümlerinizi kendiniz mi barındırıyorsunuz? Bölge ve kaynak ihtiyaçlarınıza göre NexCore s-ui için hafif bir bulut sunucusu, VPS veya fiziksel sunucu seçin.

| VPS IP türü | Kullanılabilir konumlar (Aralık 2026) |
| --- | --- |
| Konut IP | Hong Kong, Çin; Tayvan, Çin; Japonya; Güney Kore; Vietnam; Amerika Birleşik Devletleri; Birleşik Krallık; Almanya |
| Yerel IP | Hong Kong, Çin; Tayvan, Çin; Japonya; Güney Kore; Singapur; Vietnam; Amerika Birleşik Devletleri; Birleşik Krallık; Almanya |
| Dual-ISP | Hong Kong, Çin; Tayvan, Çin; Japonya; Güney Kore; Malezya; Filipinler; Vietnam; Amerika Birleşik Devletleri; Birleşik Krallık; Almanya; Fransa; İspanya |
| Dinamik konut IP | Tayvan, Çin |

[VPS paketlerini ve aylık fiyatları karşılaştırın →](https://tovanix.com/product/cloud/vps) Güncel stok durumunu görmek için konuma ve IP türüne göre filtreleyin.

---

## Sistem gereksinimleri

- **Önerilen ve test edilen sistemler** — Ubuntu 24.04 LTS
- **Uyumlu sistemler** — Ubuntu 20.04+ / Debian 11+ / CentOS Stream 8+ / OpenCloudOS / Linux + systemd
- **Mimariler** — `amd64` / `arm64` / `386` / `armv5` / `armv6` / `armv7` / `s390x`
- 80/443 portlarını, ACME sertifikalarını ve TUN aygıtlarını kullanmak için root yetkisiyle çalıştırın. Statik olarak bağlanan musl derlemeleri, ana sistemdeki glibc sürümüne bağımlı değildir.

---

## Kurulum

**En son sürüm**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh)
```

**Belirli bir sürüm**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh) v1.0.0
```

**Veritabanını silmeden yeniden kurulumu zorla**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh) --force
```

> İlk kurulumda rastgele oluşturulan kullanıcı adı ve parolayla birlikte panel URL’sini hemen kaydedin. Parola yalnızca bir kez gösterilir. Kaybederseniz `nexcore-s-ui` menüsünden sıfırlayın.

**Örnek çıktı**

```
NexCore s-ui
Panel bağlantı noktası: 3095
Panel yolu: /app/
Panel adresi: http://1.2.3.4:3095/app/
Kullanıcı adı: admin_a3f9k2
Parola: 9KqL4mPzN2vR
```

---

## Yönetim komutları (`nexcore-s-ui` CLI)

### Hizmet

```text
nexcore-s-ui                      Etkileşimli menüyü aç
nexcore-s-ui start|stop|restart   Başlat, durdur veya yeniden başlat
nexcore-s-ui status               Durumu göster
nexcore-s-ui enable|disable       Sistem açılışında otomatik başlatmayı etkinleştir veya devre dışı bırak
nexcore-s-ui log                  Günlükleri göster
```

### Kurulum ve kaldırma

```text
nexcore-s-ui install [tag]   Kur veya yükselt
nexcore-s-ui update [tag]    Kurulumla aynı işlemi uygula, veritabanını koru
nexcore-s-ui uninstall       Uygulamayı kaldır ve verileri sil
```

### Oturum açma bilgileri ve portlar

```text
sui admin -show                         Mevcut yöneticiyi göster
sui admin -username <u> -password <p>   Kullanıcı adını ve parolayı değiştir
sui setting -port <N>                   Panel portunu değiştir
sui setting -path </app/>               Panel yolunu değiştir
sui setting -subPort <N>                Abonelik portunu değiştir
sui setting -show                       Ayarları göster
sui uri                                 Yerel ağ ve genel erişim URL’lerini göster
```

`/usr/local/nexcore-s-ui/sui` çalıştırılabilir dosyadır. `nexcore-s-ui` kurulumu ve systemd’yi yönetir.

Tüm komutları göster: `nexcore-s-ui help`

---

## Panel özellikleri

- CPU, bellek, disk, ağ ve çekirdek durumu · sing-box · goroutines
- **Gelen bağlantı protokolleri** — VLESS / VMess / Trojan / Shadowsocks / ShadowTLS / Hysteria(2) / Naive / TUIC / AnyTLS / WireGuard / Tailscale / Warp / Tor / SSH / Reality / ECH / XTLS
- **Kurallar** — Reklamları, kötü amaçlı yazılımları ve kimlik avı girişimlerini engellemek veya Çin ana karasındaki hedeflere ve özel IP adreslerine doğrudan bağlanmak için kural kümeleri ve hazır ayarlar.
- **Abonelikler** — Kullanım ve son geçerlilik bilgileriyle birlikte protokole özgü bağlantılar, JSON, Clash ve QR kodları.
- **TLS** — Sertifikalar / Reality / ECH / ACME (Cloudflare)
- **Trafik** — Giriş, çıkış ve kullanıcı bazında kullanım ile en çok trafik oluşturan 5 istemci.
- **API** — Adlandırılabilen, geçerlilik süresi belirlenebilen ve iptal edilebilen belirteçler. Gizli değer yalnızca bir kez gösterilir.
- **Erişim günlükleri** — `/apiv2/*` ve `/api/v1/*` isteklerini filtreleyin, sayfa sayfa görüntüleyin veya temizleyin. Her kayıtta istek yöntemi, yol, durum, gecikme, IP adresi ve belirteç etiketi yer alır.

---

## Cloudflare ile TLS sertifikaları

TLS ayarlarını açın ve Cloudflare üzerinden sertifika alma seçeneğini belirleyin.

1. `Zone:DNS:Edit + Zone:Read` izinlerine sahip bir Cloudflare API belirteci veya genel hesap anahtarı (Global Key) ile ACME e-posta adresini girin.
2. Alan adını ve ön eki seçin (rastgele, özel veya kök alan adı). Genel IP adresini girin ya da otomatik algılatın ve Cloudflare proxy’sinin kullanılıp kullanılmayacağını belirleyin.
3. TLS yapılandırmasına bir ad verip gönderin. Panel bir A kaydı ekler ve ACME ayarlarını sing-box’a iletir. DNS-01 doğrulamasını ve sertifika yenilemeyi başlangıçta sing-box gerçekleştirir.

**Entegrasyon örneği**

```bash
TOKEN=...  ; CF=...  ; BASE=http://node:3095/app/api/v1

# DNS bölgelerini listele
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST -d "{\"token\":\"$CF\"}" $BASE/sui/cloudflare/zones

# Rastgele ön ekle bir A kaydı ekle
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST $BASE/sui/cloudflare/dns/upsert-a -d "{
    \"token\":\"$CF\",\"zoneId\":\"<zone-id>\",
    \"random\":true,\"prefix\":\"nodeA\",
    \"ip\":\"1.2.3.4\",\"proxied\":false}"

# ACME ayarlarıyla bir TLS kaydı oluştur
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST $BASE/sui/cloudflare/tls/issue -d "{
    \"name\":\"cf-auto\",\"fqdn\":\"nodeA-x9k3m2.example.com\",
    \"email\":\"a@b.c\",\"token\":\"$CF\"}"
```

---

## REST API

REST başvuru kılavuzunun tamamını panelin API konsolunda bulabilirsiniz.

`/api/v1`

| Ön ek | Kimlik doğrulama | Yanıt | Amaç |
| --- | --- | --- | --- |
| `/api/*` | session cookie | `{success, msg, obj}` | Panel arayüzü |
| `/apiv2/*` | Bearer / X-API-Token / Token | `{success, msg, obj}` | Betikler |
| `/api/v1/*` | Bearer / X-API-Token | `{data}` / `{error,code,message,details}` | Merkezi denetleyici |

| Kaynak | Uç noktalar |
| --- | --- |
| Bağlantı denetimi | `GET /api/v1/health` |
| Kimlik doğrulama denetimi | `GET /api/v1/me` |
| Sunucu | `GET /server/status` |
| sing-box | `GET /xray/status` · `POST /xray/restart` · `GET /xray/config` · `GET /xray/logs` |
| Gelen bağlantı protokolleri | `GET\|POST /inbounds` · `GET\|PUT\|DELETE /inbounds/:id` |
| Çıkışlar | `GET\|POST /outbounds` · `GET\|PUT\|DELETE /outbounds/:id` |
| Hizmet uç noktaları / TLS | `GET /endpoints` · `GET /services` · `GET /tls` |
| İstemciler | `GET /clients` · `GET /clients/:identifier/traffic` · `POST /clients/:identifier/reset-traffic` |
| Çevrimiçi kullanıcılar | `GET /onlines` · `GET /online-ips[/:tag]` · `GET /online-ips-by-email` |
| Trafik | `GET /traffic` · `GET /traffic/live` |
| Tokens | `GET\|POST /tokens` · `DELETE /tokens/:id` |
| Ayarlar | `GET\|PATCH /settings` |
| Erişim günlükleri | `GET\|DELETE /access-logs` |
| Sistem | `POST /system/restart-panel` |
| Cloudflare (s-ui) | `POST /sui/cloudflare/zones` · `POST /sui/cloudflare/dns/upsert-a` · `POST /sui/cloudflare/tls/issue` |
| sing-box (s-ui) | `GET /sui/singbox/raw-config` · `GET /sui/subscription-uri` |

**Entegrasyon örneği**

```bash
TOKEN=...  ; BASE=http://node:3095/app/api/v1

# Sağlık durumu
curl $BASE/health

# Geçerli kimlik
curl -H "Authorization: Bearer $TOKEN" $BASE/me

# Girişleri listele
curl -H "Authorization: Bearer $TOKEN" $BASE/inbounds

# Abonelik portunu değiştir
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X PATCH $BASE/settings -d '{"subPort":3199}'

# İstemci trafiği
curl -H "Authorization: Bearer $TOKEN" $BASE/clients/alice/traffic
```

---

## [nexcore-x-ui](https://github.com/Tovanix2021/nexcore-x-ui) ile uyumluluk

Yollar, üst bilgiler, yanıt biçimi, HTTP durum kodları, hata kodları ve milisaniye cinsinden Unix zaman damgaları aynıdır. Temel URL’yi aşağıda gösterildiği gibi değiştirin.

```diff
- HOST=https://x-node.example.com/api/v1     # nexcore-x-ui
+ HOST=https://s-node.example.com/app/api/v1 # nexcore-s-ui
  # Authorization: Bearer <token>
  # {data} / {error,code,message}
  # HTTP
```

Uyumluluk için `xray` yolu korunmuştur. Giriş ayarlarında Xray değil, sing-box biçimi kullanılır. Doğru şemayı `impl` alanının değerine göre seçin. Bu alan `/health` yanıtında yer alır.

---

## Çevrimiçi güncellemeler

**Kurulu komut satırı arayüzünden**

```bash
nexcore-s-ui update            # En son sürüm
nexcore-s-ui update v1.0.0     # Belirli bir etiket
```

**Bağımsız betik**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/update.sh)
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/update.sh) v1.0.0
```

Betik arşivi indirip SHA256 ile doğrular, hizmeti durdurur, çalıştırılabilir dosyaları değiştirir, veri geçişini gerçekleştirir ve hizmeti yeniden başlatır. TLS ve istemci verileri dahil `db/` dizinini korur ve bağımlılık kurulumunu atlar. systemd birimini yalnızca değişmişse günceller ve öncesinde yedekler. Tam yeniden kurulum için `install.sh --force` kullanın.

---

## Yapılandırma

| Yol | İçerik |
| --- | --- |
| `/usr/local/nexcore-s-ui/sui` | Ana çalıştırılabilir dosya |
| `/usr/local/nexcore-s-ui/bin/sing-box` | Alt süreç · sing-box |
| `/usr/local/nexcore-s-ui/db/nexcore-s-ui.db` | SQLite veritabanı · Abonelikler ve istemciler / TLS / API |
| `/etc/systemd/system/nexcore-s-ui.service` | systemd |
| `/usr/bin/nexcore-s-ui` | Yönetim komut satırı arayüzü → `/usr/local/nexcore-s-ui/nexcore-s-ui.sh` |

### Ortam değişkenleri

| Değişken | Varsayılan | Açıklama |
| --- | --- | --- |
| `SUI_DB_FOLDER` | `<binary dir>/db` | Veritabanı dizini |
| `SUI_BIN_FOLDER` | `bin` | Çalıştırılabilir dosya dizini · sing-box |
| `SUI_LOG_LEVEL` | `info` | `debug` / `info` / `warn` / `error` |
| `SUI_DEBUG` | `false` | Hata ayıklama modu |
| `GH_OWNER` / `GH_REPO` | Betiklere bakın: [install.sh](install.sh) / [update.sh](update.sh) | Güncelleme kaynağı (`install.sh` / `update.sh`) |
| `INSTALL_DIR` | `/usr/local/nexcore-s-ui` | Kurulum dizini |

---

## [alireza0/s-ui](https://github.com/alireza0/s-ui) ile birlikte çalıştırma

İki panelin yolları, hizmetleri, veritabanları ve komutları birbirinden ayrıdır. Her panele farklı portlar atayın.

| Bileşen | Kaynak proje `s-ui` | `nexcore-s-ui` |
| --- | --- | --- |
| Kurulum dizini | `/usr/local/s-ui/` | `/usr/local/nexcore-s-ui/` |
| Veritabanı | `db/s-ui.db` | `db/nexcore-s-ui.db` |
| systemd | `s-ui.service` | `nexcore-s-ui.service` |
| Komut | `/usr/bin/s-ui` | `/usr/bin/nexcore-s-ui` |
| Varsayılan panel portu | 2095 | **3095** |
| Varsayılan abonelik portu | 2096 | **3096** |
| Tarayıcı çerezi | `s-ui` | `nexcore-s-ui` |
| `sui -v` | `S-UI Panel 1.4.x` | `nexcore-s-ui 1.0.0` |

`nexcore-s-ui` kaldırıldığında `/usr/local/s-ui/` dizini olduğu gibi kalır.

---

## Geliştirme

```bash
git clone https://github.com/Tovanix2021/nexcore-s-ui.git
cd nexcore-s-ui
./build.sh
```

Betik ön yüzü derler, kaynak dosyalarını kopyalar ve Go kodunu derleyerek `./sui` çalıştırılabilir dosyasını oluşturur (Linux ve macOS arm64 üzerinde yaklaşık 75 MB).

`cd frontend && npm i && npm run build` → `cp -R frontend/dist/* web/html/` → `go build -tags "with_quic,with_grpc,with_utls,with_acme,with_gvisor,with_naive_outbound,with_musl,badlinkname,tfogo_checklinkname0,with_tailscale" -o sui main.go`

### Yalnızca ön yüz

```bash
cd frontend
npm i
npm run dev    # Vite :3000 · /app/api → :3095
```

### Derleme ve yayımlama

Uzak depoya bir etiket gönderildiğinde GitHub Actions, Linux için 7 ve Windows için 2 mimaride sürüm derlemesini başlatır.

```bash
git tag v1.0.1 && git push origin v1.0.1
```

---

## Teşekkürler

[alireza0/s-ui](https://github.com/alireza0/s-ui) · [SagerNet](https://github.com/SagerNet/sing-box) · [Element Plus](https://element-plus.org/) · [Vue 3](https://vuejs.org/) · [Cloudflare API](https://developers.cloudflare.com/api/)

GPL v3
