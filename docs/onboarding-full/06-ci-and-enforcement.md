# 06 · CI, enforcement & deployment

> **In one line:** the **human/CI-facing** enforcement layer — git pre-commit hooks, the
> re-run-everything CI stack, the security/policy tooling (Semgrep · Conftest · gitleaks ·
> actionlint · hadolint), branch-protection rulesets, and the deploy pipeline — sitting *outside*
> the Claude Code harness of [01](01-the-harness.md) and forming the real merge gate.

The [harness](01-the-harness.md) hooks are in-session, advisory, and best-effort — they steer the
agent, they don't stop a merge. **This** layer is what actually gates code into `main` and out to
staging. A joiner's first confusion is almost always the word "hook": Claude Code **PreToolUse/Stop
hooks** (Python, `.claude/hooks/`, best-effort) are a *different thing* from **git pre-commit hooks**
(`.pre-commit-config.yaml`, blocking at commit/push). This guide is about the second kind and
everything downstream of it. Governed by ADR-0014 (CI) + ADR-0016 (Tier A enforcement).

---

## Section A · The defense-in-depth model (read this first)

Enforcement is layered from **most-advisory** to **most-binding**. No single layer is trusted; the
outer layers assume the inner ones were bypassed.

```
 Layer 1  Claude Code PreToolUse/Stop hooks    in-session, advisory, best-effort
          (.claude/hooks — see 01)             fast steering; NEVER the gate
              │  bypassable: a hook is fail-open; a human never sees it
              ▼
 Layer 2  git pre-commit hooks                 local, blocking at commit / push time
          (.pre-commit-config.yaml, ~55 hooks) fast feedback on the developer's machine
              │  bypassable: `git commit --no-verify` (the inline Bash guard blocks it
              │              for Claude, but a human at a raw terminal can still do it)
              ▼
 Layer 3  CI Tier A re-run                      lint.yml re-runs the WHOLE pre-commit /
          (.github/workflows/lint.yml)          semgrep / conftest / gitleaks stack with
              │                                 full history — catches the --no-verify bypass
              ▼
 Layer 4  Branch-protection rulesets            required status checks gate the merge button
          (policies/github/rulesets/            nothing merges until they are green
           main-protection.json)
```

The key insight — **local hooks are for speed, CI is the actual gate.** Layer 2 exists so a
developer gets a red result in ~seconds instead of waiting on a CI round-trip; but the moment
someone runs `git commit --no-verify`, Layer 2 is gone. Layer 3 (`lint.yml`) re-runs the *identical*
stack in CI with `fetch-depth: 0` (full history), so the bypass is caught anyway. Layer 4 then
refuses to expose the merge button until the required check reports green. The one required
context is **`pr-gate`**, the aggregate job of `pr.yml`. It fans in `lint.yml` (the pre-commit,
infra and `scripts/tests` catch-all jobs, called as a reusable workflow), the domain lanes and the
memory and triage bot verdicts, so a skipped lane counts as green and a failed one is red. See
`main-protection.json`:

```json
"required_status_checks": [
  { "context": "pr-gate" }
]
```

The ruleset also blocks branch deletion + non-fast-forward, dismisses stale reviews on push, and
requires review-thread resolution — but the load-bearing merge gate is that status check.

---

## Section B · The pre-commit stack (`.pre-commit-config.yaml`)

`default_install_hook_types: [pre-commit, commit-msg, pre-push]` — the config installs into **three**
git stages, and *which stage a hook runs at is load-bearing* (see the branch-range gates below). The
file wires ~55 hooks. Two mechanical details worth knowing before you read the groups:

