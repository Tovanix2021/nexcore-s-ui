# NexCore s-ui

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md)<br>
[Português (Brasil)](README.pt-BR.md) · [Deutsch](README.de.md) · **Français** · [Русский](README.ru.md) · [Bahasa Indonesia](README.id.md) · [العربية](README.ar.md)<br>
[Türkçe](README.tr.md) · [Tiếng Việt](README.vi.md) · [Українська](README.uk.md) · [فارسی](README.fa.md) · [ภาษาไทย](README.th.md) · [Polski](README.pl.md)

NexCore s-ui est un panneau d’administration pour sing-box, basé sur [alireza0/s-ui](https://github.com/alireza0/s-ui) et conçu autour de son API. Vous pouvez l’exécuter sur un seul serveur ou automatiser le déploiement et gérer les nœuds depuis un service central.

> L’interface, développée avec Vue 3 et Element Plus, intègre la documentation de l’API et les journaux des requêtes. L’installation et les mises à jour ne nécessitent aucune intervention. Le programme d’installation choisit un port et génère des identifiants de manière aléatoire. L’API REST est compatible avec celle de [nexcore-x-ui](https://github.com/Tovanix2021/nexcore-x-ui). La validation DNS-01 de Cloudflare automatise l’émission et le renouvellement des certificats TLS.

## Tovanix (Publicité)

- **[Abonnement à un service proxy](https://tovanix.com/product/proxyhost)** — Connectez-vous à plusieurs régions sans avoir à gérer vos propres nœuds. Utilisez l’application Tovanix ou importez le lien d’abonnement dans sing-box ou Clash.
- **[Services cloud](https://tovanix.com/product/cloud)** — Vous hébergez vos propres nœuds ? Choisissez un serveur cloud léger, un VPS ou un serveur dédié pour NexCore s-ui selon la région et les ressources dont vous avez besoin.

| Type d’IP du VPS | Emplacements disponibles (décembre 2026) |
| --- | --- |
| IP résidentielle | Hong Kong, Chine; Taïwan, Chine; Japon; Corée du Sud; Vietnam; États-Unis; Royaume-Uni; Allemagne |
| IP native | Hong Kong, Chine; Taïwan, Chine; Japon; Corée du Sud; Singapour; Vietnam; États-Unis; Royaume-Uni; Allemagne |
| Double ISP | Hong Kong, Chine; Taïwan, Chine; Japon; Corée du Sud; Malaisie; Philippines; Vietnam; États-Unis; Royaume-Uni; Allemagne; France; Espagne |
| IP résidentielle dynamique | Taïwan, Chine |

[Comparer les offres VPS et les tarifs mensuels →](https://tovanix.com/product/cloud/vps) Filtrez par emplacement et par type d’IP pour consulter les disponibilités actuelles.

---

## Configuration requise

- **Systèmes recommandés et testés** — Ubuntu 24.04 LTS
- **Systèmes compatibles** — Ubuntu 20.04+ / Debian 11+ / CentOS Stream 8+ / OpenCloudOS / Linux + systemd
- **Architectures** — `amd64` / `arm64` / `386` / `armv5` / `armv6` / `armv7` / `s390x`
- Exécutez le panneau en tant que root pour utiliser les ports 80/443, les certificats ACME et les périphériques TUN. Les binaires liés statiquement à musl ne dépendent pas de la version de glibc du système hôte.

---

## Installation

**Dernière version**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh)
```

**Version précise**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh) v1.0.0
```

**Forcer la réinstallation sans supprimer la base de données**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh) --force
```

> Lors de la première installation, enregistrez immédiatement le nom d’utilisateur et le mot de passe générés aléatoirement, ainsi que l’URL du panneau. Le mot de passe ne s’affiche qu’une fois. Si vous le perdez, réinitialisez-le depuis le menu de `nexcore-s-ui`.

**Exemple de sortie**

```
NexCore s-ui
Port du panneau: 3095
Chemin du panneau: /app/
URL du panneau: http://1.2.3.4:3095/app/
Nom d’utilisateur: admin_a3f9k2
Mot de passe: 9KqL4mPzN2vR
```

---

## Commandes d’administration (`nexcore-s-ui` CLI)

### Service

```text
nexcore-s-ui                      Ouvrir le menu interactif
nexcore-s-ui start|stop|restart   Démarrer, arrêter ou redémarrer
nexcore-s-ui status               Afficher l’état
nexcore-s-ui enable|disable       Activer ou désactiver le lancement au démarrage du système
nexcore-s-ui log                  Afficher les journaux
```

### Installation et désinstallation

```text
nexcore-s-ui install [tag]   Installer ou mettre à niveau
nexcore-s-ui update [tag]    Identique à l’installation, mais conserve la base de données
nexcore-s-ui uninstall       Désinstaller et supprimer les données
```

### Identifiants et ports

```text
sui admin -show                         Afficher l’administrateur actuel
sui admin -username <u> -password <p>   Modifier le nom d’utilisateur et le mot de passe
sui setting -port <N>                   Modifier le port du panneau
sui setting -path </app/>               Modifier le chemin d’accès au panneau
sui setting -subPort <N>                Modifier le port des abonnements
sui setting -show                       Afficher les paramètres
sui uri                                 Afficher les URL du réseau local (LAN) et les URL publiques
```

`/usr/local/nexcore-s-ui/sui` est l’exécutable. `nexcore-s-ui` gère l’installation et systemd.

Afficher toutes les commandes: `nexcore-s-ui help`

---

## Fonctionnalités du panneau

- État du processeur, de la mémoire, du disque, du réseau et du moteur · sing-box · goroutines
- **Protocoles entrants** — VLESS / VMess / Trojan / Shadowsocks / ShadowTLS / Hysteria(2) / Naive / TUIC / AnyTLS / WireGuard / Tailscale / Warp / Tor / SSH / Reality / ECH / XTLS
- **Règles** — Jeux de règles et préréglages pour bloquer les publicités, les logiciels malveillants et l’hameçonnage ou se connecter directement à la Chine continentale et aux adresses IP privées.
- **Abonnements** — Liens natifs, JSON, Clash et codes QR avec informations sur la consommation et l’expiration.
- **TLS** — Certificats / Reality / ECH / ACME (Cloudflare)
- **Trafic** — Consommation par entrée, sortie et utilisateur, ainsi que les cinq clients qui génèrent le plus de trafic.
- **API** — Jetons nommés avec date d’expiration et possibilité de révocation. Le secret ne s’affiche qu’une fois.
- **Journaux d’accès** — Filtrez, parcourez page par page ou effacez les journaux des requêtes adressées à `/apiv2/*` et `/api/v1/*`. Chaque entrée indique la méthode, le chemin, le code d’état, la latence, l’adresse IP et le libellé du jeton.

---

## Certificats TLS avec Cloudflare

Ouvrez les paramètres TLS et sélectionnez l’émission via Cloudflare.

1. Saisissez un jeton d’API Cloudflare doté des autorisations `Zone:DNS:Edit + Zone:Read` ou une clé globale (Global Key), ainsi que l’adresse e-mail utilisée pour ACME.
2. Sélectionnez le domaine et le préfixe (aléatoire, personnalisé ou racine). Saisissez l’adresse IP publique ou lancez sa détection, puis choisissez si le trafic doit passer par le proxy Cloudflare.
3. Nommez la configuration TLS et validez. Le panneau ajoute un enregistrement A et transmet les paramètres ACME à sing-box, qui se charge de la validation DNS-01 et du renouvellement au démarrage.

**Exemple d’intégration**

```bash
TOKEN=...  ; CF=...  ; BASE=http://node:3095/app/api/v1

# Lister les zones
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST -d "{\"token\":\"$CF\"}" $BASE/sui/cloudflare/zones

# Ajouter un enregistrement A avec un préfixe aléatoire
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST $BASE/sui/cloudflare/dns/upsert-a -d "{
    \"token\":\"$CF\",\"zoneId\":\"<zone-id>\",
    \"random\":true,\"prefix\":\"nodeA\",
    \"ip\":\"1.2.3.4\",\"proxied\":false}"

# Créer une entrée TLS avec les paramètres ACME
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST $BASE/sui/cloudflare/tls/issue -d "{
    \"name\":\"cf-auto\",\"fqdn\":\"nodeA-x9k3m2.example.com\",
    \"email\":\"a@b.c\",\"token\":\"$CF\"}"
```

---

## REST API

Consultez la référence REST complète dans la console d’API du panneau.

`/api/v1`

| Préfixe | Authentification | Réponse | Usage |
| --- | --- | --- | --- |
| `/api/*` | session cookie | `{success, msg, obj}` | Interface du panneau |
| `/apiv2/*` | Bearer / X-API-Token / Token | `{success, msg, obj}` | Scripts |
| `/api/v1/*` | Bearer / X-API-Token | `{data}` / `{error,code,message,details}` | Contrôleur central |

| Ressource | Points de terminaison |
| --- | --- |
| Vérification de la connexion | `GET /api/v1/health` |
| Vérification de l’authentification | `GET /api/v1/me` |
| Serveur | `GET /server/status` |
| sing-box | `GET /xray/status` · `POST /xray/restart` · `GET /xray/config` · `GET /xray/logs` |
| Protocoles entrants | `GET\|POST /inbounds` · `GET\|PUT\|DELETE /inbounds/:id` |
| Sorties | `GET\|POST /outbounds` · `GET\|PUT\|DELETE /outbounds/:id` |
| Points de terminaison du service / TLS | `GET /endpoints` · `GET /services` · `GET /tls` |
| Clients | `GET /clients` · `GET /clients/:identifier/traffic` · `POST /clients/:identifier/reset-traffic` |
| Utilisateurs en ligne | `GET /onlines` · `GET /online-ips[/:tag]` · `GET /online-ips-by-email` |
| Trafic | `GET /traffic` · `GET /traffic/live` |
| Tokens | `GET\|POST /tokens` · `DELETE /tokens/:id` |
| Paramètres | `GET\|PATCH /settings` |
| Journaux d’accès | `GET\|DELETE /access-logs` |
| Système | `POST /system/restart-panel` |
| Cloudflare (s-ui) | `POST /sui/cloudflare/zones` · `POST /sui/cloudflare/dns/upsert-a` · `POST /sui/cloudflare/tls/issue` |
| sing-box (s-ui) | `GET /sui/singbox/raw-config` · `GET /sui/subscription-uri` |

**Exemple d’intégration**

```bash
TOKEN=...  ; BASE=http://node:3095/app/api/v1

# État du service
curl $BASE/health

# Identité actuelle
curl -H "Authorization: Bearer $TOKEN" $BASE/me

# Lister les entrées
curl -H "Authorization: Bearer $TOKEN" $BASE/inbounds

# Modifier le port des abonnements
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X PATCH $BASE/settings -d '{"subPort":3199}'

# Trafic du client
curl -H "Authorization: Bearer $TOKEN" $BASE/clients/alice/traffic
```

---

## Compatibilité avec [nexcore-x-ui](https://github.com/Tovanix2021/nexcore-x-ui)

Les chemins, les en-têtes, le format des réponses, les codes d’état HTTP, les codes d’erreur et les horodatages Unix en millisecondes sont identiques. Modifiez l’URL de base comme indiqué ci-dessous.

```diff
- HOST=https://x-node.example.com/api/v1     # nexcore-x-ui
+ HOST=https://s-node.example.com/app/api/v1 # nexcore-s-ui
  # Authorization: Bearer <token>
  # {data} / {error,code,message}
  # HTTP
```

Le chemin `xray` est conservé pour des raisons de compatibilité. Les paramètres des entrées suivent le schéma de sing-box et non celui de Xray. Pour choisir le bon schéma, utilisez la valeur de `impl` renvoyée par `/health`.

---

## Mises à jour en ligne

**Depuis l’interface en ligne de commande installée**

```bash
nexcore-s-ui update            # Dernière version
nexcore-s-ui update v1.0.0     # Tag précis
```

**Script autonome**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/update.sh)
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/update.sh) v1.0.0
```

Le script télécharge l’archive, la vérifie avec SHA256, arrête le service, remplace les binaires, effectue la migration et redémarre le service. Il conserve `db/`, y compris les données TLS et celles des clients, et ignore l’installation des dépendances. Il ne remplace l’unité systemd que si elle a changé et la sauvegarde au préalable. Pour une réinstallation complète, utilisez `install.sh --force`.

---

## Configuration

| Chemin | Contenu |
| --- | --- |
| `/usr/local/nexcore-s-ui/sui` | Exécutable principal |
| `/usr/local/nexcore-s-ui/bin/sing-box` | Processus enfant · sing-box |
| `/usr/local/nexcore-s-ui/db/nexcore-s-ui.db` | Base de données SQLite · Abonnements et clients / TLS / API |
| `/etc/systemd/system/nexcore-s-ui.service` | systemd |
| `/usr/bin/nexcore-s-ui` | Interface d’administration en ligne de commande → `/usr/local/nexcore-s-ui/nexcore-s-ui.sh` |

### Variables d’environnement

| Variable | Valeur par défaut | Description |
| --- | --- | --- |
| `SUI_DB_FOLDER` | `<binary dir>/db` | Répertoire de la base de données |
| `SUI_BIN_FOLDER` | `bin` | Répertoire des exécutables · sing-box |
| `SUI_LOG_LEVEL` | `info` | `debug` / `info` / `warn` / `error` |
| `SUI_DEBUG` | `false` | Mode débogage |
| `GH_OWNER` / `GH_REPO` | Voir les scripts: [install.sh](install.sh) / [update.sh](update.sh) | Source des mises à jour (`install.sh` / `update.sh`) |
| `INSTALL_DIR` | `/usr/local/nexcore-s-ui` | Répertoire d’installation |

---

## Exécution en parallèle avec [alireza0/s-ui](https://github.com/alireza0/s-ui)

Les deux panneaux utilisent des chemins, des services, des bases de données et des commandes distincts. Attribuez-leur des ports différents.

| Composant | Projet d’origine `s-ui` | `nexcore-s-ui` |
| --- | --- | --- |
| Répertoire d’installation | `/usr/local/s-ui/` | `/usr/local/nexcore-s-ui/` |
| Base de données | `db/s-ui.db` | `db/nexcore-s-ui.db` |
| systemd | `s-ui.service` | `nexcore-s-ui.service` |
| Commande | `/usr/bin/s-ui` | `/usr/bin/nexcore-s-ui` |
| Port par défaut du panneau | 2095 | **3095** |
| Port par défaut des abonnements | 2096 | **3096** |
| Cookie du navigateur | `s-ui` | `nexcore-s-ui` |
| `sui -v` | `S-UI Panel 1.4.x` | `nexcore-s-ui 1.0.0` |

La désinstallation de `nexcore-s-ui` laisse `/usr/local/s-ui/` intact.

---

## Développement

```bash
git clone https://github.com/Tovanix2021/nexcore-s-ui.git
cd nexcore-s-ui
./build.sh
```

Le script compile l’interface web, copie ses ressources et compile le binaire Go `./sui` (environ 75 Mo sous Linux et macOS arm64).

`cd frontend && npm i && npm run build` → `cp -R frontend/dist/* web/html/` → `go build -tags "with_quic,with_grpc,with_utls,with_acme,with_gvisor,with_naive_outbound,with_musl,badlinkname,tfogo_checklinkname0,with_tailscale" -o sui main.go`

### Interface web uniquement

```bash
cd frontend
npm i
npm run dev    # Vite :3000 · /app/api → :3095
```

### Compilation et publication

L’envoi d’un tag au dépôt déclenche dans GitHub Actions la compilation de la version pour sept architectures Linux et deux architectures Windows.

```bash
git tag v1.0.1 && git push origin v1.0.1
```

---

## Remerciements

[alireza0/s-ui](https://github.com/alireza0/s-ui) · [SagerNet](https://github.com/SagerNet/sing-box) · [Element Plus](https://element-plus.org/) · [Vue 3](https://vuejs.org/) · [Cloudflare API](https://developers.cloudflare.com/api/)

GPL v3
