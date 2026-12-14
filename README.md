### Aryan Nirmal

**Product Engineer** — I ship production systems: my own SaaS products, client deployments, and AI systems with evals to prove they work.

B.Tech Computer Science & Engineering, graduating Jun 2027 · Bengaluru / Remote.

- **Email:** aryannirmal1109@gmail.com
- **LinkedIn:** [linkedin.com/in/aryannirmal](https://linkedin.com/in/aryannirmal)
- **Portfolio:** [portfolio-eta-umber-32.vercel.app](https://portfolio-eta-umber-32.vercel.app)

---

### AI Systems (Open Source, With Evals)

| Repository | Focus | Stack | Links |
| --- | --- | --- | --- |
| **Reprofix** | Self-verifying coding agent — reproduces the bug before any edit, writes the smallest fix, proves it with before/after tests. **18/20** real bugs reproduced, **15/20 shipped**, ~**₹0.94/fix** | Python, FastAPI, pytest | [Code](https://github.com/aryan-nirmal/reprofix) |
| **llm-router** | Multi-model LLM gateway — routing by cost/quality/latency, semantic caching (TF-IDF, **0.85** threshold), fallback, per-request cost/latency logging. **50/50** routing eval, **11/11 tests** | Python, FastAPI | [Code](https://github.com/aryan-nirmal/llm-router) |
| **Distributed Task Queue** | Priority scheduling (`ZSET`), exponential backoff retries, per-worker rate limiting & live SSE dashboard — **~2,350 terminal tasks/min** across 4 workers, **4,700 attempts/min** under 50% failure injection — reproducible benchmarks in repo | Python, FastAPI, Redis, Docker | [Live](https://distributed-job-queue-system-chi.vercel.app) · [Code](https://github.com/aryan-nirmal/distributed-job-queue-system) |
| **LLM Observability Platform** | FastAPI middleware logging tokens, spend, and p50/p95 latency — diagnosed blocking-call serialization, fixed async + non-blocking logging: **2.9 → 29.5 req/s**, **~86% lower p95**, before/after benchmarks in repo | Python, FastAPI, SQLAlchemy | [Code](https://github.com/aryan-nirmal/llm-observability-platform) |
| **Offline LLM CLI** | Local-first CLI inference wrapper with session persistence via Ollama | Python, Ollama | [Code](https://github.com/aryan-nirmal/offline-llm-cli) |

---

### Shipped Production Work

Active SaaS and client production repositories are private for customer and IP security; live deployments and engineering scope below:

| Product | What It Does | Stack & Engineering Ownership | Live |
| --- | --- | --- | --- |
| **CertiFast** | Credential issuance infrastructure — signed with a sports organisation spanning **200 districts**, **1,000+ certificates issued**, every one SHA-256 verifiable. Digitize template from scan/photo → generate from Excel/CSV → verify → print → bulk email (batches of 100, idempotent retry) → reissue | React, Vite, `JSZip`, `jsPDF`, `xlsx`, Supabase, **Razorpay**, Resend — custom `.pptx` OOXML parser (EMU scaling & split merge-tag reassembly), zero roster data leaves the browser | [Live Demo](https://certificate-generator-one-rosy.vercel.app) |
| **Tablo** | QR loyalty SaaS for restaurants and cafés — built, launched and operated. Guest scans a table QR, leaves a Google review, collects stamps and scratch-card rewards; merchants ran campaigns, rewards, staff terminals, CRM and analytics from one dashboard. The business didn't find its market; the lessons in merchant onboarding, retention loops and production hardening did | React 19, Vite, Supabase (Auth, Postgres **RLS**), Vercel, Cloudflare — server-side scan tokens, staff **RBAC**, **HMAC-SHA256** POS webhook verification, audited **172k Cloudflare requests** hardening production | [tablo.co.in](https://tablo.co.in) |
| **Mr. Crafter** *(Client)* | D2C craft & gifting marketplace — operating **1 year**, **~50 orders/month**, **~600 orders** fulfilled | React, Vite, Node.js, Supabase, **Razorpay**, **Shiprocket** — catalog, checkout, wishlist, order fulfillment, inventory & promotions admin | [mrcrafter.in](https://mrcrafter.in) |
| **Defence Simplified** *(Client)* | EdTech platform & timed psychometric exam portal for NDA/CDS/SPI prep — **100+ candidates tested**, 1-page A4 candidate dossier reports | React, TypeScript, Vite, Supabase — timed exam runner, printable report workflows, SQL migrations & RLS | [defencesimplified.in](https://defencesimplified.in) |
| **Pickle Haus** *(Client)* | Production storefront rebuild for a live consumer brand | Next.js, TypeScript — end-to-end rebuild & production launch | [picklehaus.in](https://picklehaus.in) |
| **Sideline Media** *(Client)* | Marketing site + admin CMS for a pickleball media production house | Next.js 14, TypeScript, Tailwind CSS, Framer Motion — custom `/admin` dashboard & API routes | [Live](https://sideline-media-web.vercel.app) |

---

### Core Stack

- **Frontend:** TypeScript, JavaScript (ES6+), React, Next.js, Vite, Tailwind CSS
- **Backend & Data:** Node.js, Python, FastAPI, PostgreSQL, Supabase (Auth, RLS, RPCs), Redis, Docker
- **AI/LLM:** LLM routing & fallback, semantic caching, evaluation harnesses, agent tool loops, cost/latency observability
- **Commerce & Infra:** Razorpay, Shiprocket, Google OAuth, HMAC webhooks, Vercel, Cloudflare

Open to product engineering and forward-deployed engineering roles.
