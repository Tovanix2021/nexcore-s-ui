# NexCore s-ui

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · **한국어** · [Español](README.es.md)<br>
[Português (Brasil)](README.pt-BR.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Русский](README.ru.md) · [Bahasa Indonesia](README.id.md) · [العربية](README.ar.md)<br>
[Türkçe](README.tr.md) · [Tiếng Việt](README.vi.md) · [Українська](README.uk.md) · [فارسی](README.fa.md) · [ภาษาไทย](README.th.md) · [Polski](README.pl.md)

NexCore s-ui는 sing-box용 API 중심 관리 패널로, [alireza0/s-ui](https://github.com/alireza0/s-ui) 프로젝트를 기반으로 합니다. 서버 한 대에서 운영하거나 배포를 자동화하고 중앙 서비스에서 노드를 통합 관리할 수 있습니다.

> Vue 3와 Element Plus로 구현한 화면에서 API 문서와 요청 로그를 확인할 수 있습니다. 설치와 업데이트는 사용자 개입 없이 진행되며, 설치 프로그램이 포트와 인증 정보를 무작위로 설정합니다. REST API는 [nexcore-x-ui](https://github.com/Tovanix2021/nexcore-x-ui)와 호환됩니다. Cloudflare DNS-01로 TLS 인증서 발급과 갱신을 자동화합니다.

## Tovanix (광고)

- **[프록시 구독](https://tovanix.com/product/proxyhost)** — 노드를 직접 운영하지 않고도 여러 리전에 연결할 수 있습니다. Tovanix 앱을 사용하거나 sing-box 또는 Clash에서 구독 링크를 가져오세요.
- **[클라우드 서비스](https://tovanix.com/product/cloud)** — 노드를 직접 운영하시나요? 필요한 리전과 리소스에 맞춰 NexCore s-ui용 경량 클라우드 서버, VPS 또는 전용 서버를 선택하세요.

| VPS IP 유형 | 이용 가능 지역(2026년 12월) |
| --- | --- |
| 주거용 IP | 중국 홍콩; 중국 타이완; 일본; 대한민국; 베트남; 미국; 영국; 독일 |
| 네이티브 IP | 중국 홍콩; 중국 타이완; 일본; 대한민국; 싱가포르; 베트남; 미국; 영국; 독일 |
| 듀얼 ISP | 중국 홍콩; 중국 타이완; 일본; 대한민국; 말레이시아; 필리핀; 베트남; 미국; 영국; 독일; 프랑스; 스페인 |
| 유동 주거용 IP | 중국 타이완 |

[VPS 요금제 및 월 요금 비교 →](https://tovanix.com/product/cloud/vps) 지역과 IP 유형으로 필터링해 현재 이용 가능한 상품을 확인하세요.

---

## 시스템 요구 사항

- **테스트를 마친 권장 환경** — Ubuntu 24.04 LTS
- **호환 시스템** — Ubuntu 20.04+ / Debian 11+ / CentOS Stream 8+ / OpenCloudOS / Linux + systemd
- **아키텍처** — `amd64` / `arm64` / `386` / `armv5` / `armv6` / `armv7` / `s390x`
- 80/443 포트, ACME 인증서, TUN 장치를 사용하려면 root 권한으로 실행하세요. musl 정적 빌드는 호스트의 glibc 버전에 의존하지 않습니다.

---

## 설치

**최신 릴리스**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh)
```

**특정 버전**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh) v1.0.0
```

**데이터베이스를 삭제하지 않고 강제 재설치**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh) --force
```

> 처음 설치할 때 무작위로 생성된 사용자 이름, 비밀번호, 패널 URL을 즉시 저장하세요. 비밀번호는 한 번만 표시됩니다. 분실한 경우 `nexcore-s-ui` 메뉴에서 재설정하세요.

**출력 예시**

```
NexCore s-ui
관리 패널 포트: 3095
관리 패널 경로: /app/
관리 패널 URL: http://1.2.3.4:3095/app/
사용자 이름: admin_a3f9k2
비밀번호: 9KqL4mPzN2vR
```

---

## 관리 명령어 (`nexcore-s-ui` CLI)

### 서비스

```text
nexcore-s-ui                      대화형 메뉴 열기
nexcore-s-ui start|stop|restart   시작, 중지 또는 재시작
nexcore-s-ui status               상태 표시
nexcore-s-ui enable|disable       부팅 시 자동 시작 켜기 또는 끄기
nexcore-s-ui log                  로그 표시
```

### 설치 및 제거

```text
nexcore-s-ui install [tag]   설치 또는 업그레이드
nexcore-s-ui update [tag]    설치와 동일하게 실행하되 데이터베이스 유지
nexcore-s-ui uninstall       제거 및 데이터 삭제
```

### 인증 정보 및 포트

```text
sui admin -show                         현재 관리자 표시
sui admin -username <u> -password <p>   사용자 이름 및 비밀번호 변경
sui setting -port <N>                   패널 포트 변경
sui setting -path </app/>               패널 경로 변경
sui setting -subPort <N>                구독 포트 변경
sui setting -show                       설정 표시
sui uri                                 LAN 및 외부 접속용 URL 표시
```

`/usr/local/nexcore-s-ui/sui`는 실행 파일입니다. `nexcore-s-ui`는 설치와 systemd 관리를 담당합니다.

모든 명령어 표시: `nexcore-s-ui help`

---

## 패널 기능

- CPU, 메모리, 디스크, 네트워크 및 코어 상태 · sing-box · goroutines
- **인바운드 프로토콜** — VLESS / VMess / Trojan / Shadowsocks / ShadowTLS / Hysteria(2) / Naive / TUIC / AnyTLS / WireGuard / Tailscale / Warp / Tor / SSH / Reality / ECH / XTLS
- **규칙** — 광고, 악성 코드, 피싱을 차단하거나 중국 본토 및 사설 IP로 직접 연결하는 규칙 세트와 프리셋을 제공합니다.
- **구독** — 기본 형식의 링크, JSON, Clash, QR 코드를 지원하며 사용량과 만료 정보도 표시합니다.
- **TLS** — 인증서 / Reality / ECH / ACME (Cloudflare)
- **트래픽** — 인바운드별, 아웃바운드별, 사용자별 사용량과 트래픽이 가장 많은 클라이언트 5개를 표시합니다.
- **API** — 토큰에 이름과 만료일을 지정하고 권한을 취소할 수 있습니다. 토큰의 비밀값은 한 번만 표시됩니다.
- **접속 로그** — `/apiv2/*` 및 `/api/v1/*` 요청 기록을 필터링하거나 페이지별로 조회하거나 삭제할 수 있습니다. 각 항목에는 메서드, 경로, 상태, 응답 시간, IP, 토큰 라벨이 기록됩니다.

---

## Cloudflare TLS 인증서

TLS 설정을 열고 Cloudflare를 통한 발급을 선택합니다.

1. `Zone:DNS:Edit + Zone:Read` 권한이 있는 Cloudflare API 토큰 또는 글로벌 키와 ACME용 이메일 주소를 입력합니다.
2. 도메인과 접두사(무작위, 사용자 지정 또는 루트)를 선택합니다. 공인 IP를 입력하거나 자동으로 감지한 다음 Cloudflare 프록시 사용 여부를 선택합니다.
3. TLS 설정에 이름을 지정하고 제출합니다. 패널이 A 레코드를 추가하고 ACME 설정을 sing-box에 전달합니다. sing-box는 시작할 때 DNS-01 검증과 인증서 갱신을 처리합니다.

**연동 예시**

```bash
TOKEN=...  ; CF=...  ; BASE=http://node:3095/app/api/v1

# 영역 목록 조회
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST -d "{\"token\":\"$CF\"}" $BASE/sui/cloudflare/zones

# 무작위 접두사로 A 레코드 추가
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST $BASE/sui/cloudflare/dns/upsert-a -d "{
    \"token\":\"$CF\",\"zoneId\":\"<zone-id>\",
    \"random\":true,\"prefix\":\"nodeA\",
    \"ip\":\"1.2.3.4\",\"proxied\":false}"

# ACME 설정을 포함한 TLS 항목 생성
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST $BASE/sui/cloudflare/tls/issue -d "{
    \"name\":\"cf-auto\",\"fqdn\":\"nodeA-x9k3m2.example.com\",
    \"email\":\"a@b.c\",\"token\":\"$CF\"}"
```

---

## REST API

패널의 API 콘솔에서 전체 REST API 참조 문서를 확인할 수 있습니다.

`/api/v1`

| 접두사 | 인증 | 응답 | 용도 |
| --- | --- | --- | --- |
| `/api/*` | session cookie | `{success, msg, obj}` | 패널 인터페이스 |
| `/apiv2/*` | Bearer / X-API-Token / Token | `{success, msg, obj}` | 스크립트 |
| `/api/v1/*` | Bearer / X-API-Token | `{data}` / `{error,code,message,details}` | 중앙 컨트롤러 |

| 리소스 | 엔드포인트 |
| --- | --- |
| 연결 확인 | `GET /api/v1/health` |
| 인증 확인 | `GET /api/v1/me` |
| 서버 | `GET /server/status` |
| sing-box | `GET /xray/status` · `POST /xray/restart` · `GET /xray/config` · `GET /xray/logs` |
| 인바운드 프로토콜 | `GET\|POST /inbounds` · `GET\|PUT\|DELETE /inbounds/:id` |
| 아웃바운드 | `GET\|POST /outbounds` · `GET\|PUT\|DELETE /outbounds/:id` |
| 서비스 엔드포인트 / TLS | `GET /endpoints` · `GET /services` · `GET /tls` |
| 클라이언트 | `GET /clients` · `GET /clients/:identifier/traffic` · `POST /clients/:identifier/reset-traffic` |
| 온라인 사용자 | `GET /onlines` · `GET /online-ips[/:tag]` · `GET /online-ips-by-email` |
| 트래픽 | `GET /traffic` · `GET /traffic/live` |
| Tokens | `GET\|POST /tokens` · `DELETE /tokens/:id` |
| 설정 | `GET\|PATCH /settings` |
| 접속 로그 | `GET\|DELETE /access-logs` |
| 시스템 | `POST /system/restart-panel` |
| Cloudflare (s-ui) | `POST /sui/cloudflare/zones` · `POST /sui/cloudflare/dns/upsert-a` · `POST /sui/cloudflare/tls/issue` |
| sing-box (s-ui) | `GET /sui/singbox/raw-config` · `GET /sui/subscription-uri` |

**연동 예시**

```bash
TOKEN=...  ; BASE=http://node:3095/app/api/v1

# 상태 확인
curl $BASE/health

# 현재 인증 정보 조회
curl -H "Authorization: Bearer $TOKEN" $BASE/me

# 인바운드 목록 조회
curl -H "Authorization: Bearer $TOKEN" $BASE/inbounds

# 구독 포트 변경
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X PATCH $BASE/settings -d '{"subPort":3199}'

# 클라이언트 트래픽
curl -H "Authorization: Bearer $TOKEN" $BASE/clients/alice/traffic
```

---

## [nexcore-x-ui](https://github.com/Tovanix2021/nexcore-x-ui)와의 호환성

경로, 헤더, 응답 형식, HTTP 상태 코드, 오류 코드, 밀리초 단위 Unix 타임스탬프가 동일합니다. 아래 예시와 같이 기본 URL을 변경하세요.

```diff
- HOST=https://x-node.example.com/api/v1     # nexcore-x-ui
+ HOST=https://s-node.example.com/app/api/v1 # nexcore-s-ui
  # Authorization: Bearer <token>
  # {data} / {error,code,message}
  # HTTP
```

호환성을 위해 `xray` 경로를 유지합니다. 인바운드 설정은 Xray가 아닌 sing-box 규격을 따릅니다. `impl` 값을 `/health` 응답에서 확인하고 적절한 스키마를 선택하세요.

---

## 온라인 업데이트

**설치된 CLI에서 실행**

```bash
nexcore-s-ui update            # 최신 릴리스
nexcore-s-ui update v1.0.0     # 특정 태그
```

**독립 실행 스크립트**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/update.sh)
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/update.sh) v1.0.0
```

스크립트는 아카이브를 다운로드하고 SHA256으로 검증한 다음 서비스를 중지하고 바이너리를 교체합니다. 이어서 마이그레이션을 실행하고 서비스를 재시작합니다. TLS 및 클라이언트 데이터가 있는 `db/`는 유지하고 의존 패키지 설치는 건너뜁니다. systemd 유닛은 변경된 경우에만 백업한 뒤 교체합니다. 전체 재설치에는 `install.sh --force`를 사용하세요.

---

## 구성

| 경로 | 내용 |
| --- | --- |
| `/usr/local/nexcore-s-ui/sui` | 주 실행 파일 |
| `/usr/local/nexcore-s-ui/bin/sing-box` | 하위 프로세스 · sing-box |
| `/usr/local/nexcore-s-ui/db/nexcore-s-ui.db` | SQLite 데이터베이스 · 구독 및 클라이언트 / TLS / API |
| `/etc/systemd/system/nexcore-s-ui.service` | systemd |
| `/usr/bin/nexcore-s-ui` | 관리 CLI → `/usr/local/nexcore-s-ui/nexcore-s-ui.sh` |

### 환경 변수

| 변수 | 기본값 | 설명 |
| --- | --- | --- |
| `SUI_DB_FOLDER` | `<binary dir>/db` | 데이터베이스 디렉터리 |
| `SUI_BIN_FOLDER` | `bin` | 실행 파일 디렉터리 · sing-box |
| `SUI_LOG_LEVEL` | `info` | `debug` / `info` / `warn` / `error` |
| `SUI_DEBUG` | `false` | 디버그 모드 |
| `GH_OWNER` / `GH_REPO` | 스크립트 참조: [install.sh](install.sh) / [update.sh](update.sh) | 업데이트 소스 (`install.sh` / `update.sh`) |
| `INSTALL_DIR` | `/usr/local/nexcore-s-ui` | 설치 디렉터리 |

---

## [alireza0/s-ui](https://github.com/alireza0/s-ui)와 함께 실행하기

두 패널은 경로, 서비스, 데이터베이스, 명령어를 각각 따로 사용합니다. 서로 다른 포트를 할당하세요.

| 구성 요소 | 업스트림 `s-ui` | `nexcore-s-ui` |
| --- | --- | --- |
| 설치 디렉터리 | `/usr/local/s-ui/` | `/usr/local/nexcore-s-ui/` |
| 데이터베이스 | `db/s-ui.db` | `db/nexcore-s-ui.db` |
| systemd | `s-ui.service` | `nexcore-s-ui.service` |
| 명령어 | `/usr/bin/s-ui` | `/usr/bin/nexcore-s-ui` |
| 기본 패널 포트 | 2095 | **3095** |
| 기본 구독 포트 | 2096 | **3096** |
| 브라우저 쿠키 | `s-ui` | `nexcore-s-ui` |
| `sui -v` | `S-UI Panel 1.4.x` | `nexcore-s-ui 1.0.0` |

`nexcore-s-ui`를 제거해도 `/usr/local/s-ui/`는 그대로 유지됩니다.

---

## 개발

```bash
git clone https://github.com/Tovanix2021/nexcore-s-ui.git
cd nexcore-s-ui
./build.sh
```

스크립트는 프런트엔드를 빌드하고 정적 리소스를 복사한 다음 Go 바이너리 `./sui`를 컴파일합니다(Linux 및 macOS arm64에서 약 75 MB).

`cd frontend && npm i && npm run build` → `cp -R frontend/dist/* web/html/` → `go build -tags "with_quic,with_grpc,with_utls,with_acme,with_gvisor,with_naive_outbound,with_musl,badlinkname,tfogo_checklinkname0,with_tailscale" -o sui main.go`

### 프런트엔드만 빌드

```bash
cd frontend
npm i
npm run dev    # Vite :3000 · /app/api → :3095
```

### 빌드 및 릴리스

태그를 푸시하면 GitHub Actions에서 Linux 아키텍처 7개와 Windows 아키텍처 2개를 대상으로 릴리스 빌드를 시작합니다.

```bash
git tag v1.0.1 && git push origin v1.0.1
```

---

## 감사의 글

[alireza0/s-ui](https://github.com/alireza0/s-ui) · [SagerNet](https://github.com/SagerNet/sing-box) · [Element Plus](https://element-plus.org/) · [Vue 3](https://vuejs.org/) · [Cloudflare API](https://developers.cloudflare.com/api/)

GPL v3
