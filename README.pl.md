# NexCore s-ui

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md)<br>
[Português (Brasil)](README.pt-BR.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Русский](README.ru.md) · [Bahasa Indonesia](README.id.md) · [العربية](README.ar.md)<br>
[Türkçe](README.tr.md) · [Tiếng Việt](README.vi.md) · [Українська](README.uk.md) · [فارسی](README.fa.md) · [ภาษาไทย](README.th.md) · **Polski**

NexCore s-ui to panel zarządzania silnikiem sing-box, oparty na projekcie [alireza0/s-ui](https://github.com/alireza0/s-ui) i zaprojektowany z myślą o obsłudze przez API. Uruchom go na jednym serwerze lub zautomatyzuj wdrożenie i zarządzaj węzłami z poziomu centralnej usługi.

> Interfejs oparty na Vue 3 i Element Plus zawiera dokumentację API i dzienniki żądań. Instalacja i aktualizacje przebiegają bezobsługowo. Instalator losuje port i generuje losowe dane logowania. Interfejs REST API jest zgodny z API panelu [nexcore-x-ui](https://github.com/Tovanix2021/nexcore-x-ui). Mechanizm DNS-01 w Cloudflare automatyzuje wydawanie i odnawianie certyfikatów TLS.

## Tovanix (Reklama)

- **[Subskrypcja proxy](https://tovanix.com/product/proxyhost)** — Łącz się z wieloma regionami bez utrzymywania własnych węzłów. Użyj aplikacji Tovanix lub zaimportuj link do subskrypcji w aplikacji sing-box albo Clash.
- **[Usługi chmurowe](https://tovanix.com/product/cloud)** — Utrzymujesz własne węzły? Wybierz dla panelu NexCore s-ui lekki serwer w chmurze, VPS lub serwer dedykowany w zależności od potrzebnego regionu i wymaganych zasobów.

| Typ adresu IP serwera VPS | Dostępne lokalizacje (grudzień 2026) |
| --- | --- |
| Rezydencjalne IP | Hongkong, Chiny; Tajwan, Chiny; Japonia; Korea Południowa; Wietnam; Stany Zjednoczone; Wielka Brytania; Niemcy |
| Natywne IP | Hongkong, Chiny; Tajwan, Chiny; Japonia; Korea Południowa; Singapur; Wietnam; Stany Zjednoczone; Wielka Brytania; Niemcy |
| Dual-ISP | Hongkong, Chiny; Tajwan, Chiny; Japonia; Korea Południowa; Malezja; Filipiny; Wietnam; Stany Zjednoczone; Wielka Brytania; Niemcy; Francja; Hiszpania |
| Dynamiczne rezydencjalne IP | Tajwan, Chiny |

[Porównaj plany VPS i ceny miesięczne →](https://tovanix.com/product/cloud/vps) Filtruj według lokalizacji i typu adresu IP, aby sprawdzić bieżącą dostępność.

---

## Wymagania systemowe

- **Zalecane i przetestowane** — Ubuntu 24.04 LTS
- **Zgodne systemy** — Ubuntu 20.04+ / Debian 11+ / CentOS Stream 8+ / OpenCloudOS / Linux + systemd
- **Architektury** — `amd64` / `arm64` / `386` / `armv5` / `armv6` / `armv7` / `s390x`
- Do obsługi portów 80/443, certyfikatów ACME i urządzeń TUN uruchom panel jako root. Kompilacje statyczne z musl nie zależą od wersji glibc na hoście.

---

## Instalacja

**Najnowsze wydanie**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh)
```

**Konkretna wersja**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh) v1.0.0
```

**Wymuś ponowną instalację bez usuwania bazy danych**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh) --force
```

> Przy pierwszej instalacji od razu zapisz losowo wygenerowaną nazwę użytkownika i hasło oraz adres URL panelu. Hasło wyświetla się tylko raz. Jeśli je zgubisz, zresetuj je w menu `nexcore-s-ui`.

**Przykładowy wynik**

```
NexCore s-ui
Port panelu: 3095
Ścieżka panelu: /app/
Adres panelu: http://1.2.3.4:3095/app/
Nazwa użytkownika: admin_a3f9k2
Hasło: 9KqL4mPzN2vR
```

---

## Polecenia administracyjne (`nexcore-s-ui` CLI)

### Usługa

```text
nexcore-s-ui                      Otwórz menu interaktywne
nexcore-s-ui start|stop|restart   Uruchom, zatrzymaj lub uruchom ponownie
nexcore-s-ui status               Pokaż stan
nexcore-s-ui enable|disable       Włącz lub wyłącz uruchamianie przy starcie systemu
nexcore-s-ui log                  Pokaż dzienniki
```

### Instalacja i usuwanie

```text
nexcore-s-ui install [tag]   Zainstaluj lub zaktualizuj
nexcore-s-ui update [tag]    Tak samo jak przy instalacji, z zachowaniem bazy danych
nexcore-s-ui uninstall       Odinstaluj i usuń dane
```

### Dane logowania i porty

```text
sui admin -show                         Pokaż bieżącego administratora
sui admin -username <u> -password <p>   Zmień nazwę użytkownika i hasło
sui setting -port <N>                   Zmień port panelu
sui setting -path </app/>               Zmień ścieżkę panelu
sui setting -subPort <N>                Zmień port subskrypcji
sui setting -show                       Pokaż ustawienia
sui uri                                 Pokaż adresy URL w sieci LAN i publiczne adresy URL
```

`/usr/local/nexcore-s-ui/sui` to plik wykonywalny. `nexcore-s-ui` służy do zarządzania instalacją i usługą systemd.

Pokaż wszystkie polecenia: `nexcore-s-ui help`

---

## Funkcje panelu

- Stan procesora, pamięci, dysku, sieci i rdzenia · sing-box · goroutines
- **Protokoły połączeń przychodzących** — VLESS / VMess / Trojan / Shadowsocks / ShadowTLS / Hysteria(2) / Naive / TUIC / AnyTLS / WireGuard / Tailscale / Warp / Tor / SSH / Reality / ECH / XTLS
- **Reguły** — Zestawy reguł i gotowe ustawienia do blokowania reklam, złośliwego oprogramowania i phishingu lub do bezpośrednich połączeń z adresami IP w Chinach kontynentalnych i prywatnymi adresami IP.
- **Subskrypcje** — Linki w formacie natywnym, JSON, Clash i kody QR z informacjami o zużyciu transferu i terminie ważności.
- **TLS** — Certyfikaty / Reality / ECH / ACME (Cloudflare)
- **Ruch** — Zużycie transferu w podziale na połączenia przychodzące, wychodzące i użytkowników oraz pięciu klientów generujących największy ruch.
- **API** — Tokeny z nazwą i terminem ważności, które można unieważnić. Wartość tajna wyświetla się tylko raz.
- **Dzienniki dostępu** — Filtruj żądania do `/apiv2/*` i `/api/v1/*`, przeglądaj je strona po stronie lub wyczyść ich historię. Każdy wpis zawiera metodę, ścieżkę, kod stanu, czas odpowiedzi, adres IP i etykietę tokenu.

---

## Certyfikaty TLS przez Cloudflare

Otwórz ustawienia TLS i wybierz wystawianie certyfikatów przez Cloudflare.

1. Podaj token API Cloudflare z uprawnieniami `Zone:DNS:Edit + Zone:Read` lub globalny klucz API oraz adres e-mail do obsługi ACME.
2. Wybierz domenę i prefiks (losowy, własny lub domena główna). Wpisz publiczny adres IP lub wykryj go automatycznie i zdecyduj, czy ruch ma przechodzić przez proxy Cloudflare.
3. Nadaj konfiguracji TLS nazwę i zatwierdź ją. Panel dodaje rekord A i przekazuje ustawienia ACME do sing-box, który przy uruchomieniu przeprowadza weryfikację DNS-01 i obsługuje odnawianie certyfikatów.

**Przykład integracji**

```bash
TOKEN=...  ; CF=...  ; BASE=http://node:3095/app/api/v1

# Wyświetl listę stref
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST -d "{\"token\":\"$CF\"}" $BASE/sui/cloudflare/zones

# Dodaj rekord A z losowym prefiksem
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST $BASE/sui/cloudflare/dns/upsert-a -d "{
    \"token\":\"$CF\",\"zoneId\":\"<zone-id>\",
    \"random\":true,\"prefix\":\"nodeA\",
    \"ip\":\"1.2.3.4\",\"proxied\":false}"

# Utwórz wpis TLS z ustawieniami ACME
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST $BASE/sui/cloudflare/tls/issue -d "{
    \"name\":\"cf-auto\",\"fqdn\":\"nodeA-x9k3m2.example.com\",
    \"email\":\"a@b.c\",\"token\":\"$CF\"}"
```

---

## REST API

Pełną dokumentację REST znajdziesz w konsoli API panelu.

`/api/v1`

| Prefiks | Uwierzytelnianie | Odpowiedź | Przeznaczenie |
| --- | --- | --- | --- |
| `/api/*` | session cookie | `{success, msg, obj}` | Interfejs panelu |
| `/apiv2/*` | Bearer / X-API-Token / Token | `{success, msg, obj}` | Skrypty |
| `/api/v1/*` | Bearer / X-API-Token | `{data}` / `{error,code,message,details}` | Centralny kontroler |

| Zasób | Punkty końcowe |
| --- | --- |
| Sprawdzenie połączenia | `GET /api/v1/health` |
| Sprawdzenie uwierzytelniania | `GET /api/v1/me` |
| Serwer | `GET /server/status` |
| sing-box | `GET /xray/status` · `POST /xray/restart` · `GET /xray/config` · `GET /xray/logs` |
| Protokoły połączeń przychodzących | `GET\|POST /inbounds` · `GET\|PUT\|DELETE /inbounds/:id` |
| Połączenia wychodzące | `GET\|POST /outbounds` · `GET\|PUT\|DELETE /outbounds/:id` |
| Punkty końcowe usług / TLS | `GET /endpoints` · `GET /services` · `GET /tls` |
| Klienci | `GET /clients` · `GET /clients/:identifier/traffic` · `POST /clients/:identifier/reset-traffic` |
| Użytkownicy online | `GET /onlines` · `GET /online-ips[/:tag]` · `GET /online-ips-by-email` |
| Ruch | `GET /traffic` · `GET /traffic/live` |
| Tokens | `GET\|POST /tokens` · `DELETE /tokens/:id` |
| Ustawienia | `GET\|PATCH /settings` |
| Dzienniki dostępu | `GET\|DELETE /access-logs` |
| System | `POST /system/restart-panel` |
| Cloudflare (s-ui) | `POST /sui/cloudflare/zones` · `POST /sui/cloudflare/dns/upsert-a` · `POST /sui/cloudflare/tls/issue` |
| sing-box (s-ui) | `GET /sui/singbox/raw-config` · `GET /sui/subscription-uri` |

**Przykład integracji**

```bash
TOKEN=...  ; BASE=http://node:3095/app/api/v1

# Stan usługi
curl $BASE/health

# Bieżąca tożsamość
curl -H "Authorization: Bearer $TOKEN" $BASE/me

# Wyświetl listę połączeń przychodzących
curl -H "Authorization: Bearer $TOKEN" $BASE/inbounds

# Zmień port subskrypcji
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X PATCH $BASE/settings -d '{"subPort":3199}'

# Ruch klienta
curl -H "Authorization: Bearer $TOKEN" $BASE/clients/alice/traffic
```

---

## Zgodność z [nexcore-x-ui](https://github.com/Tovanix2021/nexcore-x-ui)

Ścieżki, nagłówki, format odpowiedzi, kody stanu HTTP, kody błędów i znaczniki czasu Unix w milisekundach są takie same. Zmień bazowy adres URL zgodnie z poniższym przykładem.

```diff
- HOST=https://x-node.example.com/api/v1     # nexcore-x-ui
+ HOST=https://s-node.example.com/app/api/v1 # nexcore-s-ui
  # Authorization: Bearer <token>
  # {data} / {error,code,message}
  # HTTP
```

Ścieżkę `xray` zachowano dla zgodności. Ustawienia połączeń przychodzących są zgodne z formatem sing-box, a nie Xray. Wybierz właściwy schemat na podstawie wartości `impl` z `/health`.

---

## Aktualizacje online

**Z zainstalowanego interfejsu CLI**

```bash
nexcore-s-ui update            # Najnowsze wydanie
nexcore-s-ui update v1.0.0     # Konkretny tag
```

**Samodzielny skrypt**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/update.sh)
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/update.sh) v1.0.0
```

Skrypt pobiera archiwum, weryfikuje jego sumę kontrolną SHA256, zatrzymuje usługę, podmienia pliki binarne, przeprowadza migrację i ponownie uruchamia usługę. Zachowuje katalog `db/` wraz z danymi TLS i klientów oraz pomija instalację zależności. Plik jednostki systemd zastępuje tylko w razie zmian, po uprzednim wykonaniu kopii zapasowej. Aby przeprowadzić pełną ponowną instalację, użyj `install.sh --force`.

---

## Konfiguracja

| Ścieżka | Zawartość |
| --- | --- |
| `/usr/local/nexcore-s-ui/sui` | Główny plik wykonywalny |
| `/usr/local/nexcore-s-ui/bin/sing-box` | Proces potomny · sing-box |
| `/usr/local/nexcore-s-ui/db/nexcore-s-ui.db` | Baza danych SQLite · Subskrypcje i klienci / TLS / API |
| `/etc/systemd/system/nexcore-s-ui.service` | systemd |
| `/usr/bin/nexcore-s-ui` | Interfejs CLI do zarządzania → `/usr/local/nexcore-s-ui/nexcore-s-ui.sh` |

### Zmienne środowiskowe

| Zmienna | Wartość domyślna | Opis |
| --- | --- | --- |
| `SUI_DB_FOLDER` | `<binary dir>/db` | Katalog bazy danych |
| `SUI_BIN_FOLDER` | `bin` | Katalog plików wykonywalnych · sing-box |
| `SUI_LOG_LEVEL` | `info` | `debug` / `info` / `warn` / `error` |
| `SUI_DEBUG` | `false` | Tryb debugowania |
| `GH_OWNER` / `GH_REPO` | Zobacz skrypty: [install.sh](install.sh) / [update.sh](update.sh) | Źródło aktualizacji (`install.sh` / `update.sh`) |
| `INSTALL_DIR` | `/usr/local/nexcore-s-ui` | Katalog instalacji |

---

## Równoległa praca z [alireza0/s-ui](https://github.com/alireza0/s-ui)

Oba panele korzystają z oddzielnych ścieżek, usług, baz danych i poleceń. Przypisz im różne porty.

| Składnik | Projekt źródłowy `s-ui` | `nexcore-s-ui` |
| --- | --- | --- |
| Katalog instalacji | `/usr/local/s-ui/` | `/usr/local/nexcore-s-ui/` |
| Baza danych | `db/s-ui.db` | `db/nexcore-s-ui.db` |
| systemd | `s-ui.service` | `nexcore-s-ui.service` |
| Polecenie | `/usr/bin/s-ui` | `/usr/bin/nexcore-s-ui` |
| Domyślny port panelu | 2095 | **3095** |
| Domyślny port subskrypcji | 2096 | **3096** |
| Plik cookie przeglądarki | `s-ui` | `nexcore-s-ui` |
| `sui -v` | `S-UI Panel 1.4.x` | `nexcore-s-ui 1.0.0` |

Odinstalowanie `nexcore-s-ui` nie narusza zawartości `/usr/local/s-ui/`.

---

## Rozwój projektu

```bash
git clone https://github.com/Tovanix2021/nexcore-s-ui.git
cd nexcore-s-ui
./build.sh
```

Skrypt buduje frontend, kopiuje jego zasoby i kompiluje program w Go do pliku binarnego `./sui` (około 75 MB w systemach Linux i macOS na arm64).

`cd frontend && npm i && npm run build` → `cp -R frontend/dist/* web/html/` → `go build -tags "with_quic,with_grpc,with_utls,with_acme,with_gvisor,with_naive_outbound,with_musl,badlinkname,tfogo_checklinkname0,with_tailscale" -o sui main.go`

### Tylko frontend

```bash
cd frontend
npm i
npm run dev    # Vite :3000 · /app/api → :3095
```

### Kompilacja i wydawanie wersji

Wysłanie tagu do repozytorium uruchamia w GitHub Actions kompilację wydania dla siedmiu architektur systemu Linux i dwóch architektur systemu Windows.

```bash
git tag v1.0.1 && git push origin v1.0.1
```

---

## Podziękowania

[alireza0/s-ui](https://github.com/alireza0/s-ui) · [SagerNet](https://github.com/SagerNet/sing-box) · [Element Plus](https://element-plus.org/) · [Vue 3](https://vuejs.org/) · [Cloudflare API](https://developers.cloudflare.com/api/)

GPL v3
