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
