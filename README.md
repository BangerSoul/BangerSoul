<div align="center">

<img src="./assets/m3-hero.svg" alt="Shaik Azmathulla (@BangerSoul) — Junior Java Developer Transitioning from Enterprise IT Support & B2B Ops" width="100%" />

<br/><br/>

<a href="https://www.linkedin.com/in/iamazmathulla"><img src="./assets/pill-linkedin.svg" alt="LinkedIn — iamazmathulla" height="42" /></a>&nbsp;
<a href="https://youtube.com/@BangerSoul"><img src="./assets/pill-youtube.svg" alt="Tech Made Easy India on YouTube" height="42" /></a>&nbsp;
<a href="https://cal.com/bangersoul"><img src="./assets/pill-cal.svg" alt="Book 15m Call on Cal.com" height="42" /></a>&nbsp;
<a href="https://t.me/BangerSoul"><img src="./assets/pill-telegram.svg" alt="Telegram DM — @BangerSoul" height="42" /></a>&nbsp;
<a href="mailto:iamshaikhazmathulla@gmail.com"><img src="./assets/pill-email.svg" alt="Email — iamshaikhazmathulla@gmail.com" height="42" /></a>

<br/><br/>

<img src="./assets/m3-stack-matrix.svg" alt="Java 17 Backend, Databases, Systems and AI-Assisted Engineering Matrix" width="100%" />

<br/><br/>

<img src="./assets/m3-career-bento.svg" alt="Career and Education Overview (2021 – Present)" width="100%" />

<br/><br/>

<img src="./assets/m3-github-activity.svg" alt="Verified 2026 GitHub Activity — 570 Contributions, 226 Dec Commits Across 10 Repos, 12/12 Merged Dec PRs, Upstream OSS (@BerriAI, @waydroid, @BasedHardware)" width="100%" />

<br/><br/>

<img src="./assets/m3-oss-and-beyond.svg" alt="Java Repositories, Backend Study and Off-Clock Interests" width="100%" />

</div>

---

### How I Build &amp; Transition (Transparency Note)
> I am a **B.Tech CSE (First Class, Minor in IT)** graduate with **4+ years in enterprise IT support (HDFC Bank), B2B distribution ops (Diageo / SunStore), and HRMS SaaS discovery (PagarBook HRMS via Gyankaar Technologies)**, actively transitioning into **Junior / Associate Java Backend Development**. I use AI-assisted workflows (`Claude`, `Antigravity`, `GitHub Copilot`) to move fast while focusing hands-on on **Java 17 fundamentals, OOP, Collections/Streams, `BigDecimal`, JDBC/SQL, thread safety, automated testing, and code audits**.
>
> **Full skill-by-skill breakdown (Which, Where, How, Why):** **[JAVA_SKILLS_SHOWCASE.md](./JAVA_SKILLS_SHOWCASE.md)**

---

### Java &amp; Backend Portfolio (Start Here)

