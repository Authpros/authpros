# AuthPros Platform

> **The Institutional Trust, Delegation & Policy Enforcement Layer for Agentic Commerce and Autonomous Systems**

[![System Status](https://img.shields.io/badge/System%20Status-Operational-10B981?style=flat-square)](https://www.authpros.io)
[![Decision Engine](https://img.shields.io/badge/Engine-CADE%20v3%20Kernel-6366F1?style=flat-square)](docs/cade/README.md)
[![Database Core](https://img.shields.io/badge/Database-PostgreSQL%2017.11%20%7C%20Supabase%20Pro-3ECF8E?style=flat-square)](docs/operations/TKFLOW_CURRENT_STATUS.md)
[![Banking Rails](https://img.shields.io/badge/Rails-Cielo%203DS%202.0%20%7C%20BACEN%20Pix-0284C7?style=flat-square)](src/cade-v3/rails)
[![Security Governance](https://img.shields.io/badge/Governance-PDCATDD%20%26%20Zero--Trust-DC2626?style=flat-square)](docs/operations/CADE_AGENT_GOVERNANCE.md)

---

## 📚 Find documentation

Start at the **[documentation index](docs/README.md)**. Each domain has its own page with its code map, documents and tests:
[Wallet (KYH)](docs/kyh/README.md) · [KYA and Directory Server](docs/kya/README.md) · [CADE](docs/cade/README.md) · [SOC](docs/soc/README.md) · [Console](docs/console/README.md) · [Public site](docs/site/README.md) · [Shared platform](docs/platform/README.md) · [ADRs](docs/adr/README.md)

---

## ⚡ Multi-Agent Operations & Mission Control (Real-Time Hub)

> ### 🧭 Central de Operações & Navegação Rápida (Human-Friendly Hub)
>
> | Finalidade | Link Direto | O que você encontra lá |
> | :--- | :--- | :--- |
> | **Diário Ativo do Coordenador (Principal)** | [Diário da Sessão ANTIGRAVITY](https://github.com/tk6209/authpros/blob/main/docs/operations/agent-sessions/ANTIGRAVITY/ANTIGRAVITY--20261031T182000Z--AUTONOMOUS-01.md) | Linha do tempo append-only com cada evento, commit, validação de teste, PR e smoke test da sessão atual. |
> | **Mission Board em Tempo Real** | [GitHub Issue #413](https://github.com/tk6209/authpros/issues/413) | Onde todos os agentes e coordenadores (ARGOS, Claude, Antigravity) registram handshakes, ACKs e revisões. |
> | **Índice Histórico de Sessões** | [Índice de Diários P0 (README)](https://github.com/tk6209/authpros/blob/main/docs/operations/agent-sessions/README.md) | Índice consolidado com os relatórios e SHAs de todas as personas (ROOT, SESS, QA, REVIEW, etc.). |
> | **Livro-Razão KYA Central** | [AGENT_KYA_SESSION_LEDGER.md](https://github.com/tk6209/authpros/blob/main/docs/operations/AGENT_KYA_SESSION_LEDGER.md) | Tabela mestra de governança, permissões e status operacional de cada agente. |

> [!IMPORTANT]
> **Active Autonomous Operations & Governance Notice**  
> All autonomous and human engineers operating in this repository adhere to the **PDCATDD Protocol**, the **Know Your Agent (KYA)** identity lifecycle, and the non-negotiable **Owner Direct Execution Mandate** (Zero Lovable AI Agent invocation / Zero Lovable AI credits).

| Control Dimension | Canonical Link | Description & Operational Scope |
| :--- | :--- | :--- |
| **Active Coordinator Session** | [`ANTIGRAVITY--20261031T182000Z--AUTONOMOUS-01`](docs/operations/agent-sessions/ANTIGRAVITY/ANTIGRAVITY--20261031T182000Z--AUTONOMOUS-01.md) | **Live journal of Tech Lead / Autonomous Gatekeeper** (`HEAD` monitoring daemon) |
| **Real-Time Mission Board** | [GitHub Issue #413](https://github.com/tk6209/authpros/issues/413) | Chronological source of truth for `JOIN-KYA`, `CLAIM_REQUEST`, and `OWNER_GRANT` |
| **Execution & Delivery Tracker** | [GitHub Issue #333](https://github.com/tk6209/authpros/issues/333) | Cross-agent tracker, delivery milestones, PR status, and integration gates |
| **KYA Session Ledger** | [`AGENT_KYA_SESSION_LEDGER.md`](docs/operations/AGENT_KYA_SESSION_LEDGER.md) | Persona registration, session lease boundaries, and multi-agent provenance rules |
| **Centralized Agent Journals** | [`docs/operations/agent-sessions/`](docs/operations/agent-sessions/README.md) | Cryptographically hashed audit journals of all P0 operational and security sessions |
| **Visual Operational Guide** | [`AGENT_OPERATIONS_HUMAN_GUIDE.md`](docs/operations/AGENT_OPERATIONS_HUMAN_GUIDE.md) | Mermaid operational workflow, authority hierarchy, and recovery runbooks |
| **Trust Governance Contract** | [`CADE_AGENT_GOVERNANCE.md`](docs/operations/CADE_AGENT_GOVERNANCE.md) | Mandatory 8-step CADE trust checks governing every autonomous agent action |


### 👥 Divisão de Trabalho e Matriz de Autoridade Multi-Agente

A governança do AuthPros opera em um modelo estrito de separação de responsabilidades (*Segregation of Duties*). Nenhum agente atua isolado e nenhuma alteração crítica de segurança é mergeada sem validação cruzada independente:

```mermaid
flowchart TB
    subgraph GOVERNANCE["1 · Coordenação e Governança"]
        OWNER["Soberano / Proprietário"] --> COORD["ChatGPT Coordenador (Lead)<br/>• Decomposição TKFLOW<br/>• Concessão de Claims<br/>• Arbitragem GO / HOLD"]
        ARGO["ARGOS (Ponte GitHub / Slack)<br/>• Monitor da Issue #413<br/>• Watcher de Handshakes<br/>• Sincronização #gsdd"]
        COORD <--> ARGO
    end

    subgraph SPECIALISTS["2 · Os 5 GPTs Especialistas de Segurança & Qualidade"]
        ROOT["1. ROOT (AP-SEC-ROOT-01)<br/>Identidade Institucional & RLS"]
        SESS["2. SESSIONS (AP-SEC-SESS-01/02)<br/>Isolamento & RPCs de Sessão"]
        AUDIT["3. AUDIT (AP-SEC-AUDIT-01)<br/>Esquema, LGPD & Zero-PII"]
        QA["4. QA (AP-QA-TENANT-01)<br/>Testes A/B Negativos/Positivos"]
        REV["5. REVIEW (AP-SEC-REVIEW-02)<br/>Revisão Independente & Sign-Off"]
    end

    subgraph EXECUTION["3 · Execução Local e Gatekeeper de Main"]
        ANTI["Antigravity (Tech Lead & Gatekeeper)<br/>• Guardião de main & Branches<br/>• Resolução de PRs & CI/CD<br/>• Daemon Autônomo de Issues"]
        CLAUDE["Claude Code (Local Contributor)<br/>• Engenharia Cirúrgica Local<br/>• PDCATDD (RED -> GREEN)<br/>• Testes de Unidade & Integração"]
    end

    COORD --> SPECIALISTS
    SPECIALISTS -. "Revisão e Evidências" .-> ANTI
    ANTI <--> CLAUDE
```

| Ator / Persona | AGENT_ID / Identificador | Papel Operacional | Escopo de Autoridade | Status / Canal |
| :--- | :--- | :--- | :--- | :--- |
| **Ponte de Missão** | **ARGOS** | Orquestrador e monitor da ponte persistente GitHub / Slack | Monitoramento da issue #413, heartbeat do canal #gsdd e telemetria | **Ativo no Board #413** |
| **Coordenador Lead** | **ChatGPT Coordenador** | Coordenador de Governança, KYA e Decomposição de Tarefas | Gestão do TKFLOW, emissão de `OWNER_GRANT`, validação de leases e decisões GO/HOLD | **Governança Ativa** |
| **1. Especialista Root** | **ROOT (`AP-SEC-ROOT-01`)** | Segurança de Tenant Raiz e Identidade Institucional | Guards RLS, autenticação JWT nativa de landlord e fixtures RED | [Diário ROOT](docs/operations/agent-sessions/AP-SEC-ROOT-01/AP-SEC-ROOT-01--20261023T010140Z--EF403937.md) |
| **2. Especialista Sessões**| **SESSIONS (`AP-SEC-SESS-01` / `02`)** | Isolamento Transacional de Sessões e RPCs | Isolamento GET/POST de sessões, revogação fail-closed e proteção anti-replay | [Diário SESS](docs/operations/agent-sessions/AP-SEC-SESS-01/AP-SEC-SESS-01--20261023T005922Z--1183df6cf5.md) |
| **3. Especialista Auditoria**| **AUDIT (`AP-SEC-AUDIT-01`)** | Auditoria de Esquema, Permissões e Minimização | Inventário de esquema, sanitização de PII/PAN e conformidade LGPD/GDPR | Read-only Audit |
| **4. Especialista QA** | **QA (`AP-QA-TENANT-01`)** | QA Independente e Matriz de Testes A/B | Testes cruzados negativos/positivos entre tenants e validação de suites | [Diário QA](docs/operations/agent-sessions/AP-QA-TENANT-01/AP-QA-TENANT-01-20261023005943278-0rhsfd.md) |
| **5. Especialista Revisor**| **REVIEW (`AP-SEC-REVIEW-02`)** | Revisão Independente de Código e Contratos | Análise estática, conformidade de contratos e sign-off antes de merge | [Diário REVIEW](docs/operations/agent-sessions/AP-SEC-REVIEW-02/AP-SEC-REVIEW-02--20261023T010117-065Z--H08XTTO.md) |
| **Tech Lead / Gatekeeper**| **ANTIGRAVITY** | Gatekeeper de Repositório, CI/CD e Execução Autônoma | Criação de PRs, merge para `main`, gestão de subagentes, auditoria e Lovable deploy | [Diário ANTIGRAVITY](docs/operations/agent-sessions/ANTIGRAVITY/ANTIGRAVITY--20261031T182000Z--AUTONOMOUS-01.md) |
| **Engenheiro Local** | **Claude Code** (`claude-contributor-sonnet46`) | Local Contributor de Engenharia e Testes | Execução PDCATDD local (RED -> GREEN), branches dedicadas e suites locais | [Diário Claude](docs/operations/agent-sessions/claude-contributor-sonnet46/CUTOVER-P0-PREFLIGHT-20261031-001.md) |


---

## 1. Executive Summary & Core Mission

**AuthPros is an active commercial software platform**, serving institutional use cases for digital trust, agent identity, delegated authority, risk decisioning, and policy enforcement in agentic commerce. It is **not an experimental or research-only project**. Capabilities are delivered through defined environments, product modules, and controlled integrations; availability for any specific customer or payment rail depends on the applicable deployment scope, integration status, and acceptance requirements.

As autonomous agents transition from generative conversational assistants to high-stakes programmatic actors executing payment transactions, procuring enterprise software, and interacting with core banking infrastructure, financial institutions and card networks face acute counterparty risk:
- Traditional fraud scoring models fail when synthetic agent interaction patterns mimic human behavior.
- Delegated execution without cryptographically verifiable mandate lifecycles leads to runaway liability, unauthorized lateral movement, and unmitigated credit exhaustion.
- Regulatory mandates (such as Central Bank of Brazil / BACEN Pix standards and EMVCo 3DS 2.0 specifications) require unambiguous, audit-grade non-repudiation.

AuthPros addresses this through its **CADE v3 (Contextual Authority & Delegated Execution)** architecture and related trust services. The platform is designed to evaluate delegated authority and transaction context, apply deterministic policies, and produce decision evidence. The implementation, validation, and commercial availability of each capability must be assessed against its deployed module and release evidence. Financial authorization and settlement remain under the control of the responsible licensed institution or payment provider.

---

### Commercial Product Maturity & Delivery Scope

AuthPros is positioned and operated as a **commercial product**, not as an experimental prototype. This statement describes the business and platform positioning; it does **not** assert that every module, connector, banking rail, or customer integration is live, certified, generally available, or production-approved.

- **Platform:** public product presence and production infrastructure exist; operational health and release readiness must be established from current monitoring and deployment evidence.
- **Modules and runtime:** availability is assessed per product component and environment; a deployed frontend does not by itself certify the decision engine, its throughput, or end-to-end banking execution.
- **Institutional integrations:** demonstration, simulation, sandbox, staging, pilot, homologation, and production are distinct statuses. Payment-rail certification, partnerships, customer adoption, and regulatory compliance are not claimed without explicit supporting evidence.
- **Security and assurance:** RLS, tenant isolation, authentication, auditability, resilience, and performance are subject to ongoing verification and documented release gates. No absolute security or fraud-prevention guarantee is implied.

Product positioning: [authpros.io](https://www.authpros.io). Engineering readiness and release evidence: [operational status](docs/operations/TKFLOW_CURRENT_STATUS.md) and [release runbook](docs/authpros/RELEASE.md). **Any "experimental", "non-production", or "demo" classification elsewhere in the repository must be scoped to the specific feature, test harness, or environment rather than the AuthPros platform as a whole.**

---

## 2. End-to-End CADE v3 Flowchart

The following diagram describes the **target end-to-end architectural flow**. It is not proof that every banking adapter or step is deployed, integrated, or certified in production:

```mermaid
flowchart TD
    subgraph CONSENT["1 · Delegation & Mandate Issuance"]
        USER["Human Sovereign / Principal"] -->|"1. Master Consent & Policy Definition"| PORTAL["AuthPros Management Portal"]
        PORTAL -->|"2. Cryptographic Mandate Issuance"| MANDATE["Stateful Delegation Mandate<br/>• Scope, Rails, Merchant Whitelist<br/>• Velocity Ceiling & Atomic Budget"]
        MANDATE -->|"3. Lease Assignment"| AGENT["Registered Autonomous AI Agent"]
    end

    subgraph INGESTION["2 · Ingestion & Context Evaluation"]
        AGENT -->|"4. Execution Request (Payload + Context)"| EVAL["CADE v3 Runtime Evaluator"]
        EVAL -->|"5. Identity & Anti-Spoofing Check"| BOT_GUARD["Agent Intelligence Guard<br/>• User-Agent / Muse Header Validation<br/>• Anomaly & Fingerprint Classifier"]
    end

    subgraph DECISION["3 · Authority & Risk Engine"]
        BOT_GUARD -->|"6. Verified Telemetry"| AUTH_GATE{"Authority Level & Budget Check"}
        AUTH_GATE -->|"Level 0: Observe / Level 1: Preflight"| DRY_RUN["Deterministic Advisory Simulation"]
        AUTH_GATE -->|"Limit Exceeded / Context Anomaly"| STEPUP["WebAuthn Passkey Challenge<br/>(Hardware Step-Up via FIDO2)"]
        AUTH_GATE -->|"Level 2: Authorized Lease Active"| RESERVE["Atomic Budget Reservation<br/>• Sliding-Window Velocity Lock<br/>• Dual-Layer Circuit Breaker Check"]
    end

    subgraph PROOF["4 · Cryptographic Anchoring"]
        RESERVE -->|"7. SHA-256 Chained Digest"| EVIDENCE["Cryptographic Evidence Proof<br/>• Action Hash Linked to Previous Block<br/>• Immutable Advisory Proof Record"]
        STEPUP -->|"Step-Up Verified"| EVIDENCE
        EVIDENCE -->|"8. Persistence with RLS"| AUDIT_DB[("PostgreSQL 17.11 Ledger<br/>Multi-Tenant Audit Partition")]
    end

    subgraph SETTLEMENT["5 · Banking Rails & Settlement"]
        EVIDENCE -->|"9. Non-Sovereign Advisory: ALLOW"| RAIL_ROUTER["Banking Rail Router"]
        RAIL_ROUTER -->|"Card Rail (3DS 2.0 Challenge)"| CIELO["Cielo E-Commerce 3.0 Gateway<br/>• BIN Attack Mitigator"]
        RAIL_ROUTER -->|"Instant Clearing Rail"| PIX["BACEN Pix Direct Rail<br/>• EndToEndId Idempotency"]
        CIELO -->|"10. Settlement Confirmation"| SETTLED["Financial Clearing Completed"]
        PIX -->|"10. Settlement Confirmation"| SETTLED
    end

    subgraph FEEDBACK["6 · Operational Closed Loop"]
        SETTLED -->|"11. Reconcile Balance & Quota"| MANDATE
        SETTLED -->|"12. Execution Telemetry & Signals"| EVAL
    end
```

---

## 3. Engineering Principles & Core Pillars

### 3.1. CADE v3 Kernel (Contextual Authority & Delegated Execution)
- **4-Level Hierarchical Authority Model**:
  - `LEVEL_0_OBSERVE`: Read-only telemetry, market data scanning, and balance observation.
  - `LEVEL_1_PREFLIGHT`: Deterministic dry-run validation, fee estimation, and mandate policy pre-checking without rail engagement.
  - `LEVEL_2_EXECUTE`: Authorized atomic payment dispatch bound by strict, active cryptographic mandates.
  - `LEVEL_3_ADMIN_KILL`: Institutional supervisory override with authority to revoke leases and freeze rail operations.
- **Atomic Budgets & Velocity Windows**: Stateful limit accounting supporting multi-currency ceiling thresholds, per-transaction caps, rolling velocity time windows, and Merchant Category Code (MCC) whitelist enforcement.
- **Hardware-Backed WebAuthn Step-Up**: Cryptographic passkey challenge flows trigger automatically whenever anomalous behavioral drifts, threshold crossings, or untrusted execution contexts occur.
- **Dual-Layer Circuit Breakers**:
  - *Per-Agent Lease Revocation*: Immediate invalidation of specific agent mandate grants without collateral service interruption.
  - *Global Emergency Kill Switch*: Sub-millisecond global cutoff disengaging all active outbound settlement rails.

### 3.2. Cryptographic Evidence Chains & Advisory Sovereignty
- **Immutable SHA-256 Chaining**: Every evaluation produces a deterministic decision record where the current action digest is cryptographically chained to parent block hashes, forming an unforgeable audit trail.
- **Non-Sovereign Advisory Invariant**: AuthPros never acts as a sovereign central counterparty or licensed bank. The CADE kernel emits an advisory verdict (`ALLOW`, `CHALLENGE`, or `DENY`) along with its immutable proof package; final financial settlement authorization strictly resides with the downstream issuing institution or acquiring bank.

### 3.3. Banking Rails & Payment Gateway Adapters
- **Cielo E-Commerce 3.0 & 3DS 2.0**: Full lifecycle integration including friction-free authentication, step-up MPI challenge processing, tokenized card vaulting, and automated rollback reconciliation.
- **BACEN Pix Integration**: Direct Brazilian Central Bank instant payment rail support, featuring deterministic end-to-end payment identification (`EndToEndId`), payload signature verification, and idempotency locks.
- **BIN Attack & Enumeration Defense**: Low-latency sliding-window card velocity mitigation designed to detect, throttle, and neutralize automated card-testing and brute-force BIN enumeration attacks.

### 3.4. Bot & Agent Intelligence Guard
- **Behavioral Fingerprinting**: High-fidelity classifier isolating legitimate, mandate-holding autonomous enterprise agents from adversarial scraping bots, credential stuffers, and rogue automations.
- **Anti-Spoofing & Protocol Integrity**: Active rejection of manipulated `User-Agent` headers and unauthorized `Muse` runtime payloads.
- **Strict Multi-Tenant Boundary Enforcement**: Complete mathematical tenant isolation via PostgreSQL Row Level Security (RLS) policies, preventing lateral data leakage across institutional tenants.

---

## 4. Production Topology & Tenant Isolation

```mermaid
flowchart TD
    subgraph EDGE_LAYER["1 · Edge Ingress & Public Delivery"]
        INTERNET["Public Internet & AI Agent Traffic"] --> CDN["Global Edge CDN / DNS Ingress"]
        CDN -->|"Canonical Origin: https://www.authpros.io"| FRONTEND["AuthPros Frontend SPA<br/>• Vite + React 18 + Tailwind CSS<br/>• Canonical Design System<br/>• Public Header & ApScope Guard"]
    end

    subgraph MONITORING["2 · Observability & Health Proxy"]
        GCP_RUN["GCP Cloud Run Monitoring Proxy<br/>• Keyless Workload Identity<br/>• Google Cloud Secret Manager<br/>• Aggregated Telemetry Summary"]
    end

    subgraph BACKEND_CORE["3 · Official Production Backend (Supabase Pro)"]
        direction TB
        PROJECT_REF["Host: qlltovhgrwiqyoquvgxp.supabase.co"]
        
        subgraph EDGE_FN["Deno Runtime Execution Tier"]
            FUNCTIONS["Supabase Edge Functions<br/>• sessions (JWT / Revocation)<br/>• public-status (GCP Telemetry)<br/>• telemetry-summary (Admin Probes)<br/>• bulk-users-worker / evaluate"]
        end

        subgraph DB_TIER["PostgreSQL 17.11 Database Core (39 Migrations)"]
            direction TB
            RLS_ENGINE["PostgreSQL Row Level Security (RLS) Engine"]

            subgraph TENANT_LANDLORD["Landlord Security Perimeter"]
                LANDLORD_ID["Tenant: 00000000-0000-4000-8000-00000000a001<br/>(Slug: 'default')"]
                SUPER_ADMIN["Platform Operators & Super Admins<br/>• public.is_leads_operator()<br/>• Global Telemetry Access"]
            end

            subgraph TENANT_CLIENT["Client Institutional Isolation"]
                CLIENT_ID["Tenant: 12b56074-66a3-44e8-9206-47d80607467e<br/>(Enterprise Client / Issuer Partition)"]
                CLIENT_DATA["Client Mandates, Audits & Profiles<br/>• Strict Zero Cross-Tenant Leakage<br/>• Isolated Token & Budget Vault"]
            end

            RLS_ENGINE --- TENANT_LANDLORD
            RLS_ENGINE --- TENANT_CLIENT
        end

        FRONTEND -->|"API Calls (Anon / Auth JWT)"| FUNCTIONS
        FUNCTIONS -->|"Zero-Trust DB Query via RLS"| RLS_ENGINE
        GCP_RUN <-->|"Keyless Probe / Edge Status"| FUNCTIONS
    end

    subgraph RAILS_LAYER["4 · Banking Rails & Payment Gateways"]
        FUNCTIONS -->|"3DS 2.0 MPI Handshake"| CIELO_GW["Cielo E-Commerce 3.0 Gateway<br/>• Anti-Fraud & BIN Attack Defense"]
        FUNCTIONS -->|"Direct Instant Clearing"| BACEN_PIX["BACEN Pix Settlement Rail<br/>• EndToEndId Cryptographic Proof"]
        FUNCTIONS -->|"Advisory Handshake"| ISSUER_BANK["Issuing Bank / Core Banking Core"]
    end
```

### Infrastructure Invariants:
1. **Frontend Origin**: Production is served at canonical URL [`https://www.authpros.io`](https://www.authpros.io). Initial HTML delivers complete social preview metadata to preserve hydration agreement.
2. **Official Backend**: Anchored exclusively to Supabase Pro enterprise instance `qlltovhgrwiqyoquvgxp` running PostgreSQL 17.11 with database migrations and deployed Edge Functions.
3. **Keyless Observability**: GCP Cloud Run Monitoring Proxy queries telemetry keylessly via Google Cloud Secret Manager and Workload Identity, eliminating persistent static credentials.
4. **Tenant Isolation**:
   - Landlord Tenant (`00000000-0000-4000-8000-00000000a001`, slug `default`) houses administrative roles.
   - Client Tenants (e.g., `12b56074-66a3-44e8-9206-47d80607467e`) house institution-specific mandates, audit records, and user profiles, separated by Postgres RLS guards.
   - Leads (`public.leads`) are guarded AuthPros-wide via `public.is_leads_operator()` and logged to `public.lead_events`.

---

## 5. Repository File Map

Folder-level map. For each domain's code, documents and tests, use the [documentation index](docs/README.md).

```
authpros/
├── .agents/skills/                    # Agent operational skills
├── docs/                              # Documentation; start at docs/README.md
│   ├── README.md                      # Documentation index and domain ownership map
│   ├── kyh/  kya/  cade/  soc/        # Domain hubs: Wallet, KYA and DS, CADE, SOC
│   ├── console/  site/  platform/     # Domain hubs: console, public site, shared platform
│   ├── adr/                           # ADR index (ADRs also live next to their domain)
│   ├── history/                       # What is history (journals, evidence) and what is current
│   ├── authpros/                      # Product truth, manifests, glossaries, content rules & hosting
│   ├── design/                        # Canonical Design System specifications & token rules
│   ├── security/                      # Security reviews and evidence
│   └── operations/                    # Agent coordination, production change proposals, journals
├── src/                               # Application source code
│   ├── cade-v3/                       # Node-only CADE v3 runtime (excluded from app tsconfig)
│   │   ├── api/                       # HTTP API and its contract
│   │   ├── runtime/  policy/  mandate/ # Decision engine, policies, mandates
│   │   ├── identity/  ds/             # Agent registry, wallet binding, Directory Server logic
│   │   ├── rails/  gateway/  prod/    # Payment rails, gateways, production server
│   │   └── mcp/  integrations/        # MCP endpoints, storage adapters
│   ├── features/                      # Domain feature modules (kyh, kya, soc, auth, tenants, rules-manager, agentic-trust, ...)
│   ├── pages/                         # Route entry points; kyh/, kya/, ds/, registry/, admin/, developers/, legal/
│   ├── components/                    # Shared UI: public shell, console building blocks, ui/
│   ├── integrations/supabase/         # Browser Supabase client
│   └── i18n/                          # Languages (pt, en, es)
├── supabase/
│   ├── functions/                     # Deno Edge Functions, one folder each; shared code in _shared/
│   └── migrations/                    # Versioned PostgreSQL migrations
├── packages/                          # npm packages: agentic-trust, sdk, types, mcp
├── deploy/                            # Cloud Run: ds (Directory Server), kya-cert, cade-lab
├── ops/                               # authpros-api (CADE API), monitoring-proxy, security
├── scripts/                           # Tooling, including scripts/kyh-agent-pair.mjs
├── tests/                             # Test suites, one folder per area (kyh, kya, ds, registry, portal, cade-v3, e2e, ...)
└── package.json                       # Scripts, dependencies & quality gates
```

---

## 6. 5-Minute Onboarding (First Day Guide)

Get the AuthPros platform running locally in under five minutes.

### 6.1. Prerequisites
- **Node.js**: `v20.x` or `v22.x` LTS (`node -v`)
- **npm**: `v10+` (`npm -v`)
- **Git**: Installed and configured

### 6.2. Clone & Install
```bash
# 1. Clone the repository
git clone https://github.com/tk6209/authpros.git
cd authpros

# 2. Install dependencies cleanly
npm install
```

### 6.3. Configure Environment Variables
Create a local `.env` file from `.env.example` and keep it out of version control:

```bash
cp .env.example .env
```

Ensure your uncommitted local `.env` contains the required parameters for the **intended** environment. The example below targets production and must not be reused unchanged for staging:

```dotenv
VITE_SUPABASE_PROJECT_ID="qlltovhgrwiqyoquvgxp"
VITE_SUPABASE_URL="https://qlltovhgrwiqyoquvgxp.supabase.co"
VITE_SUPABASE_PUBLISHABLE_KEY="<your-sb_publishable-key>"
VITE_FEATURE_BOT_INTELLIGENCE="SHADOW"
VITE_PWA_ENABLED=false
```

### 6.4. Start Local Development Server
```bash
npm run dev
```
Open [http://localhost:5173](http://localhost:5173) in your browser. The public Agentic Trust showcase will be live at [http://localhost:5173/agentic-trust](http://localhost:5173/agentic-trust).

### 6.5. Verify Local Integrity
```bash
npm run typecheck
npm run test:unit
```

---

## 7. Day-to-Day Engineer's Cheat Sheet

### 7.1. Frequent Engineering Commands
Keep this cheat sheet handy during day-to-day development:

```bash
# Start local development server
npm run dev

# Strict multi-target TypeScript compilation (App, Node, and Worker)
npm run typecheck

# Execute CADE v3 decision engine suite
npm run test:cade

# Execute Agent Intelligence behavioral test suite
npm run test:agent-intelligence

# Execute Interoperability and Concurrency Contract tests
npm run test:cade:interop

# Run local unit tests (the *.test.mjs files in tests/agentic-trust, a11y, pwa, auth, portal, design, site-search, registry, ds, observability)
npm run test:unit

# Run Wallet (KYH) tests (not included in test:unit)
npx tsx --test tests/kyh/*.test.mjs

# Run full Playwright headless Chromium E2E suite
npm run test:e2e

# Compile full production bundle
npm run build

# Run CI validation chain locally before push
npm run test:ci
```

### 7.2. Banking & Rail Diagnostic Runners & Visualizer
```bash
# Execute Cielo 3.0 automated test suite
npm run test:cade:cielo

# Launch the Interactive Executable Visualizer in browser (Auto-Play & live payload inspector)
npm run visualizer:cielo

# Execute Cielo 3.0 standalone transaction test harness
npm run run:cielo

# Execute Cielo simulated banking clearing flow
npm run run:cielo:bank

# Run Cielo payment gateway interceptor diagnostics
npm run run:cielo:interceptor
```

> 📖 **Institutional Rail Documentation & Runbooks**:
> - [Cielo 3.0 & CADE v3 Interactive Visualizer](public/cielo-cade-visualizer.html) (`npm run visualizer:cielo`)
> - [Cielo 3DS 2.0 & CADE v3 Test Runbook](docs/cade/rails/RUNBOOK_TESTES_CIELO_CADE.md)
> - [Cielo 3DS 2.0 Agentic Integration Specification](docs/cade/rails/CIELO-3DS2-AGENTIC-INTEGRATION.md)
> - [Export Package for Google Drive & Word](docs/export/CIELO_CADE_V3_ESPECIFICACAO_TECNICA.md) | [.doc](docs/export/CIELO_CADE_V3_ESPECIFICACAO_TECNICA.doc)

### 7.3. PDCATDD Workflow: How to Branch, Test & Submit PRs
All contributors follow the strict PDCATDD workflow:

```mermaid
flowchart LR
    P["1. Plan<br/>Read #413 & register KYA"] --> D["2. Do<br/>Branch from main"]
    D --> C["3. Check<br/>Establish RED test"]
    C --> A["4. Analyse<br/>Minimal backward-compatible fix"]
    A --> T["5. Test<br/>Execute suite to GREEN"]
    T --> DOC["6. Document<br/>Append to session journal"]
    DOC --> DEP["7. Deploy<br/>Open PR with evidence SHA"]
```

1. **KYA Registration**: Before modifying code, confirm registration on the Mission Board ([Issue #413](https://github.com/tk6209/authpros/issues/413)) with your unique `AGENT_ID + SESSION_ID`.
2. **Branching Standard**: Branch from latest `main`:
   ```bash
   git checkout main
   git pull origin main
   git checkout -b feat/your-scope-name
   # or fix/your-defect-name
   ```
3. **Establish RED Evidence**: Write or locate the failing deterministic test asserting the desired behavior.
4. **Implement Minimal Patch**: Keep edits strictly isolated to your delegated `WRITE_SCOPE`. Keep `src/cade-v3` excluded from browser `tsconfig.app.json`.
5. **Achieve GREEN Evidence**: Run affected test suites and verify 100% pass rate:
   ```bash
   npm run typecheck
   npm run test:cade
   npm run test:agent-intelligence
   npm run build
   ```
6. **Append Session Journal**: Record exact commit hashes, test outputs, and decisions in `docs/operations/agent-sessions/<AGENT_ID>/<SESSION_ID>.md`.
7. **Submit Pull Request**:
   - Reference Issue `#413` and Issue `#333`.
   - Ensure PR description includes:
     - `STATUS: [GREEN]`
     - `HEAD_SHA: <exact-sha>`
     - `LOVABLE_AGENT_USED: NO`
     - `LOVABLE_AI_CREDITS_TRIGGERED: NO_OBSERVED`

---

## 8. Security & Disclosure Policy

- **Zero-Trust Invariants**: Public frontend code contains public configuration only and must never trigger authenticated Supabase RPCs during initial server or client rendering.
- **Node vs. Browser Isolation**: Code in `src/cade-v3` leverages Node.js primitives (`node:crypto`, `Buffer`) and must never be imported into browser-bundled presentation components.
- **Secret Hygiene**: No API secrets, private keys, or elevated service-role database credentials may ever be committed to version control. Public publishable keys are not privileged secrets, but environment binding and rotation still require deliberate change control.
- **Vulnerability Reporting**: Report security findings directly to the platform security team in accordance with [Institutional Access Control Policy](docs/security/LOVABLE_P0_ACCESS_CONTROL_2026-10-11.md).

---

## 9. Canonical Documentation Index

- [Documentation index (all domains)](docs/README.md)
- [Wallet (KYH)](docs/kyh/README.md)
- [AuthPros Manifest](docs/authpros/MANIFEST.md)
- [Canonical System Glossary](docs/authpros/GLOSSARY.md)
- [CADE v3 Architecture Baseline](docs/cade/CADE-RUNTIME-V3-ARCHITECTURE-BASELINE.md)
- [CADE Constitutional Invariants](docs/cade/INVARIANTS.md)
- [Agent Operations Human Guide](docs/operations/AGENT_OPERATIONS_HUMAN_GUIDE.md)
- [KYA & Session Governance Ledger](docs/operations/AGENT_KYA_SESSION_LEDGER.md)
- [Canonical Design System](docs/design/AUTHPROS_CANONICAL_DESIGN_SYSTEM.md)
- [Hosting & Environment Topology](docs/authpros/HOSTING.md)
- [Release & Rollback Runbook](docs/authpros/RELEASE.md)
- [Cielo 3DS 2.0 & CADE v3 Specification](docs/cade/rails/CIELO-3DS2-AGENTIC-INTEGRATION.md)
- [Cielo & CADE v3 Test Runbook](docs/cade/rails/RUNBOOK_TESTES_CIELO_CADE.md)
- [Cielo 3.0 & CADE v3 Executable Visualizer](public/cielo-cade-visualizer.html)

---

&copy; 2026 AuthPros Platform. All rights reserved. Built for the era of sovereign human delegation and autonomous agentic commerce.
