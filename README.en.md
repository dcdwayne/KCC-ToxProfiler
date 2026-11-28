<div align="center">

# ⚛️ KCC ToxProfiler — Carcinogen Key Characteristics & Hazard Assessment Platform

**An End-to-End Toxicological Systematic Review Platform Combining Two-Stage Hybrid RAG, IARC 10 KCCs Weight-of-Evidence Scoring, and a FastMCP AI Advisor**

[繁體中文](./README.md) | [English](./README.en.md)

![Vue 3](https://img.shields.io/badge/Frontend-Vue%203%20%2B%20Vite-4FC08D?logo=vuedotjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/Backend-FastAPI%20%2B%20FastMCP-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL%20%2B%20pgvector-336791?logo=postgresql&logoColor=white)
![Gemini](https://img.shields.io/badge/LLM-Google%20Gemini%20API-4285F4?logo=google&logoColor=white)
![Voyage AI](https://img.shields.io/badge/Embedding-Voyage--3%20(1024d)-10B981)
![Docker](https://img.shields.io/badge/Deploy-Docker%20Compose%20on%20AWS%20EC2-2496ED?logo=docker&logoColor=white)

> 🔗 **Live Demo**: `https://kcc-toxprofiler.dcdwayne.com/` 

</div>

---

## 1. Project Overview & Quick Try

**KCC ToxProfiler** is an automated **Carcinogen Hazard Identification** platform built for regulatory toxicologists, researchers, and the general public. Grounded in the IARC **10 Key Characteristics of Carcinogens (10 KCCs)** framework, it automates PubMed literature retrieval, sentence-aware semantic chunking, `pgvector` HNSW recall, Cross-Encoder reranking, and Weight-of-Evidence (WoE) quantitative scoring. It generates dual-track bilingual (**English / Traditional Chinese**) reports—a **Public Health Summary** and an **Expert Regulatory Report**—and connects them to **Dr. Manhattan**, a closed-book AI advisor powered by **FastMCP**.

### 🚀 Quick Try (Test Dr. Manhattan in 30 Seconds)

You can evaluate **Dr. Manhattan** directly on the live platform using either mode below:

#### Mode A: Instant Guest Tour (No Registration, 0s Latency, 0 Token Cost)
1. Open the platform and click **"👤 Continue as Guest"** in the sign-in modal (toggle **`EN` / `中文`** at the top-right corner anytime).
2. In **Dr. Manhattan**, choose your perspective: **"General Public"** or **"Expert"**.
3. Select a target chemical (e.g., `Benzo[a]pyrene`, `PFOA` — filtered dynamically by records bound for the active language).
4. Click any **Guided Topic Card Button** (e.g., *Major Exposure Routes & Prevention* or *10 KCCs Synthesis*) to retrieve pre-sliced report chapters instantaneously at zero token cost.
   - 💡 **Interactive Feature**: Under the **Expert** perspective, click any blue APA citation badge (e.g., `(Author et al., 2022)`) to **pin the tooltip** and easily copy the original PubMed **PMID**.

#### Mode B: Member / Expert Free-Text Q&A & Guardrail Testing
1. Click **"Sign In"** at the top-right and log in with a Member/Expert account (or submit a registration request for Admin approval).
2. After choosing a perspective and chemical, the bottom input bar unlocks for free-text queries (up to 200 characters):
   - **In-Scope Mechanistic Query**: Ask *"Which KCC mechanisms have the strongest evidence for Benzo[a]pyrene?"* $\rightarrow$ Receive a concise, bulleted, report-grounded answer in seconds.
   - **Closed-Book Hallucination Defense**: Ask an out-of-scope question like *"What is the weather in Taipei today?"* $\rightarrow$ Observe the strict closed-book guardrail politely refusing off-topic queries.
   - **Real-Time Quota Tracking**: Click the bottom-left **"⚡ Quota"** button to inspect remaining daily questions and live Token usage progress bars.

---

## 2. Project at a Glance

| Dimension | Specification & Implementation |
| :--- | :--- |
| **Scientific Framework** | IARC 10 Key Characteristics of Carcinogens (10 KCCs) Weight-of-Evidence (WoE) Scoring Model |
| **Frontend Stack** | Vue 3 (Composition API), Vite, Vue Router, Lightweight Reactive Stores (`authStore` / `i18nStore`), Full Desktop / Tablet / Mobile RWD |
| **Backend Stack** | Python FastAPI, SQLAlchemy ORM, FastMCP, Starlette `SessionMiddleware` (`itsdangerous`), `ThreadPoolExecutor` Parallel Generation |
| **AI & Retrieval Engine** | Voyage AI (`voyage-3` 1024-dim embeddings), `pgvector` HNSW Cosine Recall, Cross-Encoder Reranking, Google Gemini API (Model Splitting & Auto-Failover) |
| **Database Schema** | PostgreSQL 15 + `pgvector` with **13 core tables** (Literature, Vectors, Curated Evidence Pools, RBAC & Daily Token Quotas) |
| **Security & RBAC** | 4-Tier RBAC (System Admin, Expert, Member, Guest), Admin Approval Workflow, Instant Revocation, Login Audit Logs, 5-Layer API Quota Guardrails |
| **Bilingual Support** | Instant ZH/EN UI switching; supports independent Chinese & English reports per chemical (1 ZH + 1 EN active FastMCP binding per compound) |
| **Cloud Deployment** | Cloudflare (DNS / HTTPS) $\rightarrow$ AWS EC2 Docker Compose 3-Container Stack (`Nginx+Vue3`, `FastAPI+FastMCP`, `PostgreSQL+pgvector`) |

---

## 3. Problems Solved

Traditional toxicological hazard identification and systematic literature reviews suffer from four major bottlenecks that **KCC ToxProfiler** directly resolves:

- **📚 Time-Consuming Literature Triage**: Screening thousands of PubMed abstracts to classify experimental models (Human Cohort / In Vivo / In Vitro) and Scimago SJR journal quartiles (Q1–Q4) normally takes weeks $\rightarrow$ **Automated ETL and MeSH/text classifiers compress preliminary screening into seconds**.
- **🔬 Keyword Blind Spots in Mechanistic Mapping**: Boolean keyword searches miss semantic synonyms and implicit mechanistic evidence $\rightarrow$ **Two-stage hybrid RAG (`pgvector` 1024-dim HNSW recall + Cross-Encoder reranking) maps abstract sentences directly to 10 KCCs and highlights matched evidence spans**.
- **🗣️ Communication Gap Between Experts and the Public**: Regulatory reports are dense for citizens, while public summaries lack scientific traceability $\rightarrow$ **One curated evidence pool generates both an accessible 3-chapter Public Summary and a 4-chapter Expert Report with interactive APA 7th PMID citations**.
- **💸 LLM Hallucinations & Runaway API Costs**: Open-ended chatbots risk fabricating toxicological claims or exhausting API budgets $\rightarrow$ **Closed-book grounding strictly binds answers to approved reports, backed by 5-layer RBAC quota guardrails and 0-token cached topic buttons**.

---

## 4. Key Highlights

- **⚡ Progressive 10 KCC Hybrid RAG Pipeline**: Combines `pgvector` HNSW semantic recall with Cross-Encoder reranking. As KC01–KC10 complete in the background, the UI polls every 1.5s and progressively unlocks each KCC card with a real-time `✨ READY` pop animation.
- **🚀 5-Pronged LLM Report Acceleration & Latency Optimization**:
  1. **Parallel Dual-Thread Generation & Independent Unlock**: `BackgroundTasks` + `ThreadPoolExecutor` run `generate_public_report` and `generate_expert_report` concurrently. The shorter Public Summary finishes first and immediately unlocks in the UI, cutting perceived latency in half.
  2. **Targeted RAG Context Capping**: Caps input to `PUBLIC_MAX_PAPERS_PER_KCC = 1` and `EXPERT_MAX_PAPERS_PER_KCC = 3`, accelerating prefill time while preventing "lost in the middle" attention degradation.
  3. **Dedicated Model Pools (`REPORT_MODELS` vs. `CHAT_MODELS`)**: High-reasoning models handle formal regulatory reports, while fast chat models run with `thinking_budget=0` and `max_output_tokens=600` to deliver 1.5–3s chat responses.
  4. **Zero-Delay Multi-Model Failover (`_FASTEST_MODEL_INDEX`)**: On HTTP 429/503 errors, requests fail over immediately in 0s and cache the fastest healthy model index for subsequent calls.
  5. **Pay-as-you-go Tier 1 Throughput**: Upgraded Gemini API billing unlocks high RPM/TPM limits for reliable parallel report synthesis.
- **📌 Site-Wide Pin-to-Copy Citations (`GlobalPinTooltip`)**: Overcomes the browser limitation where CSS `::after` tooltips cannot be selected. Users hover to preview and **click any APA citation or highlighted abstract chunk to pin the tooltip**, copy the PMID cleanly, and click anywhere outside to dismiss.
- **🛡️ 4-Role Session RBAC & 5-Layer Quota Protection**:
  - Uses Starlette `SessionMiddleware` with real-time PostgreSQL status verification for zero-delay account approval, role updates, instant suspension, one-click daily quota reset, and date-range login audit logs.
  - Enforces 5 guardrails: *Guest Hard-Block $\rightarrow$ 5s Cooldown $\rightarrow$ Member Daily Cap (10 Q / 50k Tokens) $\rightarrow$ Global 1M-Token Circuit Breaker $\rightarrow$ 200-Char Cap & `<user_query>` Prompt Injection Isolation*.
- **🌐 Zero-Migration Dual-Language Architecture & Full RWD**:
  - Stores report language (`zh` / `en`) inside `evaluations.filter_criteria` (`JSONB`) with zero `schema.sql` alterations, enabling 1 ZH + 1 EN active binding per chemical.
  - Responsive layouts engineered for Desktop, Tablet (`600px < width <= 1200px`), and Mobile (`360px < width <= 600px`) with touch-friendly horizontal table scrolling.

---

## 5. Feature Showcase & API Sequence Flows

### 5.1 Stage 1: Preliminary Retrieval & 10 KCC Systematic Review

Experts select a target chemical (automatically expanding CAS RN and synonyms), publication year range, minimum citations, document type, and SJR quartiles (Q1–Q4). After previewing matched counts, submitting triggers two-stage hybrid RAG across all 10 KCCs. Experts can then refine each KCC pool by study model or rerank score, inspect highlighted matched abstract chunks, or manually exclude papers.

> 🎬 **Interactive Demo GIF**
> ![Preliminary Search & Systematic Review Demo](./docs/gifs/demo_1_search_review.gif)

#### API Sequence Diagram: Search, 2-Stage Hybrid RAG & Evidence Curation
![API Sequence 1: Search & Systematic Review](./docs/images/seq_1_search_and_review.png)

---

### 5.2 Stage 2: Weight-of-Evidence Meta-Analysis & Dual-Track Reports

Clicking **"Run Meta-Analysis"** synchronously computes 10 KCC scores and the overall Hazard Score (0–100) using model weights (*Cohort: 10 pts, In Vivo: 7 pts, In Vitro: 3 pts*) in ~0.05s to render the WoE Dashboard immediately. Concurrently, background threads call Gemini API to unlock the **Public Summary** first, followed by the **Expert Report** complete with interactive APA 7th PMID tooltips.

> 🎬 **Interactive Demo GIF**
> ![Meta-Analysis Dashboard & Dual-Track Reports Demo](./docs/gifs/demo_2_meta_reports.gif)

#### API Sequence Diagram: WoE Scoring & Asynchronous Dual-Track Synthesis
![API Sequence 2: Meta-Analysis & Reports](./docs/images/seq_2_meta_analysis.png)

---

### 5.3 Stage 3: Session RBAC, Dr. Manhattan (FastMCP) & Quota Guardrails

Once representative evaluations (up to 1 Chinese + 1 English per chemical) are bound in **Historical Records**, **Dr. Manhattan** queries them through FastMCP tools:
- **Case A (Guided Topic Button — All Roles)**: Slices cached report chapters directly with 0s latency and 0 Token consumption.
- **Case B (Free-Text Q&A — Member / Expert / Admin)**: Passes through 5-layer guardrails, executes a closed-book prompt with `thinking_budget=0`, and logs exact token usage to `user_daily_quotas`.

> 🎬 **Interactive Demo GIF**
> ![Dr. Manhattan Bilingual Q&A & Quota Tracking Demo](./docs/gifs/demo_3_dr_manhattan_chat.gif)

#### API Sequence Diagram: RBAC Auth, FastMCP Q&A & 5-Layer Guardrails
![API Sequence 3: Dr. Manhattan & RBAC](./docs/images/seq_3_chat_and_rbac.png)

---

## 6. System & Frontend Architecture

### 6.1 Cloud & Container System Architecture

Deployed on AWS EC2 via Docker Compose orchestrating three isolated containers behind Cloudflare DNS/HTTPS, connecting Nginx static hosting & reverse proxy, FastAPI + FastMCP business logic, and PostgreSQL with `pgvector`.

![Cloud System Architecture](./docs/images/system_architecture.png)

| Layer | Component / Container | Technology & Responsibilities |
| :--- | :--- | :--- |
| **Edge / Ingress** | **Cloudflare** | Provides DNS routing, DDoS mitigation, and HTTPS / SSL termination. |
| **Frontend & Proxy** | **`tox-frontend-nginx`** (`Nginx + Vue 3`) | Serves the Vite-built Vue 3 SPA static bundle and reverse-proxies `/api/*` traffic to the backend (Port 8000). |
| **Core Backend** | **`tox-backend`** (`FastAPI + FastMCP`) | Handles search, systematic review, WoE scoring, parallel LLM report generation, Session RBAC guards, quota enforcement, and FastMCP tools. |
| **Database & Vector** | **`tox-postgres`** (`PostgreSQL 15 + pgvector`) | Persists 13 relational tables and executes high-speed 1024-dim cosine similarity search via `pgvector` HNSW indexes. |
| **External APIs** | **PubMed / Voyage AI / Gemini API** | PubMed E-utilities for scientific articles; Voyage AI (`voyage-3`) for 1024-dim embeddings; Gemini API for dual-track synthesis and Dr. Manhattan chat. |

---

### 6.2 Frontend Component Architecture

Built with **Vue 3 Composition API** and lightweight native reactive stores (`authStore.js`, `i18nStore.js`), sharing global navigation, authentication modals, step-by-step bilingual user guides, and the pin-to-copy citation tooltip across all six route views.

![Frontend Component Architecture](./docs/images/frontend_architecture.png)

- **Global Reactive Stores (`src/utils`)**: `authStore.js` manages real-time session state & 4-tier RBAC; `i18nStore.js` drives instant ZH/EN translations and chemical name mappings.
- **Navigation Guard (`router/index.js`)**: Blocks unauthorized URL access before component mounting (e.g., restricting Guest/Member users from `/history` and `/account`).
- **Global Shared Components (`src/components`)**: `Nav.vue` (RBAC-aware navbar & language toggle), `AuthModal.vue` (Login/Register/Guest), `InfoGuideModal.vue` (Step 1–5 bilingual guide), and `GlobalPinTooltip.vue` (hover preview + click-to-pin PMID copying).
- **Route Views & Sub-Components (`src/views`)**: `HomeView`, `SystematicReview` (`SystematicReviewList`, `PaperDetailModal`), `MetaAnalysis` (`MetaDashboard`, `MetaPublic`, `MetaExpert`), `HistoryView`, `ChatAdvisorView`, and `AccountManageView`.

---

## 7. Data Sources, ETL Pipeline & Data Model

### 7.1 Data Sources & ETL Vector Indexing Pipeline

The offline/ingestion pipeline unifies three authoritative scientific sources into PostgreSQL + `pgvector`:
1. **PubMed E-utilities API**: Fetches titles, abstracts, author affiliations, MeSH terms, and citation counts using CAS Registry Numbers and synonyms from `target_chemicals`.
2. **Scimago Journal Rank (SJR CSV)**: Ingests journal ISSNs, Q1–Q4 quartiles, SJR scores, and H-indexes into `journal_rankings` for automatic impact matching during paper ingestion.
3. **IARC 10 KCCs Mechanistic Queries**: Encodes standardized 10 KCC definitions and sentence-aware abstract chunks via **Voyage AI (`voyage-3`)** into 1024-dimensional embeddings indexed with HNSW.

![ETL & Vector Indexing Flowchart](./docs/images/flow_chart_2.png)

---

### 7.2 Entity-Relationship Diagrams (ERD)

#### High-Level ERD Overview
Solid lines indicate enforced physical foreign keys (`FOREIGN KEY`); dashed lines indicate indexed logical joins (`cas_number`, `issn`, `query_code`):

![ERD Overview](./docs/images/er-diagram-overview_2.png)

#### Detailed 13-Table Schema ERD
![Full 13-Table ERD](./docs/images/er-diagram_2.png)

---

### 7.3 Core Database Tables (13 Tables)

| Domain Group | Table Name | Purpose & Key Columns |
| :--- | :--- | :--- |
| **Literature & Vector Core** | **`target_chemicals`** | Stores target chemical `cas_number`, `chemical_name`, and primary/synonym flags (`is_primary`). |
| | **`journal_rankings`** | Stores Scimago SJR rankings (`issn` unique index, `quartile` Q1–Q4, `sjr_score`, `h_index`). |
| | **`papers`** | Stores PubMed metadata (`pmid` unique index, `cas_number`, `article_title`, `abstract`, `pub_year`, `citation_count`, `quartile`). |
| | **`paper_authors`** | Stores ordered authors (`author_order`, `last_name`, `fore_name`) and `affiliation` for APA 7th citations and modal previews. |
| | **`paper_models`** | 1-to-1 with `papers`; stores classified study models (`model_category`: Human / In Vivo / In Vitro) and `base_score` derived from MeSH & abstract terms. |
| | **`chunks`** | Stores sentence-aware abstract chunks (`chunk_index`, `char_start`/`char_end`, `chunk_text`) and 1024-dim `embedding vector(1024)` with HNSW cosine index. |
| **10 KCC Evaluation Pool** | **`kcc_queries`** | Stores IARC 10 KCC definitions (`kcc_id`, `kcc_title`, `query_code`, `query_text`). |
| | **`kcc_query_embeddings`** | 1-to-1 with `kcc_queries`; pre-computed `vector(1024)` embeddings for fast online HNSW recall. |
| | **`evaluations`** | Master hazard evaluation record (`filter_criteria` JSONB storing filter settings & report `lang`, `status`, `hazard_score`, `risk_level`, `kcc_scores`, `public_report`, `expert_report`, `is_selected` FastMCP binding). |
| | **`evaluation_evidence`** | Curated per-KCC evidence records (`max_cosine_score`, `max_rerank_score`, `matched_chunks` JSONB for abstract highlighting, `is_selected` curation flag). |
| **RBAC & Quota Auditing** | **`users`** | Registered user profiles (`email`, `password_hash`, `name`, `phone`, `role`, `approval_status`, `account_status`, `login_count`, `approved_at`). |
| | **`user_login_logs`** | Security audit trail recording successful logins, guest entries, and blocked attempts with `ip_address` and timestamps (retains logs via `ON DELETE SET NULL`). |
| | **`user_daily_quotas`** | Unique `(user_id, usage_date)` tracker recording daily `question_count`, `prompt_tokens`, `completion_tokens`, `total_tokens`, and `last_asked_at` for cooldown enforcement. |

---

## 8. Getting Started (Local Setup)

### Prerequisites
- **Docker** & **Docker Compose** (recommended for one-command deployment)
- **Node.js 18+** & **Python 3.11+** (optional, for local hot-reload development)
- External API Keys: **Google Gemini API Key** (report synthesis & chat) and **Voyage AI API Key** (vector embeddings)

### Step 1: Clone the Repository & Configure `.env`

```bash
git clone [https://github.com/dcdwayne/KCC-ToxProfiler.git](https://github.com/dcdwayne/KCC-ToxProfiler.git)
cd KCC-ToxProfiler
```

Create a `.env` file in the project root with the following required variables:

```env
# PostgreSQL Database Configuration
POSTGRES_USER=postgres
POSTGRES_PASSWORD=your_secure_password
POSTGRES_DB=kcc_toxprofiler
DATABASE_URL=postgresql://postgres:your_secure_password@postgres:5432/kcc_toxprofiler

# Session Cookie Signing Key (e.g., generated via `openssl rand -hex 32`)
SESSION_SECRET_KEY=your_random_session_secret_key

# External AI API Keys
GEMINI_API_KEY=your_gemini_api_key
VOYAGE_API_KEY=your_voyage_api_key
```

### Step 2: Launch Containers & Initialize Database Schema

```bash
# 1. Build and start the 3-container stack (PostgreSQL+pgvector, FastAPI, Nginx+Vue3)
docker compose up -d --build

# 2. Import the 13-table schema and HNSW vector indexes
docker exec -i tox-postgres psql -U postgres -d kcc_toxprofiler < backend/sql/schema.sql
```

Once running, access the services at:
- **Web Application**: `http://localhost`
- **FastAPI Interactive Swagger Docs**: `http://localhost:8000/docs`

### Step 3: Local Hot-Reload Development (Optional)

For active frontend/backend development outside Docker:

```bash
# Start FastAPI backend (Port 8000)
cd backend
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

# In another terminal, start Vue 3 + Vite frontend (Port 5173, auto-targets Port 8000)
cd frontend
npm install
npm run dev
```

---

## 9. Project Structure

<details>
<summary>📂 Click to expand full project directory tree</summary>

```text
KCC-ToxProfiler/
├── backend/
│   ├── app/
│   │   ├── main.py                      # FastAPI entry point, CORS & SessionMiddleware setup
│   │   ├── database.py                  # SQLAlchemy engine & SessionLocal dependency
│   │   ├── mcp_server.py                # FastMCP tools serving Dr. Manhattan bilingual KB
│   │   ├── models/                      # SQLAlchemy ORM models for all 13 tables
│   │   ├── routers/
│   │   │   ├── auth.py                  # Login, registration, guest entry & live session check
│   │   │   ├── admin.py                 # Role approval, account deletion, quota reset & audit logs
│   │   │   ├── search.py                # Preliminary filter preview & 2-stage hybrid RAG launch
│   │   │   ├── review.py                # 10 KCC evidence pool, advanced filtering & curation
│   │   │   ├── meta.py                  # 10 KCC WoE dashboard, APA 7th mapping & tabbed reports
│   │   │   ├── history.py               # Multi-sort history, ZH/EN binding & safe deletion
│   │   │   └── chat.py                  # Dr. Manhattan Q&A, 0-token topics & 5-layer guardrails
│   │   └── rag/
│   │       ├── scorer.py                # 10 KCC Weight-of-Evidence & Hazard Score calculator
│   │       └── generator.py             # Parallel bilingual Gemini report generator & failover
│   └── sql/
│       └── schema.sql                   # PostgreSQL 15 + pgvector full 13-table DDL dump
├── frontend/
│   └── src/
│       ├── App.vue                      # Root layout, global RWD rules & GlobalPinTooltip
│       ├── router/index.js              # Vue Router with RBAC navigation guards
│       ├── utils/
│       │   ├── authStore.js             # Reactive session & 4-role RBAC store
│       │   └── i18nStore.js             # Lightweight ZH / EN bilingual engine
│       ├── components/
│       │   ├── Nav.vue                  # RBAC-aware navbar & language toggle
│       │   ├── AuthModal.vue            # Sign-in, registration (name/phone required) & guest modal
│       │   ├── InfoGuideModal.vue       # Step 1–5 bilingual user guide modal
│       │   ├── GlobalPinTooltip.vue     # Site-wide hover preview & click-to-pin PMID tooltip
│       │   ├── SystematicReviewList.vue # Paper row with study model, quartile & rerank badges
│       │   ├── PaperDetailModal.vue     # Full abstract modal with pinnable KCC highlight spans
│       │   ├── MetaDashboard.vue        # 10 KCCs WoE scorecard grid
│       │   ├── MetaPublic.vue           # Public health tabbed typewriter report view
│       │   └── MetaExpert.vue           # Expert regulatory report view with APA 7th citations
│       └── views/
│           ├── HomeView.vue             # Step 1: Chemical & preliminary literature retrieval
│           ├── SystematicReview.vue     # Step 2: 10 KCC systematic review & curation
│           ├── MetaAnalysis.vue         # Step 3: WoE meta-analysis & dual-track reports
│           ├── HistoryView.vue          # Step 4: Historical records & FastMCP KB binding
│           ├── ChatAdvisorView.vue      # Dr. Manhattan AI chat & real-time quota popover
│           └── AccountManageView.vue    # Step 5: Role approval, quota control & login logs
├── plugin/
│   └── skills/tox-advisor/SKILL.md      # Dr. Manhattan closed-book grounding instructions
├── docs/
│   ├── images/                          # System, frontend, ETL, ERD & API sequence diagrams
│   └── gifs/                            # Interactive workflow demo GIFs
├── docker-compose.yml                   # Local development Docker Compose configuration
└── docker-compose.ec2.yml               # AWS EC2 production 3-container deployment stack
```

</details>

---

## 10. Roadmap

- [ ] **📄 One-Click Report Export (PDF / Word `.docx`)**: Export Expert Regulatory Reports, Public Health Summaries, 10 KCC scorecards, and formatted APA 7th bibliographies for formal review and archival.
- [ ] **📖 PubMed Central (PMC) Full-Text Parsing**: Expand beyond abstracts to parse Open Access Methods and Results sections for automated extraction of quantitative dose-response metrics (BMDL₁₀ / NOAEL / MoE).
- [ ] **🧪 On-Demand Custom Chemical ETL**: Allow experts to submit any CAS Registry Number via the UI to trigger background PubMed ingestion, study-model classification, and Voyage-3 vector indexing.
- [ ] **🔌 External MCP Client Ecosystem**: Extend `mcp_server.py` with Streamable HTTP / SSE transport so external AI agents (e.g., Claude Desktop, Codex CLI) can securely query curated KCC evaluations via bearer tokens.
- [ ] **🔄 Scheduled Incremental Literature Sync**: Add automated background jobs to periodically ingest newly published PubMed studies and updated Scimago SJR journal rankings.

---

## 11. Disclaimer & License

### ⚠️ Toxicological Assessment & AI Disclaimer
All literature retrieval results, 10 KCC Weight-of-Evidence scores, hazard classifications, Public Health Summaries, Expert Regulatory Reports, and Dr. Manhattan AI responses generated by **KCC ToxProfiler** are synthesized from publicly available scientific abstracts (PubMed) using automated information retrieval and Large Language Models. They are intended **strictly for academic research, systematic literature review assistance, and public science communication**.

Outputs from this platform **do not constitute and must not replace** official regulatory hazard assessments or carcinogenicity classifications issued by authorities such as IARC, US EPA, EFSA, or national regulatory bodies, nor should they be used as clinical medical advice or legal evidence. Users are advised to verify all claims against the original peer-reviewed publications via the built-in **PMID citation traceability** feature and consult qualified toxicologists or healthcare professionals.

### 📄 License
This project is licensed under the [MIT License](./LICENSE).