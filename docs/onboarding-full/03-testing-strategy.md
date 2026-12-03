# 03 · Testing strategy

> **In one line:** the pyramid (unit / integration / E2E) gives coverage; **mutation testing is the
> sole quality gate**; **property-based tests** encode invariants; and a set of **erosion classes**
> stops an agent from quietly weakening any of it across `/clear`.

Authoritative reference: `docs/reference/testing-strategy.md`, governed by ADR-0008 / ADR-0018 /
ADR-0019 / ADR-0026 / ADR-0032.

> ⚠️ **Trust the config over the prose.** `testing-strategy.md` was authored early and marks
> Playwright, frontend Stryker, property tests, and the frozen clock as "deferred." The current
> checkout has all of them **live**. When in doubt, believe `package.json` / `pyproject.toml` /
> `stryker.config.cjs` / the on-disk test dirs.

---

## 1 · The pyramid

| Layer | Purpose | Backend | Frontend |
|---|---|---|---|
| **Unit** | Pure logic, no DB/network/Nuxt runtime | `backend/tests/unit/**` (pytest) | `frontend/tests/**` (Vitest) |
| **Integration** | Real DB / HTTP / Celery / testcontainer | `backend/tests/integration/**`, `tests/api/**` | `@nuxt/test-utils` mounted-Nuxt |
| **E2E** | Full browser journey | — | Playwright (+ POM in `tests/e2e/pom/`) |

Orthogonal overlays that don't fit the layer split: **snapshot**, **property-based**, contract
(Schemathesis / OpenAPI), accessibility (`@axe-core/playwright`).

- **Unit** — `pytest>=8.3` (`asyncio_mode="auto"`, xdist + split); default run excludes property
  tests (`-m 'not pbt'`). Frontend `vitest run` + Vue Test Utils + v8 coverage.
- **Integration** — real **testcontainers Postgres** (`testcontainers[postgres,localstack]>=4.8`),
  per-test rollback; a LocalStack container for SES/SNS/SQS. FastAPI `TestClient` for the API layer;
  Celery worker tests run eager (`task_always_eager=True`) against a real sync session — **no mock
  broker**.
- **E2E** — four Playwright configs: `playwright.config.ts`, `-ct` (component testing),
  `deploy-smoke` (`@smoke`), `local-stack` (`@local-stack`, driven by `make e2e-local`). Page-Object
  models under `frontend/tests/e2e/pom/`.

### The no-`AsyncSession`-mocking rule (ADR-0008)

A hard, Semgrep-enforced discipline:

- Tests **must not** mock `AsyncSession`, `async_sessionmaker`, `sessionmaker`, or anything in the
  `sqlalchemy` namespace (`ban-mock-async-session`).
- Integration tests **must** use the testcontainers Postgres fixture.
- Unit tests under `tests/unit/**` **must not** import `testcontainers` or instantiate an
  `Engine`/`Session`.

Rationale: the app uses raw `AsyncSession` via `Depends(get_session)`, no repository pattern,
`lazy="raise_on_sql"`. Mocking the query API produces tests that pass against a fake and miss real
SQL errors. Test against real Postgres or don't claim the behaviour.

---

## 2 · Snapshot testing — byte-diff evidence

The channel for any *"no behavioural drift / byte-identical"* claim (ADR-0018/0019 axis b):

- **Backend:** **syrupy** `*.ambr` snapshots co-located in `__snapshots__/`; update with `pytest
  --snapshot-update`.
- **Frontend:** Vitest `toMatchSnapshot` / `toMatchInlineSnapshot`, `*.snap`; update with `vitest -u`.
- **Frozen clock** (cross-stack anchor): `2026-05-01T00:00:00Z` — backend `time-machine`, frontend
  `vi.useFakeTimers`. Snapshot files are excluded from the trailing-whitespace hook.
- Snapshots **never auto-retire** — deleting one is an erosion event that must be justified.

---

## 3 · Mutation testing — the sole quality gate (ADR-0026)

Rainbow does **not** treat line coverage as a quality gate — every coverage grain is gameable
without exercising behaviour. The quality signal is **mutation score**: does the test actually fail
when the code is broken?

