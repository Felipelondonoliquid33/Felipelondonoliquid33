<div align="center">
  <img src="https://raw.githubusercontent.com/Felipelondonoliquid33/Felipelondonoliquid33/main/assets/hero-banner.svg?v=2" alt="Felipe Londoño Humar — AI Product Manager &amp; AI Product Delivery Lead" width="100%" />
  <br/><br/>
  <a href="https://www.linkedin.com/in/felipe-londo%C3%B1o-humar/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://www.sigillabs.agency"><img src="https://img.shields.io/badge/Sigil_Labs-Agency-111827?style=for-the-badge&logo=vercel&logoColor=white" alt="Sigil Labs" /></a>
  <a href="https://github.com/Felipelondonoliquid33/sigil-product-os"><img src="https://img.shields.io/badge/Framework-Sigil_Product_OS-0EA5E9?style=for-the-badge" alt="Sigil Product OS" /></a>
  <a href="https://www.linkedin.com/in/felipe-londo%C3%B1o-humar/"><img src="https://img.shields.io/badge/CertiProf-AIGPC™_Certified-10B981?style=for-the-badge" alt="AIGPC Certified" /></a>
</div>

<br/>

<img src="https://raw.githubusercontent.com/Felipelondonoliquid33/Felipelondonoliquid33/main/assets/impact-metrics.svg?v=2" alt="Verified Production Impact Metrics" width="100%" />

---

### About Me

- **AI Product Manager & AI Product Delivery Lead** translating business and learner needs into scoped bets, clear acceptance criteria, automated quality gates, and working production releases.
- **Production AI & Agentic Systems:** shipping grounded Hybrid RAG microservices (BM25 + dense vector embeddings), operational eval suites, and enterprise AI enablement agents (Azure AI Foundry / Copilot Studio).
- **EdTech & Open LMS Ecosystems:** deep domain leadership across Moodle 5.2+, Blackboard Ultra, LTI 1.3 Advantage, xAPI 2.0, and WCAG 2.2 AA accessibility — without touching LMS core code.
- **Commercial & Solutions DNA:** background in consultative sales, technical discovery, live executive demos, cloud cost modeling, RFPs, and adoption handover.
- **Governance-First Delivery:** **CertiProf AIGPC™** certified; working fluency across Python, TypeScript, SQL, Docker, and CI gates to keep technical tradeoffs legible between business, engineering, QA, and customers.

### Stack & Capabilities

<img src="https://raw.githubusercontent.com/Felipelondonoliquid33/Felipelondonoliquid33/main/assets/tech-stack.svg?v=1" alt="Capabilities and Tech Stack — AI, Product Governance, EdTech, Frontend, Data/Cloud, Solutions Engineering" width="100%" />


---

### Operating Model — Liquid AI Product Delivery