- **`fail_fast: true` on the four auto-fixers** (trailing-whitespace, end-of-file-fixer, `ruff --fix`,
  `ruff-format`). When an auto-fixer modifies a file, the run aborts *before* the slow strict hooks
  (mypy) execute — this deliberately avoids a stash/restore index-desync bug. Practically: if a
  formatter touches your file, the commit fails, you `git add` the fix and re-commit, and the second
  pass is clean. This is expected, not an error (it's why `/commit` re-stages mid-run).
- **Path-scoped `files:` regexes** mean most hooks no-op on an unrelated diff. A docs-only commit
  pays for almost none of this stack.

### (a) Third-party formatters / linters (auto-fixing where possible)

| Hook | Catches | Notes |
|---|---|---|
| `trailing-whitespace`, `end-of-file-fixer` | hygiene | snapshot `*.ambr` / `*.snap` excluded (leading blank-line indentation is load-bearing there) |
| `ruff` (`--fix`) + `ruff-format` | Python lint + format | backend |
| `mypy` (`--strict`) | type errors | three scopes: backend (`app alembic tests`), the **Claude stack** (`.claude/hooks`, `.claude/scripts`, `scripts`), and a **`mypy-gate-coverage` meta-gate** that walks the repo and fails if *any* `.py` file escapes both mypy `files:` regexes — so a new top-level Python dir can't silently dodge type-checking |
| `eslint`, `vue-tsc` (`--strict`), `vitest` | frontend lint / types / unit | file-scoped at pre-commit, with `-discover` twins at **pre-push** that always run the full project (catches a shared-config edit that breaks a file the commit didn't touch) |
| `hadolint` | Dockerfile lint | system binary, `--failure-threshold error` |
| `tofu fmt -check` | HCL formatting | recursive over `infra/` |
| `actionlint` | GitHub workflow YAML | incl. SHA-pinning (S-19/S-20) |

### (b) The `repo: local` project-discipline gates

These are the **enforcement arm of the ADRs** — the mechanical floor under the advisory
context-inject hooks of [01](01-the-harness.md). They split into three shapes.

**pygrep ban-rules** — fast regex bans, each *paired* with an authoritative Semgrep AST rule (see
Section C for the pairing rationale). A sample of what they refuse:

- `ban-mock-async-session` — no mocking `AsyncSession` / `sessionmaker` / `sqlalchemy.` in tests
  (ADR-0008; the AST twin is Semgrep S-03).
- `ban-print-in-app` — structlog only, no `print()` in `backend/app/` (ADR-0013).
- `ban-base-http-middleware` — no `BaseHTTPMiddleware`, use pure ASGI (ADR-0013; the regex is a
  fast-path heuristic, Semgrep S-02 is authoritative and also catches multi-line imports).
- `ban-aws-keys-in-workflows` — no `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` in workflow YAML;
  OIDC-only (S-19).
- `ban-upload-code-coverage-action` — refuses `uses: actions/upload-code-coverage`, i.e. refuses
  coverage-as-a-health-signal as a project-sanctioned wire (ADR-0026). A structural block, because a
  future agent regenerating from cache might "fix" the apparent omission.

**Branch-range discipline gates** — these run at **pre-push** and walk `git log <base>..HEAD` over the
whole branch (not a single commit), so they need the full range that only exists at push time:

- `fix-tdd-check` — a `fix(...)` commit must pair a test (own diff, a preceding `test(...)` commit, or
  a `fix(no-test):` exemption) (ADR-0018 axis d).
- `snapshot-phrase-check` — a behavioural-drift / "byte-identical" claim in a commit body must either
  touch a `__snapshots__/` path or carry a shape-A/B/C hedge (ADR-0018 axis b).
- `claim-discipline-check` — every precise quantitative claim in a commit body or edited
  `docs/decisions` / `docs/adrs` file must be shape A (measured + ref) / B (hedge) / C
  (`[unverified]` / `[illustrative]`) (ADR-0018 axis e).
- `migration-check` — a new top-level `StrEnum` / `Enum` / `@dataclass` / `BaseModel` paired with a
  migration phrase must also touch a `policies/semgrep/` file (ban the old form) (ADR-0018 axis c).
- **`erosion-check`** — the keystone. It scans the `<base>..HEAD` diff for **eight erosion classes** —
  snapshot deletion, mutation-scope narrowing, hook-handler deletion, Semgrep/Conftest rule removal,
  vocabulary-line removal, `xfail`/`skip` addition, registry-row removal, ADR amendment — and each
  requires a strict-shape `# <Erosion-type>: <reason>` commit-body marker **plus** a decision-log
  entry. It also enforces registry coherence (a new top-level dir needs a propagation-registry row).
  This is the mechanical backstop for the whole erosion-class story in
  [03 · Testing strategy](03-testing-strategy.md).

**Structural / parity gates** (mostly `stages: [pre-commit]`, stateless against git history):

- `i18n-parity-gate` — every non-default locale's key set matches `fr.json` modulo the deferred
  allowlist (SPEC-0007 FR-8).
- `tasks-substrate-validate` — the `docs/tasks/` files satisfy the row-ID grammar / status vocab /
  heading-freshness / date rules (mirrors `scripts/tasks.py validate`).
- `compose-parity-check` — `compose.dev.app.yaml` env ⊇ the Fargate task-def env, and the LocalStack
  `SERVICES=` set ⊇ the backend's boto3 service set.
- `email-template-lints` — `.html.jinja`/`.txt.jinja` pairing, cross-locale block-name parity, and
  FR-typography NBSP checks (SPEC-0006).
- `design-md-contrast` — WCAG 2.1 AA relative-luminance contrast on every `pair_with:` in DESIGN.md
  (ADR-0023 §9).
- `spec0028-contract-parity` — the admin dashboard-metrics Pydantic model and its Zod mirror are in
  structural lock-step (names + nesting + nullability, both directions).
- Meta-gates keeping the substrate honest: `check-memory-store` (ADR-0033 snapshot hygiene),
  `gen-claude-rules --check` (the `.claude/rules/*.md` + `generated_reminders.py` must match the
  roster), `check-path-drift`, `check-adr-standards-sync`, `check-hook-reminder-sync`, and file-scoped
  `unittest-*` twins for each gate script.

---

## Section C · The policy tooling (deep dive)

Four external policy engines run here, each catching a class the others can't. The recurring pattern
is **fast-path regex at commit-time, authoritative AST/plan analysis in CI** — speed where you want a
sub-second local answer, correctness where it actually gates the merge.

### Semgrep — AST-authoritative security + discipline rules

- **What it is:** a static analyser that matches on the *parsed syntax tree*, so it catches shapes a
  regex can't (multi-line imports, taint flows, structural patterns).
- **Config:** `.semgrep.yml` at the root is the master orchestrator listing every rule pack, and it's
  parity-audited by `scripts/check_semgrep_manifest.py` (so a pack can't be added on disk but left
  out of the manifest, or vice-versa). The rules themselves live in `policies/semgrep/` — **50 rule
  `.yaml` packs** plus a `fixtures/` tree of positive/negative cases.
- **Where it runs:** pre-commit (`semgrep-rainbow`, `semgrep --config policies/semgrep --error`, scoped
  to `backend/**/*.py` + `infra/**/*.tf` + `scripts/**/*.py`) **and** CI (`infra.yml` for the HCL packs,
  `lint.yml` for the Python packs). The weekly `tier-a-weekly.yml` cron proves each rule still *fires*
  on its bad fixtures and stays *silent* on its good ones — that's the rule-erosion catch (a rule
  that's been quietly neutered is a rule that no longer fails on its fixture).
- **Rule families:**
  - `rainbow.yaml` — no-`BaseHTTPMiddleware`, Stripe-webhook `construct_event` + raw-body discipline,
    `DeclarativeBase` naming, raw-SQL-on-soft-delete ban, no-stdlib-logging.
  - `adr_0024_*` (JWT/auth, ~9 packs) — no unverified JWT decode, JWKS single-source, DSR-token
    confinement, frontend auth-literal bans.
  - `adr_0025_*` (IaC, ~11 packs) — Fargate no-spot / no-public-IP / no-`:latest`, IAM no-user /
    no-account-id-literal, S3 / ECR / VPC / Route53 / SQS shapes.
  - feature packs — `spec_0021_no_nextval` (no `nextval`/SEQUENCE on invoicing), `spec_0009_*` (BAT
    event-name + PII-field bans), and taint rules (`taint_vue_v_html_route_data` for `v-html` XSS,
    `taint_subprocess_in_scripts` for env→subprocess).
- **The pairing pattern:** many Semgrep rules have a `ban-*` pygrep twin in `.pre-commit-config.yaml`.
  The regex is the fast heuristic that fails in milliseconds at commit; Semgrep is the AST-correct
  check that is *authoritative* (it catches what the regex, by design, cannot). Both fire; the regex
  just gets you a faster red.

### Conftest (OPA / Rego) — structural policy over the assembled plan

- **What it is:** an OPA/Rego policy runner. The crucial distinction from Semgrep: **Semgrep reads the
  source HCL; Conftest reads the resolved tofu-plan JSON.** That means Conftest sees *cross-resource*
  facts — the fully-assembled plan with references resolved — which source-level analysis can't reach.
- **Config:** **21 `.rego` policies** in `policies/conftest/` plus a Rego unit-test suite (`tests/`).
- **Where it runs:** pre-commit (`renovate-conftest`, over `renovate.json5`) and CI (`infra.yml`,
  `conftest test` over the plan JSON per environment).
- **Examples:** `vpc_topology.rego`, `rds_shape.rego`, `fargate_shape.rego`, `iam_shape.rego`,
  `ecr_scan_thresholds.rego`, `observability_shape.rego` (log-retention floors), `env_parity.rego`, and
  `r108_cross_walk.rego` — the last is the standout: a **cross-file walk** asserting an S3
  bucket-policy principal matches the IAM role ARN that's supposed to hold it, exactly the kind of
  two-resource invariant Semgrep can't express because neither file alone contains the violation.

### gitleaks — committed-secret scanner

- **What / where:** scans for committed secrets; runs at pre-commit **and** CI. CI uses
  `fetch-depth: 0`, so a secret that was **added-then-removed** in an earlier commit is still caught —
  the fix is to rotate the secret, not to delete the line, and gitleaks enforces that by seeing the
  whole history.

### actionlint (+ shellcheck) — workflow YAML lint

- **What / where:** lints GitHub workflow YAML, including **SHA-pinning** of third-party actions
  (S-19/S-20). Runs pre-commit and CI. actionlint bundles **shellcheck** to lint the `run:` scripts
  *embedded inside workflow steps*.
- **⚠️ Known hole:** there is currently **no dedicated wired shellcheck gate for standalone
  `scripts/*.sh` files**, even though those scripts are nominally "kept under shellcheck." shellcheck
  only reaches shell that lives *inside* a workflow step. A standalone `.sh` under `scripts/` is not
  linted by any gate today. (Flagged here in the same spirit as [03](03-testing-strategy.md)'s
  config-over-prose warning — the discrepancy is real.)

### hadolint — Dockerfile lint

System binary, `--failure-threshold error`, fires on any `Dockerfile`. Pre-commit only (there is no
Docker daemon in the pre-commit environment; it's a pure static lint).

### tofu / tflint — HCL formatting + validation

`tofu fmt -check` at pre-commit; `tofu validate` + `tofu plan` and `tflint --recursive` in CI
(`infra.yml`). tflint's recursive lint is CI-only (it needs the initialised provider tree).

### commitlint — Conventional Commits

- **What / where:** `.commitlintrc.json`, run at the **`commit-msg`** stage. It enforces
  `type-enum = build / chore / ci / docs / feat / fix / **infra** / perf / refactor / revert / test`
  (note the project-specific `infra` type — not in stock config-conventional) and `header-max-length = 72`.
- **What it does *not* enforce — read this, joiners conflate it constantly.** commitlint does **not**
  enforce G-06/G-07: the no-`Co-Authored-By: Claude` trailer, the no-`🤖 Generated with Claude Code`
  footer, and the branch-shape rules are enforced *elsewhere* — by the `/commit` skill (which strips
  the trailers) and the `branch-name-convention` / `no-feature-push-to-main` local hooks. commitlint
  only checks the *type* and the *header length*.

---

## Section D · The CI pipeline

There are **23 workflow files** in `.github/workflows/`. Grouped by role (not enumerated
mechanically):

### Per-PR gates

| Workflow | Runs | Required? |
|---|---|---|
| `backend.yml` | ruff / mypy / pytest unit+integration (testcontainers Postgres), `alembic check`, Cobertura coverage | contributes |
| `frontend.yml` | eslint / vue-tsc / vitest / build / Playwright e2e / design-md | contributes |
| `infra.yml` | the multi-step IaC gate (fmt → tflint → semgrep → validate → plan → conftest → env-parity → plan-diff → erosion-check); the aggregate **`infra-gate`** job is a **required** check. **Caveat: the `env-parity` step enforces nothing** — `scripts/env_parity_walk.py::_diff_plans` is a stub returning `[]`, the job is gated `github.event_name != 'pull_request'`, and `infra-gate` counts `skipped` as pass (task #919) | **`infra-gate` required** |
| `lint.yml` | the Tier A CI re-run of the whole pre-commit / semgrep / conftest / gitleaks stack; its job **`pre-commit (Tier A enforcement)`** is a **required** check, and so is its separate job **`catch-all (scripts/tests)`** | **required** |
| `main-canary.yml` job `cadence` | the ADR-0026 keystone: asserts the weekly mutation cron is healthy (goes red if the last green run is stale). Runs nightly on main only; the per-PR `mutation-cadence.yml` was deleted 2026-11-19 | no |
| `coverage.yml` | coverage readiness (mutation-scope-readiness input, *not* a quality gate) | contributes |

### Scheduled crons

| Workflow | Cadence | Role |
|---|---|---|
| `mutation.yml` | weekly | full mutation run; **WARN-only**, auto-issues a `mutation-survivors-*` rollup on a kill-count drop |
| `pbt-nightly.yml` | nightly | Hypothesis + Schemathesis at full budget (property tests off the PR path per ADR-0032) |
| `main-canary.yml` | nightly | tests `main`-tip to catch drift that per-PR gates missed |
| `infra-drift-detect.yml` | nightly | `tofu plan` drift detection → SNS notification |
| `tier-a-weekly.yml` | weekly | the rule-fixture erosion catch (each Semgrep/Conftest rule still fires on bad fixtures, silent on good) |
| `graph-publish.yml` | schedule only (every 2 hours) | rebuilds + publishes the graphify graph asset consumed by `/graphify-sync` |

(Also present: `coverage-readiness-weekly.yml`,
`telemetry-consolidate.yml`, `seed-staging.yml`, `e2e-local-stack.yml`.)

### The `*-noop.yml` twin trick (non-obvious plumbing)

Branch-protection rulesets have **no "pass if path-skipped" semantics** — a required check that never
runs because its paths didn't change reports **PENDING forever**, and PENDING blocks the merge. So a
docs-only PR would hang on `infra-gate` even though there's no infra to check.

The fix: each path-filtered required workflow has a **noop twin** that fires on the *inverted* paths and
emits the **same required job name**. `infra-noop.yml` triggers on the `paths-ignore` of `infra.yml`'s
`paths:` block and emits a green `infra-gate`; `lint-docs-noop.yml` and `lint-memory-snapshot-noop.yml`
do the same for `lint.yml`'s doc/snapshot skips. Net effect: for any given PR, exactly one of
{`infra.yml`, `infra-noop.yml`} runs, and either way GitHub sees an `infra-gate` context report green
instead of hanging. The two sides' path filters must mirror each other *exactly* — widening one without
the other is the bug to watch for.

---

## Section E · Deployment (how code reaches production)

### App deploy — `deploy-staging.yml`

Fires **automatically on push to `main`**. End to end:

1. **OIDC** — the job requests `id-token: write` and assumes an AWS role via short-lived OIDC
   credentials (`role-to-assume: AWS_ROLE_DEPLOY_STAGING`). **No long-lived AWS keys** — this is what
   the S-19 `ban-aws-keys-in-workflows` gate enforces.
2. **Build + push to ECR** — builds the Docker image and pushes it to **ECR** under a tag keyed on the
   full commit SHA (`github.sha`); the ECR repo is `image_tag_mutability = "IMMUTABLE"` (R-ADR0025-56),
   so a tag can never be overwritten (the workflow even runs an idempotence probe to distinguish
   "already pushed" from a real failure).
3. **Migrate** — a one-shot `aws ecs run-task` running `alembic upgrade head` (and *only* that).
4. **Deploy** — `aws ecs update-service` for the api / worker / frontend services on **Fargate**
   (region **`eu-west-3`**), then `aws ecs wait services-stable` gated on `rolloutState == COMPLETED`.
5. **Frontend** — `nuxi generate` (SSG) → `aws s3 sync` to the frontend bucket → CloudFront
   invalidation.

Staging app-deploy is effectively **unattended** — auto-on-merge, no human gate (the solo-dev
posture). The human gate lives on the *infra* side, not here.

### Infra apply — `infra-apply.yml`

`workflow_dispatch`-only. The operator supplies a **merged PR number**; the workflow replays the
**binary `plan-staging-tfplan` artefact** from that merge's `infra.yml` run (so what's applied is
exactly what was planned and reviewed — `tofu apply` consumes the binary plan, never a re-plan). It's
gated by the **`infra-apply-staging` GitHub Environment** (which requires a reviewer approval, scoped
via the `environment:infra-apply-staging` OIDC sub-claim) plus a plan-staleness guard. **This — not app
deploy — is where the human approval gate lives.**

### Rollback — the `/rollback` skill

Rolls a Fargate service back to a prior ECR image SHA. By design it **refuses** IAM / RDS / S3 / KMS /
ECR scopes (forward-fix only for those); a matched refused scope short-circuits the whole AWS body. A
prod rollback requires a prior `--dry-run` **in the same session** (R-33).

### Honest maturity flags

- **There is no `deploy-prod.yml`.** Production app-deploy is **unbuilt** — deferred to a future
  storefront-launch SPEC. Everything above targets *staging*.
- **There is no prod infra-apply path** either; `infra-apply.yml` is staging-scoped.

A joiner must not assume a merge to `main` reaches production. It reaches **staging**, automatically.
Production delivery is not yet wired.

---

*Back to [00 · Start here](00-start-here.md) · or the harness this layer sits outside of,
[01 · The harness](01-the-harness.md).*
