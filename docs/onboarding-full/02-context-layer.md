# 02 · The context layer

> **In one line:** the redundant set of channels that give a fresh, memoryless agent the *right
> knowledge at the right moment* — CLAUDE.md gates, `.claude/rules`, the graphify graph, the
> memory store, and the ADR/SPEC + propagation-registry backbone.

The [harness](01-the-harness.md) delivers discipline text via hooks. But hooks are *best-effort*
— a matcher can silently go dead. So the same knowledge is carried by several **independent**
channels. This is the deliberate redundancy of ADR-0028: *"external CI gates without internal
channels = a system fighting itself."*

The **seven internalization channels** (R-ADR0017-11) that keep a discipline alive across `/clear`:

```
   ADR/SPEC text  ·  .claude/rules roster  ·  context-inject hook  ·  graphify graph
        ·  CLAUDE.md self-check  ·  propagation registry  ·  memory store
```

Any one can fail; the discipline survives because the others don't.

---

## 1 · CLAUDE.md — awareness + first-action gates

`CLAUDE.md` is the **always-loaded** file. Its discipline (ADR-0028) is that it holds *only* what
would cause the agent to take a wrong first action if it didn't know it — awareness lines and
pathless gates. Everything else lives **one hop away** (a rule, a hook, graphify, a linked doc).

- **§1 How to operate** — the pathless first-action gates (worktree, `/commit`+`/ship`, graphify-first,
  `/explore-plan`, tasks-as-data).
- **§2 Module map** — a coarse signpost; graphify is the real source of truth.
- **§3 Refactor-safety self-check, items 1–7** — the stack-agnostic core to weigh on *every* change.
- **§4 Path → discipline index** — an awareness line per discipline; touching the path loads the detail.
- **§5 Session process** — resume, end-of-architect-session sync, memory validation.

> **Negative invariant:** the worktree gate and self-check items 1–7 (testing / TDD / mutation)
> must **never** move out of CLAUDE.md into a path-gated rule. They are pathless — they must load
> on *every* session, before any path is touched. The redundancy channel let CLAUDE.md shrink to a
> lean awareness core precisely so these gating items aren't buried.

---

## 2 · `.claude/rules/*.md` — the native redundancy channel (ADR-0028)

Claude Code natively loads `.claude/rules/*.md` files, glob-scoped by a `paths:` frontmatter, lazily
on matching-path touch, **independent of hooks**. Rainbow uses this as a *second* path-gated channel
so that a single dead hook matcher doesn't silently drop a discipline at edit time.

- The rules are **generated** from one source: `policies/claude-rules-roster.yaml` →
  `scripts/gen_claude_rules.py` (CI/pre-commit gate `--check`). **Edit the roster, not the rule file.**
- Each rule's frontmatter carries `covers_items`, `adrs`, `redundant_with_hook` (names its paired
  context-inject hook, or `none`), `marker_class`, `armed_until`, `rule_ids`.
- 25 rule files on disk today (e.g. `authn.md`, `cart-checkout.md`, `invoicing.md`, `pbt.md`,
  `autonomy-loop.md`). Class 36 `Rule-floor-removed` guards the roster from erosion.

So each discipline has, at edit time, up to **three** path-gated channels: the native rule, the
context-inject hook, and graphify — plus the ADR text behind them.

---

## 3 · graphify — the knowledge graph ("graphify first")

`graphify` builds a **persistent knowledge graph** from the whole corpus (code *and* docs). The
current graph (`graphify-out/GRAPH_REPORT.md`) spans **~50k nodes / ~84k edges / ~2,843 communities**
over ~3,448 files. Community hubs / "god nodes" (`ResolvedActor`, `Order`, `AuditedMixin`,
`ADR-0024`, `schemas.ts`, …) are the navigation anchors.

**The mandate (CLAUDE.md §1):** for **any** codebase / module / ADR / SPEC question, run
`graphify query` **before grepping** (the `/graphify` skill auto-routes these) — seeded on ONE
exact name that exists in the code, **not a prose phrase**. Read the `Start:[…]` line: a
generic-word start means the seed collapsed; re-anchor (≠ "not in the graph"). It's the only
channel that stays correct as the code drifts.

> **This is a whole part of the tour.** How the graph is built, how to *read* a query result
> (decoding `Traversal:` / `Start:[…]` / `NODE … [community=…]`), the god nodes and community
> structure, and the three freshness mechanisms all live in
> **[07 · The knowledge graph](07-the-knowledge-graph.md)**.