- **Backend: mutmut v3** (`[tool.mutmut]` in `backend/pyproject.toml`). **Frontend: Stryker v9.6**
  (`stryker.config.cjs`, Vitest runner + TypeScript checker that rejects mutants which don't compile).
- **Cadence:** weekly cron (`0 22 * * 0` = Sunday **22:00 UTC**) in `.github/workflows/mutation.yml`,
  plus `workflow_dispatch` for on-demand pre-merge runs. (ADR-0018 words this as "Sunday 22:00
  Europe/Paris"; the job actually fires at 22:00 UTC — a known, workflow-documented drift.)
- **Not warn-only.** Surviving mutants are **auto-issued** (`mutation-survivors-<scope>` label) → a
  tasks-substrate row → kill-mutant PRs (triaged by `/triage-mutant`). A human stays on the merge gate.
- **Gate-tightening trigger** (defined in ADR-0018): score **≥ 80 % for 4 consecutive weekly runs →
  switch to "block on regression from the last-green baseline"** (relative, not an absolute threshold — absolutes are
  brittle under scope expansion). The per-PR gate is a **mutant-count delta** guard
  (`mutation_check_regression.py`), not a percentage.
- **Anti-rot:** a `mutation-cadence-decayed` check (nightly, in `main-canary.yml`; it was per-PR until 2026-11-19) goes red if the last green run is >14 days
  old; the survivor kill-list goes red if any issue is >30 days untriaged.
- **Scope discipline:** backend `paths_to_mutate` is a deliberately-curated list of pure-logic modules
  (pricing, orders service, payments, preflight, invoicing allocator, BAT, …); `app/models/` is
  **excluded** (declarations produce uniformly-equivalent mutants). Frontend mutates only `.ts`
  (`.vue` SFCs are out of scope) and is **sharded ~13 ways** (`STRYKER_SHARD`) balanced by *measured
  mutant count* per file, not LOC — with structural guards pinning the shard union to the on-disk
  file list so nothing silently falls out of scope.

### Coverage's actual role (ADR-0026)

Coverage is **mutation-scope-readiness input, not a quality gate.** A file graduates into
`paths_to_mutate` only once its coverage passes a threshold (initially 70 % line). A
`coverage-uncovered-new-files` floor catches the "we forgot this file exists" shape. The
`/substrate-health` skill is the operator's decay radar.

---

## 4 · Property-based testing (ADR-0032)

Beyond example-based tests, invariants are encoded as **properties**:

- **Tools:** **Schemathesis** (OpenAPI-conformance fuzzing at the FastAPI seam), **Hypothesis**
  (backend domain invariants), **fast-check** (frontend). Backend `tests/property/**` is live; the
  frontend arm is forward-armed.
- **Inherits ADR-0026:** *"a property is just a test; its strength is judged by mutation, never by
  PR-time execution."*

### The load-bearing rule: a drafted property is not a verified invariant

An agent can write a plausible property that is subtly wrong — one that **ossifies a bug**. So
(R-ADR0032-02) a property is not trusted until it is **all three** of:

1. **Mutation-killed** — it must kill ≥1 otherwise-surviving mutant (a property that kills nothing is
   vacuous). Verified by a recorded targeted mutmut/Stryker check, never assumed from the weekly run.
2. **Architect-ratified** — only the human can catch a false-but-non-vacuous property. Ratification
   also confirms the per-property mutation-kill is actually wired.
3. **SPEC / Class-N-seeded** — derived from an invariant a SPEC, erosion class, or ratified ADR /
   decision-record clause already asserts, not from code shape alone.

Every property file carries a `# proves:` provenance line (`Class NN`, or the ratified ADR /
decision-record clause it is seeded from); `/draft-properties`-emitted files
are stamped `# UNRATIFIED` until an architect signs off. Deletion or weakening fires **Class 47
`PBT-property-weakened`**.

---

## 5 · The refactor-safety self-check & erosion classes

This is how the testing floors *survive a memoryless agent*. CLAUDE.md §3 carries the **self-check,
items 1–7** — weighed on *every* change:

1. **Mutation testing** — is the changed area in mutation scope? (+ the ADR-0032 property check)
2. **Snapshots** — updated, diff zero, on any "no drift" claim?
3. **Post-migration completeness** — new enum/type → ban the old form + prove exhaustiveness same PR?
4. **TDD-for-fix** — a `fix(...)` commit's own diff touches a test (or a prior `test(...)` commit, or
   `fix(no-test):` + justification)?
5. **Claim discipline** — every quantitative claim is shape A (measured+ref) / B (softened+hedge) /
   C (`[unverified]`/`[illustrative]`)?
6. **Propagation** — touching an erosion class → strict-shape justification + decision-log?
7. **Registry** — new path/file-kind/type/discipline-ADR → add a propagation-registry row?

Items 8+ are path-gated (they load when you touch the relevant code). The `/refactor-check` skill
walks the full list on demand and is auto-surfaced by a Stop hook after a `refactor(...)`/`fix(...)`
commit.

### Erosion classes ("Class N")

Named, greppable PR-time surfaces for discipline-weakening diffs, detected by file-deletion /
line-removal scans (`scripts/erosion_check.py`, run on pre-push and mirrored in `lint.yml`). The
**eight base classes** (ADR-0018): a deleted snapshot, a narrowed `paths_to_mutate` line, a deleted
hook handler, a removed Semgrep migration rule, a removed vocabulary entry, an added `xfail`/`skip`, a
removed registry row, an ADR amendment. Each demands a strict, mechanically-parseable commit-body
marker (`# <Erosion-type>: <reason>`) plus a decision-log entry.

Beyond the base eight, **every SPEC mints its own Class-N floor** — e.g. Class 38 (cart "quote ==
charge"), Class 41 (raw order-state never on the wire), Class 47 (PBT), Class 54 (loop floor). These
are exactly the invariants that properties are seeded from. Full index:
`docs/reference/refactor-safety-index.md`.

> The erosion-check hook lives where its *own deletion* would fire the gate — so an agent can't
> quietly disable the guard.

Continue → [04 · Skills & workflows](04-skills-and-workflows.md).
