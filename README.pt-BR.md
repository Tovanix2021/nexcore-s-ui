# NexCore s-ui

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md)<br>
**Português (Brasil)** · [Deutsch](README.de.md) · [Français](README.fr.md) · [Русский](README.ru.md) · [Bahasa Indonesia](README.id.md) · [العربية](README.ar.md)<br>
[Türkçe](README.tr.md) · [Tiếng Việt](README.vi.md) · [Українська](README.uk.md) · [فارسی](README.fa.md) · [ภาษาไทย](README.th.md) · [Polski](README.pl.md)

NexCore s-ui é um painel de controle para sing-box, baseado em [alireza0/s-ui](https://github.com/alireza0/s-ui) e projetado com foco na API. Execute o painel em um único servidor ou automatize a implantação e gerencie os nós a partir de um serviço central.

> A interface em Vue 3 e Element Plus inclui a documentação da API e os logs de requisições. A instalação e as atualizações dispensam intervenção manual. O instalador escolhe uma porta e gera credenciais aleatoriamente. A API REST é compatível com a do [nexcore-x-ui](https://github.com/Tovanix2021/nexcore-x-ui). A validação DNS-01 da Cloudflare automatiza a emissão e a renovação de certificados TLS.

## Tovanix (Anúncio)

- **[Assinatura de proxy](https://tovanix.com/product/proxyhost)** — Conecte-se a várias regiões sem precisar manter seus próprios nós. Use o aplicativo da Tovanix ou importe o link da assinatura no sing-box ou no Clash.
- **[Serviços em nuvem](https://tovanix.com/product/cloud)** — Vai hospedar seus próprios nós? Escolha um servidor leve em nuvem, um VPS ou um servidor dedicado para o NexCore s-ui de acordo com a região e os recursos de que precisa.

| Tipo de IP do VPS | Localidades disponíveis (dezembro de 2026) |
| --- | --- |
| IP residencial | Hong Kong, China; Taiwan, China; Japão; Coreia do Sul; Vietnã; Estados Unidos; Reino Unido; Alemanha |
| IP nativo | Hong Kong, China; Taiwan, China; Japão; Coreia do Sul; Singapura; Vietnã; Estados Unidos; Reino Unido; Alemanha |
| ISP duplo | Hong Kong, China; Taiwan, China; Japão; Coreia do Sul; Malásia; Filipinas; Vietnã; Estados Unidos; Reino Unido; Alemanha; França; Espanha |
| IP residencial dinâmico | Taiwan, China |

[Comparar planos de VPS e preços mensais →](https://tovanix.com/product/cloud/vps) Filtre por localidade e tipo de IP para consultar a disponibilidade atual.

---

## Requisitos do sistema

- **Sistemas recomendados e testados** — Ubuntu 24.04 LTS
- **Sistemas compatíveis** — Ubuntu 20.04+ / Debian 11+ / CentOS Stream 8+ / OpenCloudOS / Linux + systemd
- **Arquiteturas** — `amd64` / `arm64` / `386` / `armv5` / `armv6` / `armv7` / `s390x`
- Execute o painel como root para usar as portas 80/443, os certificados ACME e os dispositivos TUN. As compilações estáticas com musl não dependem da versão da glibc do sistema host.

---

## Instalação

**Versão mais recente**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh)
```

**Versão específica**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh) v1.0.0
```

**Forçar a reinstalação sem excluir o banco de dados**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/install.sh) --force
```

> Na primeira instalação, salve imediatamente o nome de usuário e a senha gerados aleatoriamente, além da URL do painel. A senha é exibida apenas uma vez. Se perdê-la, redefina-a pelo menu do `nexcore-s-ui`.

**Exemplo de saída**

```
NexCore s-ui
Porta do painel: 3095
Caminho do painel: /app/
URL do painel: http://1.2.3.4:3095/app/
Usuário: admin_a3f9k2
Senha: 9KqL4mPzN2vR
```

---

## Comandos de gerenciamento (`nexcore-s-ui` CLI)

### Serviço

```text
nexcore-s-ui                      Abrir o menu interativo
nexcore-s-ui start|stop|restart   Iniciar, parar ou reiniciar
nexcore-s-ui status               Mostrar status
nexcore-s-ui enable|disable       Ativar ou desativar o início automático na inicialização do sistema
nexcore-s-ui log                  Exibir logs
```

### Instalação e remoção

```text
nexcore-s-ui install [tag]   Instalar ou atualizar
nexcore-s-ui update [tag]    Igual à instalação, mas mantém o banco de dados
nexcore-s-ui uninstall       Desinstalar e excluir os dados
```

### Credenciais e portas

```text
sui admin -show                         Mostrar o administrador atual
sui admin -username <u> -password <p>   Alterar o nome de usuário e a senha
sui setting -port <N>                   Alterar a porta do painel
sui setting -path </app/>               Alterar o caminho do painel
sui setting -subPort <N>                Alterar a porta de assinaturas
sui setting -show                       Exibir configurações
sui uri                                 Exibir URLs da rede local (LAN) e URLs públicas
```

`/usr/local/nexcore-s-ui/sui` é o executável. `nexcore-s-ui` gerencia a instalação e o systemd.

Mostrar todos os comandos: `nexcore-s-ui help`

---

## Recursos do painel

- Status da CPU, da memória, do disco, da rede e do núcleo · sing-box · goroutines
- **Protocolos de entrada** — VLESS / VMess / Trojan / Shadowsocks / ShadowTLS / Hysteria(2) / Naive / TUIC / AnyTLS / WireGuard / Tailscale / Warp / Tor / SSH / Reality / ECH / XTLS
- **Regras** — Conjuntos de regras e predefinições para bloquear anúncios, malware e phishing ou estabelecer conexões diretas com a China continental e IPs privados.
- **Assinaturas** — Links nativos, JSON, Clash e códigos QR com dados de consumo e validade.
- **TLS** — Certificados / Reality / ECH / ACME (Cloudflare)
- **Tráfego** — Consumo por entrada, saída e usuário, além dos cinco clientes com mais tráfego.
- **API** — Tokens com nome, prazo de validade e opção de revogação. O segredo é exibido apenas uma vez.
- **Logs de acesso** — Filtre, consulte por página ou limpe os registros de requisições a `/apiv2/*` e `/api/v1/*`. Cada registro inclui método, caminho, status, latência, IP e rótulo do token.

---

## Certificados TLS com a Cloudflare

Abra as configurações de TLS e selecione a emissão pela Cloudflare.

1. Informe um token de API da Cloudflare com `Zone:DNS:Edit + Zone:Read` ou uma chave global (Global Key), além do endereço de e-mail para o ACME.
2. Selecione o domínio e o prefixo (aleatório, personalizado ou raiz). Informe o IP público ou use a detecção automática e escolha se o tráfego passará pelo proxy da Cloudflare.
3. Dê um nome à configuração de TLS e envie-a. O painel adiciona um registro A e repassa as configurações do ACME ao sing-box, que cuida da validação DNS-01 e da renovação na inicialização.

**Exemplo de integração**

```bash
TOKEN=...  ; CF=...  ; BASE=http://node:3095/app/api/v1

# Listar zonas
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST -d "{\"token\":\"$CF\"}" $BASE/sui/cloudflare/zones

# Adicionar um registro A com prefixo aleatório
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST $BASE/sui/cloudflare/dns/upsert-a -d "{
    \"token\":\"$CF\",\"zoneId\":\"<zone-id>\",
    \"random\":true,\"prefix\":\"nodeA\",
    \"ip\":\"1.2.3.4\",\"proxied\":false}"

# Criar uma entrada TLS com configurações do ACME
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X POST $BASE/sui/cloudflare/tls/issue -d "{
    \"name\":\"cf-auto\",\"fqdn\":\"nodeA-x9k3m2.example.com\",
    \"email\":\"a@b.c\",\"token\":\"$CF\"}"
```

---

## REST API

Consulte a referência REST completa no console de API do painel.

`/api/v1`

| Prefixo | Autenticação | Resposta | Finalidade |
| --- | --- | --- | --- |
| `/api/*` | session cookie | `{success, msg, obj}` | Interface do painel |
| `/apiv2/*` | Bearer / X-API-Token / Token | `{success, msg, obj}` | Scripts |
| `/api/v1/*` | Bearer / X-API-Token | `{data}` / `{error,code,message,details}` | Controlador central |

| Recurso | Endpoints |
| --- | --- |
| Verificação de conexão | `GET /api/v1/health` |
| Verificação de autenticação | `GET /api/v1/me` |
| Servidor | `GET /server/status` |
| sing-box | `GET /xray/status` · `POST /xray/restart` · `GET /xray/config` · `GET /xray/logs` |
| Protocolos de entrada | `GET\|POST /inbounds` · `GET\|PUT\|DELETE /inbounds/:id` |
| Saídas | `GET\|POST /outbounds` · `GET\|PUT\|DELETE /outbounds/:id` |
| Endpoints de serviço / TLS | `GET /endpoints` · `GET /services` · `GET /tls` |
| Clientes | `GET /clients` · `GET /clients/:identifier/traffic` · `POST /clients/:identifier/reset-traffic` |
| Usuários online | `GET /onlines` · `GET /online-ips[/:tag]` · `GET /online-ips-by-email` |
| Tráfego | `GET /traffic` · `GET /traffic/live` |
| Tokens | `GET\|POST /tokens` · `DELETE /tokens/:id` |
| Configurações | `GET\|PATCH /settings` |
| Logs de acesso | `GET\|DELETE /access-logs` |
| Sistema | `POST /system/restart-panel` |
| Cloudflare (s-ui) | `POST /sui/cloudflare/zones` · `POST /sui/cloudflare/dns/upsert-a` · `POST /sui/cloudflare/tls/issue` |
| sing-box (s-ui) | `GET /sui/singbox/raw-config` · `GET /sui/subscription-uri` |

**Exemplo de integração**

```bash
TOKEN=...  ; BASE=http://node:3095/app/api/v1

# Integridade do serviço
curl $BASE/health

# Identidade atual
curl -H "Authorization: Bearer $TOKEN" $BASE/me

# Listar entradas
curl -H "Authorization: Bearer $TOKEN" $BASE/inbounds

# Alterar a porta de assinaturas
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -X PATCH $BASE/settings -d '{"subPort":3199}'

# Tráfego do cliente
curl -H "Authorization: Bearer $TOKEN" $BASE/clients/alice/traffic
```

---

## Compatibilidade com [nexcore-x-ui](https://github.com/Tovanix2021/nexcore-x-ui)

Os caminhos, os cabeçalhos, o formato das respostas, os códigos de status HTTP, os códigos de erro e os timestamps Unix em milissegundos são idênticos. Altere a URL base conforme indicado abaixo.

```diff
- HOST=https://x-node.example.com/api/v1     # nexcore-x-ui
+ HOST=https://s-node.example.com/app/api/v1 # nexcore-s-ui
  # Authorization: Bearer <token>
  # {data} / {error,code,message}
  # HTTP
```

O caminho `xray` é mantido por compatibilidade. As configurações de entrada seguem o esquema do sing-box, não o do Xray. Use o valor de `impl` retornado por `/health` para escolher o esquema correto.

---

## Atualizações online

**Pela CLI instalada**

```bash
nexcore-s-ui update            # Versão mais recente
nexcore-s-ui update v1.0.0     # Tag específica
```

**Script independente**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/update.sh)
bash <(curl -fsSL https://raw.githubusercontent.com/Tovanix2021/nexcore-s-ui/main/update.sh) v1.0.0
```

O script baixa o pacote, verifica sua integridade com SHA256, para o serviço, substitui os binários, executa a migração e reinicia o serviço. Preserva `db/`, inclusive os dados de TLS e dos clientes, e pula a instalação de dependências. Só substitui a unidade do systemd se houver alterações e faz um backup antes da substituição. Para uma reinstalação completa, use `install.sh --force`.

---

## Configuração

| Caminho | Conteúdo |
| --- | --- |
| `/usr/local/nexcore-s-ui/sui` | Executável principal |
| `/usr/local/nexcore-s-ui/bin/sing-box` | Processo filho · sing-box |
| `/usr/local/nexcore-s-ui/db/nexcore-s-ui.db` | Banco de dados SQLite · Assinaturas e clientes / TLS / API |
| `/etc/systemd/system/nexcore-s-ui.service` | systemd |
| `/usr/bin/nexcore-s-ui` | CLI de gerenciamento → `/usr/local/nexcore-s-ui/nexcore-s-ui.sh` |

### Variáveis de ambiente

| Variável | Valor padrão | Descrição |
| --- | --- | --- |
| `SUI_DB_FOLDER` | `<binary dir>/db` | Diretório do banco de dados |
| `SUI_BIN_FOLDER` | `bin` | Diretório de executáveis · sing-box |
| `SUI_LOG_LEVEL` | `info` | `debug` / `info` / `warn` / `error` |
| `SUI_DEBUG` | `false` | Modo de depuração |
| `GH_OWNER` / `GH_REPO` | Ver scripts: [install.sh](install.sh) / [update.sh](update.sh) | Origem das atualizações (`install.sh` / `update.sh`) |
| `INSTALL_DIR` | `/usr/local/nexcore-s-ui` | Diretório de instalação |

---

## Execução em paralelo com [alireza0/s-ui](https://github.com/alireza0/s-ui)

Os dois painéis usam caminhos, serviços, bancos de dados e comandos separados. Atribua portas diferentes a cada um.

| Componente | Projeto original `s-ui` | `nexcore-s-ui` |
| --- | --- | --- |
| Diretório de instalação | `/usr/local/s-ui/` | `/usr/local/nexcore-s-ui/` |
| Banco de dados | `db/s-ui.db` | `db/nexcore-s-ui.db` |
| systemd | `s-ui.service` | `nexcore-s-ui.service` |
| Comando | `/usr/bin/s-ui` | `/usr/bin/nexcore-s-ui` |
| Porta padrão do painel | 2095 | **3095** |
| Porta padrão de assinaturas | 2096 | **3096** |
| Cookie do navegador | `s-ui` | `nexcore-s-ui` |
| `sui -v` | `S-UI Panel 1.4.x` | `nexcore-s-ui 1.0.0` |

A desinstalação do `nexcore-s-ui` mantém `/usr/local/s-ui/` intacto.

---

## Desenvolvimento

```bash
git clone https://github.com/Tovanix2021/nexcore-s-ui.git
cd nexcore-s-ui
./build.sh
```

O script compila o frontend, copia os recursos e compila o binário Go `./sui` (cerca de 75 MB no Linux e no macOS arm64).

`cd frontend && npm i && npm run build` → `cp -R frontend/dist/* web/html/` → `go build -tags "with_quic,with_grpc,with_utls,with_acme,with_gvisor,with_naive_outbound,with_musl,badlinkname,tfogo_checklinkname0,with_tailscale" -o sui main.go`

### Apenas frontend

```bash
cd frontend
npm i
npm run dev    # Vite :3000 · /app/api → :3095
```

### Compilação e publicação

Ao enviar uma tag ao repositório, o GitHub Actions inicia a compilação da versão para sete arquiteturas do Linux e duas do Windows.

```bash
git tag v1.0.1 && git push origin v1.0.1
```

---

## Agradecimentos

[alireza0/s-ui](https://github.com/alireza0/s-ui) · [SagerNet](https://github.com/SagerNet/sing-box) · [Element Plus](https://element-plus.org/) · [Vue 3](https://vuejs.org/) · [Cloudflare API](https://developers.cloudflare.com/api/)

GPL v3
