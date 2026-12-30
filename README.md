<div align="center">
  <img src="assets/banner.svg" alt="David Kuro Zipamone — Backend and Full-Stack Engineer" width="100%" />
</div>

### Backend & full-stack engineer building reliable, well-tested platforms.

I work mainly with **Python/Django** on the backend and **TypeScript/Next.js** on the frontend. My recent work is in healthcare and recruitment platforms where tenant isolation, auditable workflows, and automation that stays under human control are non-negotiable.

<p>
  <a href="mailto:ozdgreatone@gmail.com"><img src="https://img.shields.io/badge/Email-ozdgreatone%40gmail.com-0B1729?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://www.linkedin.com/in/david-o-zipamone-a56713219/"><img src="https://img.shields.io/badge/LinkedIn-David_Zipamone-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://medium.com/@ozdgreatone"><img src="https://img.shields.io/badge/Medium-@ozdgreatone-12100E?style=for-the-badge&logo=medium&logoColor=white" alt="Medium" /></a>
  <img src="https://img.shields.io/badge/Open_to-Remote_%26_International_Roles-2DD4BF?style=for-the-badge" alt="Open to remote and international roles" />
</p>

## Selected work

> **Public now:** [Neon Apex](https://davidoz-creator.github.io/neon-apex/) — a playable browser racing game — and [Relay](https://github.com/Davidoz-creator/relay), a Go event relay with a tested delivery engine. My other strongest recent projects are private client/product repositories; screenshots use demo data, and I am happy to give a walkthrough or live demo on request.

### Neon Apex — original neon night-city arcade racer · [Play now](https://davidoz-creator.github.io/neon-apex/)

[![CI](https://github.com/Davidoz-creator/neon-apex/actions/workflows/ci.yml/badge.svg)](https://github.com/Davidoz-creator/neon-apex/actions/workflows/ci.yml)
[![Play](https://img.shields.io/badge/Play-Live-2dd4bf?logo=githubpages&logoColor=white)](https://davidoz-creator.github.io/neon-apex/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://github.com/Davidoz-creator/neon-apex/blob/main/LICENSE)

![Neon Apex gameplay](assets/neon-apex-gameplay.png)

An original browser racing game built with **Three.js, TypeScript and Vite** — every car, building, texture and sound is generated procedurally, with no copyrighted assets.

- **Play:** weave through four lanes of traffic, chain near misses for up to a x5 combo, flick the handbrake into a smoking drift and bank the points, manage three shields, burn nitrous and chase a saved personal best. Complete three daily missions, claim credits, unlock paint and upgrade nitrous in the garage.
- **Feel:** low-poly 3D sports car, scrolling neon skyline, custom sky shader, chase camera with speed-based FOV and impact shake, exhaust flames, speed streaks and a Web Audio engine/crash soundscape.
- **Engineering:** pure rules and progression modules separated from the renderer; 27 Node tests covering physics, slip-angle drift/banking, nitro tiers, near-miss combos, collisions, spawn logic, daily missions, credits and purchases; pooled sprite tyre smoke, Web Audio engine/squeal synths, keyboard + touch controls, responsive HUD and garage; **CI and GitHub Pages deployment green** (v0.3.0 released).
- **Live:** [davidoz-creator.github.io/neon-apex](https://davidoz-creator.github.io/neon-apex/) · **Source:** [Davidoz-creator/neon-apex](https://github.com/Davidoz-creator/neon-apex)

`TypeScript` · `Three.js` · `WebGL` · `Vite` · `Web Audio` · `Node.js` · `GitHub Actions` · `GitHub Pages`

---

### Relay — transactional outbox & signed webhook delivery

[![CI](https://github.com/Davidoz-creator/relay/actions/workflows/ci.yml/badge.svg)](https://github.com/Davidoz-creator/relay/actions/workflows/ci.yml)
[![Go](https://img.shields.io/badge/Go-1.24-00ADD8?logo=go&logoColor=white)](https://github.com/Davidoz-creator/relay)

A small Go service that accepts events over HTTP, writes the event and one delivery per matching subscriber in a single SQLite transaction, and delivers signed webhooks at-least-once.

- **Transactional outbox, no dual-write:** events and deliveries commit atomically; subscriptions match by exact type, `*` or namespace patterns such as `invoice.*`.
- **Reliable delivery:** leased claims recover after worker crashes; exponential-backoff retries for `5xx`, `408`, `429`, network errors and redirects; permanent `4xx` responses go straight to a dead-letter queue with explicit replay; idempotent ingestion via `Idempotency-Key`.
- **Trust and operations:** HMAC-SHA256 webhook signatures, replay-safe IDs and attempt headers, Prometheus metrics, health check, graceful shutdown and an independent webhook sink for local demos.
- **Verified:** 14 test functions (18 cases) against real SQLite and `httptest` servers; `go test -race`, `go vet`, formatting and build are green in GitHub Actions. The README and ADR document why the system is at-least-once, not exactly-once, and where SQLite gives way to Postgres at scale.

`Go` · `SQLite` · `net/http` · `HMAC` · `Docker` · `GitHub Actions`

**[View source and README →](https://github.com/Davidoz-creator/relay)**

---

### Devodata — multi-tenant job-application platform

<img src="assets/devodata-operations.png" alt="Devodata operations console showing active clients, application pipeline and recent activity" width="100%" />

A platform for a UK healthcare recruitment agency: client onboarding, CRM, vacancy discovery, an evidence-based application workflow, and separate client, staff and admin dashboards.

- **Backend:** Django 5.2 + Django REST Framework, PostgreSQL, Celery + Redis. Queryset-level tenant isolation, encrypted registration and integration secrets, an immutable audit trail, OpenAPI docs and a 16-state application state machine with explicit guards.
- **Frontend:** Next.js 15, React 19, TypeScript and Tailwind CSS 4 behind a same-origin proxy, keeping session cookies `httpOnly`.
- **Quality:** 315 pytest tests passing in GitHub Actions CI on PostgreSQL, covering auth, isolation, workflow, uploads, CRM, background automation and browser flows; frontend typecheck, lint and build; Docker Compose for the full stack.
- **Guarded automation:** a Playwright-based worker prepares applications from verified client records, captures evidence, and requires a recorded admin decision before any submission. OTP handoff and session rules are covered by tests.

`Python` · `Django` · `DRF` · `PostgreSQL` · `Celery` · `Redis` · `Next.js` · `TypeScript` · `Docker` · `GitHub Actions`

*Private repository — architecture walkthrough and demo available on request.*

---

### Boamed — connected-care platform

A multi-role healthcare platform with patient, doctor, nurse, pharmacy, laboratory and administrator workspaces.

- **Backend:** Django 5.2 + DRF API across 12 domain apps — accounts and OTP/Google sign-in, provider verification, appointments, encrypted records, vitals alerts, labs, pharmacy orders, payments, notifications and AI assistance.
- **Security model:** encrypted clinical fields, consent-based `AccessGrant`s, object-level permissions, audit logging, JWT rotation and rate limiting; Django remains the single authority on access.
- **Web & mobile:** Next.js 16, React 19, TypeScript and Tailwind 4 web app with server-side sessions; Flutter client in Dart (~6,000 lines) consuming the same API.
- **AI & integrations:** lab-result parsing, drug information, safety and emergency-escalation rules, a provider-abstracted AI assistant (deterministic demo engine by default), and Paystack, Flutterwave and demo payment adapters.
- **Verified:** **266 backend tests passing**, 8 TypeScript BLE-decoder tests passing, and a successful production web build.

`Python` · `Django` · `DRF` · `PostgreSQL` · `Redis` · `Celery` · `Next.js` · `TypeScript` · `Flutter` · `Dart` · `Docker`

*Private preview — demo and architecture walkthrough available on request.*

---

### Signal Scout — evidence-first Solana token monitor

A Python Telegram bot that watches new Solana tokens, filters out obvious junk using transparent scoring and safety checks, and **tracks what happened to every alert afterwards** at 15m, 1h, 6h and 24h so the filter can be measured rather than hyped.

- DexScreener and RugCheck data sources, explicit hard blocks, explainable scores, SQLite persistence, and 8 passing pytest tests in CI.
- Built around a simple principle: show fewer, better-checked tokens and publish the track record.

`Python` · `Telegram Bot API` · `SQLite` · `pytest`

*Private repository — walkthrough available on request.*

---

### Paragon Sports Development Foundation — nonprofit website & donations

A content-managed website and donation flow for a sports development foundation.

- Django 5, Tailwind CSS and vanilla JavaScript with no Node build step.
- Models for programs, events, stories, partners, volunteers and gallery; Paystack and Flutterwave checkout with webhook verification; PostgreSQL-ready and deployable via Gunicorn.

`Python` · `Django` · `PostgreSQL` · `Tailwind CSS` · `JavaScript`

*Client project — source is private; available to discuss.*

## Toolkit

| | |
|---|---|
| **Backend** | Go, Python, Django, Django REST Framework, Celery, Redis, PostgreSQL, SQLite, REST APIs, OpenAPI |
| **Frontend** | TypeScript, JavaScript, React 19, Next.js (App Router), Tailwind CSS, HTML/CSS |
| **Creative / visual** | Three.js, WebGL, procedural 3D scenes, Web Audio synthesis, Vite |
| **Mobile** | Dart, Flutter |
| **AI & automation** | LLM provider adapters (Anthropic, Gemini, OpenAI-compatible), prompt versioning, Playwright, pytest |
| **Infrastructure** | Docker, Docker Compose, GitHub Actions, Caddy, Cloudflare Workers, Render, Linux/Bash |
| **Engineering practice** | Multi-tenant isolation, RBAC, field-level encryption, audit logging, automated testing, CI, technical documentation |

**Currently deepening:** Java/Spring Boot and Node.js for backend breadth, applied AI (RAG with evaluation harnesses), and cloud infrastructure (AWS/Terraform).

## How I work

- **Isolation and least privilege by default.** Access rules live on the server, in one place, and are tested at the boundaries.
- **Tests are part of the feature.** I write the test that proves the risky behaviour, not just the happy path.
- **Boring architecture, documented trade-offs.** I prefer a well-structured modular monolith over premature microservices, and I write down why.
- **AI with guardrails.** Model output is validated, costly actions wait for human approval where it matters, and usage is measured.
- **Clear history.** Meaningful commits, honest attribution and READMEs that explain how to run and verify the project.

## Let's talk

I'm open to **Senior Backend, Python/Django, Full-Stack, AI Application Engineering and Software Architecture** roles — remote or international.

- Email: [ozdgreatone@gmail.com](mailto:ozdgreatone@gmail.com)
- LinkedIn: [david-o-zipamone-a56713219](https://www.linkedin.com/in/david-o-zipamone-a56713219/)
- Location: Woodbridge, Virginia, USA