| Repository | Attribution | Core Java / Backend Evidence |
|---|---|---|
| [**appliance-service-api-java**](https://github.com/BangerSoul/appliance-service-api-java) ![CI](https://github.com/BangerSoul/appliance-service-api-java/actions/workflows/ci.yml/badge.svg) | **Original Repo** *(Java 17)* | Zero-dependency **Java 17 REST API** for smart appliance service tickets &amp; warranty billing. Layered **Controller → Service → Repository** (constructor DI), `record`s, `EnumMap` state machine, `BigDecimal` (`HALF_UP`) 18% GST, `ConcurrentHashMap` thread safety, `JdbcTicketRepositoryExample` (`try-with-resources`, batching, `DataSource`), normalized **MySQL 8 `schema.sql`**, GitHub Actions CI, and **11 passing unit + live HTTP integration tests** (`./scripts/test.sh`). |
| [**Aivance**](https://github.com/BangerSoul/Aivance) | **Original Repo** *(Java + Gradle + SQL)* | Native Android/Capacitor Java plugins (`MainActivity.java`, `ShareTargetPlugin.java`, `PlayBillingPlugin.java`) applying Builder pattern, listener interfaces, lambdas, API guards, cold-start buffering (`pendingText`), and lifecycle cleanup. Compile-time SDK isolation via Gradle product flavors (`FlavorPlugins.java` across `play`/`pro`/`foss` + `playImplementation`) and PostgreSQL RLS migrations (`entitlements`/`ai_usage` `SELECT`-only for clients). |
| [**HRRecordsTerminal**](https://github.com/BangerSoul/HRRecordsTerminal) | **Public Fork** *(Study &amp; Audit)* | Fork of `AsmaSulthana345/HRRecordsTerminal` (51 `.java` files, classic **Jakarta Servlet / JSP / JDBC / DAO / MVC / MySQL** HR app). Audited manual ACID transactions (`setAutoCommit(false)`/`commit`/`rollback`), text blocks, `try-with-resources`, and `LocalDate`; identified Spring Boot 3 refactoring items: hardcoded DB creds (`Dbc.java:13`), `double` math &amp; division-by-zero (`DaoImpl.java:782`), early-return connection leak + N+1 loop inserts (`DaoImpl.java:683,707`), `doGet()` state mutation (`LeaveApprovalServlet.java:19`), and plain-text auth. |
| [**vyaparvani**](https://github.com/BangerSoul/vyaparvani) ([Live Demo](https://vyaparvani-iota.vercel.app)) | **Original Repo** *(Backend Analogue)* | Containerized local-first app (`docker compose up --build`), `/api/health` readiness probes (Spring Actuator analogue), SQLite/IndexedDB persistence, 96/96 local NLU eval, and 12/12 passing Playwright E2E suites. |
| [**whatsapp-mtd-sales-automation**](https://github.com/BangerSoul/whatsapp-mtd-sales-automation) | **Original Repo** *(Batch/MIS Analogue)* | Automated B2B FMCG Daily Run Rate (DRR), MTD pacing, and Excel dashboard generation — enterprise MIS / Spring Batch / Apache POI analogue built from real Diageo operations. |
| [**Email-Bot**](https://github.com/BangerSoul/Email-Bot) | **Original Repo** *(Auth/Policy Analogue)* | Privacy-first Google **OAuth 2.0** Gmail rules engine with deterministic priority conflict resolution and dry-run-by-default (`--execute`) safety design. |

---

### Core Java Highlights (Verified Against Source)
- **Applied Fixes (`appliance-service-api-java`):** Directly implemented the modernizations identified in `HRRecordsTerminal` — `BigDecimal` (`HALF_UP`) over `double`, injected `DataSource` + `try-with-resources` + JDBC batching over unpooled hardcoded `DriverManager`, immutable `record`s + `ConcurrentHashMap` over mutable shared state, and structured `400`/`404`/`409` JSON error mapping. Run locally in 10s: `git clone https://github.com/BangerSoul/appliance-service-api-java && cd appliance-service-api-java && ./scripts/test.sh`.
- **Self-Audit &amp; Next Engineering Iteration:** Identified read-modify-write locking gaps on same-ticket updates (`TicketService.updateStatus` / `quoteAndApplyBilling` → `computeIfPresent` or JPA `@Version` optimistic locking) and `PlayBillingPlugin`'s single `pendingPurchaseCall` slot in `Aivance`, alongside porting the REST API to **Spring Boot 3 + Spring Data JPA + JUnit 5**.
- **Thread &amp; Lifecycle Safety (`Aivance`):** Nulling static plugin references in `handleOnDestroy()` and marshaling billing UI calls onto the Android UI thread (`runOnUiThread`).

---

### Infrastructure, Docs &amp; Open Source
- [**EmberbirdOS**](https://github.com/BangerSoul/EmberbirdOS) · [**TB311FU**](https://github.com/BangerSoul/TB311FU) · [**AI-Skills-Registry**](https://github.com/BangerSoul/AI-Skills-Registry) · [**waydroid**](https://github.com/BangerSoul/waydroid) — Windows/Hyper-V virtualization KBs, schema validation/routing engines, bootloader recovery SOPs, and Linux/Android container PRs (`#2393`, `#2392`, `#2388`).
- Currently deepening: **Java 17 Collections &amp; Streams · Spring Boot 3 · Spring Data JPA · MySQL Indexing &amp; Query Tuning · JUnit 5 &amp; MockMvc**.
