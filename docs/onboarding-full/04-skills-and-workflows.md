# 04 · Skills & workflows

> **In one line:** **skills** are the project's slash-commands — packaged, versioned workflows that
> replace raw git/gh commands so the project's overrides are applied uniformly. The core loop is
> **worktree → `/explore-plan` → code → `/commit` → `/ship`**.

Skills live under `.claude/skills/<name>/SKILL.md` and are invoked as `/<name>`. They exist because
a raw command (`git commit -m …`, `gh pr create`, `aws ecs update-service`) skips the project's
conventions; a skill bakes them in so every session behaves the same.

---

## 1 · The core development loop

```
 1. worktree      git worktree add .claude/worktrees/<type>+<slug> --no-track -b <type>/<slug> origin/main
 2. /graphify-sync   pull the full graph into the fresh worktree (else graphify query misleads)
 3. /explore-plan    orient (graphify), map the discipline gates that will fire, write docs/plans/<brief>.md
 4. …code…        edit in the worktree; context-inject hooks fire as you touch gated paths
 5. /commit       narrative commit (project overrides applied)
 6. /ship         push branch + open PR + review-coordinator fan-out + watch CI
 7. /sync-memory  (after merge / architect session) fold journals, update orientation files
```

Why each non-obvious step exists:

- **Worktree, not `main`.** A parallel session may hold the main checkout. Sibling worktrees isolate
  work and let concurrent sessions run without collision. The cloud entry branch (`claude/<slug>`)
  is orientation-only — the pre-commit gate rejects commits on it by design.
- **`/explore-plan` before non-trivial work.** Don't ad-hoc grep-and-edit. Orient with graphify, map
  the parity/discipline gates, and write a brief to `docs/plans/` *first*. The brief can also carry a
  ```loop-manifest``` step list that arms the [self-advancing loop](05-the-agentic-loop.md).
- **`/commit`, not `git commit`.** Applies the project overrides: **no** `Co-Authored-By: Claude`
  (G-06), **no** `🤖 Generated with Claude Code` (G-07), 72-char subject cap, Conventional-Commit type
  set (incl. `infra`), narrative body. Re-stages files auto-fixed by pre-commit (whitespace, ruff).
- **`/ship`, not `gh pr create`.** Pushes, opens the PR, and crosses the `review-coordinator`
  auto-spawn threshold (ADR-0017: `effective_lines ≥ 150 OR effective_files ≥ 5`) so the right
  reviewers fan out. Confirm before invoking — opening a PR is visible to others.

---

## 2 · The skill catalog by purpose

### Session lifecycle & orientation

| Skill | Use |
|---|---|
| `/cloud-init` | First action in a fresh cloud session — restore the memory snapshot, verify the env, then `/clear`. |
| `/start` | Deterministic session-start orientation — fetch `origin/main`, graph-freshness, a computed resume digest. |
| `/graphify-sync` | Materialise the full published graph into a fresh worktree. Run first. |

### Planning & implementation

| Skill | Use |
|---|---|
| `/explore-plan` | Pre-implementation orientation + written brief in `docs/plans/`. |
| `/task`, `/queue-pop` | Read/mint/close tasks-substrate rows via `scripts/tasks.py` — never edit `docs/tasks/` by hand. |
| `/reconcile` | After a slice lands, check the branch against its brief (plan-conformance drift) or a SPEC. |

### Commit, ship, review

| Skill | Use |
|---|---|
| `/commit` | Narrative commit with project overrides (see above). |
| `/ship` | Push + PR + review-coordinator fan-out + CI watch. |
| `/refactor-check` | Walk the 8-invariant refactor-safety self-check after a `refactor(...)`/`fix(...)` commit. |

### Testing & mutation

| Skill | Use |
|---|---|
| `/draft-properties` | Draft property-based tests (emitted `# UNRATIFIED` until architect sign-off). |
| `/triage-mutant` | Triage a weekly `mutation-survivors-*` issue: annotate-equivalent / write-killing-test / escalate. |
| `/substrate-health` | Operator decay radar over the testing/discipline substrate. |

### Memory & knowledge

| Skill | Use |
|---|---|
| `/sync-memory` | End-of-session synchroniser — fold journals into canonical, update orientation files, clear the staleness watermark. |
| `/deploy-memory` | Restore the committed snapshot into the live memory dir (repo→live; never clobbers silently). |
| `/next-slice` | Hand a fresh session the next SPEC slice across a `/clear` boundary. |
| `/graphify-docs` | Add ADR↔SPEC cross-reference edges after a new ADR/SPEC is accepted. |
| `/graphify-audit` | RTK token savings, cache-hit rate, graphify usage frequency. |

### Operations (infra)

| Skill | Use |
|---|---|
| `/rollback` | Roll an ECS Fargate service back to a prior image SHA. **Refuses** IAM/RDS/S3/KMS/ECR scopes by design (forward-fix only); prod requires a prior `--dry-run` in the same session. |
| `/sync-routines` | Reconcile scheduled Routines from their versioned specs in `.claude/routines/*.md`. |

### Periodic reviews

`/quarterly-review` (ADR-0018 axis-f propagation-registry review), `/discipline-audit` (is a discipline
earning its friction?), `/graphify-audit`, `/agent-memory-harvest` (monthly sub-agent memory walk).

---

## 3 · Sub-agents

Beyond skills, Rainbow ships **specialised sub-agents** (see `.claude/agents/`) that a session spawns
for focused work — e.g. `security-reviewer`, `python-specialist`, `vue-specialist`,
`gdpr-reviewer`, `i18n-reviewer`, `rgaa-reviewer`, `infra-specialist`, `test-writer`,
`architect`, and the `final-code-auditor` / `final-deep-auditor` pre-merge gate. `/ship`'s
`review-coordinator` fans out to the relevant ones based on the paths a PR touches (ADR-0017 §C.6).

Sub-agents that mutate the repo still go through the same guards — e.g. a sub-agent's raw `git commit
-m …` is transparently rewritten by `commit_message_redirect.py` (see [01 · The harness](01-the-harness.md))
so it lands with the project's commit shape even though the sub-agent never saw the `/commit` skill.

---

## 4 · The token-optimisation layer (nice to know)

Two auxiliary systems reduce token cost and keep the substrate honest, not required reading day one:

- **RTK** ("Rust Token Killer") — a CLI that compresses command output before it reaches the model.
  A Claude Code hook rewrites Bash tool calls transparently (`git status` → `rtk git status`), so
  it's zero-effort at the call site.
- **Discipline telemetry** (ADR-0035) — every discipline that fires is recorded to a per-session
  side-car and shipped to a `telemetry-data/*` branch, so `/discipline-audit` can later measure fire
  volume, precision, and follow-through per discipline.

Continue → [05 · The agentic loop](05-the-agentic-loop.md).
