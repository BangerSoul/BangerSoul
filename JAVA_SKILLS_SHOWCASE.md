# Java Skills Showcase — Which, Where, How, and Why (`@BangerSoul`)

This document maps every Java and backend skill across my public GitHub repositories with **strict, recruiter-safe attribution**: clearly distinguishing **original Java code**, **public fork study/audit**, and **non-Java backend/systems analogues** (no inflated claims, and no private repositories listed).

> **Build Transparency:** I use AI-assisted workflows (`Claude`, `Antigravity`, `GitHub Copilot`) to accelerate boilerplate and exploration, while verifying compilation (`javac --release 17 -Xlint:all -Werror`), running tests, auditing edge cases, and mapping legacy bugs to Spring Boot 3 best practices.

---

## 1. Original Java 17 Backend Project — [`appliance-service-api-java`](https://github.com/BangerSoul/appliance-service-api-java)
**Attribution:** Original Repo · Pure Java 17 (zero external JARs) · GitHub Actions CI + 11 passing unit & live HTTP integration tests

| Java Skill (**Which**) | Repo Location (**Where**) | Implementation (**How**) | Engineering Rationale (**Why**) |
|---|---|---|---|
| **Java 17 `record`s & Immutability** | `model/Appliance.java`, `model/ServiceTicket.java`, `model/InvoiceSummary.java`, `dto/*.java` | Compact constructors validate non-null invariants and `warrantyEndDate >= purchaseDate`; state updates return new immutable copies (`withTransition`, `withBilling`). | Prevents accidental shared-state mutation across concurrent HTTP threads and mirrors immutable Spring Boot DTOs. |
| **`EnumMap` / `EnumSet` State Machine** | `model/TicketStatus.java` (`canTransitionTo`) | Declares legal ticket transitions (`OPEN → ASSIGNED → IN_PROGRESS → RESOLVED → CLOSED`) in a static `EnumMap`. | Eliminates brittle `if/else` string chains and blocks invalid jumps (e.g., `CLOSED → IN_PROGRESS`) with HTTP `409 Conflict`. |
| **`BigDecimal` Financial Precision** | `service/WarrantyBillingService.java` (`calculateQuote`) | Uses `BigDecimal`, `setScale(2, RoundingMode.HALF_UP)`, and explicit `signum() < 0` guards for parts, labor, and 18% GST. | Eliminates binary floating-point drift inherent in `double`/`float` currency calculations (fixing a real bug spotted in legacy HR code). |
| **Layered Architecture & Manual DI** | `Main.java`, `controller/TicketController.java`, `service/TicketService.java`, `repository/*Repository.java` | Wires interfaces (`ApplianceRepository`, `TicketRepository`) into `TicketService` via constructor injection, mirroring `@RestController → @Service → @Repository`. | Keeps business logic testable without starting an HTTP server and eases migration to Spring Boot 3. |
| **Thread Safety & Concurrency** | `repository/InMemoryApplianceRepository.java`, `InMemoryTicketRepository.java`, `controller/ApiServer.java` | Uses `ConcurrentHashMap.putIfAbsent` for atomic case-insensitive serial uniqueness, `AtomicLong` IDs, and an 8-thread `ExecutorService`. | Prevents duplicate registrations and lost writes under parallel requests (verified by an 8-thread × 25-ticket test). |
| **Streams, `Optional` & Lambdas** | `service/TicketService.java` (`listTickets`, `buildSummaryMetrics`) | Filters/sorts tickets with `Stream.filter`, `Comparator`, `switch` expression, and aggregates totals via `Collectors.groupingBy` + `BigDecimal::add`. | Replaces verbose nested loops with readable, null-safe data pipelines. |
| **Structured Exception Handling** | `exception/ApiException.java` (`ValidationException`, `NotFoundException`, `ConflictException`) | Custom runtime exceptions carry HTTP status + error code; `TicketController.handle` translates them centrally into JSON (`400`/`404`/`409`/`500`). | Never leaks internal stack traces to callers; mirrors Spring Boot `@RestControllerAdvice`. |
| **Defensive JDBC & SQL Design** | `repository/JdbcTicketRepositoryExample.java`, `sql/schema.sql`, `sql/practice_queries.sql` | Injects `DataSource` (no hardcoded creds), wraps `Connection`/`PreparedStatement` in `try-with-resources`, restores `autoCommit`, uses `setBigDecimal` & `executeBatch()`. | Prevents connection leaks, SQL injection, N+1 inserts, and partial writes in relational MySQL 8 workloads. |
| **HTTP Server & Integration Testing** | `controller/ApiServer.java`, `util/MiniJson.java`, `src/test/.../TestRunner.java` | Runs `com.sun.net.httpserver.HttpServer` + tests full REST lifecycle via Java 17 `java.net.http.HttpClient`. | Demonstrates end-to-end verification of status codes, JSON escaping, and business rules with zero dependency setup. |