I lead digital product and AI delivery from commercial discovery through verified production releases. My operating framework, **[`sigil-product-os`](https://github.com/Felipelondonoliquid33/sigil-product-os)**, separates **Product & Delivery Governance** from **Engineering Execution** (`hola-ai` XP/TDD) so every release is scoped by fixed appetite, de-risked by Pre-Mortems, and verified end-to-end before handoff.

<img src="https://raw.githubusercontent.com/Felipelondonoliquid33/Felipelondonoliquid33/main/assets/sigil-pulses.svg?v=2" alt="Sigil Product OS — 5 Liquid Pulses" width="100%" />

---

### Interactive Production Case Studies *(click to expand)*

<details open>
<summary><strong>1. Production Hybrid RAG AI Tutor — Praxuz Microservice</strong> &nbsp;<code>BM25 + Vectors · MRR 0.458→0.597 · ~290ms Retrieval · 39 MiB RAM</code></summary>
<br/>

- **Problem:** Deliver grounded, fast learner and staff support over a live EdTech campus without risking write access to production Moodle/WordPress systems.
- **Architecture (v1.1.0 Hybrid Upgrade):** Read-only, non-root Docker microservice (**39 MiB / 256 MiB RAM**) combining **BM25 lexical search + dense vector embeddings (`openai/text-embedding-3-small`)** stored in embedded **SQLite + NumPy** (**195 vectors** + multimedia tutorials). Zero Docker socket exposure; zero LMS/CMS write credentials; instant kill switch (`HYBRID_EMBEDDINGS=0`) with graceful fallback to BM25.
- **Verified Production Metrics:** Holdout paraphrase Top-5 improved **6/12 → 9/12**, **MRR 0.458 → 0.597 (+30.3%)**, **42/42** coverage, **35/35** live baseline evals, **~290 ms** hybrid retrieval, **0 restarts**, formally handed over to client on Dec 1, 2026.
- **Explore Blueprint:** [`edtech-rag-tutor-blueprint`](https://github.com/Felipelondonoliquid33/edtech-rag-tutor-blueprint)

</details>

<details>
<summary><strong>2. LMS-Agnostic AI Learning Suite Protocol</strong> &nbsp;<code>LTI 1.3 Advantage · xAPI 2.0 · Multi-Tenant PostgreSQL · Cloud / Ollama</code></summary>
<br/>

- **Problem:** Modernize LMS learning experiences with adaptive AI without modifying fragile LMS core code or locking institutions into a single vendor.
- **Architecture:** Open-standards protocol (**LTI 1.3 Advantage + xAPI 2.0**) validated first on Moodle 5.2+ and designed for Blackboard, Canvas, D2L, and B2B portals. Includes Socratic AI guardrails, SME human-in-the-loop authoring, multi-tenant isolation, and switchable cloud/local (Ollama) inference.
- **Explore Architecture:** [`lms-ai-suite-architecture`](https://github.com/Felipelondonoliquid33/lms-ai-suite-architecture) *(implementation repo kept private)*

</details>

<details>
<summary><strong>3. Enterprise AI Enablement — Blackboard</strong> &nbsp;<code>Azure AI Foundry · SharePoint · Teams · -60% Support Queries</code></summary>
<br/>

- **Delivery:** Deployed an **Azure AI Foundry** agent connected to SharePoint and Teams for sales enablement — reducing support queries by **60%** across the AI-supported knowledge ecosystem.
- **Scale & Adoption:** Designed an AI-assisted instructional-design audit pipeline across **~40 courses** (20 refined with SMEs, 17 co-created programs), increased course completion by **+40%** via gamified microlearning, and built **Blackboard Nexus** (Python + Blackboard REST API).
- **Explore Blueprint:** [`ai-enablement-nexus-blueprint`](https://github.com/Felipelondonoliquid33/ai-enablement-nexus-blueprint)

</details>

<details>
<summary><strong>4. Production Campus &amp; Digital Recovery — Praxuz &amp; Pacifista (Sigil Labs)</strong> &nbsp;<code>Moodle 5.2+ · WooCommerce SSO · 0 WCAG AA · 4,229 Restored Articles</code></summary>
<br/>

- **Praxuz Campus:** Delivered production Moodle 5.2+ campus + WooCommerce storefront connection with SSO; custom theme audit verified **0 WCAG AA contrast issues across 26 light/dark pages**.
- **Pacifista Recovery:** Restored **4,229 publications** after server and backup loss, preserved historical URLs, built a searchable Memory Center, and delivered **11 newsroom tutorials** enabling full editorial independence.
- **Explore Case Study:** [`pacifista-digital-recovery-case-study`](https://github.com/Felipelondonoliquid33/pacifista-digital-recovery-case-study)

</details>

---

### Featured Public Repositories

| Repository | Focus | What You'll Find |
|---|---|---|
| **[`sigil-product-os`](https://github.com/Felipelondonoliquid33/sigil-product-os)** | AI Product Delivery | 5-Pulse liquid methodology, `SKILL.md` for AI agents, Signal Brief & Bet Pitch templates. |
| **[`edtech-rag-tutor-blueprint`](https://github.com/Felipelondonoliquid33/edtech-rag-tutor-blueprint)** | Production Hybrid RAG | BM25 + dense vector embeddings (SQLite/NumPy, 195 vectors, MRR 0.458→0.597, ~290ms, 39 MiB RAM). |
| **[`lms-ai-suite-architecture`](https://github.com/Felipelondonoliquid33/lms-ai-suite-architecture)** | Open LMS Protocol | LMS-agnostic LTI 1.3 + xAPI 2.0 + multi-tenant AI learning suite blueprint. |
| **[`ai-enablement-nexus-blueprint`](https://github.com/Felipelondonoliquid33/ai-enablement-nexus-blueprint)** | Enterprise AI Enablement | AI course auditor (~40 courses), Nexus REST automation, Azure AI Foundry (-60% queries). |
| **[`pacifista-digital-recovery-case-study`](https://github.com/Felipelondonoliquid33/pacifista-digital-recovery-case-study)** | Crisis Delivery | 4,229 publications restored, searchable Memory Center, 11 newsroom guides. |
| **[`sigil.labs-agency`](https://github.com/Felipelondonoliquid33/sigil.labs-agency)** | Agency Platform | Production web platform for Sigil Labs (`sigillabs.agency`). |
| **[`synapsisacademy`](https://github.com/Felipelondonoliquid33/synapsisacademy)** | EdTech Product Concept | Bilingual AI-powered virtual learning academy showcase. |

---

<div align="center">
  <sub><strong>Bogotá, Colombia</strong> · Bilingual (English C2 / Spanish Native) · AI Product Manager · AI Project Manager · AI Delivery Lead</sub>
</div>
