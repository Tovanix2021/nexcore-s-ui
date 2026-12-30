# NexCore s-ui

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · **Español**<br>
[Português (Brasil)](README.pt-BR.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Русский](README.ru.md) · [Bahasa Indonesia](README.id.md) · [العربية](README.ar.md)<br>
[Türkçe](README.tr.md) · [Tiếng Việt](README.vi.md) · [Українська](README.uk.md) · [فارسی](README.fa.md) · [ภาษาไทย](README.th.md) · [Polski](README.pl.md)

NexCore s-ui es un panel de control para sing-box basado en [alireza0/s-ui](https://github.com/alireza0/s-ui) y diseñado en torno a la API. Puedes ejecutarlo en un solo servidor o automatizar el despliegue y administrar los nodos desde un servicio central.

> La interfaz, desarrollada con Vue 3 y Element Plus, incluye documentación de la API y registros de solicitudes. La instalación y las actualizaciones se ejecutan sin intervención manual. El instalador elige un puerto y genera credenciales al azar. La API REST es compatible con la de [nexcore-x-ui](https://github.com/Tovanix2021/nexcore-x-ui). La validación DNS-01 de Cloudflare automatiza la emisión y renovación de certificados TLS.

## Tovanix (Anuncio)

- **[Suscripción de proxy](https://tovanix.com/product/proxyhost)** — Conéctate a varias regiones sin tener que administrar tus propios nodos. Usa la aplicación de Tovanix o importa el enlace de suscripción en sing-box o Clash.
- **[Servicios en la nube](https://tovanix.com/product/cloud)** — ¿Alojas tus propios nodos? Elige un servidor ligero en la nube, un VPS o un servidor dedicado para NexCore s-ui según la región y los recursos que necesites.

| Tipo de IP del VPS | Ubicaciones disponibles (diciembre de 2026) |
| --- | --- |
| IP residencial | Hong Kong, China; Taiwán, China; Japón; Corea del Sur; Vietnam; Estados Unidos; Reino Unido; Alemania |
| IP nativa | Hong Kong, China; Taiwán, China; Japón; Corea del Sur; Singapur; Vietnam; Estados Unidos; Reino Unido; Alemania |
| Doble ISP | Hong Kong, China; Taiwán, China; Japón; Corea del Sur; Malasia; Filipinas; Vietnam; Estados Unidos; Reino Unido; Alemania; Francia; España |
| IP residencial dinámica | Taiwán, China |

[Comparar planes de VPS y precios mensuales →](https://tovanix.com/product/cloud/vps) Filtra por ubicación y tipo de IP para consultar la disponibilidad actual.

---

## Requisitos del sistema

- **Sistemas recomendados y probados** — Ubuntu 24.04 LTS
- **Sistemas compatibles** — Ubuntu 20.04+ / Debian 11+ / CentOS Stream 8+ / OpenCloudOS / Linux + systemd
- **Arquitecturas** — `amd64` / `arm64` / `386` / `armv5` / `armv6` / `armv7` / `s390x`
- Ejecuta el panel como root para usar los puertos 80/443, los certificados ACME y los dispositivos TUN. Las compilaciones estáticas con musl no dependen de la versión de glibc del sistema anfitrión.

---

## Instalación

**Última versión**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh)
```

**Versión específica**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh) v1.0.0
```

**Forzar la reinstalación sin eliminar la base de datos**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh) --force
```

> En la primera instalación, guarda de inmediato el nombre de usuario y la contraseña generados al azar, junto con la URL del panel. La contraseña se muestra una sola vez. Si la pierdes, restablécela desde el menú de `nexcore-s-ui`.

**Ejemplo de salida**

```
NexCore s-ui
Puerto del panel: 3095
Ruta del panel: /app/
URL del panel: http://1.2.3.4:3095/app/
Usuario: admin_a3f9k2
Contraseña: 9KqL4mPzN2vR
```

---

## Comandos de administración (`nexcore-s-ui` CLI)

### Servicio

```text
nexcore-s-ui                      Abrir el menú interactivo
nexcore-s-ui start|stop|restart   Iniciar, detener o reiniciar
nexcore-s-ui status               Mostrar el estado
nexcore-s-ui enable|disable       Activar o desactivar el inicio automático al arrancar el sistema
nexcore-s-ui log                  Mostrar registros
```

### Instalación y desinstalación

```text
nexcore-s-ui install [tag]   Instalar o actualizar
nexcore-s-ui update [tag]    Igual que la instalación, pero conserva la base de datos
nexcore-s-ui uninstall       Desinstalar y eliminar los datos
```

### Credenciales y puertos

```text
sui admin -show                         Mostrar el administrador actual
sui admin -username <u> -password <p>   Cambiar el nombre de usuario y la contraseña
sui setting -port <N>                   Cambiar el puerto del panel
sui setting -path </app/>               Cambiar la ruta del panel
sui setting -subPort <N>                Cambiar el puerto de suscripciones
sui setting -show                       Mostrar la configuración
sui uri                                 Mostrar las URL de la red local (LAN) y las públicas
```

`/usr/local/nexcore-s-ui/sui` es el ejecutable. `nexcore-s-ui` administra la instalación y systemd.

Mostrar todos los comandos: `nexcore-s-ui help`

---

## Funciones del panel

- Estado de la CPU, la memoria, el disco, la red y el núcleo · sing-box · goroutines
- **Protocolos de entrada** — VLESS / VMess / Trojan / Shadowsocks / ShadowTLS / Hysteria(2) / Naive / TUIC / AnyTLS / WireGuard / Tailscale / Warp / Tor / SSH / Reality / ECH / XTLS
- **Reglas** — Conjuntos de reglas y configuraciones predefinidas para bloquear anuncios, malware y phishing o conectarse directamente a China continental y a direcciones IP privadas.
- **Suscripciones** — Enlaces nativos, JSON, Clash y códigos QR con datos de consumo y vencimiento.
- **TLS** — Certificados / Reality / ECH / ACME (Cloudflare)
- **Tráfico** — Consumo por entrada, salida y usuario, además de los cinco clientes con más tráfico.
- **API** — Tokens con nombre, fecha de vencimiento y opción de revocación. El secreto se muestra una sola vez.
- **Registros de acceso** — Filtra, consulta por páginas o borra los registros de solicitudes a `/apiv2/*` y `/api/v1/*`. Cada entrada registra el método, la ruta, el estado, la latencia, la IP y la etiqueta del token.

---

## Certificados TLS con Cloudflare

Abre la configuración de TLS y selecciona la emisión mediante Cloudflare.

1. Ingresa un token de API de Cloudflare con `Zone:DNS:Edit + Zone:Read` o una clave global (Global Key), además de la dirección de correo electrónico para ACME.
2. Selecciona el dominio y el prefijo (aleatorio, personalizado o raíz). Ingresa la IP pública o usa la detección automática y elige si el tráfico pasará por el proxy de Cloudflare.
3. Asigna un nombre a la configuración de TLS y envíala. El panel agrega un registro A y pasa la configuración de ACME a sing-box, que se encarga de la validación DNS-01 y de la renovación al iniciarse.

**Ejemplo de integración**

```bash
TOKEN=...  ; CF=...  ; BASE=http://node:3095/app/api/v1

# Listar zonas
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST -d "{\"token\":\"$CF\"}" $BASE/sui/cloudflare/zones

# Agregar un registro A con un prefijo aleatorio
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST $BASE/sui/cloudflare/dns/upsert-a -d "{
    \"token\":\"$CF\",\"zoneId\":\"<zone-id>\",
    \"random\":true,\"prefix\":\"nodeA\",
    \"ip\":\"1.2.3.4\",\"proxied\":false}"

# Crear una entrada TLS con la configuración de ACME
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST $BASE/sui/cloudflare/tls/issue -d "{
    \"name\":\"cf-auto\",\"fqdn\":\"nodeA-x9k3m2.example.com\",
    \"email\":\"a@b.c\",\"token\":\"$CF\"}"
```

---

## REST API

Consulta la referencia REST completa en la consola de API del panel.

`/api/v1`

| Prefijo | Autenticación | Respuesta | Finalidad |
| --- | --- | --- | --- |
| `/api/*` | session cookie | `{success, msg, obj}` | Interfaz del panel |
| `/apiv2/*` | Bearer / X-API-Token / Token | `{success, msg, obj}` | Scripts |
| `/api/v1/*` | Bearer / X-API-Token | `{data}` / `{error,code,message,details}` | Controlador central |

| Recurso | Endpoints |
| --- | --- |
| Comprobación de la conexión | `GET /api/v1/health` |
| Comprobación de la autenticación | `GET /api/v1/me` |
| Servidor | `GET /server/status` |
| sing-box | `GET /xray/status` · `POST /xray/restart` · `GET /xray/config` · `GET /xray/logs` |
| Protocolos de entrada | `GET\|POST /inbounds` · `GET\|PUT\|DELETE /inbounds/:id` |
| Salidas | `GET\|POST /outbounds` · `GET\|PUT\|DELETE /outbounds/:id` |
| Endpoints de servicio / TLS | `GET /endpoints` · `GET /services` · `GET /tls` |
| Clientes | `GET /clients` · `GET /clients/:identifier/traffic` · `POST /clients/:identifier/reset-traffic` |
| Usuarios en línea | `GET /onlines` · `GET /online-ips[/:tag]` · `GET /online-ips-by-email` |
| Tráfico | `GET /traffic` · `GET /traffic/live` |
| Tokens | `GET\|POST /tokens` · `DELETE /tokens/:id` |
| Configuración | `GET\|PATCH /settings` |
| Registros de acceso | `GET\|DELETE /access-logs` |
| Sistema | `POST /system/restart-panel` |
| Cloudflare (s-ui) | `POST /sui/cloudflare/zones` · `POST /sui/cloudflare/dns/upsert-a` · `POST /sui/cloudflare/tls/issue` |
| sing-box (s-ui) | `GET /sui/singbox/raw-config` · `GET /sui/subscription-uri` |

**Ejemplo de integración**

```bash
TOKEN=...  ; BASE=http://node:3095/app/api/v1

# Estado del servicio
curl $BASE/health

# Identidad actual
curl -H "Authorization: Bearer $TOKEN" $BASE/me

# Listar entradas
curl -H "Authorization: Bearer $TOKEN" $BASE/inbounds

# Cambiar el puerto de suscripciones
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X PATCH $BASE/settings -d '{"subPort":3199}'

# Tráfico del cliente
curl -H "Authorization: Bearer $TOKEN" $BASE/clients/alice/traffic
```

---

## Compatibilidad con [nexcore-x-ui](https://github.com/Tovanix2021/nexcore-x-ui)

Las rutas, los encabezados, el formato de respuesta, los códigos de estado HTTP, los códigos de error y las marcas de tiempo Unix en milisegundos son idénticos. Cambia la URL base como se indica a continuación.

```diff
- HOST=https://x-node.example.com/api/v1     # nexcore-x-ui
+ HOST=https://s-node.example.com/app/api/v1 # nexcore-s-ui
  # Authorization: Bearer <token>
  # {data} / {error,code,message}
  # HTTP
```

La ruta `xray` se conserva por compatibilidad. La configuración de las entradas sigue el esquema de sing-box, no el de Xray. Usa el valor de `impl` que devuelve `/health` para elegir el esquema correcto.

---

## Actualizaciones en línea

**Desde la CLI instalada**

```bash
nexcore-s-ui update            # Última versión
nexcore-s-ui update v1.0.0     # Etiqueta específica
```

**Script independiente**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/update.sh)
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/update.sh) v1.0.0
```

El script descarga el paquete, lo verifica con SHA256, detiene el servicio, reemplaza los binarios, realiza la migración y reinicia el servicio. Conserva `db/`, incluidos los datos de TLS y de los clientes, y omite la instalación de dependencias. Solo reemplaza la unidad de systemd si cambió y antes crea una copia de seguridad. Para una reinstalación completa, usa `install.sh --force`.

---

## Configuración

| Ruta | Contenido |
| --- | --- |
| `/usr/local/nexcore-s-ui/sui` | Ejecutable principal |
| `/usr/local/nexcore-s-ui/bin/sing-box` | Proceso hijo · sing-box |
| `/usr/local/nexcore-s-ui/db/nexcore-s-ui.db` | Base de datos SQLite · Suscripciones y clientes / TLS / API |
| `/etc/systemd/system/nexcore-s-ui.service` | systemd |
| `/usr/bin/nexcore-s-ui` | CLI de administración → `/usr/local/nexcore-s-ui/nexcore-s-ui.sh` |

### Variables de entorno

| Variable | Valor predeterminado | Descripción |
| --- | --- | --- |
| `SUI_DB_FOLDER` | `<binary dir>/db` | Directorio de la base de datos |
| `SUI_BIN_FOLDER` | `bin` | Directorio de ejecutables · sing-box |
| `SUI_LOG_LEVEL` | `info` | `debug` / `info` / `warn` / `error` |
| `SUI_DEBUG` | `false` | Modo de depuración |
| `GH_OWNER` / `GH_REPO` | Ver scripts: [install.sh](install.sh) / [update.sh](update.sh) | Origen de las actualizaciones (`install.sh` / `update.sh`) |
| `INSTALL_DIR` | `/usr/local/nexcore-s-ui` | Directorio de instalación |

---

## Ejecución en paralelo con [alireza0/s-ui](https://github.com/alireza0/s-ui)

Los dos paneles usan rutas, servicios, bases de datos y comandos independientes. Asigna puertos distintos a cada uno.

| Componente | Proyecto original `s-ui` | `nexcore-s-ui` |
| --- | --- | --- |
| Directorio de instalación | `/usr/local/s-ui/` | `/usr/local/nexcore-s-ui/` |
| Base de datos | `db/s-ui.db` | `db/nexcore-s-ui.db` |
| systemd | `s-ui.service` | `nexcore-s-ui.service` |
| Comando | `/usr/bin/s-ui` | `/usr/bin/nexcore-s-ui` |
| Puerto predeterminado del panel | 2095 | **3095** |
| Puerto predeterminado de suscripciones | 2096 | **3096** |
| Cookie del navegador | `s-ui` | `nexcore-s-ui` |
| `sui -v` | `S-UI Panel 1.4.x` | `nexcore-s-ui 1.0.0` |

Al desinstalar `nexcore-s-ui`, el directorio `/usr/local/s-ui/` permanece intacto.

---

## Desarrollo

```bash
git clone https://github.com/Tovanix2021/nexcore-s-ui.git
cd nexcore-s-ui
./build.sh
```

El script compila el frontend, copia sus recursos y compila el binario de Go `./sui` (unos 75 MB en Linux y macOS arm64).

`cd frontend && npm i && npm run build` → `cp -R frontend/dist/* web/html/` → `go build -tags "with_quic,with_grpc,with_utls,with_acme,with_gvisor,with_naive_outbound,with_musl,badlinkname,tfogo_checklinkname0,with_tailscale" -o sui main.go`

### Solo frontend

```bash
cd frontend
npm i
npm run dev    # Vite :3000 · /app/api → :3095
```

### Compilación y publicación

Al enviar una etiqueta al repositorio, GitHub Actions inicia la compilación de la versión para siete arquitecturas de Linux y dos de Windows.

```bash
git tag v1.0.1 && git push origin v1.0.1
```

---

## Agradecimientos

[alireza0/s-ui](https://github.com/alireza0/s-ui) · [SagerNet](https://github.com/SagerNet/sing-box) · [Element Plus](https://element-plus.org/) · [Vue 3](https://vuejs.org/) · [Cloudflare API](https://developers.cloudflare.com/api/)

GPL v3
