<div align="center">

# ⚛️ KCC ToxProfiler — 致癌物關鍵特徵歸納與風險評估平臺

**結合二階段混合式 RAG、IARC 10 KCCs 證據權重計分與 FastMCP 智能助理的毒理學系統性文獻回顧平臺**

[繁體中文](./README.md) | [English](./README.en.md)

![Vue 3](https://img.shields.io/badge/Frontend-Vue%203%20%2B%20Vite-4FC08D?logo=vuedotjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/Backend-FastAPI%20%2B%20FastMCP-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL%20%2B%20pgvector-336791?logo=postgresql&logoColor=white)
![Gemini](https://img.shields.io/badge/LLM-Google%20Gemini%20API-4285F4?logo=google&logoColor=white)
![Voyage AI](https://img.shields.io/badge/Embedding-Voyage--3%20(1024d)-10B981)
![Docker](https://img.shields.io/badge/Deploy-Docker%20Compose%20on%20AWS%20EC2-2496ED?logo=docker&logoColor=white)

> 🔗 **線上體驗網址 (Live Demo)**：`https://kcc-toxprofiler.dcdwayne.com/`

</div>

---

## 1. 專案簡介與快速測試

**KCC ToxProfiler** 是一個專為毒理學專家、法規評估人員與一般大眾打造的 **致癌物危害辨識（Hazard Identification）自動化評估平臺**。系統以國際癌症研究機構（IARC）定義之 **10 大致癌關鍵特徵（10 Key Characteristics of Carcinogens, 10 KCCs）** 為核心框架，自動化整合 PubMed 科學文獻檢索、語意切片向量召回、Cross-Encoder 精準重排、證據權重（Weight of Evidence, WoE）量化計分，並透過 LLM 生成「民眾科普版」與「專家法規版」中英雙語報告，最終透過內建 **FastMCP** 工具的專屬 AI 助理 **Dr. Manhattan** 提供實證風險問答。

### 🚀 如何快速測試（30 秒體驗 Dr. Manhattan 智能助理）

無須繁瑣設定，進入線上平臺後可立即依以下兩種模式體驗 **Dr. Manhattan**：

#### 模式 A：訪客快速導覽（免註冊、0 秒回應、0 Token 消耗）
1. 開啟平臺，於登入彈出視窗點擊 **「👤 以『訪客』身份進入」**（或於右上角點擊 **`EN` / `中文`** 自由切換雙語介面）。
2. 在 **Dr. Manhattan** 對話視窗中點選視角：**「一般民眾」** 或 **「專家」**。
3. 點選目標化學物質（例如：`苯駢芘 / Benzo[a]pyrene`、`全氟辛酸 / PFOA` 等已於歷史紀錄綁定之物質）。
4. 點擊任一張**預設主題卡片按鈕**（如「主要暴露途徑」或「10 KCCs 分析成果詳解」），即可 0 秒讀取快取章節報告。
   - 💡 **互動彩蛋**：切換至「專家」視角後，點擊報告內藍底 APA 引用標籤（如 `(Author et al., 2022)`），懸浮卡片將**自動定住**，方便直接反白複製原始 **PMID** 代碼進行文獻溯源！

#### 模式 B：會員 / 專家自由提問與額度保護網測試
1. 點擊右上角 **「登入 / 註冊」**，使用測試帳號登入（或申請帳號由管理員核准）。
2. 選定視角與化學物質後，即可解鎖底部輸入框進行自由提問（單次限 200 字）：
   - **報告內提問測試**：輸入 `「苯駢芘在哪些 KCC 機轉證據最強？」` $\rightarrow$ 觀察模型於數秒內引用實證報告精簡條列回覆。
   - **閉卷防幻覺測試（超綱攔截）**：輸入無關問題如 `「今天台北天氣如何？」` $\rightarrow$ 系統將觸發閉卷防線並統一禮貌拒答，嚴格杜絕 AI 幻覺。
   - **即時額度追蹤測試**：點擊輸入框左下角 **「⚡ 剩餘次數 / 額度」** 按鈕，展開今日剩餘提問次數與真實 Token 消耗雙進度條。

---

## 2. 專案速覽

| 維度 | 規格與實作內容 |
| :--- | :--- |
| **核心方法論** | IARC 10 Key Characteristics of Carcinogens (10 KCCs) 證據權重（WoE）量化模型 |
| **前端技術棧** | Vue 3 (Composition API)、Vite、Vue Router、原生 Reactive Store (`authStore` / `i18nStore`)、完整桌機 / 平板 / 手機 RWD |
| **後端技術棧** | Python FastAPI、SQLAlchemy ORM、FastMCP、Starlette `SessionMiddleware` (`itsdangerous` 簽章)、`ThreadPoolExecutor` 平行處理 |
| **AI 與檢索引擎** | Voyage AI (`voyage-3` 1024 維向量)、`pgvector` HNSW 餘弦相似度召回、Cross-Encoder 二階段重排、Google Gemini API（多模型分流與自動備援） |
| **資料庫架構** | PostgreSQL 15 + `pgvector` 擴充，共 **13 張核心資料表**（涵蓋文獻、向量、評估證據池、RBAC 與每日 Token 額度） |
| **權限與安全 (RBAC)** | 四級角色（系統管理者、專家、會員、訪客）、申請審核制、即時停權同步、登入稽核 Log、五層 Gemini API 額度保護網 |
| **多語系支援** | 全站繁體中文 / 英文即時切換，支援單一化學物質於歷史紀錄中獨立建立並同時綁定「1 份中文報告 ＋ 1 份英文報告」 |
| **雲端部署** | Cloudflare (DNS / HTTPS) $\rightarrow$ AWS EC2 Docker Compose 三容器架構（`Nginx+Vue3`、`FastAPI+FastMCP`、`PostgreSQL+pgvector`） |

---

## 3. 解決什麼問題？

傳統毒理學家在進行致癌物危害辨識與系統性文獻回顧（Systematic Review）時，面臨四大瓶頸，本平臺提供端到端的工程解法：

- **📚 文獻海撈針與跨模型篩選耗時**：單一化學物質在 PubMed 動輒數千篇文獻，人工辨識「人體流行病學 (Cohort) / 動物實驗 (In Vivo) / 細胞實驗 (In Vitro)」與期刊等級 (SJR Q1–Q4) 極度耗時 $\rightarrow$ **透過自動化 ETL 與 MeSH/摘要分類器，將數週的初篩縮短至秒級**。
- **🔬 關鍵詞搜尋漏抓機轉語意**：傳統布林檢索容易漏掉同義詞或隱含致癌機轉描述 $\rightarrow$ **導入 1024 維 `pgvector` 語意召回 ＋ Cross-Encoder 重排，自動將摘要句子精準對齊至 10 大 KCC 機轉，並於原文高亮標示命中片段**。
- **🗣️ 專家報告艱澀、科普溝通斷層**：法規毒理報告難以讓一般民眾理解日常風險，而科普文章又缺乏文獻溯源 $\rightarrow$ **同一證據池自動產出「民眾科普版（3 章節）」與「專家法規版（4 章節含 APA 7th 與 PMID 溯源）」，並以 Dr. Manhattan 提供分眾互動問答**。
- **💸 開放式 LLM 容易產生幻覺與 API 帳單暴衝**：直接串接通用 LLM 容易捏造毒理數據或遭惡意刷取額度 $\rightarrow$ **採「閉卷實證限制（Closed-Book Grounding）」強制僅引用審定報告，並建立五層 RBAC 額度保護網與 0 Token 快取主題按鈕**。

---

## 4. 專案核心亮點

- **⚡ 雙階段混合式 RAG 與漸進式解鎖體驗**：結合 `pgvector` HNSW 向量召回與 Cross-Encoder 二階段精排；背景逐一檢索 KC01～KC10 時，前端每 1.5 秒輪詢並即時以彈跳動畫逐顆點亮已就緒的 KCC 按鈕，大幅降低等待焦慮。
- **🚀 五大報告生成加速與體感優化策略**：
  1. **雙執行緒平行生成與獨立解鎖**：透過 `BackgroundTasks` 與 `ThreadPoolExecutor` 平行執行 `generate_public_report` 與 `generate_expert_report`，篇幅較短的民眾版率先寫入 DB 解鎖前端閱讀，等待時間體感減半。
  2. **精準 RAG Context 上限控制**：設定 `PUBLIC_MAX_PAPERS_PER_KCC = 1` 與 `EXPERT_MAX_PAPERS_PER_KCC = 3`，降低 Prefill 延遲並避免長文本「重點迷失（Lost in the middle）」。
  3. **報告 / 聊天專用模型池分流**：報告採用高推理品質的 `REPORT_MODELS`，聊天室採用極速 `CHAT_MODELS` 搭配 `thinking_budget=0` 關閉隱藏思考鏈與 `max_output_tokens=600`，實現 1.5～3 秒極速回覆。
  4. **0 秒無縫模型備援與順暢模型記憶 (`_FASTEST_MODEL_INDEX`)**：遭遇 HTTP 429/503 時不原地重試，0 秒切換備援模型並記憶最快節點。
  5. **付費層級高併發配額**：整合 Google Cloud Billing Tier 1 突破免費版 RPM/TPM 限制，支撐多執行緒平行生成與高頻問答。
- **📌 全站互動式「點擊定住複製」文獻溯源 (`GlobalPinTooltip`)**：解決原生 CSS `::after` 偽元素無法反白複製的痛點。滑鼠移至專家報告的 APA 引用或摘要黃色高亮句子可即時預覽，**點擊即可固定視窗自由選取複製 PMID**，點擊空白處自動收合。
- **🛡️ 四級 RBAC 權限管理與五層 API 額度保護網**：
  - 採用 Starlette `SessionMiddleware` + PostgreSQL 即時狀態查驗，支援管理員在後台執行**權限核准、角色升降級、帳號停權（即時踢除生效）、一鍵重置會員額度與時間區間登入稽核**。
  - 內建「訪客硬攔截 $\rightarrow$ 5 秒連點冷卻 $\rightarrow$ 會員每日 10 次 / 50,000 Tokens 上限 $\rightarrow$ 全站 100 萬 Tokens 總熔斷線 $\rightarrow$ 200 字上限與 `<user_query>` 防 Prompt Injection 隔離」。
- **🌐 零 Schema 變動的中英雙語獨立報告與全站 RWD**：
  - 善用 `evaluations.filter_criteria` (`JSONB`) 儲存語系標籤（`zh` / `en`），免改資料表結構即可讓單一化學物質在歷史紀錄中同時綁定「1 份中文 ＋ 1 份英文」代表評估，Dr. Manhattan 嚴格依當前介面語系提供對應物質與語言報告。
  - 全面適配桌機、平板（`600px < width <= 1200px`）與手機（`360px < width <= 600px`），寬表格支援觸控平滑左右拖曳。

---

## 5. 功能展示與 API 互動時序

### 5.1 階段一：初步條件檢索與 10 KCC 系統性文獻回顧

專家於首頁選定目標化學物質（自動展開 CAS 與同義詞）、出版年份、最低引用數、文獻類型與 SJR 期刊分級（Q1–Q4），預覽篇數後啟動二階段混合式 RAG 檢索。進入系統性文獻回顧頁面後，可依實驗模型（Cohort / In Vivo / In Vitro）、適配度百分比進階過濾，或點擊文獻檢視摘要中的黃色 KCC 命中片段並手動精鍊證據池。

> 🎬 **操作示範 GIF**
> ![初步條件檢索與系統性文獻回顧操作示範](./docs/gifs/demo_1_search_review.gif)

#### API 呼叫時序圖：條件檢索、混合式 RAG 與文獻精鍊
![API 時序圖 1：條件檢索與系統性文獻回顧](./docs/images/seq_1_search_and_review.png)

---

### 5.2 階段二：10 KCC 證據權重統合分析與雙軌 AI 報告

點擊「執行統合分析」後，後端於 0.05 秒內依據實驗模型權重（Cohort: 10 分、In Vivo: 7 分、In Vitro: 3 分）、期刊等級與適配度完成 10 KCC 算分與總體危害分數（Hazard Score 0–100），前端瞬間呈現 10 KCC 儀表板；同時背景透過雙執行緒平行呼叫 Gemini API，率先解鎖「民眾版科普報告」，緊接著解鎖含互動式 APA 7th 引用與 PMID 溯源的「專家版法規報告」。

> 🎬 **操作示範 GIF**
> ![統合分析儀表板與雙軌報告操作示範](./docs/gifs/demo_2_meta_reports.gif)

#### API 呼叫時序圖：WoE 量化計分與雙軌報告非同步生成
![API 時序圖 2：統合分析與雙軌報告生成](./docs/images/seq_2_meta_analysis.png)

---

### 5.3 階段三：Session RBAC、Dr. Manhattan (FastMCP) 問答與額度保護網

透過「歷史紀錄管理」勾選各化學物質之代表性評估單（支援中、英各綁定一筆）後，**Dr. Manhattan** 透過 FastMCP 工具讀取實證知識庫：
- **情境 A（點擊主題卡片按鈕）**：所有角色（含訪客）皆可免費無限點擊，後端直接切分快取報告回傳（0 秒延遲、0 Token 消耗）。
- **情境 B（自由輸入提問）**：僅開放會員、專家與管理員使用，經五層防護與額度檢查後，由高速聊天模型依據閉卷報告回覆並即時扣抵更新 `user_daily_quotas`。

> 🎬 **操作示範 GIF**
> ![Dr. Manhattan 雙語問答與額度追蹤操作示範](./docs/gifs/demo_3_dr_manhattan_chat.gif)

#### API 呼叫時序圖：RBAC 驗證、FastMCP 問答與五層額度防線
![API 時序圖 3：Dr. Manhattan 問答與 RBAC 額度控制](./docs/images/seq_3_chat_and_rbac.png)

---

## 6. 系統與前端架構

### 6.1 雲端與容器系統架構

系統部署於 AWS EC2 並由 Docker Compose 編排三大核心容器，前端流量經由 Cloudflare DNS/HTTPS 進入 Nginx 反向代理，後端整合 FastAPI 與 FastMCP 並對接 PostgreSQL (`pgvector`) 及三大外部 API。

![系統雲端架構圖](./docs/images/system_architecture.png)

| 架構層級 | 元件 / 容器名稱 | 技術與職責說明 |
| :--- | :--- | :--- |
| **邊緣安全層 (Ingress)** | **Cloudflare** | 提供 DNS 解析、DDoS 防護與 HTTPS / SSL 加密傳輸終止。 |
| **前端與代理容器** | **`tox-frontend-nginx`** (`Nginx + Vue 3`) | 託管 Vite 打包後的 Vue 3 靜態資源，並將 `/api/*` 請求反向代理至後端容器（Port 8000）。 |
| **後端核心容器** | **`tox-backend`** (`FastAPI + FastMCP`) | 提供檢索、文獻回顧、統合算分、背景雙軌報告生成、Session RBAC 守衛、額度管控與 FastMCP 知識庫工具。 |
| **資料庫容器** | **`tox-postgres`** (`PostgreSQL 15 + pgvector`) | 儲存 13 張關聯式資料表，並透過 `pgvector` HNSW 索引執行 1024 維語意向量高速餘弦相似度查詢。 |
| **外部資料與 AI 服務** | **PubMed / Voyage AI / Gemini API** | PubMed E-utilities 提供文獻來源；Voyage AI (`voyage-3`) 提供文本向量化；Gemini API 驅動雙軌報告與 Dr. Manhattan 對話。 |

---

### 6.2 前端組件架構

前端採用 **Vue 3 Composition API** 搭配輕量級全域反應式狀態管理（`authStore.js` 與 `i18nStore.js`），避免引入過重的第三方依賴；所有頁面共用頂層導覽列、登入註冊彈窗、步驟式雙語使用說明與全站「點擊定住複製」懸浮提示組件。

![前端組件架構圖](./docs/images/frontend_architecture.png)

- **全域狀態層 (`src/utils`)**：`authStore.js` 同步後端 Session 與四級角色權限；`i18nStore.js` 驅動全站繁中 / 英文即時切換與化學物質名稱映射。
- **路由守衛 (`router/index.js`)**：於頁面渲染前依 RBAC 規則攔截未授權存取（例如限制會員/訪客存取 `/history` 或 `/account`）。
- **全域共用組件 (`src/components`)**：`Nav.vue`（動態權限導覽列）、`AuthModal.vue`（登入 / 註冊 / 訪客入口）、`InfoGuideModal.vue`（Step 1~5 雙語操作說明）、`GlobalPinTooltip.vue`（APA 引用與 PMID 點擊定住複製）。
- **六大功能視圖與子組件 (`src/views`)**：涵蓋 `HomeView`、`SystematicReview`（含列表列與摘要詳情彈窗）、`MetaAnalysis`（含 10 KCC 儀表板與民眾/專家打字機報告）、`HistoryView`、`ChatAdvisorView` 與 `AccountManageView`。

---

## 7. 資料來源、ETL 管線與資料模型

### 7.1 資料來源與 ETL 向量管線流程

系統整合三大權威公開資料源進行自動化 ETL 與向量索引建置：
1. **PubMed E-utilities API**：依據目標化學物質（`target_chemicals`）之 CAS 與同義詞抓取毒理文獻標題、摘要、作者機構、MeSH 詞彙與引用次數。
2. **Scimago Journal Rank (SJR CSV)**：匯入國際期刊 ISSN 與 Q1–Q4 分級、SJR 分數與 H-index，於文獻入庫時自動對應期刊影響力。
3. **IARC 10 KCCs 機轉定義庫**：將 10 大致癌關鍵特徵拆解為標準化語意查詢句，與切分後的文獻摘要切片一併經由 **Voyage AI (`voyage-3`)** 轉為 1024 維向量並建立 `HNSW` 索引。

![ETL 與向量索引流程圖](./docs/images/flow_chart_2.png)

---

### 7.2 資料庫實體關聯圖 (ERD)

#### 高階實體關聯總覽（Overview）
實線代表實體外鍵約束（`FOREIGN KEY`），虛線代表透過 `cas_number`、`issn` 與 `query_code` 建立的索引邏輯關聯：

![資料庫高階關聯總覽圖](./docs/images/er-diagram-overview_2.png)

#### 完整 13 張資料表欄位明細（Full Schema ERD）
![資料庫完整實體關聯圖](./docs/images/er-diagram_2.png)

---

### 7.3 核心資料表說明（共 13 張表）

| 資料表分群 | 資料表名稱 | 核心用途與關鍵欄位說明 |
| :--- | :--- | :--- |
| **文獻與語意向量群** | **`target_chemicals`** | 儲存目標化學物質之 `cas_number`、`chemical_name` 與主要名稱／同義詞標記 (`is_primary`)。 |
| | **`journal_rankings`** | 儲存 Scimago SJR 期刊排名資料（`issn` 唯一索引、`quartile` Q1–Q4、`sjr_score`、`h_index`）。 |
| | **`papers`** | 儲存 PubMed 原始文獻中繼資料（`pmid` 唯一索引、`cas_number`、`article_title`、`abstract`、`pub_year`、`citation_count`、`quartile`）。 |
| | **`paper_authors`** | 儲存每篇文獻之作者排序（`author_order`）、姓名（`last_name` / `fore_name`）與機構單位（`affiliation`），用於 APA 7th 引用與彈窗詳情。 |
| | **`paper_models`** | 與 `papers` 1對1 關聯，記錄規則引擎自 MeSH / 摘要辨識出之實驗模型（`model_category`：Human / In Vivo / In Vitro）與基準權重分（`base_score`）。 |
| | **`chunks`** | 儲存文獻摘要之句子級語意切片（`chunk_index`、`char_start`/`char_end`、`chunk_text`）及 1024 維 `embedding vector(1024)`（含 HNSW 餘弦索引）。 |
| **10 KCC 評估證據群** | **`kcc_queries`** | 儲存 IARC 10 KCCs 各機轉分類代碼（`kcc_id`、`kcc_title`、`query_code`）與毒理學查詢敘述（`query_text`）。 |
| | **`kcc_query_embeddings`** | 與 `kcc_queries` 1對1 關聯，預先存放每個 KCC 查詢句的 `vector(1024)` 向量，加速線上召回。 |
| | **`evaluations`** | 記錄每一次危害辨識評估主單（`filter_criteria` JSONB 內含檢索條件與中/英語系 `lang`、`status`、`hazard_score`、`risk_level`、`kcc_scores`、`public_report`、`expert_report`、`is_selected` 綁定狀態）。 |
| | **`evaluation_evidence`** | 儲存該評估單經 RAG 召回與重排後之證據池明細（`max_cosine_score`、`max_rerank_score`、`matched_chunks` JSONB 高亮片段、`is_selected` 專家精鍊開關）。 |
| **RBAC 與額度稽核群** | **`users`** | 儲存註冊帳號資訊（`email`、`password_hash`、`name`、`phone`、`role`、`approval_status`、`account_status`、`login_count`、`approved_at`）。 |
| | **`user_login_logs`** | 記錄所有登入成功、訪客進入與異常攔截（密碼錯誤 / 待審核 / 未通過 / 停用）之來源 `ip_address` 與台灣時區稽核軌跡（刪除帳號時設 `user_id = NULL` 保留軌跡）。 |
| | **`user_daily_quotas`** | 以 `(user_id, usage_date)` 唯一鍵追蹤每位使用者每日 AI 提問次數（`question_count`）、輸入/輸出與總 Token 數（`total_tokens`）及最後提問時間（`last_asked_at` 冷卻判斷）。 |

---

## 8. 本地啟動與開發指南

### 環境需求
- **Docker** 與 **Docker Compose**（推薦一鍵容器化啟動）
- **Node.js 18+** 與 **Python 3.11+**（若需本地端前後端分離開發）
- 外部 API 金鑰：**Google Gemini API Key**（報告生成與對話）、**Voyage AI API Key**（向量索引與檢索）

### 步驟 1：複製專案並設定環境變數

```bash
git clone [https://github.com/dcdwayne/KCC-ToxProfiler.git](https://github.com/dcdwayne/KCC-ToxProfiler.git)
cd KCC-ToxProfiler
```

於專案根目錄建立 `.env` 檔案並填入以下必要參數：

```env
# PostgreSQL 資料庫設定
POSTGRES_USER=postgres
POSTGRES_PASSWORD=your_secure_password
POSTGRES_DB=kcc_toxprofiler
DATABASE_URL=postgresql://postgres:your_secure_password@postgres:5432/kcc_toxprofiler

# Session Cookie 簽章密鑰（建議使用 openssl rand -hex 32 產生）
SESSION_SECRET_KEY=your_random_session_secret_key

# 外部 AI 模型 API 金鑰
GEMINI_API_KEY=your_gemini_api_key
VOYAGE_API_KEY=your_voyage_api_key
```

### 步驟 2：啟動 Docker 容器與初始化資料表

```bash
# 1. 建置並啟動三大核心容器（PostgreSQL+pgvector、FastAPI、Nginx+Vue3）
docker compose up -d --build

# 2. 匯入 13 張資料表結構與 HNSW 向量索引
docker exec -i tox-postgres psql -U postgres -d kcc_toxprofiler < backend/sql/schema.sql
```

啟動完成後即可存取：
- **前端平臺入口**：`http://localhost`
- **後端 Swagger API 互動文件**：`http://localhost:8000/docs`

### 步驟 3：本地端熱重載開發（選用）

若需於本地端即時修改前後端程式碼：

```bash
# 啟動後端 FastAPI（Port 8000）
cd backend
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

# 另開終端機啟動前端 Vue 3 + Vite（Port 5173，自動對接 Port 8000）
cd frontend
npm install
npm run dev
```

---

## 9. 專案目錄結構

<details>
<summary>📂 點擊展開完整專案目錄樹狀圖</summary>

```text
KCC-ToxProfiler/
├── backend/
│   ├── app/
│   │   ├── main.py                      # FastAPI 進入點、CORS 與 SessionMiddleware 設定
│   │   ├── database.py                  # SQLAlchemy Engine 與 SessionLocal 管理
│   │   ├── mcp_server.py                # FastMCP 工具層（對接 Dr. Manhattan 雙語知識庫）
│   │   ├── models/                      # 13 張資料表之 SQLAlchemy ORM 模型定義
│   │   ├── routers/
│   │   │   ├── auth.py                  # 登入、註冊申請、訪客切換與 Session 即時驗證
│   │   │   ├── admin.py                 # 權限核准、角色調整、帳號刪除、額度重置與登入 Log
│   │   │   ├── search.py                # 首頁條件檢索預覽與二階段混合式 RAG 觸發
│   │   │   ├── review.py                # 10 KCC 證據池查詢、進階篩選、人工剔除與統合啟動
│   │   │   ├── meta.py                  # 10 KCC 儀表板、APA 7th 引用轉換與雙軌報告切分
│   │   │   ├── history.py               # 歷史紀錄多維排序、中/英雙語互斥綁定與安全刪除
│   │   │   └── chat.py                  # Dr. Manhattan 問答、0 Token 導覽與五層額度保護網
│   │   └── rag/
│   │       ├── scorer.py                # 10 KCC 證據權重 (WoE) 與總體危害分數算分引擎
│   │       └── generator.py             # Gemini 雙軌中/英文報告平行生成器與模型備援機制
│   └── sql/
│       └── schema.sql                   # PostgreSQL 15 + pgvector 完整 13 表結構匯出檔
├── frontend/
│   └── src/
│       ├── App.vue                      # 根組件、全站 RWD 容器與 GlobalPinTooltip 掛載
│       ├── router/index.js              # Vue Router 與前端 RBAC 路由守衛
│       ├── utils/
│       │   ├── authStore.js             # 全域 Session 與四級角色反應式狀態
│       │   └── i18nStore.js             # 輕量級繁中 / 英文雙語切換引擎
│       ├── components/
│       │   ├── Nav.vue                  # 動態 RBAC 導覽列與中英切換按鈕
│       │   ├── AuthModal.vue            # 登入、註冊（含姓名與電話必填）與訪客入口視窗
│       │   ├── InfoGuideModal.vue       # Step 1~5 雙語系統使用說明彈窗
│       │   ├── GlobalPinTooltip.vue     # 全站 Hover 預覽與點擊定住複製 PMID 提示卡
│       │   ├── SystematicReviewList.vue # 單篇文獻模型、期刊等級與適配度列表列
│       │   ├── PaperDetailModal.vue     # 文獻摘要詳情與黃色 KCC 命中片段定住彈窗
│       │   ├── MetaDashboard.vue        # 10 KCC 證據強度儀表板卡片
│       │   ├── MetaPublic.vue           # 民眾科普版分頁打字機報告視圖
│       │   └── MetaExpert.vue           # 專家法規版分頁報告與互動式 APA 7th 引用視圖
│       └── views/
│           ├── HomeView.vue             # Step 1：化學物質與初步條件檢索頁
│           ├── SystematicReview.vue     # Step 2：10 KCC 系統性文獻回顧頁
│           ├── MetaAnalysis.vue         # Step 3：統合分析與雙軌報告頁
│           ├── HistoryView.vue          # Step 4：歷史紀錄管理與 FastMCP 綁定頁
│           ├── ChatAdvisorView.vue      # Dr. Manhattan 智能助理對話與額度追蹤頁
│           └── AccountManageView.vue    # Step 5：帳號核准、額度管理與登入稽核頁
├── plugin/
│   └── skills/tox-advisor/SKILL.md      # Dr. Manhattan 閉卷回答規範與防幻覺系統指令
├── docs/
│   ├── images/                          # 系統架構、前端組件、ETL、ERD 與 API 時序圖
│   └── gifs/                            # 各模組動態操作展示 GIF
├── docker-compose.yml                   # 本地 / 開發容器編排設定
└── docker-compose.ec2.yml               # AWS EC2 正式環境三容器部署設定
```

</details>

---

## 10. 未來擴充藍圖 (Roadmap)

- [ ] **📄 評估報告一鍵匯出（PDF / Word `.docx`）**：支援將專家版與民眾版統合分析報告、10 KCC 儀表板圖表與 APA 7th 參考文獻清冊直接匯出為正式檔案，便於法規審查與學術歸檔。
- [ ] **📖 PubMed Central (PMC) 全文深度解析**：從現有摘要（Abstract）層級延伸至開放取用全文（Methods / Results 段落），強化劑量效應（BMDL₁₀ / NOAEL）與暴露邊際（MoE）數值的自動萃取精度。
- [ ] **🧪 動態新增自訂化學物質（On-Demand ETL）**：開放專家於前端輸入任意 CAS 號碼後，由背景排程自動觸發 PubMed 抓取、模型分類與 Voyage-3 向量化入庫。
- [ ] **🔌 外部 MCP Client 生態系整合**：擴充 `mcp_server.py` 支援 Streamable HTTP / SSE 傳輸協定，讓 Claude Desktop、Codex CLI 等外部 AI Agent 可直接透過授權金鑰查詢本平臺的實證毒理知識庫。
- [ ] **🔄 定期增量文獻更新排程**：導入排程機制定期同步 PubMed 最新發表文獻與年度 Scimago SJR 期刊排名，維持證據池的時效性。

---

## 11. 免責聲明與授權條款

### ⚠️ 毒理學評估與 AI 免責聲明 (Disclaimer)
本平臺（**KCC ToxProfiler**）所呈現之文獻檢索結果、10 KCC 證據權重量化分數、危害分級、民眾科普摘要、專家法規報告以及 Dr. Manhattan 智能助理之所有回覆，皆係基於公開學術文獻（PubMed）透過資訊檢索與大型語言模型輔助整理而成，**僅供學術研究、毒理學系統性文獻回顧輔助與科普教育參考**。

本系統之輸出結果**不構成且不取代**國際癌症研究機構（IARC）、美國環保署（US EPA）、歐盟食品安全局（EFSA）或各國主管機關之正式法規毒理評估與致癌性分級，亦**不得作為臨床醫療診斷、治療或法律裁量之依據**。使用者引用相關數據與結論前，請務必透過本平臺提供之 **PMID 文獻溯源功能**查閱原始同行審查論文並諮詢專業毒理學家或醫療人員。

### 📄 授權條款 (License)
本專案採用 [MIT License](./LICENSE) 授權條款。