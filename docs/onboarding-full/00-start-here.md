# Onboarding — How Project Rainbow is developed

> Full onboarding chapters from the application repository. References to application source and internal files describe the original repository. For a shorter overview, see the [onboarding digest](../onboarding/00-start-here.md).

> **Audience:** anyone (human or agent) about to work in this repo.
> **Prerequisite:** read the root [README](../../README.md) and `CLAUDE.md` first.

Rainbow is an **agentic-developed project**. An AI agent (Claude, via Claude Code) is the
**primary developer**; the human owner is **architect and reviewer**. Almost everything unusual
in this repo exists to make that arrangement *safe and durable* — to survive the fact that the
agent has no memory across sessions, can be wrong, and works one `/clear` at a time.

This guide is deliberately split into parts you can read independently:

| # | Part | What it covers |
|---|---|---|
| 00 | **Start here** (this file) | The posture, the core problem, and the map |
| 01 | [The harness](01-the-harness.md) | Claude Code hooks — dispatchers, context-injection, guards, telemetry |
| 02 | [The context layer](02-context-layer.md) | CLAUDE.md gates, `.claude/rules`, graphify graph, memory store, ADR/SPEC |
| 03 | [Testing strategy](03-testing-strategy.md) | The pyramid, mutation testing, property-based testing, coverage governance, erosion classes |
| 04 | [Skills & workflows](04-skills-and-workflows.md) | The skill catalog, the worktree → `/commit` → `/ship` flow |
| 05 | [The agentic loop](05-the-agentic-loop.md) | Session lifecycle, the self-advancing loop, telemetry |
| 06 | [CI & enforcement](06-ci-and-enforcement.md) | Pre-commit hooks, the CI pipeline, policy tooling, branch protection, deployment |
| 07 | [The knowledge graph](07-the-knowledge-graph.md) | graphify — what the graph is built from, how to read a query, god nodes & communities, freshness |

---

## The core problem: no memory across `/clear`

A fresh Claude session knows nothing about yesterday's decisions. Left unmanaged, that means
architectural drift — the agent re-derives conventions, forgets invariants, and quietly erodes
hard-won guarantees. Rainbow's entire development substrate is an answer to one question:

> **How do you make a stateless agent behave like a disciplined long-term team member?**

The answer is *not* "write a giant prompt". It is a **layered system of redundant channels**,
each catching what the others miss:

```
        ┌─────────────────────────────────────────────────────────────┐
        │  CLAUDE.md  — awareness + first-action gates (always loaded)  │
        └───────────────┬─────────────────────────────────────────────┘
                        │ names the disciplines; detail lives "one hop away"
      ┌─────────────────┼──────────────────┬───────────────────────────┐
      ▼                 ▼                  ▼                            ▼
 .claude/rules/    hooks (harness)     graphify graph            memory store
 native rule       inject rule text    "where is X / why"        survives /clear
 text on path      on path-touch;      drift-proof code map      (5-file snapshot)
 touch             guard + telemetry
      └─────────────────┴──────────────────┴───────────────────────────┘
                        │ all backed by immutable decisions:
                        ▼
           ADR (architecture decisions) + SPEC (feature specs)
                 + propagation-registry (erosion classes)
```

Any one channel can fail (a hook is best-effort, a graph can be stale, a memory file can drift)
— so the **same discipline is carried by two or three channels at once** (ADR-0028, the
"redundancy channel" decision). That redundancy is the design, not an accident.

---

## The three roles

- **Architect (human).** Owns ADRs and SPECs. Walks design decisions one axis at a time
  (ADR-0005), ratifies invariants, reviews PRs. Decisions are captured as immutable artefacts,
  not tribal knowledge.
- **Developer (Claude).** Implements within the gated substrate: works in a worktree, orients
  with graphify, plans with `/explore-plan`, codes, tests to the mutation/property floors,
  commits with `/commit`, ships with `/ship`.
- **The harness (automation).** Hooks that fire on every tool call, prompt, and turn-end — they
  inject the right discipline at the right moment, block the few hard-illegal actions, auto-run
  follow-up checks, and record telemetry about which disciplines fired.

---

## The non-negotiables (memorise these)

These are the first-action gates from CLAUDE.md §1. They gate the agent's *first* move, so they
live in the always-loaded file rather than one hop away:

1. **Always work in a worktree.** Branch a sibling under `.claude/worktrees/<type>+<slug>/` off
   fresh `origin/main` (`--no-track`). Never edit a shared `main`. The cloud entry branch
   (`claude/<slug>`) is for orientation only — the pre-commit gate rejects commits on it.
2. **Commit via `/commit`, ship via `/ship`** — never raw `git commit` / `git push` /
   `gh pr create`. The skills apply the project's overrides (no `Co-Authored-By: Claude`, 72-char
   subject, narrative body).
3. **graphify first.** For any "where / why / how is this structured" question, run
   `graphify query "<exact symbol>"` before grepping.
4. **`/explore-plan` before non-trivial implementation.** Orient, map the discipline gates that
   will fire, write a brief to `docs/plans/`, *then* code.
5. **Tasks are structured data.** Read/edit `docs/tasks/` only via `scripts/tasks.py` or the
   `/task` · `/queue-pop` skills.

---

## Where to go next

- New to the **product**? → root [README](../../README.md) + `docs/project/vision.md`.
- New to the **codebase**? → `graphify query` a symbol you see, then read what it points to.
  Learn to read the graph → [07 · The knowledge graph](07-the-knowledge-graph.md).
- Setting up **local dev**? → `docs/reference/local-dev-setup.md`.
- Want the **full discipline index**? → CLAUDE.md §4 + `docs/reference/refactor-safety-index.md`.
- How does **CI / merge gating / deploy** work? → [06 · CI & enforcement](06-ci-and-enforcement.md).
- Continue this tour → [01 · The harness](01-the-harness.md).