---

## 4 · The memory store — surviving `/clear`

A fresh session has no conversational memory. The **memory store** carries the cross-session state.

- **Where it lives:** the *live* dir `~/.claude/projects/<slug>/memory/` (slug = the absolute
  project path with every non-alphanumeric char → `-`), reached via the **memory tool** — **not** a
  repo path. It is mirrored into the repo at `.claude/memory-snapshot/` (via `scripts/claude-memory.sh
  snapshot`/`deploy`). There is **no repo-root `memory/`** — an absent repo-relative `memory/` is
  never evidence the snapshot is missing.
- **Shape (ADR-0033):** one always-on **index** `MEMORY.md` (hard line budget) that links many
  lazily-loaded **detail** files — volatile `project_*.md` state plus durable `feedback_*` /
  `reference_*` / `user_*` lessons (~80 entries).
- **The resume pointer:** on resume, read `project_resume_protocol.md` first — it holds a single
  "State as of" section (highest accepted ADR + the "Immediate next action").

### The end-of-session sync (mandatory after an ADR/SPEC/decision)

`.claude/rules/session-discipline.md` requires syncing the orientation files an architect-session
touched — the index hook, the resume protocol, the project overview, `docs/project/roadmap.md`, and
`docs/index.md`. The `/sync-memory` skill does this and clears the staleness watermark.

### The concurrency + validation ADRs

- **ADR-0030 (concurrency-robust persistence)** — parallel cloud containers used to race on one hot
  file. The fix: volatile per-session handoffs become **append-only journals** at
  `memory/handoffs/<session-id>--<host8>-<nonce12>.md` (§F-A: disjoint per session *and* per
  machine → git auto-merges with zero conflict); the canonical
  "State as of" stays single-writer; `/sync-memory` is the human-gated consolidator.
- **ADR-0033 (content validation)** — a **warn-only** hygiene floor (a threshold must never *block* a
  legitimate memory write). Four zero-false-positive mechanical checks gate the snapshot pre-commit
  (`scripts/check_memory_store.py`): no dangling `MEMORY.md` link, no orphan file, correct
  naming-prefix, exactly one "State as of". Class 48 erosion row.

### Bring-up skills

`/cloud-init` (restore the snapshot into the slug dir, verify the env, then `/clear`),
`/deploy-memory` (repo→live; populates when empty, refuses/prompts on non-empty — never clobbers),
`/sync-memory` (end-of-session synchroniser).

---

## 5 · ADR / SPEC discipline — how decisions govern code

This is the backbone the other channels reference.

- **ADRs** (`docs/adrs/ADR-NNNN-*.md`) — architecture decisions, status `draft → proposed → accepted
  → superseded`, immutable once accepted, with an "accept-on-first-substrate" precedent (flip to
  `accepted` when the first substrate PR ships). Design happens as architect-relayed **multi-axis
  walks**, one decision at a time (ADR-0005), applying the **agentic-safety lens** at each
  sub-question: *"would future-Claude, regenerating this from cache, silently get the wrong shape?"*
- **SPECs** (`docs/specs/SPEC-NNNN-*.md`) — forward-looking feature specs with acceptance criteria;
  each mints its own **Class-N erosion floor** and rule cluster.
- **Coding rules** (`R-ADRNNNN-NN` / `R-SPECNNNN-NN`) — minted in the ADR/SPEC and paired same-PR
  with a row in `coding-standards-claude.md`; `check_adr_standards_sync.py` enforces the count match
  bidirectionally.

### The propagation registry — carrying discipline to code that doesn't exist yet

`docs/reference/propagation-registry.md` (ADR-0018 axis f) is the single source of **trigger →
action** rules that scale the disciplines to *future* code. Rows have a status lifecycle: `armed`
(waiting) → `fired` (the trigger landed; action taken in a cited PR; the row stays for the trace) →
`retired` (deliberately retired with a decision-log entry). Each row carries a **stack tag**
(`backend` / `frontend` / `both` / `claude-stack` / `infra-stack`). The registry is **itself
erosion-gated** — adding
a row is an ordinary commit, but *removing* one fires the gate and requires a strict-shape commit-body
marker plus a decision-log entry. It's reviewed quarterly (`/quarterly-review`).

Erosion classes and the refactor-safety self-check that enforce all this are covered next →
[03 · Testing strategy](03-testing-strategy.md).
