# Hi there, I'm Mateo Pavoni!

### About Me
I am a **Full Stack Developer** with a practical mindset and a passion for building scalable solutions that solve real-world problems. I work mainly with **React, .NET (C#) and TypeScript**, build my own projects in **Java (Spring Boot)**, and I'm increasingly focused on **AI built into products**.

- **Currently:** Junior Full Stack Developer at **AR IT Services**.
- **Education:** Graduated in **Software Development** (Higher Technician) at Inst. Superior Cura Gabriel Brochero (GPA 9.45/10, 100% merit-based scholarship) and completed the Full Stack Development Program at **Coderhouse**. Studying **Information Systems Engineering** at UTN-FRC.
- **Next:** Bachelor's Degree in **Artificial Intelligence** at Universidad Blas Pascal (Mar 2027 – Jul 2028, expected).

---

### Technical Stack
| Category | Tools & Technologies |
| :--- | :--- |
| **Frontend** | React, TypeScript, Next.js, Angular, SvelteKit, React Native (Expo), Tailwind CSS, Sass, Bootstrap 5 |
| **Backend & DB** | .NET (C#), Java (Spring Boot), Node.js, Python (FastAPI), Go, Elixir (Phoenix), PHP, SQL Server, PostgreSQL, MySQL, MongoDB, Redis |
| **Infrastructure** | Docker, Dokku, Coolify, VPS Management, Cloudflare, Linux |
| **Automation & AI** | n8n (Self-hosted), WhatsApp/Meta API, Claude Code (agents, subagents, skills, MCP, hooks), Gemini API, Google Cloud APIs |
| **Quality & QA** | xUnit, Testcontainers, Playwright (E2E Testing), Lighthouse (Performance/SEO) |

---

### Featured Project: [Vicaría Hogar Misericordia](https://github.com/mateopavoni/vicaria-hogar-misericordia)
**Management system for a day center run by a social organization in Córdoba.** Final project of my software development degree, built by a team of five. My role: development and QA.
- **The Stack:** .NET 9, C#, ASP.NET Core, Entity Framework Core, SQL Server, Angular, TypeScript, Docker, GitHub Actions.
- **The Solution:** Replaces paper records with person files, a timeline of observations, attendance, medication, a shared calendar and role-based access, with an audit log of every relevant change.
- **Extras:** Unit and integration tests with xUnit and Testcontainers against a real SQL Server, Vitest on the frontend and Playwright for UI flows.

### Featured Project: [ChronoFlow](https://github.com/mateopavoni/chronoflow)
**Event-driven workflow engine on directed acyclic graphs (DAGs).**
- **The Stack:** Python, FastAPI, PostgreSQL, asyncio, React, TypeScript, React Flow.
- **The Solution:** Async parallel DAG execution, JSONPath expressions for dynamic payloads, and Time-Travel Debugging via event-sourcing (replay the historical state of any run, node by node).
- **Extras:** Visual graph editor built with React Flow.

### Featured Project: [TuTienda](https://github.com/mateopavoni/tutienda)
**Multi-store ecommerce builder, SaaS-style (à la Shopify / Tienda Nube).**
- **The Stack:** Go, MongoDB, Redis, SvelteKit, TypeScript, Docker, microservices.
- **The Solution:** Never oversell stock under concurrent load, isolated per store — atomic MongoDB operations and time-boxed cart holds with Redis, in a multi-tenant Go microservices architecture.
- **Extras:** SvelteKit frontend covering marketing, storefront per store, and merchant dashboard.

### Featured Project: [ClubCore](https://github.com/mateopavoni/clubcore)
**REST API for membership management at a health/sports club.**
- **The Stack:** Java 21, Spring Boot 3.5, MySQL 8, Flyway, MapStruct, Resilience4j, Bucket4j, Docker, GitHub Actions.
- **The Solution:** On-demand membership state engine (no caching). Real concurrency control: an initial @Transactional + SELECT FOR UPDATE attempt failed under load (commit happens after method return) — fixed with a per-client JVM lock + TransactionTemplate, verified with a 10-parallel-request test against a quota of 1.
- **Extras:** 53 tests (unit, plus integration with Testcontainers), retry + circuit breaker on outgoing webhooks, rate limiting, and plan-catalog caching. CI/CD with GitHub Actions.

### Featured Project: [Chaos Playground](https://github.com/mateopavoni/chaos-playground)
**Chaos Engineering playground with real OTP processes, not simulations.**
- **The Stack:** Elixir, Phoenix LiveView, PostgreSQL, Tailwind, Docker.
- **The Solution:** Every infrastructure node on the canvas (load balancer, API, DB, cache, queue) is a real GenServer under a DynamicSupervisor — "killing" a node runs an actual `Process.exit(pid, :kill)`. Deliberate `:temporary` restart strategy to show real "let it crash" behavior, no auto-heal masking the failure.
- **Extras:** Live metrics dashboard (RPS, p99, error rate), automatic Chaos Monkey, and a centralized traffic simulator generating concurrent load. 117 tests running in CI/CD on every push to main.

### Featured Project: [CodeSync](https://github.com/mateopavoni/codesync)
**Collaborative IDE for learning to code, with sandboxed execution of untrusted code.**
- **The Stack:** .NET 8 (Clean Architecture + CQRS/MediatR), Angular 20, Firebase (Firestore, Realtime DB, Auth), Monaco Editor, Docker, Playwright.
- **The Solution:** A room holds at most 4 people, and the first optimistic `Count < 4` check let two simultaneous joins both take the last seat. An integration test with 2 parallel joins against the real Firestore emulator caught it; fixed with a Firestore transaction (`RunTransactionAsync`).
- **Extras:** User code runs in ephemeral Docker containers (7 languages, no network, 256MB, 5s SIGKILL timeout, read-only filesystem, non-root), HTML/CSS graded with headless Chromium. Real-time Monaco sync with remote cursors and chat, AI Coach (OpenRouter) with rate limiting and a fallback to pre-generated hints, 34 seeded challenges, 58 unit tests plus Playwright E2E.

---

### Let's Connect!
- **Portfolio:** [mateopavoni.com.ar](https://www.mateopavoni.com.ar)
- **Resume (Spanish):** [PDF](https://www.mateopavoni.com.ar/cv.pdf)
- **Email:** mateopavoni6@gmail.com
- **LinkedIn:** [mateopavonidev](https://www.linkedin.com/in/mateopavonidev/)
- **GitHub:** [mateopavoni](https://github.com/mateopavoni)