**Self-Audit (Known Trade-offs I Would Fix Next):**
- **Same-ticket lost updates:** `TicketService.updateStatus` and `quoteAndApplyBilling` perform read-modify-write (`getTicket` → `save`) without per-ticket atomicity. Fix: `ConcurrentHashMap.computeIfPresent` in-memory, or JPA `@Version` optimistic locking / `SELECT ... FOR UPDATE` in MySQL.
- **Duplicate serial race test:** `TestRunner.testConcurrencySafety` stress-tests 8 threads creating 25 tickets each; next test to add is 8 threads registering the *same* serial number simultaneously (asserting exactly one `201` and seven `409`s via `InMemoryApplianceRepository`'s `putIfAbsent`).
- **Framework migration:** Move `ApiServer`/`MiniJson`/`TestRunner` to **Spring Boot 3 + Jackson + Spring Data JPA + Flyway + JUnit 5/MockMvc**.

---

## 2. Original Native Java Plugins & Gradle Build — [`Aivance`](https://github.com/BangerSoul/Aivance)
**Attribution:** Original Repo · Android / Capacitor Java layer + Gradle build isolation + PostgreSQL RLS

| Java / Backend Skill (**Which**) | Repo Location (**Where**) | Implementation (**How**) | Engineering Rationale (**Why**) |
|---|---|---|---|
| **OOP, Inheritance & Method Overriding** | `android/app/src/main/java/com/aivance/careeros/MainActivity.java` | Extends `BridgeActivity`, overrides `onCreate` and `onNewIntent`, and adds an anonymous `OnBackPressedCallback` subclass. | Integrates native Android lifecycle, keyboard/inset margins, and back-stack handling cleanly inside a hybrid web container. |
| **Lambdas, Guards & Input Sanitization** | `MainActivity.java` (`handleShareIntent`, `createNotificationChannel`) | Uses lambda window-inset listener, `Build.VERSION.SDK_INT` guard for API 26+, trims/deduplicates `EXTRA_SUBJECT`/`EXTRA_TEXT`, then clears consumed `Intent` extras. | Prevents duplicate share payloads on activity recreation and avoids crashes on older Android versions. |
| **Lifecycle Cleanup & Cold-Start Buffering** | `ShareTargetPlugin.java` (`load`, `handleOnDestroy`, `deliver`) | Buffers incoming shared text in `pendingText` before plugin initialization and nulls static `instance` only when `instance == this`. | Avoids dropped cold-start events and prevents retaining stale destroyed Activity references (memory leak risk). |
| **Interfaces, Builder Pattern & UI Threading** | `android/app/src/play/java/com/aivance/careeros/PlayBillingPlugin.java` | Implements `PurchasesUpdatedListener`, constructs requests via `BillingClient.newBuilder` / `BillingFlowParams.newBuilder`, and marshals `launchBillingFlow` via `activity.runOnUiThread(...)`. | Keeps async Play Billing callbacks decoupled, enforces input validation, and avoids Android main-thread violations. *(Audit note: single `pendingPurchaseCall` field would need a keyed map/guard if concurrent purchases are allowed.)* |
| **Compile-Time Polymorphism via Gradle** | `android/app/build.gradle` + `FlavorPlugins.java` (`play`, `pro`, `foss`) | Defines `flavorDimensions "edition"` with `playImplementation "com.android.billingclient:billing:7.1.1"` and flavor-scoped `final class FlavorPlugins`. | Excludes proprietary billing SDKs completely from `foss` and direct `pro` builds at compile time rather than using runtime flags. |
| **PostgreSQL Row-Level Security (RLS)** | `supabase/migrations/20261227020000_v2_sync_billing_releases.sql`, `20261227030000_grants_and_advisor_fixes.sql` | Enables RLS (`auth.uid() = user_id`), restricts `entitlements`/`ai_usage` to `SELECT` for `authenticated`, and revokes public `EXECUTE` on `consume_ai_quota`. | Enforces least-privilege access at the database layer so clients cannot tamper with subscription quotas. |

---

## 3. Public Fork Study & Modernization Audit — [`HRRecordsTerminal`](https://github.com/BangerSoul/HRRecordsTerminal)
**Attribution:** **Public Fork** of [`AsmaSulthana345/HRRecordsTerminal`](https://github.com/AsmaSulthana345/HRRecordsTerminal) (51 `.java` files, Jakarta Servlet/JSP/JDBC/MySQL). **I did NOT author the original code** — I forked and audited it to sharpen Java EE debugging and Spring Boot 3 migration thinking.

| Audit Finding (**Which**) | Exact File & Line (**Where**) | What Exists Now (**How**) | Spring Boot 3 Fix (**Why**) |
|---|---|---|---|
| **Hardcoded DB Creds & No Pooling** | `DBConnection/Dbc.java:13` | `DriverManager.getConnection("jdbc:mysql://localhost:3306/Organization","root","root")`; returns `null` after `printStackTrace()`. | Replace with **HikariCP `DataSource` + environment variables**, failing fast on misconfiguration. |
| **Float/Double Money & Div-by-Zero** | `DAOImpl/DaoImpl.java:782-783` (`calculatePayroll`) | `double perDaySalary = emp.getSalary() / att.getWorkingDays();` with no `workingDays == 0` guard. | Switch to **`BigDecimal` (`RoundingMode.HALF_UP`)** and reject `workingDays <= 0`. |
| **Connection Leak & N+1 Loop Inserts** | `DAOImpl/DaoImpl.java:670-719` (`approveLeave`; leak line `683`, loop insert `707`) | Early `if (!rs.next()) return false;` exits without closing `con`/`ps1`, lacks `finally`, and runs `ps3.executeUpdate()` inside a `while` loop per leave day. | Use **`try-with-resources`** + **`addBatch()`/`executeBatch()`** (implemented in `appliance-service-api-java`). |
| **GET Mutation & Missing Auth Hardening** | `Servlet/LeaveApprovalServlet.java:19`, `EmployeeLoginServlet.java:19`, `DaoImpl.java:46,179,232` | Approves/rejects leave inside `doGet()`; compares plain-text passwords; calls `Integer.parseInt` without handling `NumberFormatException`; uses `SELECT *`. | Move mutations to **`POST`/`PATCH` with CSRF**, hash passwords with **BCrypt**, validate DTOs (`@Valid`), and rotate session IDs. |
| **Modern Patterns Observed (Positives)** | `DAO/Dao.java`, `DaoImpl.java:354-384, 491, 697, 724` | Interface-based DAO, `PreparedStatement` parameters, manual `setAutoCommit(false)`/`commit`/`rollback`, Java text blocks (`"""`), `LocalDate`, and `try-with-resources` in newer methods. | Good conceptual foundation that directly translates into Spring Data JPA / `@Transactional`. |

---

## 4. Non-Java Backend, Automation & Systems Analogues (Original Repos)
**Attribution:** Original non-Java repositories demonstrating transferable enterprise backend habits:

| Repository | Stack | Transferable Java / Enterprise Backend Skill |
|---|---|---|
| [**vyaparvani**](https://github.com/BangerSoul/vyaparvani) ([Live](https://vyaparvani-iota.vercel.app)) | TypeScript · Next.js · Docker · SQLite/IndexedDB · Playwright | Containerized boot (`docker compose up --build`), `/api/health` readiness probes (Spring Actuator analogue), 96/96 local eval, and 12/12 passing E2E suites. |
| [**whatsapp-mtd-sales-automation**](https://github.com/BangerSoul/whatsapp-mtd-sales-automation) | Python · Excel · Route-to-Market MIS | Daily Run Rate (DRR), MTD pacing, and automated report generation — **Spring Batch / Apache POI** analogue grounded in real Diageo FMCG ops. |
| [**Email-Bot**](https://github.com/BangerSoul/Email-Bot) | Python · Google OAuth 2.0 | Local-first OAuth 2.0 token handling, deterministic priority set-math conflict resolution, and dry-run-by-default (`--execute`) safety. |
| [**AI-Skills-Registry**](https://github.com/BangerSoul/AI-Skills-Registry) | Python · JSON/Catalog Schema | Declarative schema validation, routing contracts, and automated test infrastructure. |
| [**EmberbirdOS**](https://github.com/BangerSoul/EmberbirdOS) · [**TB311FU**](https://github.com/BangerSoul/TB311FU) · [**waydroid**](https://github.com/BangerSoul/waydroid) | Linux · Shell · Python · Docs | Systems debugging, Hyper-V/QEMU virtualization KBs, recovery SOPs, and open-source PR workflows (`waydroid#2393`, `#2392`, `#2388`). |
