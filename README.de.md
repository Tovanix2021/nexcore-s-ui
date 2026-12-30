# NexCore s-ui

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md)<br>
[Português (Brasil)](README.pt-BR.md) · **Deutsch** · [Français](README.fr.md) · [Русский](README.ru.md) · [Bahasa Indonesia](README.id.md) · [العربية](README.ar.md)<br>
[Türkçe](README.tr.md) · [Tiếng Việt](README.vi.md) · [Українська](README.uk.md) · [فارسی](README.fa.md) · [ภาษาไทย](README.th.md) · [Polski](README.pl.md)

NexCore s-ui ist eine API-orientierte Verwaltungsoberfläche für sing-box auf Basis von [alireza0/s-ui](https://github.com/alireza0/s-ui). Sie können einen einzelnen Server betreiben oder die Bereitstellung automatisieren und mehrere Knoten zentral verwalten.

> Die Oberfläche mit Vue 3 und Element Plus enthält die API-Dokumentation und Aufrufprotokolle. Installation und Updates laufen unbeaufsichtigt. Das Installationsskript erzeugt zufällige Zugangsdaten und wählt einen zufälligen Port. Die REST-API ist mit [nexcore-x-ui](https://github.com/Tovanix2021/nexcore-x-ui) kompatibel. Cloudflare DNS-01 automatisiert die Ausstellung und Verlängerung von TLS-Zertifikaten.

## Tovanix (Anzeige)

- **[Proxy-Abonnement](https://tovanix.com/product/proxyhost)** — Nutzen Sie Verbindungen in mehreren Regionen, ohne eigene Knoten zu betreiben. Verwenden Sie die Tovanix-App oder importieren Sie den Abo-Link in sing-box oder Clash.
- **[Cloud-Dienste](https://tovanix.com/product/cloud)** — Sie betreiben eigene Knoten? Wählen Sie für NexCore s-ui je nach Standort und Leistungsbedarf einen kompakten Cloud-Server, einen VPS oder einen dedizierten Server.

| VPS-IP-Typ | Verfügbare Standorte (Dezember 2026) |
| --- | --- |
| Residential-IP | Hongkong, China; Taiwan, China; Japan; Südkorea; Vietnam; Vereinigte Staaten; Vereinigtes Königreich; Deutschland |
| Native IP-Adresse | Hongkong, China; Taiwan, China; Japan; Südkorea; Singapur; Vietnam; Vereinigte Staaten; Vereinigtes Königreich; Deutschland |
| Dual-ISP-Adresse | Hongkong, China; Taiwan, China; Japan; Südkorea; Malaysia; Philippinen; Vietnam; Vereinigte Staaten; Vereinigtes Königreich; Deutschland; Frankreich; Spanien |
| Dynamische Residential-IP | Taiwan, China |

[VPS-Tarife und Monatspreise vergleichen →](https://tovanix.com/product/cloud/vps) Filtern Sie nach Standort und IP-Typ, um die aktuelle Verfügbarkeit zu prüfen.

---

## Systemanforderungen

- **Empfohlen und getestet** — Ubuntu 24.04 LTS
- **Kompatible Systeme** — Ubuntu 20.04+ / Debian 11+ / CentOS Stream 8+ / OpenCloudOS / Linux + systemd
- **Architekturen** — `amd64` / `arm64` / `386` / `armv5` / `armv6` / `armv7` / `s390x`
- Für die Ports 80/443, ACME-Zertifikate und TUN-Geräte sind Root-Rechte nötig. Statische musl-Builds hängen nicht von der glibc-Version des Hosts ab.

---

## Installation

**Neueste Version**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh)
```

**Bestimmte Version**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh) v1.0.0
```

**Neuinstallation erzwingen und Datenbank behalten**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh) --force
```

> Speichern Sie bei der Erstinstallation sofort den zufälligen Benutzernamen, das Passwort und die URL der Oberfläche. Das Passwort wird nur einmal angezeigt. Falls es verloren geht, setzen Sie es im Menü von `nexcore-s-ui` zurück.

**Beispielausgabe**

```
NexCore s-ui
Port der Oberfläche: 3095
Pfad der Oberfläche: /app/
URL der Oberfläche: http://1.2.3.4:3095/app/
Benutzername: admin_a3f9k2
Passwort: 9KqL4mPzN2vR
```

---

## Verwaltungsbefehle (`nexcore-s-ui` CLI)

### Dienst

```text
nexcore-s-ui                      Interaktives Menü öffnen
nexcore-s-ui start|stop|restart   Starten, stoppen oder neu starten
nexcore-s-ui status               Status anzeigen
nexcore-s-ui enable|disable       Autostart aktivieren oder deaktivieren
nexcore-s-ui log                  Protokolle anzeigen
```

### Installation und Deinstallation

```text
nexcore-s-ui install [tag]   Installieren oder aktualisieren
nexcore-s-ui update [tag]    Wie install; Datenbank beibehalten
nexcore-s-ui uninstall       Deinstallieren und Daten löschen
```

### Zugangsdaten und Ports

```text
sui admin -show                         Aktuellen Administrator anzeigen
sui admin -username <u> -password <p>   Benutzernamen und Passwort ändern
sui setting -port <N>                   Port der Oberfläche ändern
sui setting -path </app/>               Pfad der Oberfläche ändern
sui setting -subPort <N>                Abo-Port ändern
sui setting -show                       Einstellungen anzeigen
sui uri                                 Lokale und öffentliche URLs anzeigen
```

`/usr/local/nexcore-s-ui/sui` ist die ausführbare Datei. `nexcore-s-ui` verwaltet die Installation und den systemd-Dienst.

Alle Befehle anzeigen: `nexcore-s-ui help`

---

## Funktionen

- CPU, Arbeitsspeicher, Festplatte, Netzwerk und Status des Dienstes · sing-box · goroutines
- **Eingehende Protokolle** — VLESS / VMess / Trojan / Shadowsocks / ShadowTLS / Hysteria(2) / Naive / TUIC / AnyTLS / WireGuard / Tailscale / Warp / Tor / SSH / Reality / ECH / XTLS
- **Regeln** — Regelsätze und Vorlagen zum Sperren von Werbung, Schadsoftware und Phishing sowie für direkte Verbindungen zum chinesischen Festland und zu privaten IP-Adressen.
- **Abonnements** — Native Links, JSON, Clash und QR-Codes mit Verbrauch und Ablaufdatum.
- **TLS** — Zertifikate / Reality / ECH / ACME (Cloudflare)
- **Datenverkehr** — Verbrauch je Eingang, Ausgang und Benutzer sowie die fünf Clients mit dem höchsten Verbrauch.
- **API** — Benannte Tokens mit Ablaufdatum und Widerruf. Der geheime Wert wird nur einmal angezeigt.
- **Zugriffsprotokolle** — Anfragen an `/apiv2/*` und `/api/v1/*` filtern, seitenweise anzeigen oder löschen. Jeder Eintrag enthält Methode, Pfad, Status, Dauer, IP-Adresse und Token-Name.

---

## TLS-Zertifikate mit Cloudflare

Öffnen Sie die TLS-Einstellungen und wählen Sie die Ausstellung über Cloudflare.

1. Geben Sie ein Cloudflare-API-Token mit `Zone:DNS:Edit + Zone:Read` oder einen Global Key und die E-Mail-Adresse für ACME ein.
2. Wählen Sie Domain und Präfix (zufällig, benutzerdefiniert oder Stammdomain). Geben Sie die öffentliche IP ein oder lassen Sie sie ermitteln. Legen Sie fest, ob Cloudflare als Proxy dienen soll.
3. Benennen und speichern Sie die TLS-Konfiguration. Die Oberfläche legt einen A-Eintrag an und übergibt die ACME-Einstellungen an sing-box. Beim Start übernimmt sing-box die DNS-01-Prüfung und anschließend die Verlängerung.

**Integrationsbeispiel**

```bash
TOKEN=...  ; CF=...  ; BASE=http://node:3095/app/api/v1

# Zonen auflisten
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST -d "{\"token\":\"$CF\"}" $BASE/sui/cloudflare/zones

# A-Eintrag mit zufälligem Präfix hinzufügen
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST $BASE/sui/cloudflare/dns/upsert-a -d "{
    \"token\":\"$CF\",\"zoneId\":\"<zone-id>\",
    \"random\":true,\"prefix\":\"nodeA\",
    \"ip\":\"1.2.3.4\",\"proxied\":false}"

# TLS-Eintrag mit ACME-Einstellungen erzeugen
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST $BASE/sui/cloudflare/tls/issue -d "{
    \"name\":\"cf-auto\",\"fqdn\":\"nodeA-x9k3m2.example.com\",
    \"email\":\"a@b.c\",\"token\":\"$CF\"}"
```

---

## REST API

Die vollständige REST-Referenz finden Sie in der API-Konsole der Oberfläche.

`/api/v1`

| Präfix | Authentifizierung | Antwort | Zweck |
| --- | --- | --- | --- |
| `/api/*` | session cookie | `{success, msg, obj}` | Bedienoberfläche |
| `/apiv2/*` | Bearer / X-API-Token / Token | `{success, msg, obj}` | Skripte |
| `/api/v1/*` | Bearer / X-API-Token | `{data}` / `{error,code,message,details}` | Zentrale Steuerung |

| Ressource | Endpunkte |
| --- | --- |
| Verbindungsprüfung | `GET /api/v1/health` |
| Authentifizierung prüfen | `GET /api/v1/me` |
| Server | `GET /server/status` |
| sing-box | `GET /xray/status` · `POST /xray/restart` · `GET /xray/config` · `GET /xray/logs` |
| Eingehende Protokolle | `GET\|POST /inbounds` · `GET\|PUT\|DELETE /inbounds/:id` |
| Ausgehende Verbindungen | `GET\|POST /outbounds` · `GET\|PUT\|DELETE /outbounds/:id` |
| Dienstendpunkte / TLS | `GET /endpoints` · `GET /services` · `GET /tls` |
| Clients | `GET /clients` · `GET /clients/:identifier/traffic` · `POST /clients/:identifier/reset-traffic` |
| Aktive Benutzer | `GET /onlines` · `GET /online-ips[/:tag]` · `GET /online-ips-by-email` |
| Datenverkehr | `GET /traffic` · `GET /traffic/live` |
| Tokens | `GET\|POST /tokens` · `DELETE /tokens/:id` |
| Einstellungen | `GET\|PATCH /settings` |
| Zugriffsprotokolle | `GET\|DELETE /access-logs` |
| System | `POST /system/restart-panel` |
| Cloudflare (s-ui) | `POST /sui/cloudflare/zones` · `POST /sui/cloudflare/dns/upsert-a` · `POST /sui/cloudflare/tls/issue` |
| sing-box (s-ui) | `GET /sui/singbox/raw-config` · `GET /sui/subscription-uri` |

**Integrationsbeispiel**

```bash
TOKEN=...  ; BASE=http://node:3095/app/api/v1

# Status
curl $BASE/health

# Aktuelle Identität
curl -H "Authorization: Bearer $TOKEN" $BASE/me

# Eingänge auflisten
curl -H "Authorization: Bearer $TOKEN" $BASE/inbounds

# Abo-Port ändern
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X PATCH $BASE/settings -d '{"subPort":3199}'

# Datenverkehr des Clients
curl -H "Authorization: Bearer $TOKEN" $BASE/clients/alice/traffic
```

---

## Kompatibilität mit [nexcore-x-ui](https://github.com/Tovanix2021/nexcore-x-ui)

Pfade, Header, Antwortformat, HTTP-Statuscodes, Fehlercodes und Unix-Zeitstempel in Millisekunden stimmen überein. Ersetzen Sie die Basis-URL wie folgt.

```diff
- HOST=https://x-node.example.com/api/v1     # nexcore-x-ui
+ HOST=https://s-node.example.com/app/api/v1 # nexcore-s-ui
  # Authorization: Bearer <token>
  # {data} / {error,code,message}
  # HTTP
```

Der Pfad `xray` bleibt aus Kompatibilitätsgründen erhalten. Eingehende Verbindungen verwenden das Schema von sing-box statt Xray. Wählen Sie das Schema anhand von `impl` in `/health`.

---

## Online-Updates

**Mit installierter CLI**

```bash
nexcore-s-ui update            # Neueste Version
nexcore-s-ui update v1.0.0     # Bestimmtes Tag
```

**Eigenständiges Skript**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/update.sh)
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/update.sh) v1.0.0
```

Das Skript lädt das Archiv herunter, prüft es mit SHA256, stoppt den Dienst, ersetzt die Programme, migriert die Daten und startet den Dienst neu. Es behält `db/` einschließlich TLS- und Clientdaten bei, installiert keine Abhängigkeiten neu und ersetzt die systemd-Unit nur bei Änderungen nach vorheriger Sicherung. Für eine vollständige Neuinstallation verwenden Sie `install.sh --force`.

---

## Konfiguration

| Pfad | Inhalt |
| --- | --- |
| `/usr/local/nexcore-s-ui/sui` | Hauptprogramm |
| `/usr/local/nexcore-s-ui/bin/sing-box` | Unterprozess · sing-box |
| `/usr/local/nexcore-s-ui/db/nexcore-s-ui.db` | SQLite-Datenbank · Abonnements und Clients / TLS / API |
| `/etc/systemd/system/nexcore-s-ui.service` | systemd |
| `/usr/bin/nexcore-s-ui` | Verwaltungs-CLI → `/usr/local/nexcore-s-ui/nexcore-s-ui.sh` |

### Umgebungsvariablen

| Variable | Standard | Beschreibung |
| --- | --- | --- |
| `SUI_DB_FOLDER` | `<binary dir>/db` | Datenbankverzeichnis |
| `SUI_BIN_FOLDER` | `bin` | Programmverzeichnis · sing-box |
| `SUI_LOG_LEVEL` | `info` | `debug` / `info` / `warn` / `error` |
| `SUI_DEBUG` | `false` | Debug-Modus |
| `GH_OWNER` / `GH_REPO` | Siehe Skripte: [install.sh](install.sh) / [update.sh](update.sh) | Update-Quelle (`install.sh` / `update.sh`) |
| `INSTALL_DIR` | `/usr/local/nexcore-s-ui` | Installationsverzeichnis |

---

## Parallelbetrieb mit [alireza0/s-ui](https://github.com/alireza0/s-ui)

Die beiden Oberflächen verwenden eigene Pfade, Dienste, Datenbanken und Befehle. Weisen Sie ihnen unterschiedliche Ports zu.

| Komponente | Original `s-ui` | `nexcore-s-ui` |
| --- | --- | --- |
| Installationsverzeichnis | `/usr/local/s-ui/` | `/usr/local/nexcore-s-ui/` |
| Datenbank | `db/s-ui.db` | `db/nexcore-s-ui.db` |
| systemd | `s-ui.service` | `nexcore-s-ui.service` |
| Befehl | `/usr/bin/s-ui` | `/usr/bin/nexcore-s-ui` |
| Standardport der Oberfläche | 2095 | **3095** |
| Standardport für Abonnements | 2096 | **3096** |
| Browser-Cookie | `s-ui` | `nexcore-s-ui` |
| `sui -v` | `S-UI Panel 1.4.x` | `nexcore-s-ui 1.0.0` |

Bei der Deinstallation von `nexcore-s-ui` bleibt `/usr/local/s-ui/` erhalten.

---

## Entwicklung

```bash
git clone https://github.com/Tovanix2021/nexcore-s-ui.git
cd nexcore-s-ui
./build.sh
```

Das Skript baut das Frontend, kopiert die Ressourcen und kompiliert das Go-Programm `./sui` (etwa 75 MB unter Linux und macOS arm64).

`cd frontend && npm i && npm run build` → `cp -R frontend/dist/* web/html/` → `go build -tags "with_quic,with_grpc,with_utls,with_acme,with_gvisor,with_naive_outbound,with_musl,badlinkname,tfogo_checklinkname0,with_tailscale" -o sui main.go`

### Nur Frontend

```bash
cd frontend
npm i
npm run dev    # Vite :3000 · /app/api → :3095
```

### Build und Veröffentlichung

Beim Push eines Tags erstellt GitHub Actions eine Veröffentlichung für sieben Linux- und zwei Windows-Architekturen.

```bash
git tag v1.0.1 && git push origin v1.0.1
```

---

## Danksagung

[alireza0/s-ui](https://github.com/alireza0/s-ui) · [SagerNet](https://github.com/SagerNet/sing-box) · [Element Plus](https://element-plus.org/) · [Vue 3](https://vuejs.org/) · [Cloudflare API](https://developers.cloudflare.com/api/)

GPL v3
