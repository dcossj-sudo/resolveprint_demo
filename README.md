# ResolvePrint ERP

Plataforma SaaS de gestão completa para empresas de outsourcing de impressão e suporte técnico. Cobre o ciclo operacional de ponta a ponta: clientes, equipamentos, contratos, chamados técnicos, campo, laboratório, estoque, faturamento fiscal, portal do cliente, IA, automação via WhatsApp, rentabilidade por contrato e gestão de RH. Interface traduzida em 4 idiomas com 3 temas visuais.

Cada empresa cliente roda em um **schema PostgreSQL isolado** (django-tenants), com cobrança recorrente via Stripe.

---

## Sumário

- [Arquitetura](#arquitetura)
- [Módulos do sistema](#módulos-do-sistema)
- [Funcionalidades implementadas](#funcionalidades-implementadas)
- [Pré-requisitos](#pré-requisitos)
- [Variáveis de ambiente](#variáveis-de-ambiente)
- [Rodando com Docker](#rodando-com-docker)
- [Multi-tenant: primeiro deploy](#multi-tenant-primeiro-deploy)
- [Usuário administrador inicial](#usuário-administrador-inicial)
- [Acesso remoto (Cloudflare Tunnel)](#acesso-remoto-cloudflare-tunnel)
- [Upload de manuais grandes](#upload-de-manuais-grandes)
- [Estrutura de diretórios](#estrutura-de-diretórios)
- [Comandos úteis](#comandos-úteis)

---

## Arquitetura

```
Browser / App Móvel
        │
        ▼
Cloudflare Tunnel (wildcard *.resolveprint.com.br)
        │
        ▼
Nginx (wildcard server_name, Host header preservado)
┌──────────────────────────────────────────────────┐
│  /              → React SPA (Vite)               │
│  /api/          → Django :8000                   │
│  /admin/        → Django Admin                   │
│  /ws/           → Django Channels (WebSocket)    │
│  /static/       → WhiteNoise (gzip + brotli)     │
│  /media/        → Volume compartilhado           │
│  /webhook/      → WhatsApp + Stripe              │
└──────────────────────────────────────────────────┘
        │                    │
        ▼                    ▼
Django (Daphne ASGI)     Celery Worker + Beat
        │                    │
        ├── PostgreSQL        ├── Redis (broker + cache)
        │   (multi-schema)   └── Tarefas agendadas
        └── django-tenants
            ├── schema: public   → tenants, saas, admin
            ├── schema: empresa_a → ERP completo isolado
            └── schema: empresa_b → ERP completo isolado
```

**Stack:**

| Camada         | Tecnologia                                                  |
|----------------|-------------------------------------------------------------|
| Frontend       | React 19 + Vite 7 + CSS Variables (3 temas) + i18next       |
| Backend        | Django 5 + Django REST Framework + Daphne (ASGI)            |
| Multi-tenant   | django-tenants 3.6 — schema per tenant no PostgreSQL        |
| Banco          | PostgreSQL 16                                               |
| Cache / Fila   | Redis 7 + Celery 5 + Celery Beat                            |
| WebSocket      | Django Channels + channels-redis                            |
| Proxy          | Nginx 1.27 (wildcard subdomain)                             |
| Auth           | JWT (SimpleJWT) — access 60 min / refresh 7 dias            |
| IA             | OpenAI `gpt-4o-mini` (chat/WhatsApp) + `gpt-4o` (visão)    |
| Fiscal         | NF-e 4.0 SEFAZ-SP (lxml + signxml) + NFS-e Campinas ABRASF |
| PDF            | reportlab (DANFE A4)                                        |
| WhatsApp       | Meta Cloud API (webhook + state machine Redis)              |
| Pagamentos     | Stripe (checkout sessions + webhooks)                       |
| Deploy         | Docker Compose + Cloudflare Tunnel                          |
| i18n           | react-i18next (PT-BR, EN, ES, Kreyòl Ayisyen)              |
| Temas          | 3 temas (Normal, Escuro, Futurista) — CSS Variables         |
| PWA offline    | IndexedDB (idb) + fila de sincronização automática          |
| SNMP           | pysnmp (telemetria de impressoras)                          |

---

## Módulos do sistema

### Apps no schema público (compartilhado)

| App Django  | Descrição                                                              |
|-------------|------------------------------------------------------------------------|
| `tenants`   | Modelo Tenant + Domain, planos (trial/starter/growth/enterprise)       |
| `saas`      | Signup self-service, Stripe checkout/webhook, admin de tenants          |

### Apps por tenant (isolados por schema)

| App Django     | Descrição                                                          |
|----------------|--------------------------------------------------------------------|
| `accounts`     | Usuários, papéis (admin, manager, tech, lab_tech, lab_assistant, stock, support, client), RH, módulos de acesso, custo/hora |
| `clients`      | Clientes, filiais, contatos, atribuição de funcionário comercial   |
| `equipment`    | Marcas, modelos, equipamentos (SNMP), movimentações de frota       |
| `contracts`    | Contratos de serviço (páginas inclusas BW/color, vigência, aditivos)|
| `tickets`      | Chamados de suporte, SLA, prioridade, histórico de status          |
| `lab`          | Ordens de laboratório com fluxo por etapas                         |
| `inventory`    | Peças, fornecedores, estoque, movimentações, OCs, desmontagem, RMA |
| `billing`      | Ciclos de faturamento, faturas, ordens de venda, NF-e, NFS-e       |
| `dashboard`    | KPIs agregados (frota, SLA, saúde operacional, rentabilidade)      |
| `insights`     | Alertas operacionais e sugestões baseadas em dados                  |
| `supplies`     | Suprimentos por equipamento, alertas de nível crítico              |
| `telemetry`    | Pings SNMP, estado atual de leituras (contadores, % toner)         |
| `selfservice`  | Artigos de conhecimento, manuais PDF com IA, diagnóstico por visão |
| `portal`       | Portal isolado para clientes (auth própria, OS, contratos, NPS)    |
| `notifications`| Notificações em tempo real (WebSocket + Celery)                    |
| `whatsapp`     | Bot WhatsApp via Meta Cloud API (state machine Redis + IA)         |

---

## Funcionalidades implementadas

### 1 · Gestão operacional completa (26 páginas)

| Processo | Módulo / Página |
|---|---|
| Abertura e execução de OS | `tickets` / `/os` |
| Portal do cliente (OS, contratos, NPS) | `portal` / `/portal` |
| Controle de estoque e movimentações | `inventory` / `/estoque`, `/movimentacoes` |
| Remessa de peças | `inventory` / `/remessa` |
| Remessa de equipamentos | `inventory` / `/remessa-equipamentos` |
| Gestão de contratos e aditivos | `contracts` / `/contratos` |
| Laboratório (fluxo por etapas) | `lab` / `/lab` |
| Quadro de diagnóstico | `lab` / `/diagnostico` |
| Campo (PWA técnico móvel) | `tickets` / `/tecnico`, `/campo` |
| Suprimentos e alertas de toner | `supplies` / `/remessa-suprimentos` |
| Telemetria SNMP em tempo real | `telemetry` / `/telemetry` |
| Faturamento operacional | `billing` / `/financeiro` |
| Faturamento de contratos + NFS-e | `billing` / `/faturamento-contratos` |
| Venda de produtos + NF-e SEFAZ | `billing` / `/venda-produtos` |
| Venda de serviços + NFS-e | `billing` / `/venda-servicos` |
| Compras e ordens de compra | `inventory` / `/compras` |
| Pagamentos e serviços terceiros | `billing` / `/pagamentos` |
| Orçamentos de serviço | `billing` / `/orcamentos` |
| Rentabilidade por contrato | `billing` / `/rentabilidade` |
| RMA e devolução | `inventory` / `/rma` |
| Mau uso de equipamentos | `inventory` / `/mau-uso` |
| Baixa de kit técnico | `inventory` / `/baixa-kit` |
| Reposição de kit técnico | `inventory` / `/reposicao-kit` |
| Troca de equipamentos | `inventory` / `/troca-equipamentos` |
| Recursos Humanos (onboarding + perfil) | `accounts` / `/rh` |
| Base de conhecimento (artigos de OS) | `selfservice` / `/knowledge-base` |

---

### 2 · Inteligência Artificial

#### Assistente de manuais (RAG)
- Upload de manuais PDF → chunking + embeddings OpenAI → busca semântica
- `GET /api/copilot/consult/?q=...` — resposta em português com fonte e número de página

#### Diagnóstico por Visão Computacional (`imple_12`)
Endpoint: `POST /api/vision/diagnose/` (multipart, campo `image`)

| Tipo (`diagnosis_type`) | O que detecta |
|---|---|
| `auto` | Identifica automaticamente o problema |
| `model_id` | Reconhece o modelo da impressora pela foto |
| `component` | Identifica componente danificado + peça sugerida (catálogo) |
| `print_quality` | Analisa defeito de impressão (manchas, listras, etc.) |
| `error_code` | Lê código de erro no display + passo a passo de solução |

Integrado em `TicketDetailPage` e `EquipmentDetailPage` com botão "Copiar para observações".

---

### 3 · Bot WhatsApp (`imple_9`)
Endpoint de webhook: `POST /webhook/whatsapp/`

**Fluxo de conversa (state machine Redis, TTL 30 min):**

```
→ MENU
    1. Abrir OS
    2. Status do chamado  
    3. Nível de toner
    4. Falar com IA

→ ABRIR_OS_EQUIP → (número de série)
→ ABRIR_OS_PROBLEMA → (descrição)
→ AGUARDA_CONFIRMACAO → sim/não → cria Ticket source='selfservice'

→ CHAT_IA → GPT-4o-mini até usuário digitar "sair"
```

**Notificações automáticas** (via sinais Django):
- Ticket muda para `in_field` / `concluded` / `waiting_parts` → `os_status_update` template
- Suprimento atinge status `critical` / `empty` → mensagem de alerta de toner

---

### 4 · Fiscal NF-e / NFS-e (`imple_8`)

#### NF-e 4.0 (SEFAZ-SP)
- XML gerado com `lxml` (sem dependência nfelib)
- Assinatura digital com `signxml` (rsa-sha1, método enveloped)
- Envio via mTLS (certificado A1 PFX → PEM temporário)
- Chave de acesso 44 dígitos calculada com módulo 11
- DANFE PDF gerado com `reportlab` (A4 retrato)
- Cancelamento em até 24h com justificativa
- Alerta diário Celery se certificado A1 expira em ≤ 30 dias

**Actions no `SalesOrderViewSet`:**
```
POST /api/sales-orders/{id}/emitir_nfe/    → emite + salva protocolo + cria FiscalDocument
GET  /api/fiscal-documents/{id}/danfe/     → baixa DANFE PDF
POST /api/fiscal-documents/{id}/cancelar_nfe/ → cancela no SEFAZ
```

#### NFS-e (Prefeitura de Campinas — ABRASF v2.03)
- Geração de RPS, envio ao webservice municipal, retorno de número + código de verificação
- ISS 5%, ItemListaServico 1.05, CodigoMunicipio 3509502

**Action no `BillingCycleViewSet`:**
```
POST /api/billing-cycles/{id}/emitir_nfse/ → emite + salva numero_nfse + link_consulta
```

---

### 5 · Multi-tenant SaaS (`imple_11`)

#### Isolamento
Cada empresa tem um **schema PostgreSQL isolado**. Usuário de tenant A nunca acessa dados do tenant B.

#### Signup self-service
`POST /api/saas/signup/`
- Valida CNPJ (algoritmo módulo 11)
- Cria schema PostgreSQL + Domain + usuário admin via `tenant_context`
- Envia e-mail de boas-vindas (Celery)
- Trial 14 dias automático

#### Planos

| Plano | Preço | Usuários | Clientes | Equipamentos | IA/mês | WhatsApp |
|---|---|---|---|---|---|---|
| Trial | Grátis | 3 | 5 | 20 | 50 | ✗ |
| Starter | R$ 297/mês | 5 | 20 | 100 | 500 | ✗ |
| Growth | R$ 797/mês | 20 | 100 | 1.000 | 5.000 | ✓ |
| Enterprise | Sob consulta | ∞ | ∞ | ∞ | ∞ | ✓ |

`PlanLimitMiddleware` intercepta criação de usuários/clientes/equipamentos e retorna HTTP 402 quando o limite é atingido.

#### Stripe
- `POST /api/saas/checkout/` → cria sessão de upgrade
- `POST /api/saas/webhook/stripe/` → atualiza plano automaticamente
- Evento `customer.subscription.deleted` → reverte para trial

#### Admin interno
`GET /api/saas/tenants/` — lista todos os tenants com MRR, plano, status  
`PATCH /api/saas/tenants/{id}/` — suspend, reativar, upgrade manual
Acessível em `/admin/saas` (link "Tenants" na NavBar para `is_staff`)

---

### 6 · Internacionalização (i18n)

Interface traduzida com `react-i18next` + detecção automática do idioma do navegador.

| Idioma | Código | Arquivo |
|---|---|---|
| Português (Brasil) | `ptBR` | `frontend/src/i18n/translations/ptBR.js` |
| English | `en` | `frontend/src/i18n/translations/en.js` |
| Español | `es` | `frontend/src/i18n/translations/es.js` |
| Kreyòl Ayisyen | `ht` | `frontend/src/i18n/translations/ht.js` |

Seletor de idioma na NavBar. Preferência salva em `localStorage`.

---

### 7 · Temas visuais

3 temas com alternância na NavBar (persiste em `localStorage`):

| Tema | Descrição |
|---|---|
| Normal | Fundo claro, modo light corporativo |
| Escuro | Dark mode com tons de slate/navy |
| Futurista | Ultra-dark com glow cyan/violet, glassmorphism e backdrop-blur |

CSS Variables dinâmicas (`--rp-*`) aplicadas no `:root` via `ThemeContext`.

---

### 8 · PWA Técnico de campo (offline-first)

- Layout mobile isolado (`TechLayout`) em `/tecnico`
- **Fila offline** com IndexedDB (`idb`): ações são enfileiradas sem conexão e sincronizadas automaticamente ao voltar online
- **Captura de câmera** (`CameraCapture.jsx`) — foto direta do dispositivo
- **Assinatura digital** (`SignatureCanvas.jsx`) — coleta de assinatura do cliente
- Páginas: Home técnico, Visita, Kit, Manuais

---

### 9 · Controle de acesso por módulo

`ModuleRoute` verifica `allowed_module_ids` e `dashboard_scope` do usuário antes de renderizar cada página. Módulos não permitidos redirecionam para `/dashboard`.

A `SideBar` agrupa módulos em 9 seções (Atendimento, Clientes & Contratos, Estoque & Remessas, Compras & Parceiros, Laboratório, Comercial, Financeiro, Inteligência, Pessoal) e exibe apenas os módulos acessíveis ao perfil.

---

### 10 · Venda de Serviços (NFS-e)

Página `/venda-servicos` — pedidos de serviço com emissão de NFS-e.

Fluxo: Rascunho → Aprovado → Emitir NFS-e → Atendido.

---

### 11 · Pagamentos e Serviços de Terceiros

Página `/pagamentos` — controle de pagamentos a parceiros e contratação de serviços externos.

**Dois tipos de ordem:**
- **Pagamento a parceiro**: Solicitado → Em Análise → Em Pagamento → Concluído
- **Serviço tomado**: Solicitado → Ag. Aprovação → Aprovado → Ag. Fornecedor → Concluído

Ações: aprovar, reprovar, registrar pagamento, confirmar fornecedor, concluir, cancelar.

---

### 12 · Rentabilidade por Contrato

Página `/rentabilidade` — margem operacional por contrato.

- **Fórmula**: Margem = Receita − (Peças + MO + Suprimentos)
- KPIs: receita total, custo total, margem, contratos críticos/em alerta
- Histórico 12 meses por contrato (modal)
- Exportação CSV
- API: `GET /api/reports/rentabilidade/` e `GET /api/reports/rentabilidade/historico/`

---

### 13 · Recursos Humanos

Página `/rh` — gestão do perfil RH dos funcionários (separado de credenciais/permissões).

- Onboarding de novos funcionários
- Campos: cargo, departamento (8 opções), turno, status (ativo/onboarding/afastado/inativo), gestor direto, data de admissão
- Filtros por departamento, papel e status
- Resumo com contadores por status

---

### 14 · Base de Conhecimento

Página `/knowledge-base` — artigos gerados automaticamente a partir da resolução de OS.

- Editor inline com publicação/despublicação
- Filtro por visibilidade (público / interno)
- Tags e busca textual
- Rastreabilidade: link para OS de origem via slug

---

### 15 · Faturamento Operacional

Página `/financeiro` — painel financeiro completo.

- KPIs: faturado, em aberto, pago, em atraso, ciclos abertos, contratos com excedente, notas emitidas
- Faturas com emissão de NF, registro de pagamento, impressão e exportação XML
- Ciclos de faturamento com fechamento e geração de fatura
- Top contratos por receita
- Exportação CSV com filtros

---

### 16 · Home como Central de Módulos

Página `/home` — vitrine operacional personalizada por perfil.

- Módulos priorizados por `dashboard_scope` do usuário
- Cards em 3 tamanhos (grande, médio, rápido) com ícones e descrições traduzidas
- Painel lateral com visão do funcionário (escopo, setor, cargo, módulos visíveis)

---

## Pré-requisitos

- Docker >= 24
- Docker Compose >= 2.20
- Conta OpenAI (funcionalidades de IA opcionais)
- Número WhatsApp Business + App Meta (bot opcional)
- Certificado digital A1 PFX (NF-e opcional)
- Conta Stripe + produtos criados (billing SaaS opcional)
- Cloudflare Tunnel token + domínio configurado (acesso externo opcional)

---

## Variáveis de ambiente

Copie e edite o arquivo de exemplo:

```bash
cp .env.example .env
```

### Obrigatórias

```env
POSTGRES_DB=resolve_db
POSTGRES_USER=resolve_user
POSTGRES_PASSWORD=sua_senha_segura

DJANGO_SECRET_KEY=chave_secreta_longa_e_aleatoria
DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1,.resolveprint.com.br
CSRF_TRUSTED_ORIGINS=http://localhost:8080,https://resolveprint.com.br
CORS_ALLOWED_ORIGINS=http://localhost:8080
```

### IA (OpenAI)

```env
OPENAI_API_KEY=sk-proj-...
OPENAI_CHAT_MODEL=gpt-4o-mini
OPENAI_EMBEDDING_MODEL=text-embedding-3-small
OPENAI_EMBEDDING_DIMENSIONS=1536
MANUALS_EMBEDDING_PROVIDER=openai
```

### WhatsApp Bot

```env
WHATSAPP_TOKEN=EAAxxxxxxx          # token do app Meta
WHATSAPP_PHONE_ID=1234567890       # ID do número de telefone
WHATSAPP_VERIFY_TOKEN=token_aleatorio_secreto
```

### NF-e / Fiscal

```env
NFE_CNPJ=00000000000000
NFE_RAZAO_SOCIAL=Empresa Ltda
NFE_LOGRADOURO=Rua Exemplo
NFE_NUMERO=100
NFE_BAIRRO=Centro
NFE_MUNICIPIO=Sao Paulo
NFE_UF=SP
NFE_CEP=01310100
NFE_CERTIFICADO_PFX=/app/certs/certificado.pfx
NFE_CERTIFICADO_SENHA=senha_do_pfx
NFE_AMBIENTE=homologacao     # ou: producao
```

### SaaS / Stripe

```env
STRIPE_SECRET_KEY=sk_live_...
STRIPE_WEBHOOK_SECRET=whsec_...
STRIPE_PRICE_STARTER=price_xxx
STRIPE_PRICE_GROWTH=price_yyy
STRIPE_PRICE_ENTERPRISE=price_zzz
```

### Infra

```env
CLOUDFLARE_TUNNEL_TOKEN=eyJh...
REDIS_HOST=redis
REDIS_PORT=6379
```

---

## Rodando com Docker

```bash
# Build e start completo
docker compose up --build -d

# Logs em tempo real
docker compose logs -f

# Apenas backend e worker
docker compose logs backend celery_worker -f
```

A aplicação fica disponível em `http://localhost:8080`.

```bash
# Parar todos os serviços
docker compose down

# Reset total (apaga volumes e banco)
docker compose down -v
```

---

## Multi-tenant: primeiro deploy

Após o primeiro `up`, aplique as migrations do schema público e crie o tenant inicial:

```bash
# 1. Migrations do schema public (tenants, auth, admin)
docker compose exec backend python manage.py migrate_schemas --shared

# 2. Migrations de todos os tenants existentes
docker compose exec backend python manage.py migrate_schemas

# 3. Criar o tenant da instalação atual (migração dos dados existentes)
docker compose exec backend python manage.py create_tenant \
  --schema_name=resolveprint \
  --name="ResolvePrint" \
  --domain=app.resolveprint.com.br

# 4. Criar superusuário no schema public (para acessar /admin/saas)
docker compose exec backend python manage.py createsuperuser
```

> **Atenção**: O passo 3 cria apenas o schema. Para migrar dados existentes do schema `public` para o novo schema, use o script `manage.py migrate_to_tenant --schema=resolveprint` (a implementar conforme necessidade).

### DNS e SSL (produção)

```bash
# Wildcard DNS no Cloudflare: *.resolveprint.com.br → IP do servidor

# SSL wildcard via certbot + Cloudflare DNS challenge
certbot certonly --dns-cloudflare \
  --dns-cloudflare-credentials ~/.cloudflare.ini \
  -d resolveprint.com.br -d '*.resolveprint.com.br'
```

---

## Usuário administrador inicial

```bash
# Dentro do schema do tenant (ERP)
docker compose exec backend python manage.py shell -c "
from django_tenants.utils import tenant_context
from apps.tenants.models import Tenant
t = Tenant.objects.get(schema_name='resolveprint')
with tenant_context(t):
    from apps.accounts.models import User
    User.objects.create_superuser('admin', 'admin@resolveprint.com.br', 'senha123')
    print('Superusuário criado no tenant resolveprint')
"
```

---

## Acesso remoto (Cloudflare Tunnel)

1. Crie um tunnel em **one.dash.cloudflare.com** → Zero Trust → Networks → Tunnels
2. Configure Public Hostname: `*.resolveprint.com.br` → `http://nginx:80`
3. Configure segundo hostname: `resolveprint.com.br` → `http://nginx:80`
4. Adicione ao `.env`:
   ```env
   CLOUDFLARE_TUNNEL_TOKEN=eyJh...token_completo...
   ```
5. Suba o tunnel:
   ```bash
   docker compose up -d cloudflared
   ```

---

## Upload de manuais grandes

O limite do Nginx está em 200 MB. Para arquivos maiores ou conexões instáveis:

```bash
# Copiar PDF para o volume
docker cp /caminho/local/manual.pdf resolveprint-backend:/app/media/manuals/

# Registrar no banco e disparar indexação
docker compose exec backend python manage.py shell -c "
from django_tenants.utils import tenant_context
from apps.tenants.models import Tenant
t = Tenant.objects.get(schema_name='resolveprint')
with tenant_context(t):
    from apps.selfservice.models import ManualDocument
    from apps.selfservice.tasks import ingest_manual_document_task
    doc = ManualDocument.objects.create(
        title='Manual XPTO',
        slug='manual-xpto',
        manufacturer='Kyocera',
        model_code='MA6000ifx',
        equipment_family='mfp',
        language='en',
        source_type='pdf',
        source_file='manuals/manual.pdf',
    )
    ingest_manual_document_task.delay(doc.id)
    print('Ingestion disparado:', doc.id)
"
```

---

## Estrutura de diretórios

```
resolveprint/
├── backend/
│   ├── apps/
│   │   ├── accounts/       # Usuários, papéis, custo/hora, RH
│   │   ├── billing/        # Faturamento, NF-e, NFS-e, DANFE, rentabilidade
│   │   │   ├── nfe/        # builder.py, signer.py, sender.py, danfe.py
│   │   │   ├── nfse/       # campinas.py (ABRASF v2.03)
│   │   │   └── reports.py  # Rentabilidade + histórico
│   │   ├── clients/        # Clientes, filiais, contatos, atribuição comercial
│   │   ├── contracts/      # Contratos, aditivos, solicitações, remessa equip.
│   │   ├── dashboard/      # KPIs, overview, fleet health, SLA radar, alerts
│   │   ├── equipment/      # Frota + SNMP + movimentações
│   │   ├── insights/       # Alertas operacionais + sugestões
│   │   ├── inventory/      # Estoque, peças, OC, RMA, kit, swap, mau uso
│   │   ├── lab/            # Ordens de laboratório (fluxo por etapas)
│   │   ├── notifications/  # WebSocket em tempo real (Channels + Redis)
│   │   ├── portal/         # Portal do cliente (auth própria, 13 páginas)
│   │   ├── saas/           # Signup, Stripe, admin SaaS, check trials
│   │   ├── selfservice/    # Manuais IA, visão computacional, knowledge base
│   │   ├── supplies/       # Suprimentos, alertas de toner, forecast
│   │   ├── telemetry/      # Telemetria SNMP (pings + estados)
│   │   ├── tenants/        # Tenant/Domain, planos, PlanLimitMiddleware
│   │   ├── tickets/        # Chamados, campo, field service visits
│   │   └── whatsapp/       # Bot WhatsApp (state machine + IA)
│   ├── config/
│   │   ├── settings.py     # SHARED_APPS + TENANT_APPS (django-tenants)
│   │   ├── urls.py         # URL conf dos schemas de tenant
│   │   ├── public_urls.py  # URL conf do schema public
│   │   ├── api_urls.py     # 50+ rotas REST registradas
│   │   ├── asgi.py         # Daphne ASGI + Channels
│   │   └── celery.py       # 6 tarefas agendadas
│   ├── seed_employees.py   # Seed de funcionários
│   ├── seed_production.py  # Seed de produção (contratos, tickets, lab, supplies)
│   ├── seed_test_data.py   # Seed de dados de teste
│   ├── prompts/            # Prompts de IA
│   ├── Dockerfile
│   ├── Dockerfile.prod
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── api/            # 19 serviços (apiClient, billing, inventory...)
│   │   ├── components/     # GlobalSearch, NotificationBell, VisionDiagnose
│   │   │   └── tech/       # CameraCapture, SignatureCanvas
│   │   ├── config/         # navigationModules.js (30+ módulos com ícones)
│   │   ├── context/        # Auth, Theme, Dashboard, Equipment, Ticket
│   │   ├── hooks/          # useNotifications (WebSocket + toast)
│   │   ├── i18n/           # react-i18next (PT-BR, EN, ES, HT)
│   │   ├── layouts/        # MainLayout, NavBar, SideBar, Portal, Tech
│   │   ├── pages/
│   │   │   ├── HomePage.jsx          # Central de módulos personalizada
│   │   │   ├── DashboardPage.jsx     # Dashboard com KPIs por perfil
│   │   │   ├── LandingPage.jsx       # Landing SaaS com pricing
│   │   │   ├── SignupPage.jsx        # Cadastro self-service
│   │   │   ├── LoginPage.jsx
│   │   │   ├── RegisterPage.jsx
│   │   │   ├── SearchPage.jsx        # Busca global
│   │   │   ├── admin/               # Users, Manuais (2 páginas)
│   │   │   ├── clients/             # ClientsPage
│   │   │   ├── equipement/          # Lista, Detalhe, Criar (3 páginas)
│   │   │   ├── manuals/             # Assistente de manuais IA
│   │   │   ├── operations/          # 26 páginas operacionais
│   │   │   ├── portal/              # Portal do cliente (13 páginas)
│   │   │   ├── rh/                  # Recursos Humanos
│   │   │   ├── saas/                # TenantAdminPage
│   │   │   ├── tecnico/             # PWA técnico (5 páginas)
│   │   │   └── tickets/             # Lista, Detalhe, Criar OS
│   │   ├── routes/         # Public, Private, Admin, Portal, Module
│   │   └── utils/          # offlineQueue.js (IndexedDB)
│   ├── package.json
│   └── vite.config.js
├── nginx/
│   ├── nginx.conf          # wildcard *.resolveprint.com.br
│   └── Dockerfile
├── docs/
│   ├── ARCHITECTURE.md
│   └── ROADMAP.md
├── docker-compose.yml
├── docker-compose.prod.yml
├── docker-compose2.yml
├── .env.example
├── .env.prod.example
└── .env
```

---

## Comandos úteis

```bash
# Aplicar migrations em todos os tenants
docker compose exec backend python manage.py migrate_schemas

# Aplicar migrations apenas no schema public
docker compose exec backend python manage.py migrate_schemas --shared

# Listar todos os tenants
docker compose exec backend python manage.py shell -c "
from apps.tenants.models import Tenant
for t in Tenant.objects.all():
    print(t.schema_name, t.plan, t.is_active)
"

# Rodar task manualmente no contexto de um tenant
docker compose exec backend python manage.py shell -c "
from django_tenants.utils import tenant_context
from apps.tenants.models import Tenant
t = Tenant.objects.get(schema_name='resolveprint')
with tenant_context(t):
    from apps.supplies.tasks import forecast_toner_depletion
    forecast_toner_depletion()
"

# Ver logs do Celery
docker compose logs celery_worker -f --tail=100

# Ver logs do Celery Beat
docker compose logs celery_beat -f --tail=50

# Shell Django (schema public)
docker compose exec backend python manage.py shell

# Rebuild somente o backend
docker compose up --build -d backend
```

---

## Tarefas Celery Beat

| Task | Schedule | Descrição |
|---|---|---|
| `check_sla_compliance` | A cada 5 min | Verifica e atualiza SLA de chamados abertos |
| `poll_all_equipment_snmp` | A cada 5 min | Coleta contadores SNMP de todas as impressoras |
| `forecast_toner_depletion` | Diário 07:00 | Prevê esgotamento de toner por equipamento |
| `check_deficit_contracts` | Dia 1 de cada mês 08:00 | Alerta contratos com margem negativa por 2 meses |
| `alert_certificate_expiry` | Diário 09:00 | Alerta se certificado A1 expira em ≤ 30 dias |
| `check_expired_trials` | Diário 06:00 | Desativa tenants com trial expirado |
