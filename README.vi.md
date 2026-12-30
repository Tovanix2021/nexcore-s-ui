# NexCore s-ui

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md)<br>
[Português (Brasil)](README.pt-BR.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Русский](README.ru.md) · [Bahasa Indonesia](README.id.md) · [العربية](README.ar.md)<br>
[Türkçe](README.tr.md) · **Tiếng Việt** · [Українська](README.uk.md) · [فارسی](README.fa.md) · [ภาษาไทย](README.th.md) · [Polski](README.pl.md)

NexCore s-ui là bảng điều khiển dành cho sing-box, được phát triển dựa trên [alireza0/s-ui](https://github.com/alireza0/s-ui) theo hướng ưu tiên API. Bạn có thể chạy trên một máy chủ hoặc tự động hóa việc triển khai và quản lý các nút từ một dịch vụ trung tâm.

> Giao diện dùng Vue 3 và Element Plus, tích hợp tài liệu API và nhật ký yêu cầu. Quá trình cài đặt và cập nhật không cần người dùng can thiệp. Trình cài đặt chọn cổng và tạo thông tin đăng nhập ngẫu nhiên. API REST tương thích với [nexcore-x-ui](https://github.com/Tovanix2021/nexcore-x-ui). Cloudflare DNS-01 tự động hóa việc cấp và gia hạn chứng chỉ TLS.

## Tovanix (Quảng cáo)

- **[Gói đăng ký proxy](https://tovanix.com/product/proxyhost)** — Kết nối tới nhiều khu vực mà không cần tự vận hành các nút. Dùng ứng dụng Tovanix hoặc nhập liên kết đăng ký vào sing-box hay Clash.
- **[Dịch vụ đám mây](https://tovanix.com/product/cloud)** — Bạn muốn tự vận hành các nút? Hãy chọn máy chủ đám mây gọn nhẹ, VPS hoặc máy chủ riêng cho NexCore s-ui theo khu vực và tài nguyên bạn cần.

| Loại IP của VPS | Địa điểm hiện có (tháng 12 năm 2026) |
| --- | --- |
| IP dân cư | Hồng Kông, Trung Quốc; Đài Loan, Trung Quốc; Nhật Bản; Hàn Quốc; Việt Nam; Hoa Kỳ; Vương quốc Anh; Đức |
| IP bản địa | Hồng Kông, Trung Quốc; Đài Loan, Trung Quốc; Nhật Bản; Hàn Quốc; Singapore; Việt Nam; Hoa Kỳ; Vương quốc Anh; Đức |
| Dual-ISP | Hồng Kông, Trung Quốc; Đài Loan, Trung Quốc; Nhật Bản; Hàn Quốc; Malaysia; Philippines; Việt Nam; Hoa Kỳ; Vương quốc Anh; Đức; Pháp; Tây Ban Nha |
| IP dân cư động | Đài Loan, Trung Quốc |

[So sánh các gói VPS và giá hằng tháng →](https://tovanix.com/product/cloud/vps) Lọc theo địa điểm và loại IP để kiểm tra tình trạng còn hàng hiện tại.

---

## Yêu cầu hệ thống

- **Đã kiểm thử và khuyến nghị sử dụng** — Ubuntu 24.04 LTS
- **Hệ thống tương thích** — Ubuntu 20.04+ / Debian 11+ / CentOS Stream 8+ / OpenCloudOS / Linux + systemd
- **Kiến trúc** — `amd64` / `arm64` / `386` / `armv5` / `armv6` / `armv7` / `s390x`
- Chạy với quyền root để sử dụng cổng 80/443, chứng chỉ ACME và thiết bị TUN. Các bản biên dịch liên kết tĩnh với musl không phụ thuộc vào phiên bản glibc trên máy chủ.

---

## Cài đặt

**Bản phát hành mới nhất**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh)
```

**Phiên bản cụ thể**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh) v1.0.0
```

**Buộc cài đặt lại mà không xóa cơ sở dữ liệu**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh) --force
```

> Khi cài đặt lần đầu, hãy lưu ngay tên đăng nhập và mật khẩu được tạo ngẫu nhiên cùng URL của bảng điều khiển. Mật khẩu chỉ hiển thị một lần. Nếu bị mất, hãy đặt lại trong menu `nexcore-s-ui`.

**Ví dụ về đầu ra**

```
NexCore s-ui
Cổng bảng điều khiển: 3095
Đường dẫn bảng điều khiển: /app/
URL bảng điều khiển: http://1.2.3.4:3095/app/
Tên người dùng: admin_a3f9k2
Mật khẩu: 9KqL4mPzN2vR
```

---

## Lệnh quản lý (`nexcore-s-ui` CLI)

### Dịch vụ

```text
nexcore-s-ui                      Mở menu tương tác
nexcore-s-ui start|stop|restart   Khởi động, dừng hoặc khởi động lại
nexcore-s-ui status               Xem trạng thái
nexcore-s-ui enable|disable       Bật hoặc tắt tự khởi động cùng hệ thống
nexcore-s-ui log                  Xem nhật ký
```

### Cài đặt và gỡ cài đặt

```text
nexcore-s-ui install [tag]   Cài đặt hoặc nâng cấp
nexcore-s-ui update [tag]    Như khi cài đặt, giữ nguyên cơ sở dữ liệu
nexcore-s-ui uninstall       Gỡ cài đặt và xóa dữ liệu
```

### Thông tin đăng nhập và cổng

```text
sui admin -show                         Xem tài khoản quản trị hiện tại
sui admin -username <u> -password <p>   Đổi tên đăng nhập và mật khẩu
sui setting -port <N>                   Đổi cổng bảng điều khiển
sui setting -path </app/>               Đổi đường dẫn bảng điều khiển
sui setting -subPort <N>                Đổi cổng đăng ký
sui setting -show                       Xem thiết lập
sui uri                                 Xem URL trong mạng LAN và URL công khai
```

`/usr/local/nexcore-s-ui/sui` là tệp thực thi. `nexcore-s-ui` quản lý việc cài đặt và systemd.

Hiển thị tất cả lệnh: `nexcore-s-ui help`

---

## Tính năng của bảng điều khiển

- Trạng thái CPU, bộ nhớ, ổ đĩa, mạng và lõi proxy · sing-box · goroutines
- **Giao thức đầu vào** — VLESS / VMess / Trojan / Shadowsocks / ShadowTLS / Hysteria(2) / Naive / TUIC / AnyTLS / WireGuard / Tailscale / Warp / Tor / SSH / Reality / ECH / XTLS
- **Quy tắc** — Bộ quy tắc và cấu hình đặt sẵn để chặn quảng cáo, phần mềm độc hại và các trang lừa đảo hoặc kết nối trực tiếp tới Trung Quốc đại lục và các địa chỉ IP riêng.
- **Gói đăng ký** — Liên kết gốc, JSON, Clash và mã QR kèm thông tin về lưu lượng đã dùng và thời hạn.
- **TLS** — Chứng chỉ / Reality / ECH / ACME (Cloudflare)
- **Lưu lượng** — Lưu lượng theo từng đầu vào, đầu ra và người dùng, cùng năm máy khách có lưu lượng lớn nhất.
- **API** — Có thể đặt tên, đặt thời hạn và thu hồi token. Giá trị bí mật chỉ hiển thị một lần.
- **Nhật ký truy cập** — Lọc, xem theo trang hoặc xóa nhật ký yêu cầu tới `/apiv2/*` và `/api/v1/*`. Mỗi mục nhật ký ghi lại phương thức, đường dẫn, trạng thái, độ trễ, IP và nhãn token.

---

## Chứng chỉ TLS qua Cloudflare

Mở phần thiết lập TLS và chọn cấp chứng chỉ qua Cloudflare.

1. Nhập token API Cloudflare có quyền `Zone:DNS:Edit + Zone:Read` hoặc Global Key, rồi nhập địa chỉ email ACME.
2. Chọn tên miền và tiền tố (ngẫu nhiên, tùy chỉnh hoặc dùng tên miền gốc). Nhập hoặc tự động phát hiện IP công khai và chọn có dùng proxy Cloudflare hay không.
3. Đặt tên cho cấu hình TLS rồi gửi. Bảng điều khiển thêm bản ghi A và chuyển thiết lập ACME cho sing-box. Khi khởi động, sing-box xử lý việc xác thực DNS-01 và gia hạn chứng chỉ.

**Ví dụ tích hợp**

```bash
TOKEN=...  ; CF=...  ; BASE=http://node:3095/app/api/v1

# Liệt kê các vùng DNS
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST -d "{\"token\":\"$CF\"}" $BASE/sui/cloudflare/zones

# Thêm bản ghi A với tiền tố ngẫu nhiên
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST $BASE/sui/cloudflare/dns/upsert-a -d "{
    \"token\":\"$CF\",\"zoneId\":\"<zone-id>\",
    \"random\":true,\"prefix\":\"nodeA\",
    \"ip\":\"1.2.3.4\",\"proxied\":false}"

# Tạo mục TLS với thiết lập ACME
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST $BASE/sui/cloudflare/tls/issue -d "{
    \"name\":\"cf-auto\",\"fqdn\":\"nodeA-x9k3m2.example.com\",
    \"email\":\"a@b.c\",\"token\":\"$CF\"}"
```

---

## REST API

Xem tài liệu tham khảo REST đầy đủ trong bảng điều khiển API của ứng dụng.

`/api/v1`

| Tiền tố | Xác thực | Phản hồi | Mục đích |
| --- | --- | --- | --- |
| `/api/*` | session cookie | `{success, msg, obj}` | Giao diện bảng điều khiển |
| `/apiv2/*` | Bearer / X-API-Token / Token | `{success, msg, obj}` | Tập lệnh |
| `/api/v1/*` | Bearer / X-API-Token | `{data}` / `{error,code,message,details}` | Bộ điều khiển trung tâm |

| Tài nguyên | Điểm cuối |
| --- | --- |
| Kiểm tra kết nối | `GET /api/v1/health` |
| Kiểm tra xác thực | `GET /api/v1/me` |
| Máy chủ | `GET /server/status` |
| sing-box | `GET /xray/status` · `POST /xray/restart` · `GET /xray/config` · `GET /xray/logs` |
| Giao thức đầu vào | `GET\|POST /inbounds` · `GET\|PUT\|DELETE /inbounds/:id` |
| Đầu ra | `GET\|POST /outbounds` · `GET\|PUT\|DELETE /outbounds/:id` |
| Điểm cuối dịch vụ / TLS | `GET /endpoints` · `GET /services` · `GET /tls` |
| Máy khách | `GET /clients` · `GET /clients/:identifier/traffic` · `POST /clients/:identifier/reset-traffic` |
| Người dùng trực tuyến | `GET /onlines` · `GET /online-ips[/:tag]` · `GET /online-ips-by-email` |
| Lưu lượng | `GET /traffic` · `GET /traffic/live` |
| Tokens | `GET\|POST /tokens` · `DELETE /tokens/:id` |
| Thiết lập | `GET\|PATCH /settings` |
| Nhật ký truy cập | `GET\|DELETE /access-logs` |
| Hệ thống | `POST /system/restart-panel` |
| Cloudflare (s-ui) | `POST /sui/cloudflare/zones` · `POST /sui/cloudflare/dns/upsert-a` · `POST /sui/cloudflare/tls/issue` |
| sing-box (s-ui) | `GET /sui/singbox/raw-config` · `GET /sui/subscription-uri` |

**Ví dụ tích hợp**

```bash
TOKEN=...  ; BASE=http://node:3095/app/api/v1

# Tình trạng dịch vụ
curl $BASE/health

# Danh tính hiện tại
curl -H "Authorization: Bearer $TOKEN" $BASE/me

# Liệt kê các đầu vào
curl -H "Authorization: Bearer $TOKEN" $BASE/inbounds

# Đổi cổng đăng ký
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X PATCH $BASE/settings -d '{"subPort":3199}'

# Lưu lượng máy khách
curl -H "Authorization: Bearer $TOKEN" $BASE/clients/alice/traffic
```

---

## Khả năng tương thích với [nexcore-x-ui](https://github.com/Tovanix2021/nexcore-x-ui)

Đường dẫn, tiêu đề HTTP, định dạng phản hồi, mã trạng thái HTTP, mã lỗi và dấu thời gian Unix tính bằng mili giây đều giống nhau. Thay đổi URL cơ sở như bên dưới.

```diff
- HOST=https://x-node.example.com/api/v1     # nexcore-x-ui
+ HOST=https://s-node.example.com/app/api/v1 # nexcore-s-ui
  # Authorization: Bearer <token>
  # {data} / {error,code,message}
  # HTTP
```

Đường dẫn `xray` được giữ lại để đảm bảo tương thích. Thiết lập đầu vào tuân theo sing-box, không phải Xray. Dựa vào giá trị `impl` do `/health` trả về để chọn đúng lược đồ.

---

## Cập nhật trực tuyến

**Qua CLI đã cài đặt**

```bash
nexcore-s-ui update            # Bản phát hành mới nhất
nexcore-s-ui update v1.0.0     # Tag cụ thể
```

**Tập lệnh độc lập**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/update.sh)
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/update.sh) v1.0.0
```

Tập lệnh tải bản lưu trữ xuống và xác minh bằng SHA256, dừng dịch vụ, thay các tệp nhị phân, di chuyển dữ liệu rồi khởi động lại dịch vụ. Tập lệnh giữ nguyên `db/`, bao gồm dữ liệu TLS và máy khách, đồng thời bỏ qua bước cài đặt các phần phụ thuộc. Chỉ khi tệp unit của systemd có thay đổi, tập lệnh mới sao lưu tệp cũ rồi thay thế. Để cài đặt lại toàn bộ, dùng `install.sh --force`.

---

## Cấu hình

| Đường dẫn | Nội dung |
| --- | --- |
| `/usr/local/nexcore-s-ui/sui` | Tệp thực thi chính |
| `/usr/local/nexcore-s-ui/bin/sing-box` | Tiến trình con · sing-box |
| `/usr/local/nexcore-s-ui/db/nexcore-s-ui.db` | Cơ sở dữ liệu SQLite · Gói đăng ký và máy khách / TLS / API |
| `/etc/systemd/system/nexcore-s-ui.service` | systemd |
| `/usr/bin/nexcore-s-ui` | CLI quản lý → `/usr/local/nexcore-s-ui/nexcore-s-ui.sh` |

### Biến môi trường

| Biến | Mặc định | Mô tả |
| --- | --- | --- |
| `SUI_DB_FOLDER` | `<binary dir>/db` | Thư mục cơ sở dữ liệu |
| `SUI_BIN_FOLDER` | `bin` | Thư mục tệp thực thi · sing-box |
| `SUI_LOG_LEVEL` | `info` | `debug` / `info` / `warn` / `error` |
| `SUI_DEBUG` | `false` | Chế độ gỡ lỗi |
| `GH_OWNER` / `GH_REPO` | Xem tập lệnh: [install.sh](install.sh) / [update.sh](update.sh) | Nguồn cập nhật (`install.sh` / `update.sh`) |
| `INSTALL_DIR` | `/usr/local/nexcore-s-ui` | Thư mục cài đặt |

---

## Chạy song song với [alireza0/s-ui](https://github.com/alireza0/s-ui)

Hai bảng điều khiển có đường dẫn, dịch vụ, cơ sở dữ liệu và lệnh riêng. Hãy đặt cổng khác nhau cho từng bảng điều khiển.

| Thành phần | Dự án gốc `s-ui` | `nexcore-s-ui` |
| --- | --- | --- |
| Thư mục cài đặt | `/usr/local/s-ui/` | `/usr/local/nexcore-s-ui/` |
| Cơ sở dữ liệu | `db/s-ui.db` | `db/nexcore-s-ui.db` |
| systemd | `s-ui.service` | `nexcore-s-ui.service` |
| Lệnh | `/usr/bin/s-ui` | `/usr/bin/nexcore-s-ui` |
| Cổng bảng điều khiển mặc định | 2095 | **3095** |
| Cổng đăng ký mặc định | 2096 | **3096** |
| Cookie trình duyệt | `s-ui` | `nexcore-s-ui` |
| `sui -v` | `S-UI Panel 1.4.x` | `nexcore-s-ui 1.0.0` |

Gỡ cài đặt `nexcore-s-ui` không ảnh hưởng đến `/usr/local/s-ui/`.

---

## Phát triển

```bash
git clone https://github.com/Tovanix2021/nexcore-s-ui.git
cd nexcore-s-ui
./build.sh
```

Tập lệnh dựng giao diện, sao chép các tài nguyên giao diện rồi biên dịch tệp nhị phân Go `./sui` (khoảng 75 MB trên Linux và macOS arm64).

`cd frontend && npm i && npm run build` → `cp -R frontend/dist/* web/html/` → `go build -tags "with_quic,with_grpc,with_utls,with_acme,with_gvisor,with_naive_outbound,with_musl,badlinkname,tfogo_checklinkname0,with_tailscale" -o sui main.go`

### Chỉ phần giao diện

```bash
cd frontend
npm i
npm run dev    # Vite :3000 · /app/api → :3095
```

### Biên dịch và phát hành

Khi bạn đẩy một tag lên kho mã, GitHub Actions sẽ biên dịch bản phát hành cho bảy kiến trúc Linux và hai kiến trúc Windows.

```bash
git tag v1.0.1 && git push origin v1.0.1
```

---

## Lời cảm ơn

[alireza0/s-ui](https://github.com/alireza0/s-ui) · [SagerNet](https://github.com/SagerNet/sing-box) · [Element Plus](https://element-plus.org/) · [Vue 3](https://vuejs.org/) · [Cloudflare API](https://developers.cloudflare.com/api/)

GPL v3
