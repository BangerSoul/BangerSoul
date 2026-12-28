<div align="center">

<img src="./assets/m3-hero.svg" alt="Shaik Azmathulla (@BangerSoul) — Junior Java Developer Transitioning from Enterprise IT Support" width="100%" />

<br/><br/>

<a href="https://www.linkedin.com/in/iamazmathulla"><img src="./assets/pill-linkedin.svg" alt="LinkedIn — iamazmathulla" height="42" /></a>&nbsp;
<a href="https://youtube.com/@BangerSoul"><img src="./assets/pill-youtube.svg" alt="Tech Made Easy India on YouTube" height="42" /></a>&nbsp;
<a href="https://cal.com/bangersoul"><img src="./assets/pill-cal.svg" alt="Book 15m Call on Cal.com" height="42" /></a>&nbsp;
<a href="https://t.me/BangerSoul"><img src="./assets/pill-telegram.svg" alt="Telegram DM — @BangerSoul" height="42" /></a>&nbsp;
<a href="mailto:iamshaikhazmathulla@gmail.com"><img src="./assets/pill-email.svg" alt="Email — iamshaikhazmathulla@gmail.com" height="42" /></a>

<br/><br/>

<img src="./assets/m3-stack-matrix.svg" alt="Java Backend, Databases, Systems and AI-Assisted Engineering Matrix" width="100%" />

<br/><br/>

<img src="./assets/m3-career-bento.svg" alt="Career and Education Overview (2021 – Present)" width="100%" />

<br/><br/>

<img src="./assets/m3-oss-and-beyond.svg" alt="Java Repositories, Backend Study and Off-Clock Interests" width="100%" />

</div>

---

### How I Build &amp; Transition (Transparency Note)
> I am a **B.Tech CSE (First Class)** graduate with **4+ years in enterprise IT support (HDFC Bank) &amp; B2B operations**, actively transitioning into **Java backend development**. I use AI-assisted workflows (`Claude`, `Antigravity`, `GitHub Copilot`) to accelerate prototyping while focusing hands-on on **Core Java fundamentals, JDBC/SQL, architecture review, debugging, testing, Docker/Linux deployment, and code hardening**—and I am building a clean **Spring Boot 3 + MySQL REST API** step-by-step to sharpen live coding fluency.

---

### Java &amp; Backend Portfolio (Start Here)

| Repository | Attribution | Core Java / Backend Evidence |
|---|---|---|
| [**Aivance**](https://github.com/BangerSoul/Aivance) | **Original Repo** | Native Android/Capacitor Java plugins (`MainActivity.java`, `ShareTargetPlugin.java`, `PlayBillingPlugin.java`) applying Builder pattern, listener interfaces, lambdas, API guards, cold-start buffering (`pendingText`), and lifecycle cleanup. Compile-time SDK isolation via Gradle product flavors (`FlavorPlugins.java` across `play`/`pro`/`foss` + `playImplementation`) and PostgreSQL RLS migrations (`entitlements`/`ai_usage` read-only for clients). |
| [**HRRecordsTerminal**](https://github.com/BangerSoul/HRRecordsTerminal) | **Public Fork** *(Study &amp; Audit)* | Fork of `AsmaSulthana345/HRRecordsTerminal` (classic **Jakarta Servlet / JSP / JDBC / DAO / MVC / MySQL** HR app). Traced manual ACID transactions (`setAutoCommit(false)`/`commit`/`rollback`), text blocks, `try-with-resources`, and `LocalDate`; identified Spring Boot 3 refactoring items: hardcoded DB creds (`Dbc.java`), division-by-zero &amp; `double` currency math (`calculatePayroll`), plain-text auth, and N+1 loop inserts (`approveLeave`). |
| [**VyaparVani**](https://github.com/BangerSoul/vyaparvani) ([Live Demo](https://vyaparvani-iota.vercel.app)) | **Original Repo** | Containerized local-first app (`docker compose up --build`), `/api/health` readiness probes (Spring Actuator analogue), SQLite/IndexedDB persistence, 96/96 local NLU eval, and 12/12 passing Playwright E2E suites. |
| [**JobHunterAI**](https://github.com/BangerSoul/JobHunterAI) | **Original Repo** | Decoupled domain service model (`ResumeService`, `InterviewService`, `JobService`), N-tier fallback routing (Resilience4j analogue), YAML-driven registry, FastAPI/SQLite/React, and Docker setup. |
| [**WhatsApp MTD Sales Automation**](https://github.com/BangerSoul/whatsapp-mtd-sales-automation) | **Original Repo** | Automated B2B FMCG Daily Run Rate (DRR), MTD pacing, and Excel dashboard generation — enterprise MIS / Spring Batch / Apache POI analogue. |
| [**Email-Bot**](https://github.com/BangerSoul/Email-Bot) | **Original Repo** | Privacy-first Google **OAuth 2.0** Gmail rules engine with deterministic priority conflict resolution and dry-run-by-default (`--execute`) safety design. |

---

### Core Java Audit Highlights (What I Learned From Reading Real Code)
- **Thread &amp; Lifecycle Safety (`Aivance`):** Nulling static plugin references in `handleOnDestroy()`, marshaling billing UI calls onto the Android UI thread, and flagging concurrent `pendingPurchaseCall` overwrite risks.
- **Enterprise Modernization (`HRRecordsTerminal` fork):** Migrating unpooled `DriverManager` + hardcoded credentials → **HikariCP + env vars**; `double` salary math → **`BigDecimal` (`HALF_UP`)**; row-by-row `executeUpdate()` loops → **JDBC batching**; raw password queries → **BCrypt + Spring Security**.

---

### Infrastructure, Docs &amp; Open Source
- [**EmberbirdOS**](https://github.com/BangerSoul/EmberbirdOS) · [**TB311FU**](https://github.com/BangerSoul/TB311FU) · [**Waydroid**](https://github.com/BangerSoul/waydroid) — Windows/Hyper-V virtualization troubleshooting KBs, Linux/Android container compatibility docs (`PR #2393`), and bootloader/brick recovery SOPs.
- Currently deepening: **Core Java 17/21 · Collections &amp; Streams · Spring Boot 3 · Spring Data JPA · MySQL Indexing · JUnit 5 &amp; MockMvc**.
