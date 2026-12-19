# Brownfield Banking Feature, End-to-End — Full-SDLC Demo

A single linear demo that shows Devin taking an unfamiliar **brownfield banking
microservice** — one that still uses a legacy playbook and does not boot
standalone out of the box — modernizing its agent workflow to Skills, making it
runnable locally, and delivering a new feature across the entire SDLC:
requirements, technical design, implementation, tests, and quality gates. Devin
orients over the service, migrates the legacy playbook to a repo Skill, fixes
the local startup path, writes the spec and design, builds the feature, catches
real brownfield bugs with tests, fixes them against the acceptance criteria,
and fans additional statement features out in parallel. Each unit of work lands
as a PR gated by a green test run.

On `main`, `ts-java-spring-boot-internet-banking` still ships the legacy
playbook at
[`.workshop/playbooks/deliver-banking-feature-sdlc.devin.md`](https://github.com/codev-workshops/ts-java-spring-boot-internet-banking/blob/main/.workshop/playbooks/deliver-banking-feature-sdlc.devin.md)
alongside the repo-specific Skill at
[`.agents/skills/banking-feature-sdlc/SKILL.md`](https://github.com/codev-workshops/ts-java-spring-boot-internet-banking/blob/main/.agents/skills/banking-feature-sdlc/SKILL.md).
Act 1 migrates that playbook into `.agents/skills/deliver-banking-feature-sdlc/SKILL.md`
so Act 2 and Act 3 run entirely on repo Skills.

## Table of Contents

- [Quick Start](#quick-start)
- [Repository](#repository)
- [Before, After, and the Verification Loop](#before-after)
- [Part 1 — Devin Runs the SDLC](#part-1)
  - [Act 1 — Orient, migrate playbook to Skill, and fix local startup](#act-1)
  - [Act 2 — Deliver one feature live, with verification](#act-2)
  - [Act 3 — Fan out statement features in parallel](#act-3)
  - [Act 4 — Confidence = programmatic verification](#act-4)
- [Part 2 — Run the Produced Artifact](#part-2)
- [Confirming Completion](#confirming-completion)
- [Where This Goes Next](#going-next)
- [Key Takeaways](#key-takeaways)

---

<a id="quick-start"></a>
## Quick Start

Build and run the verification gate from the service module:

```bash
cd core-banking-service
./gradlew test            # the verification gate — must be green
./gradlew build           # compile + test + assemble
```

Prerequisites: **Java 21** and the Gradle wrapper included in the repo. If your
machine defaults to JDK 17, point `JAVA_HOME` at JDK 21 before running Gradle.
Unit tests run on H2 with no external database; standalone `./gradlew bootRun`
does not work on `main` until Act 1 adds a self-contained `local` profile.

---

<a id="repository"></a>
## Repository

- [ts-java-spring-boot-internet-banking](https://github.com/codev-workshops/ts-java-spring-boot-internet-banking) —
  a Java 21 / Spring Boot 3.2.4 internet-banking system: a service registry,
  config server, API gateway, and domain services (core banking, user, fund
  transfer, utility payment). Feature work lands in **`core-banking-service`**,
  which owns accounts and transactions (`TransactionController`,
  `TransactionService`, `TransactionRepository`, `TransactionEntity` mapped to
  `banking_core_transaction`). On `main`, the repo carries the legacy playbook
  under `.workshop/playbooks/` and the repo Skill under `.agents/skills/`.

---

<a id="before-after"></a>
## Before, After, and the Verification Loop

| | Code & Workflow | Runtime & Data |
|---|---|---|
| **Before** | `main`: unit tests pass with `POST` transaction endpoints (fund transfer, utility payment) and **no** account-statement / transaction-history read API. `TransactionEntity` lacks a JPA no-arg constructor (masked because `main` only writes). Workflow still relies on `.workshop/playbooks/deliver-banking-feature-sdlc.devin.md`. | `application.yml` only sets `spring.application.name`; `bootstrap.yml` requires Config Server (`8090`), MySQL (`3306`), and Eureka (`8081`). Flyway seeds accounts `100015003000`–`100015003013` (no transactions) and hardcodes a `banking_core_service.` schema prefix on one `INSERT`. |
| **After** | PR branch with `.agents/skills/deliver-banking-feature-sdlc/SKILL.md` (migrated from the legacy playbook), a standalone `local` profile, `TransactionEntity` JPA fix, and the new statement feature — migration, entity change, DTO, repository query, service method, endpoint, and unit + H2 persistence tests. | `./gradlew bootRun --args='--spring.profiles.active=local'` starts cleanly on port `8092` with H2 (MySQL mode) and Flyway; `docker` profile and `main` remain untouched. |

The **before** state is a realistic brownfield service: unit tests pass, but
the workflow still uses an obsolete playbook, the service cannot boot locally
without external infrastructure, and it exposes transaction *writes* with no
way to read an account's transaction history. What Devin delivers **live** is
the full lifecycle — migrating the playbook to a Skill, fixing local
runnability, then spec → design → implementation → tests → green gate — not
just a code snippet.

The verification loop sits at the center: the feature is trusted only when
`./gradlew test` is green with tests that assert the contract and the service
boots and serves live requests. The before state is durable; the after lives on
a feature branch, which makes this safe to repeat and safe to run concurrently.

> **On "done":** a feature is done when the test suite (unit + persistence) is
> green with tests that assert the new behavior — ordering, filtering,
> pagination, and boundaries — and the service starts and serves the endpoint,
> not when the code merely compiles.

---

<a id="part-1"></a>
## Part 1 — Devin Runs the SDLC

<a id="act-1"></a>
### Act 1 — Orient, migrate playbook to Skill, and fix local startup

First, map the transaction area, inspect the legacy playbook and repo Skill,
and diagnose why `core-banking-service` does not start standalone. With
DeepWiki over the repo, Devin typically maps an unfamiliar service in minutes
(coverage depends on repo structure).

```
Using the ts-java-spring-boot-internet-banking repo, map the transaction area of the core-banking-service module: TransactionController (/api/v1/transaction), TransactionService, TransactionRepository, and TransactionEntity mapped to banking_core_transaction. Explain how a transaction links to an account (BankAccountEntity.number), what the existing endpoints do, and how the Flyway migrations under src/main/resources/db/migration build and seed the schema.

Also inspect .workshop/playbooks/deliver-banking-feature-sdlc.devin.md, .agents/skills/banking-feature-sdlc/SKILL.md, core-banking-service/src/main/resources/application.yml, core-banking-service/src/main/resources/bootstrap.yml, and core-banking-service/build.gradle. Explain what needs to change to migrate the legacy playbook to a repo Skill and why ./gradlew bootRun fails standalone today without Docker, Config Server, MySQL, or Eureka.
```

Expected: a tour of the write-side transaction flow (`fundTransfer` and
`utilPayment`), the `TransactionEntity` → `BankAccountEntity` mapping, the
Flyway migrations (seeded accounts `100015003000`–`100015003013`, zero seeded
transactions, hardcoded `banking_core_service.` prefix in
`V1.0.20210427174721__temp_data.sql`), the legacy `.workshop/playbooks/`
procedure, and the exact startup blockers (`application.yml` has no datasource
or port, `bootstrap.yml` points to Config Server on `8090`, H2 is
`testImplementation` only, and `build.gradle` pulls
`springdoc-openapi-starter-webflux-ui` instead of `webmvc-ui`).

Next, have Devin perform the playbook-to-Skill migration and fix local startup
as part of the workshop so Act 2 runs on Skills and Part 2 boots cleanly:

```
In ts-java-spring-boot-internet-banking, complete two foundational upgrades before we build the statement feature.

First, migrate the legacy playbook at .workshop/playbooks/deliver-banking-feature-sdlc.devin.md into a repo Skill at .agents/skills/deliver-banking-feature-sdlc/SKILL.md with valid YAML frontmatter (name and description), update .agents/skills/banking-feature-sdlc/SKILL.md to pair with the deliver-banking-feature-sdlc Skill instead of the obsolete !deliver-banking-feature-sdlc playbook and document the local bootRun command, and remove .workshop/playbooks/deliver-banking-feature-sdlc.devin.md.

Second, make core-banking-service boot standalone via ./gradlew bootRun --args='--spring.profiles.active=local' without Docker, Config Server, MySQL, or Eureka, while keeping the existing docker profile and docker-compose setup untouched. Add core-banking-service/src/main/resources/application-local.yml configured for port 8092 with an in-memory H2 datasource in MySQL compatibility mode whose JDBC URL creates and selects the banking_core_service schema (INIT=CREATE SCHEMA IF NOT EXISTS banking_core_service\;SET SCHEMA banking_core_service, paired with spring.flyway.default-schema=banking_core_service) so both unqualified tables and the banking_core_service.banking_core_user INSERT in V1.0.20210427174721__temp_data.sql target the same schema without editing applied migrations, Flyway enabled, and Spring Cloud Config and Eureka disabled. In core-banking-service/build.gradle, add com.h2database:h2 as runtimeOnly and switch springdoc-openapi-starter-webflux-ui to springdoc-openapi-starter-webmvc-ui to match spring-boot-starter-web.

Verify by running ./gradlew test in core-banking-service, starting the service with ./gradlew bootRun --args='--spring.profiles.active=local', and confirming GET http://localhost:8092/api/v1/account/bank-account/100015003000 returns HTTP 200.
```

<a id="act-2"></a>
### Act 2 — Deliver one feature live, with verification

The core beat. Use the `deliver-banking-feature-sdlc` and `banking-feature-sdlc`
repo Skills migrated in Act 1. Devin writes the spec and design, implements the
feature, adds unit and H2 persistence tests, catches real brownfield bugs,
fixes them against the acceptance criteria, and produces a PR that walks the
full lifecycle.

```
Follow the deliver-banking-feature-sdlc and banking-feature-sdlc repo skills under .agents/skills/ to deliver an "Account Statement & Transaction History" feature end-to-end in the core-banking-service module of ts-java-spring-boot-internet-banking. Work from the Act 1 branch (preserving the migrated skills and local Spring profile), confine code changes to core-banking-service, and follow existing patterns.

Requirements (SPEC.md at core-banking-service/SPEC.md): add a read endpoint GET /api/v1/account/{accountNumber}/transactions returning an account's transactions most-recent-first, with inclusive date-range filtering (from and to), optional transaction-type filtering, and pagination. Include acceptance criteria and edge cases (empty result, range boundaries, unknown account).

Design (DESIGN.md at core-banking-service/DESIGN.md): add a new additive Flyway migration adding a created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP column to banking_core_transaction (do not edit applied migrations), update TransactionEntity for JPA reads, add a TransactionHistoryDto (id, amount, type, reference number, timestamp), add a repository query returning an account's transactions newest-first, add a service method mapping entities to the DTO with date-range and type filtering, and add the controller endpoint with @Operation and @Tag matching existing style.

Tests: follow src/test/java/com/javatodev/finance/service/TransactionServiceTest.java for service unit tests covering the happy path, an empty result, most-recent-first ordering, and an inclusive date-range boundary case. Also add an H2 persistence test against the real Flyway migrations that saves and queries TransactionEntity rows to verify the JPA mapping and repository query end to end. Run ./gradlew test for core-banking-service and get it green.
```

**The verification beats (two real bugs caught by tests):**

1. **Missing JPA no-arg constructor on `TransactionEntity`.** On `main`,
   `TransactionEntity` carries `@Builder` without `@NoArgsConstructor` /
   `@AllArgsConstructor`. Because `main` only writes transactions and unit
   tests mock `TransactionRepository`, Hibernate never had to instantiate
   `TransactionEntity` from a result set. The H2 persistence test catches
   `InstantiationException: No default constructor for entity` immediately, and
   Devin adds `@NoArgsConstructor` and `@AllArgsConstructor` to
   `TransactionEntity`.

2. **Exclusive vs. inclusive date-range bounds.** A plausible first cut filters
   the date range with strictly exclusive bounds — `timestamp.isAfter(from) &&
   timestamp.isBefore(to)`. It compiles and the happy path passes. The boundary
   test fails:

```
TransactionServiceTest > getTransactionHistory_includesBoundaryTransactions FAILED
  org.opentest4j.AssertionFailedError:
  Expected size: 3 but was: 1
  A transaction whose timestamp equals the range end was dropped.
```

The acceptance criteria specify an **inclusive** range on both ends. The fix is
inclusive comparison (Spring Data `Between` is inclusive, or `!isBefore` /
`!isAfter`) — not relaxing the test. Re-run and the suite goes green:

```bash
./gradlew test
#   TransactionServiceTest — all tests PASSED
#   TransactionRepositoryTest — all tests PASSED
#   BUILD SUCCESSFUL
```

A "compiles and looks reasonable" review would have shipped a statement API
that crashes on real JPA reads or silently omits the last transaction of a
period — exactly the defects a banking reconciliation surfaces in production.
The verification loop caught both before the PR was opened. The full procedure
lives in the migrated `.agents/skills/deliver-banking-feature-sdlc/SKILL.md`.

<a id="act-3"></a>
### Act 3 — Fan out statement features in parallel

The remaining statement capabilities are independent, so launch a Devin session
per feature. Each follows the same repo Skills and produces its own PR gated by
a green test run — the same review bar applied many times in parallel instead
of once in series.

| Session | Feature | Primary symbols |
|---|---|---|
| 1 | Transaction history endpoint (the Act 2 worked example) | `TransactionController` + `TransactionService` + `TransactionRepository` |
| 2 | Monthly statement summary (totals by type for a period) | `TransactionService` aggregation + DTO |
| 3 | Statement export DTO (CSV/JSON projection) | `TransactionHistoryDto` + mapper |
| 4 | Balance-as-of-date query | `TransactionRepository` query + service method |

Each session branches from the Act 1 baseline onto its own feature branch
(`feature/statement-history`, `feature/statement-summary`, …) so parallel
builds never collide.

#### Parallelize from a single session (parent → child)

Instead of launching each session by hand, run one **orchestrator** session
that spawns a child Devin session per feature and monitors them — one agent
fanning itself out across the wave. Paste:

```
Act as the orchestrator for an account-statement feature wave in the core-banking-service module of codev-workshops/ts-java-spring-boot-internet-banking, using child Devin sessions to parallelize the work.

Spawn one child Devin session per feature below, starting from the Act 1 branch that holds the migrated repo Skills and local Spring profile. Give each child the repo, its own feature branch (feature/statement-history, feature/statement-summary, feature/statement-export, feature/balance-as-of), and instruct it to follow the repo's deliver-banking-feature-sdlc and banking-feature-sdlc skills under .agents/skills/: write SPEC.md and DESIGN.md, implement against existing patterns, add unit and H2 persistence tests that assert the contract, and build until ./gradlew test is green.

Features:
1. Transaction history endpoint GET /api/v1/account/{accountNumber}/transactions
2. Monthly statement summary (totals by transaction type for a period)
3. Statement export DTO (CSV/JSON projection of history)
4. Balance-as-of-date query

After launching, monitor the child sessions until each feature is delivered with a green test run. Summarize the results and call out any persistence, boundary, or ordering divergences the children caught.
```

The children inherit the organization's scoped credentials, and each writes to
its own feature branch so parallel builds never collide — the same verified
SDLC loop as a single session, run concurrently from one parent.

<a id="act-4"></a>
### Act 4 — Confidence = programmatic verification

The gates that make every PR trustworthy:

- **Build** (`./gradlew build` in `core-banking-service`): compiles the module
  and assembles the artifact.
- **Unit & persistence tests** (`./gradlew test`): JUnit 5 + Mockito service
  tests plus H2 persistence tests against real Flyway migrations asserting the
  contract — JPA entity mapping, most-recent-first ordering, inclusive
  date-range boundaries, transaction-type filtering, empty result, and
  pagination.
- **Live local run** (`./gradlew bootRun --args='--spring.profiles.active=local'`):
  proves the service boots cleanly on port `8092` and serves real HTTP requests.
- **Devin Review**: an automated reviewer on every PR that helps humans digest
  the diff and flags issues proactively.

A feature is "done" when the test suite is green and the service runs cleanly —
not when the code merely compiles.

---

<a id="part-2"></a>
## Part 2 — Run the Produced Artifact

Check out the PR branch Devin created in Act 2 (so your local checkout has both
the `local` profile and the new statement endpoint), then start
`core-banking-service` on port `8092`:

```bash
git fetch origin
git checkout <act-2-pr-branch>
cd core-banking-service
./gradlew bootRun --args='--spring.profiles.active=local'
```

In a separate terminal, verify a seeded account, create a live fund transfer
(Flyway seeds accounts `100015003000`–`100015003013`, with no initial
transactions), and exercise the new statement endpoint:

```bash
# Confirm seeded account is reachable on port 8092
curl "http://localhost:8092/api/v1/account/bank-account/100015003000"

# Create a live transaction between two seeded accounts
curl -X POST "http://localhost:8092/api/v1/transaction/fund-transfer" \
  -H "Content-Type: application/json" \
  -d '{"fromAccount":"100015003000","toAccount":"100015003001","amount":250.00}'

# Full history, most-recent-first
curl "http://localhost:8092/api/v1/account/100015003000/transactions"

# Inclusive date-range + type filter, paginated
curl "http://localhost:8092/api/v1/account/100015003000/transactions?\
from=2020-01-01T00:00:00&to=2030-12-31T23:59:59&type=FUND_TRANSFER&page=0&size=20"

# Empty result for an account with no transactions in range
curl "http://localhost:8092/api/v1/account/100015003000/transactions?\
from=1990-01-01T00:00:00&to=1990-01-02T00:00:00"
```

Then re-run the full gate to confirm the contract holds:

```bash
./gradlew test
#   BUILD SUCCESSFUL — all tests PASSED
```

> To run the full multi-service stack instead of standalone `core-banking-service`,
> build each service's `bootJar` and Docker image (`javatodev/<service>`), then
> run `cd docker-compose && docker compose up -d`.

---

<a id="confirming-completion"></a>
## Confirming Completion

The milestone is complete when four things are true. Walk through in this order:

**1. Playbook migrated to Skill, service boots locally, and spec/design match
the code.** Confirm `.agents/skills/deliver-banking-feature-sdlc/SKILL.md`
replaced `.workshop/playbooks/deliver-banking-feature-sdlc.devin.md`, and open
`core-banking-service/SPEC.md` and `core-banking-service/DESIGN.md` — the
endpoint contract, filters, ordering, pagination, `local` profile, and schema
change described there match what shipped.

**2. Both brownfield bugs were caught and fixed.** Show `TransactionEntity`
working cleanly in the H2 persistence test and
`getTransactionHistory_includesBoundaryTransactions` passing, then hit the live
endpoint on port `8092` with `to` equal to a transaction's timestamp to prove
boundary rows are kept, not dropped.

**3. The gate is green.** Show `./gradlew test` output: `BUILD SUCCESSFUL` with
unit and H2 persistence tests (happy path, empty result, ordering, boundary)
passing. A green suite is the definition of done; compiling is not.

**4. The before is untouched.** Show that `main` still has the legacy playbook,
only the write-side transaction endpoints, and no standalone `local` profile,
while the Skill migration, startup fixes, and feature live on the branches,
ready for review and merge.

---

<a id="going-next"></a>
## Where This Goes Next

The same SDLC loop extends into real team delivery workflows:

- **Devin Automations** — a ticket tagged for implementation, or a failed CI
  check on the branch, can start a session automatically that follows the repo
  Skills and pushes a fix. See
  [Automations](https://docs.devin.ai/product-guides/automations).
- **Scheduled sessions** — run recurring quality-of-life work on a cadence
  (nightly test runs, weekly coverage-gap sweeps over the transaction area).
- **Child-session fan-out** — the Act 3 orchestrator scales a feature backlog
  across many parallel sessions, each with its own branch and green gate.
- **Skills + `AGENTS.md`** — migrating legacy `.workshop/playbooks/` into
  `.agents/skills/` encodes the shared methodology and repo conventions in the
  current standard so future sessions (and every child session) inherit the
  same lifecycle and verification bar.

---

<a id="key-takeaways"></a>
## Key Takeaways

- The value on display is **Devin orchestrating the entire SDLC on a real
  brownfield service** — migrating a legacy playbook to a repo Skill,
  diagnosing why the service does not start locally, adding a clean standalone
  profile, writing the spec and design, implementing the feature, and gating it
  with tests — not just producing code snippets.
- **Confidence comes from programmatic verification.** Unit and H2 persistence
  tests gate every build, catching real brownfield divergences (a missing JPA
  no-arg constructor on `TransactionEntity` and an exclusive date-range
  boundary dropping the last transaction of a period) before the PR opens.
- **The acceptance criteria are the source of truth**: fixes correct the code
  to match the contract, never the test.
- Features are **independent and parallelizable** — multiple Devin sessions
  deliver multiple statement capabilities at once, each on its own branch with
  its own green gate and PR, guided consistently by shared repo Skills.
- Testing, compliance, and governance stay **first-class**: changes ship with a
  spec, a design, tests run on Devin's VM, and a PR that walks the lifecycle
  for review — higher throughput without giving up quality or auditability.
