# Brownfield Banking Feature, End-to-End — Full-SDLC Demo

A single linear demo showing an Applied AI Engineer how to plan and drive
Devin through an end-to-end **brownfield banking microservice** delivery —
from read-only discovery and sequencing, through agent-workflow modernization
and local runtime enablement, to a shared-schema vertical slice and
collision-free parallel feature fan-out. Rather than copy-pasting pre-baked
prompts, each phase defines the **objective, repo inputs, prompting checklist,
brownfield watch-outs, and programmatic exit gate** so you author prompts
grounded in the repository.

On `main`, `ts-java-spring-boot-internet-banking` still carries a legacy
playbook at
[`.workshop/playbooks/deliver-banking-feature-sdlc.devin.md`](https://github.com/codev-workshops/ts-java-spring-boot-internet-banking/blob/main/.workshop/playbooks/deliver-banking-feature-sdlc.devin.md)
alongside a repo-specific Skill at
[`.agents/skills/banking-feature-sdlc/SKILL.md`](https://github.com/codev-workshops/ts-java-spring-boot-internet-banking/blob/main/.agents/skills/banking-feature-sdlc/SKILL.md),
and `core-banking-service` cannot boot standalone without external
infrastructure. Every phase below closes on a green verification gate before
unlocking the next.

## Table of Contents

- [Quick Start](#quick-start)
- [Repository](#repository)
- [Execution Plan and Dependency Map](#execution-plan)
- [Part 1 — Plan and Deliver the SDLC with Devin](#part-1)
  - [Phase 1 — Discover and sequence the plan (read-only)](#phase-1)
  - [Phase 2 — Build the foundation (workflow plugin and local harness)](#phase-2)
  - [Phase 3 — Deliver the first vertical slice and shared contract](#phase-3)
  - [Phase 4 — Fan out three independent features in parallel](#phase-4)
- [Part 2 — Run and Verify the Produced Artifact](#part-2)
- [Confirming Completion](#confirming-completion)
- [Where This Goes Next](#going-next)
- [Key Takeaways](#key-takeaways)

---

<a id="quick-start"></a>
## Quick Start

Verify the Java 21 toolchain and baseline unit-test gate from the service
module:

```bash
# On Devin VMs (blueprint JDK 21); elsewhere ensure JAVA_HOME points to JDK 21
if [ -d /usr/lib/jvm/jdk-21.0.2+13 ]; then
  export JAVA_HOME=/usr/lib/jvm/jdk-21.0.2+13
  export PATH="$JAVA_HOME/bin:$PATH"
fi

cd core-banking-service
./gradlew test            # the verification gate — must be green
./gradlew build           # compile + test + assemble
```

Prerequisites: **Java 21** (installed at `/usr/lib/jvm/jdk-21.0.2+13` by
`.devin/blueprint.yaml`) and the Gradle wrapper included in the repo. If your
shell defaults to JDK 17, Gradle compilation fails until `JAVA_HOME` points at
JDK 21. Unit tests run on H2 with no external database; standalone
`./gradlew bootRun` does not work on `main` until Phase 2b adds a
self-contained `local` profile.

---

<a id="repository"></a>
## Repository

- [ts-java-spring-boot-internet-banking](https://github.com/codev-workshops/ts-java-spring-boot-internet-banking) —
  a Java 21 / Spring Boot 3.2.4 internet-banking system with a service
  registry, config server, API gateway, and domain services (core banking,
  user, fund transfer, utility payment). Feature work lands in
  **`core-banking-service`**, which owns accounts and transactions
  (`AccountController`, `TransactionController`, `TransactionService`,
  `TransactionRepository`, `TransactionEntity` mapped to
  `banking_core_transaction`). Work in your fork of the repository so upstream
  `main` stays untouched.

---

<a id="execution-plan"></a>
## Execution Plan and Dependency Map

A brownfield AI delivery succeeds when you separate **serialized prerequisites
and shared contracts** from **parallelizable leaf features**. Use this
dependency map as the backbone of your plan:

| Phase | Depends on | Deliverable | Exit gate |
|---|---|---|---|
| **Phase 1 — Discover & Plan** | Baseline `main` | Read-only service map, blocker diagnosis, and sequenced 4-phase delivery plan | Plan explicitly separates foundation, shared schema, and parallel leaf features |
| **Phase 2a — Agent Workflow** | Phase 1 | Repo-scoped plugin (`plugins/banking-feature-sdlc/` + `.devin/config.json` with `triggers: [user]`), updated `.agents/skills/banking-feature-sdlc/SKILL.md`, legacy playbook removed | Plugin loads in `<repo-plugins>`; `@skills:deliver-feature` is opt-in only; legacy playbook deleted |
| **Phase 2b — Local Harness** | Phase 1 | Standalone `local` Spring profile (`bootstrap-local.yml` + `application-local.yml`) with H2 MySQL mode and Flyway | `./gradlew test` green and `GET /api/v1/account/bank-account/100015003000` returns HTTP 200 on `127.0.0.1:8092` |
| **Phase 3 — First Vertical Slice** | Phases 2a & 2b | `GET /api/v1/account/{accountNumber}/transactions`, shared `created_at TIMESTAMP(6)` (UTC) Flyway migration, `TransactionEntity` and `EntityNotFoundException` fixes, unit + H2 persistence tests | `./gradlew test` green, live `curl` boundary check passes, Devin Review clean |
| **Phase 4 — Parallel Fan-Out** | **Phase 3** | 3 independent child-session PRs (monthly summary, CSV/JSON export, balance-as-of-date) with isolated per-feature spec/design files | All 3 PRs green on `./gradlew test` and Devin Review with zero schema or doc collisions |

**Why this order matters:**
- **Phases 2a and 2b are small, isolated PRs.** Keeping agent-workflow packaging
  separate from Spring runtime configuration keeps reviews focused and makes
  each prerequisite independently verifiable.
- **Phase 3 is serialized on purpose.** Every statement read feature needs a
  `created_at` column, a working JPA read mapping on `TransactionEntity`, and
  consistent UTC timestamp semantics. If you fan out from Phase 2 instead of
  Phase 3, parallel sessions invent competing Flyway migrations, conflicting
  timestamp types (`Instant` vs. `LocalDateTime`), and colliding `SPEC.md` /
  `DESIGN.md` files.
- **Phase 4 fans out only genuinely independent slices** on top of the merged
  Phase 3 contract — without repeating the history endpoint already shipped in
  Phase 3.

> **On "done":** a phase is complete when its programmatic exit gate passes
> (`./gradlew test`, live `bootRun` + `curl`, and Devin Review), not when the
> code merely compiles.

---

<a id="part-1"></a>
## Part 1 — Plan and Deliver the SDLC with Devin

Each phase below gives you the inputs, constraints, and pitfalls needed to
write your own prompt to Devin. Write prompts in clear, goal-driven paragraphs
rather than dictating low-level syntax — let Devin inspect the files and
propose the concrete implementation against your exit gate.

<a id="phase-1"></a>
### Phase 1 — Discover and sequence the plan (read-only)

**Objective & why now:** Ground yourself and Devin on the real brownfield
state before changing a single line of code, and turn discovery findings into
an explicit, dependency-ordered delivery plan. With DeepWiki over the repo,
Devin typically maps an unfamiliar service in minutes (coverage depends on repo
structure).

**Repo inputs to point Devin at:**
- Transaction stack: `core-banking-service/src/main/java/com/javatodev/finance/controller/TransactionController.java`, `controller/AccountController.java`, `service/TransactionService.java`, `repository/TransactionRepository.java`, `model/entity/TransactionEntity.java`, and `exception/EntityNotFoundException.java`
- Persistence & runtime: `core-banking-service/src/main/resources/db/migration/`, `application.yml`, `bootstrap.yml`, and `core-banking-service/build.gradle`
- Agent workflow: `.workshop/playbooks/deliver-banking-feature-sdlc.devin.md`, `.agents/skills/banking-feature-sdlc/SKILL.md`, and `.devin/blueprint.yaml`

**What your prompt should cover:**
- Explicitly keep this turn **read-only** (no edits or commits yet).
- Ask Devin to map the write-side transaction flow (`fundTransfer`,
  `utilPayment`), how `TransactionEntity` links to `BankAccountEntity.number`,
  and what the Flyway migrations create and seed.
- Ask Devin to diagnose two blockers: (1) why `./gradlew bootRun` fails
  standalone without Docker, Config Server, MySQL, or Eureka, and (2) what
  must change to replace the obsolete playbook with a modern repo-scoped
  workflow.
- Ask Devin to output a **sequenced delivery plan** that identifies which
  changes are prerequisites, which schema and entity changes form the shared
  contract before parallelization, and what verification gate closes each
  phase.

**Watch-outs to verify in Devin's response:**
- `TransactionEntity` carries `@Builder` with no JPA no-arg constructor and
  maps `account` as `@OneToOne(cascade = CascadeType.ALL)` (breaks as soon as
  an account has more than one transaction).
- `EntityNotFoundException` passes `(message, code)` into
  `SimpleBankingGlobalException(code, message)`, swapping `ErrorResponse`
  fields on 404 responses.
- `V1.0.20210427174721__temp_data.sql` seeds accounts
  `100015003000`–`100015003013` with zero transactions and hardcodes a
  `banking_core_service.` schema prefix on one `INSERT`.
- `bootstrap.yml` points Spring Cloud Config Client at port `8090`, H2 is
  `testImplementation` only, and `build.gradle` pulls
  `springdoc-openapi-starter-webflux-ui` instead of `webmvc-ui`.

**Exit gate:** You have a verified service map and an agreed 4-phase plan that
names the shared-schema boundary before moving to Phase 2.

---

<a id="phase-2"></a>
### Phase 2 — Build the foundation (workflow plugin and local harness)

Deliver the two prerequisites as **two small, independent PRs** so each can be
verified and reviewed cleanly before feature work begins.

#### Phase 2a — Modernize the agent workflow (Playbook → Repo Plugin)

**Objective & why now:** Replace the obsolete `.workshop/playbooks/` workflow
with a repo-scoped Devin plugin while keeping repo-specific build/package
mechanics in `.agents/skills/banking-feature-sdlc/SKILL.md`. Doing this first
ensures Phases 3 and 4 run on the modernized workflow.

**Repo inputs to point Devin at:**
- `.workshop/playbooks/deliver-banking-feature-sdlc.devin.md`
- `.agents/skills/banking-feature-sdlc/SKILL.md`

**What your prompt should cover:**
- Package the portable 7-step SDLC procedure into a repo-scoped plugin under
  `plugins/banking-feature-sdlc/` (`.devin-plugin/plugin.json`,
  `skills/deliver-feature/SKILL.md`, `references/worked-example.md` for
  progressive disclosure, and a glob-scoped plugin rule
  `rules/verification-guardrails.md` targeting `core-banking-service/**`),
  wired via `.devin/config.json` (`requiredPlugins`).
- Set `triggers: [user]` on `deliver-feature` so it mirrors explicit
  `!playbook` opt-in (`@skills:deliver-feature` or
  `/banking-feature-sdlc:deliver-feature`) instead of auto-triggering heavy
  `SPEC.md`/`DESIGN.md` ceremony on small fixes.
- Update `.agents/skills/banking-feature-sdlc/SKILL.md` to pair with
  `@skills:deliver-feature`, document the JDK 21 `JAVA_HOME` export and local
  `bootRun` command, and delete `.workshop/playbooks/deliver-banking-feature-sdlc.devin.md`.

**Watch-outs:**
- Do not duplicate the SDLC procedure into both `plugins/` and
  `.agents/skills/` — keep portable SDLC procedure + guardrails in the plugin
  and repo mechanics in `.agents/skills/banking-feature-sdlc/SKILL.md`.
- Because `triggers: [user]` hides `deliver-feature` from model-initiated
  search, verify plugin loading in `<repo-plugins>` and invoke it explicitly
  in Phases 3 and 4.

**Exit gate:** Valid plugin manifest, legacy playbook removed, plugin loads
for this repo only, and Devin Review is clean.

#### Phase 2b — Add the standalone `local` verification harness

**Objective & why now:** Make `core-banking-service` boot standalone on
`127.0.0.1:8092` with H2 and the real Flyway migrations so Phases 3 and 4 can
verify persistence and live HTTP contracts without spinning up the 11-container
Docker Compose stack.

**Repo inputs to point Devin at:**
- `core-banking-service/src/main/resources/application.yml`
- `core-banking-service/src/main/resources/bootstrap.yml`
- `core-banking-service/src/main/resources/db/migration/`
- `core-banking-service/build.gradle`

**What your prompt should cover:**
- Add a standalone `local` Spring profile while leaving the existing `docker`
  profile, `docker-compose/`, and applied Flyway migrations untouched.
- Disable Spring Cloud Config Client at **bootstrap time** (for example via
  `bootstrap-local.yml`), disable Eureka discovery, bind the server to
  `127.0.0.1:8092`, and configure H2 in MySQL compatibility mode with
  case-insensitive lookups (`IGNORECASE=TRUE`), the `banking_core_service`
  schema initialized and selected for Flyway, and Hibernate `ddl-auto: validate`
  so schema/entity drift fails fast.
- Update `core-banking-service/build.gradle` so H2 is available at runtime
  (`runtimeOnly`) and Springdoc matches `spring-boot-starter-web`
  (`springdoc-openapi-starter-webmvc-ui`).
- Verify both `./gradlew test` and a live standalone `bootRun` request against
  seeded account `100015003000`.

**Watch-outs:**
- **Bootstrap Config Server override:** Disabling Config Client only in
  `application-local.yml` is not enough. Because `spring-cloud-starter-bootstrap`
  loads `bootstrap.yml` first, a reachable Config Server on port `8090` will
  still inject remote MySQL settings and override H2 unless Config Client is
  disabled in `bootstrap-local.yml`.
- **Schema prefix in seed migration:** `V1.0.20210427174721__temp_data.sql`
  writes to `banking_core_service.banking_core_user`. Create and select the
  `banking_core_service` schema in the H2 JDBC URL and set Flyway's default
  schema to `banking_core_service` rather than editing the applied migration.

**Exit gate:** `./gradlew test` is green, standalone `bootRun` starts cleanly
on `127.0.0.1:8092` (even if Config Server is reachable),
`GET http://127.0.0.1:8092/api/v1/account/bank-account/100015003000` returns
HTTP 200, and Devin Review is clean.

---

<a id="phase-3"></a>
### Phase 3 — Deliver the first vertical slice and shared contract

**Objective & why now:** Deliver the core read endpoint
(`GET /api/v1/account/{accountNumber}/transactions`) end-to-end using the
modernized plugin and repo Skill. Because this slice lands the shared
`created_at` Flyway migration and fixes pre-existing entity and exception
defects, merging it establishes a clean contract that Phase 4's parallel
sessions can build on without colliding.

**Repo inputs to point Devin at:**
- Plugin & Skill: `@skills:deliver-feature` (`plugins/banking-feature-sdlc/`)
  and `.agents/skills/banking-feature-sdlc/SKILL.md`
- Module: `core-banking-service/` (starting from the Phase 2 baseline)
- Reference test style: `core-banking-service/src/test/java/com/javatodev/finance/service/TransactionServiceTest.java`

**What your prompt should cover:**
- Explicitly invoke `@skills:deliver-feature` alongside `banking-feature-sdlc`,
  confining all code changes to `core-banking-service`.
- Write feature-scoped spec and design docs under
  `core-banking-service/docs/statement-history-SPEC.md` and
  `core-banking-service/docs/statement-history-DESIGN.md` (not a single root
  `SPEC.md` that parallel features would overwrite).
- Define the endpoint contract: `GET /api/v1/account/{accountNumber}/transactions`
  returning an account's transactions **most-recent-first**, with **inclusive**
  `from` and `to` date-range bounds, optional `type` filter, pagination, and
  explicit edge cases (empty result, exact boundary timestamps, unknown
  account returning 404).
- Specify the shared schema contract: one new additive Flyway migration adding
  `created_at` with microsecond precision (`TIMESTAMP(6)`) and consistent UTC
  handling (never editing applied migrations), plus updating `TransactionEntity`
  for real JPA reads and multiple transactions per account.
- Require both JUnit 5 + Mockito service unit tests and an H2 persistence test
  running against the real Flyway migrations.

**Brownfield defects verified by this phase:**
Rather than relying on scripted red-to-green failures (which well-written
Skills often prevent on the first pass), confirm that the PR and test suite
explicitly cover all five real defects in `core-banking-service`:

1. **Missing JPA no-arg constructor on `TransactionEntity`** — masked on `main`
   because only writes existed; verified by the H2 persistence read test
   (`@NoArgsConstructor` + `@AllArgsConstructor`).
2. **`@OneToOne(cascade = CascadeType.ALL)` on `TransactionEntity.account`** —
   breaks when an account has multiple transactions; fixed to `@ManyToOne` and
   verified by persisting multiple rows for one account.
3. **Swapped `(message, code)` in `EntityNotFoundException`** — swaps
   `ErrorResponse` fields on 404 for unknown accounts; verified by an
   unknown-account test asserting both error code and message.
4. **Inclusive vs. exclusive date-range bounds** — exclusive `isAfter`/`isBefore`
   silently drops transactions at `timestamp == from` or `timestamp == to`;
   verified by a boundary test asserting exact-endpoint rows are kept.
5. **Subsecond timestamp precision and UTC drift** — plain `TIMESTAMP`
   truncates microseconds on boundary checks; fixed with `TIMESTAMP(6)` and
   UTC normalization.

*(Optional verification check: temporarily revert `@NoArgsConstructor` or switch
to exclusive `isAfter`/`isBefore` and re-run `./gradlew test` to observe the
exact failures — `InstantiationException` and dropped boundary rows — before
restoring the fix.)*

**Exit gate:** `./gradlew test` is green (unit + H2/Flyway persistence tests),
live `curl` checks against `127.0.0.1:8092` pass including an exact `to`
boundary timestamp, and Devin Review is clean. Merge Phase 3 into your working
base branch before starting Phase 4.

---

<a id="phase-4"></a>
### Phase 4 — Fan out three independent features in parallel

**Objective & why now:** Scale the verified SDLC loop across three remaining
statement capabilities concurrently using one **orchestrator** session that
spawns three child Devin sessions. Because Phase 3 already merged the shared
`created_at` column, `TransactionEntity` mapping, and UTC convention, these
three slices are genuinely independent.

| Child session | Feature | Branch | Isolated spec/design paths |
|---|---|---|---|
| 1 | Monthly statement summary (totals by transaction type for a period) | `feature/statement-summary` | `core-banking-service/docs/statement-summary-SPEC.md` & `DESIGN.md` |
| 2 | Statement export DTO (CSV and JSON projections of history) | `feature/statement-export` | `core-banking-service/docs/statement-export-SPEC.md` & `DESIGN.md` |
| 3 | Balance-as-of-date query | `feature/balance-as-of` | `core-banking-service/docs/balance-as-of-SPEC.md` & `DESIGN.md` |

**What your orchestrator prompt should cover:**
- Target **your fork** of `ts-java-spring-boot-internet-banking` (never
  hardcode an upstream org you cannot push to) and explicitly set the base
  branch to the **Phase 3 baseline** (not Phase 2).
- Instruct the orchestrator to spawn one child session per feature above on its
  own branch, passing `@skills:deliver-feature` and `banking-feature-sdlc`.
- Require each child to reuse Phase 3's existing `created_at` (`TIMESTAMP(6)`,
  UTC) schema and `TransactionEntity` mapping (no duplicate `created_at` Flyway
  migrations), write to its own `core-banking-service/docs/<feature>-SPEC.md`
  and `DESIGN.md`, and run `./gradlew test` (JDK 21) until green.
- Specify whether the orchestrator should stop after PR creation and Devin
  Review or also coordinate merges, and ask it to summarize any boundary,
  timezone, or ordering divergences caught across the wave.

**Watch-outs:**
- **Do not re-run Feature 1 (transaction history)** in the wave — it already
  shipped in Phase 3.
- **Keep timezone handling consistent:** require UTC (`ZoneOffset.UTC`) for
  period boundaries (`YearMonth`, `asOf`) and `@PrePersist` defaults so
  balance-as-of, summary, and export agree on boundary transactions.
- **Legacy pre-migration rows:** for monthly summaries and balance-as-of
  queries, clarify how rows without a real historical timestamp should be
  handled rather than silently attributing them to the migration timestamp.

**Exit gate:** All 3 child PRs pass `./gradlew test` (unit + H2/Flyway
persistence tests) and Devin Review with zero Flyway or `SPEC.md`/`DESIGN.md`
merge conflicts.

---

<a id="part-2"></a>
## Part 2 — Run and Verify the Produced Artifact

Check out the Phase 3 branch (or your fork's `main` after merging Phase 3) and
start `core-banking-service` standalone on `127.0.0.1:8092`:

```bash
if [ -d /usr/lib/jvm/jdk-21.0.2+13 ]; then
  export JAVA_HOME=/usr/lib/jvm/jdk-21.0.2+13
  export PATH="$JAVA_HOME/bin:$PATH"
fi

PHASE3_BRANCH="main"            # replace with your Phase 3 PR branch if unmerged
git fetch origin
git checkout "$PHASE3_BRANCH" && git pull --ff-only origin "$PHASE3_BRANCH"

cd core-banking-service
./gradlew bootRun --args='--spring.profiles.active=local'
```

In a separate terminal, verify a seeded account, create a live fund transfer
(which writes two rows: debit on `100015003000` and credit on `100015003001`),
and exercise the new statement endpoint:

```bash
# Confirm seeded account is reachable on 127.0.0.1:8092
curl "http://127.0.0.1:8092/api/v1/account/bank-account/100015003000"

# Create a live transaction between two seeded accounts
curl -X POST "http://127.0.0.1:8092/api/v1/transaction/fund-transfer" \
  -H "Content-Type: application/json" \
  -d '{"fromAccount":"100015003000","toAccount":"100015003001","amount":250.00}'

# Full history, most-recent-first
curl "http://127.0.0.1:8092/api/v1/account/100015003000/transactions"

# Inclusive date-range + type filter, paginated
curl "http://127.0.0.1:8092/api/v1/account/100015003000/transactions?from=2020-01-01T00:00:00&to=2030-12-31T23:59:59&type=FUND_TRANSFER&page=0&size=20"

# Empty result for an account with no transactions in range
curl "http://127.0.0.1:8092/api/v1/account/100015003000/transactions?from=1990-01-01T00:00:00&to=1990-01-02T00:00:00"
```

Then copy the exact `timestamp` returned by the full-history call and pass it
as `to=<exact-timestamp>` to confirm the boundary row is included, not dropped,
and re-run the full test gate:

```bash
./gradlew test
#   BUILD SUCCESSFUL — all tests PASSED
```

> **Auth note:** Standalone `local` mode calls `core-banking-service` directly
> on `127.0.0.1:8092` (bypassing API Gateway). When running the full Docker
> Compose stack (`cd docker-compose && docker compose up -d`), requests route
> through API Gateway on port `8082` and require a Keycloak Bearer token.

---

<a id="confirming-completion"></a>
## Confirming Completion

The demo is complete when four checks pass in order:

**1. Foundation is in place (Phases 2a & 2b).** Confirm
`plugins/banking-feature-sdlc/` + `.devin/config.json` replaced
`.workshop/playbooks/deliver-banking-feature-sdlc.devin.md`, and
`core-banking-service` boots standalone on `127.0.0.1:8092` via
`bootstrap-local.yml` + `application-local.yml` with H2 and Flyway.

**2. Shared contract and brownfield fixes are verified (Phase 3).** Confirm
`core-banking-service/docs/statement-history-SPEC.md` and `DESIGN.md` match the
shipped endpoint, `TransactionEntity` (`@NoArgsConstructor`,
`@AllArgsConstructor`, `@ManyToOne`) and `EntityNotFoundException` are fixed,
and both the H2 persistence test and exact-boundary `curl` call pass.

**3. Parallel fan-out landed cleanly (Phase 4).** Confirm all three wave PRs
(monthly summary, CSV/JSON export, balance-as-of-date) branched from Phase 3,
passed `./gradlew test` and Devin Review, and introduced no duplicate
`created_at` Flyway migrations or colliding `SPEC.md`/`DESIGN.md` files.

**4. Upstream baseline is untouched.** Confirm upstream `main` still holds the
original brownfield state (legacy playbook, write-only endpoints, no `local`
profile), while your fork and feature branches carry the modernized plugin,
local harness, and delivered features.

---

<a id="going-next"></a>
## Where This Goes Next

The same plan-first SDLC loop extends into team-scale delivery workflows:

- **Devin Automations** — a ticket labeled for implementation, or a failed CI
  check on a branch, can launch a session automatically that follows the repo
  plugin and Skills and pushes a fix. See
  [Automations](https://docs.devin.ai/product-guides/automations).
- **Scheduled sessions** — run recurring engineering hygiene on a cadence
  (nightly persistence test sweeps, weekly coverage-gap checks over the
  transaction area).
- **Child-session fan-out** — the Phase 4 orchestrator scales a feature backlog
  across parallel sessions once shared schema and API contracts are settled.
- **Plugins, Skills, and `AGENTS.md`** — packaging portable procedures in a
  repo plugin (with `triggers: [user]` and glob-scoped guardrails), keeping
  repo mechanics in `.agents/skills/`, and documenting always-on conventions in
  `AGENTS.md` gives the whole team — and child sessions — a consistent
  verification bar.

---

<a id="key-takeaways"></a>
## Key Takeaways

- **Plan before parallelizing:** read-only discovery (Phase 1) surfaces the
  shared-schema and entity-contract boundary so you serialize Phase 3 first and
  fan out Phase 4 without competing migrations or merge conflicts.
- **Author prompts from constraints and gates, not scripts:** an Applied AI
  Engineer who grounds prompts in repo files, invariants, and programmatic exit
  gates can adapt this workflow to any brownfield service.
- **Separate portable procedure from repo mechanics:** a repo-scoped plugin
  (`plugins/banking-feature-sdlc/` with `triggers: [user]` and glob-scoped
  guardrails) paired with `.agents/skills/banking-feature-sdlc/SKILL.md`
  replaces obsolete playbooks without over-triggering ceremony on small fixes.
- **Programmatic verification is the definition of done:** unit tests, H2 +
  Flyway persistence tests, standalone `bootRun` + `curl`, and Devin Review
  catch real brownfield defects (`@OneToOne`, missing no-arg constructor,
  swapped exception args, exclusive bounds, microsecond truncation) before code
  merges.
- **Governance scales with throughput:** parallel child sessions ship specs,
  designs, tests, and reviewed PRs on isolated branches — raising team capacity
  without trading away auditability.
