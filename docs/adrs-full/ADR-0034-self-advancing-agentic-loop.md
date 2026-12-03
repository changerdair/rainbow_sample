---
id: ADR-0034
title: Self-advancing agentic development loop — auto-advance within an approved task, opt-in self-pick-next, phased toward background operation, without eroding human gates
status: accepted
date: 2026-07-10
supersedes: []
superseded_by: []
---

# ADR-0034: Self-advancing agentic development loop

> Reference copy of the source ADR. Paths and issue numbers in the text refer to the original project. Links to files outside the showcase appear as text.

## TL;DR

**Recommend** letting the agentic dev loop self-advance to cut the human architect's
per-step "next"/"ship" orchestration burden — but only across the **mechanical** boundary,
never the **sacred** one. The autonomy line is fixed by the user: (1) auto-advance *within an
already-approved task* (plan → code → review → open-PR) without the human typing "next", plus
an **optional, opt-in** mode to self-pick the next unblocked queue item; (2) unattended write
tolerance stops at **open-PR — never merge** (merge is a human action); (3) rolled out in three
phases (live-session friction reduction → optional self-pick → true background operation).
Phase 1 is an **extension of ADR-0020's `Stop + decision:"block"` channel**, not new
architecture — the `adr_0018_context_inject.main_stop` auto-`/refactor-check` handler is a
live in-production precedent of exactly this mechanism.

**Ratified 2026-07-10 — all seven axes accepted (doc-only).** Walked one axis per turn per
ADR-0005 baby-steps; each axis's decision-log entry is linked below:
axis 1 (`../decisions/2026-07-10-adr-0034-axis-1-autonomy-taxonomy.md`) ·
axis 2 (`../decisions/2026-07-10-adr-0034-axis-2-continuation-mechanism.md`) ·
axis 3 (`../decisions/2026-07-10-adr-0034-axis-3-self-pick.md`) ·
axis 4 (`../decisions/2026-07-10-adr-0034-axis-4-orchestration-shape.md`) ·
axis 5 (`../decisions/2026-07-10-adr-0034-axis-5-background-operation.md`) ·
axis 6 (`../decisions/2026-07-10-adr-0034-axis-6-guardrails.md`) ·
axis 7 (`../decisions/2026-07-10-adr-0034-axis-7-internalization.md`). Acceptance is **doc-only**:
the Phase 1 / 2 / 3 substrate (the continuation handler, the self-pick classifier, the background
workflow) + the canonical `R-ADR0034-NN` rules + the new erosion class + registry row ship in
later substrate PRs (the ADR-0020 doc-only-acceptance precedent). The three inputs
in the TL;DR's first sentence (autonomy line, never-merge, three phases) are the user's **fixed
constraints** framing the walk — they are not themselves open axes.

## Context

Project Rainbow is agentic-developed: Claude is the primary developer across `/clear`
boundaries, the user is architect / reviewer (CLAUDE.md posture). Today the human is in the
loop at *every* step boundary — after a plan lands they type "now code it", after code lands
"now review", after review "now ship", and at session resume they name which queue item to
pick (resume-protocol step 5 literally says "ask the user … don't assume"). Much of that
orchestration is **mechanical** — the human is retyping "continue" at a boundary where the next
action is already determined by the approved task. That retyping is the friction this ADR
targets.

The lever to remove it already exists and is blessed. **ADR-0020 Axis 1** established the
`Stop + decision:"block"` channel: a Stop handler returning `{"decision":"block","reason":…}`
forces Claude past turn-end, with `reason` injected back as the continuation instruction;
`stop_dispatcher.py` aggregates handler `reason` returns. `adr_0018_context_inject.main_stop`
(auto-invokes `/refactor-check` after a `fix(...)`/`refactor(...)` commit lands) is a **live
in-production precedent** of exactly this auto-advance mechanism. So Phase 1 is an *extension*
of an accepted channel, not a green-field build.

What makes this ADR non-trivial is the **sacred/mechanical boundary**, and one hard tension:
an auto-pull-next-queue-item handler collides head-on with the sacred "ask the user which item"
gate (resume step 5). The ADR must resolve that collision structurally, not by hoping the
handler behaves.

### Constraints (fixed inputs — not open axes)

- **Autonomy line (user-ratified):** auto-advance *within* an already-approved task
  (plan → code → review → open-PR) without a human "next"; PLUS an **optional, opt-in** mode to
  self-pick the next unblocked queue item. Self-pick is off by default.
- **Write tolerance (user-ratified):** unattended, the loop may **open** PRs but must **never
  merge** — merge stays a human action, full stop.
- **Phased rollout (user-ratified):** Phase 1 = reduce live-session "next step" friction while
  the human is present; Phase 2 = optional self-pick-next; Phase 3 = true background operation
  (scheduled / webhook-driven unattended sessions).
- **Sub-agents cannot spawn sub-agents** — only the top-level (level-0) session can fan out.
  The project already pivoted the review-coordinator to main-thread for this reason
  (2026-05-31 nested-spawn-limit decision (`../decisions/2026-05-31-review-coordinator-nested-spawn-limit.md`)).
  Any orchestrator/driver MUST be the main thread; parallel fan-out is reserved for the
  existing reviewer swarm (ADR-0017 §C).
- **A durable queue already exists:** `docs/tasks/index.md` + `scripts/tasks.py`
  (verbs `validate`/`next-id`/`add`/`close`/`ready`; `ready` already computes "unblocked").
  This IS the loop's durable cursor — the ADR reuses it, it does not build a second one.
- **The channel substrate is fixed by ADR-0020:** channel-by-purpose (R-ADR0020-02), per-event
  dispatchers (R-ADR0020-03), handler return-shape ↔ event-shape (R-ADR0020-01). A continuation
  handler lives inside those rules or extends them explicitly.
- **Claude Code has no built-in loop cap.** A Stop hook returning `decision:"block"` "prevents
  Claude from stopping, continues the conversation" (code.claude.com/docs/en/hooks); terminating
  cleanly at a gate is the hook's *own* responsibility — infinite-loop risk is inherent. Any
  continuation handler MUST specify explicit terminating conditions.

### Non-goals

- This ADR does not implement the continuation handler, the self-pick classifier, or the
  background workflow; it specifies the axes, the mechanical/sacred boundary, the terminating
  conditions, the persistence surface, and the guardrails the substrate PRs must produce.
- This ADR does not move the merge gate, ADR-ratification, or queue-prioritisation into the
  agent's authority. Those stay sacred by construction across all three phases.
- This ADR does not redesign the reviewer swarm (ADR-0017 §C) or the refactor-safety self-check
  (ADR-0018); it *consumes* both as the verification floor a PR must clear before it opens.
- This ADR does not over-parallelize the core dev loop. Per Anthropic's *Building effective
  agents* (Dec 2024) and *How we built our multi-agent research system* (~Jun 2025), coding is a
  comparatively **poor** multi-agent-parallelization fit — "most coding tasks involve fewer truly
  parallelizable tasks than research" and plan → code → review is largely **sequential**. The
  core loop stays a sequential main-thread driver; parallelism is reserved for the review fan-out
  that already exists.

## Decision

Seven axes, **recommended one-per-turn** per ADR-0005 baby-steps. Each states a *recommended
position* and the alternatives it was chosen over; none is ratified until the architect walks it
and files the decision-log entry. The agentic-safety lens (*would future-Claude regenerating
this from cache silently get the wrong shape?*) is applied at each axis and flagged where it
moved the recommendation.

### Axis 1 — Autonomy taxonomy (mechanical vs sacred + a risk tier)

**Decision — ratified 2026-07-10**
(decision-log (`../decisions/2026-07-10-adr-0034-axis-1-autonomy-taxonomy.md`)). An explicit,
enumerated classification that every later axis routes against. The line is the user's, made
concrete:

| Class | Examples | Loop treatment |
|---|---|---|
| **SACRED** (human-only) | the merge click; ADR-ratification / architectural decisions; *which* queue item to prioritize (resume step 5); disposition of high/critical review findings; human-authored content | Loop stays **silent** — lets the turn end, hands to the human. Never self-approves. |
| **MECHANICAL** (auto-advanceable) | guards; post-commit ceremonies (`/refactor-check`, `/sync-memory` staging); reviewer fan-out; CI watch; finding capture; and the plan → code → review → open-PR advance *within an already-approved task* | Loop may self-advance via the Axis-2 continuation channel, subject to terminating conditions + caps. |

Layered on top: a **per-action / per-queue-row risk tier** (`low` / `high`; `unknown` treated
as `high`). The tier is what lets Axis 3's self-pick route architectural/high-risk rows to the
human while low-risk rows auto-advance. The tier idea is motivated (not copied) by framework
HITL analogues — OpenHands' `SecurityAnalyzer` rates each tool call low/med/high/unknown, LangGraph
`interrupt()` + checkpointer, OpenAI Agents SDK `needsApproval` — all of which route only
high-risk actions to a human. **These are design-informing analogues, NOT Claude Code
primitives; do not cite them as if the harness ships them.**

**Agentic-safety lens.** The classification MUST be written down somewhere a fresh post-`/clear`
Claude reads, or future-Claude regenerating the loop from cache will re-draw the line by feel and
silently auto-advance something sacred. That is Axis 7's job; Axis 1 only fixes *the line*.

### Axis 2 — Live-session continuation mechanism (Phase 1)

**Decision — ratified 2026-07-10**
(decision-log (`../decisions/2026-07-10-adr-0034-axis-2-continuation-mechanism.md`)). A **new
Stop-registered handler** (working name
`next_step_advance.main_stop`) that extends ADR-0020's `Stop + decision:"block"` channel and
registers on the existing `stop_dispatcher.py`. When the current turn ended *inside* an approved
task with a determined mechanical next step, it returns `{"reason": "<next mechanical step>"}`;
the dispatcher wraps it in `{"decision":"block","reason": …}` and Claude continues without a human
"next". At every **sacred** gate (Axis 1) and at every terminating condition it returns `None` —
the turn ends, control returns to the human. This is R-ADR0020-01/-02/-03 compliant: it is a
hard-gate-style Stop+block use, so it fits R-ADR0020-02's "hard-gate workflow violations Claude
can fix in-loop" clause — but "advance to the next approved step" is a **new *kind*** of Stop+block
use (advancing work, not correcting a violation). **Ratified: R-ADR0020-02 is extended with an
explicit fourth clause** — "determined-next-step auto-advance within an approved task" — so the
new use is legible rather than smuggled under "violation". (The alternative, reading it as already
covered by the hard-gate clause, was rejected: it hides a materially different use behind a rule
written for corrections.)

**Explicit terminating conditions (all required — the loop MUST stop when any fires).** Claude
Code imposes no built-in cap, so the handler owns termination:

1. **Queue/plan step exhausted** — no determined next step in the approved task.
2. **A `gate:` flag on the step** — the plan/task step is marked as a human checkpoint.
3. **Max-iteration counter** — a hard ceiling on consecutive auto-advances per task
   (`[illustrative]` starting value to be fixed at substrate time; a small integer, re-tunable).
4. **Pending permission prompt** — the loop must not spin against a prompt it cannot answer.
5. **"PR opened"** — reaching the write-tolerance ceiling (Axis 1 SACRED merge) ends the run.

**Persistence surface (agentic-safety lens — load-bearing).** The current-step pointer AND the
iteration counter MUST live somewhere that survives `/clear`: the disk-anchored resume state
(`project_resume_protocol.md` "State as of" / a per-task-row field), **NOT conversational
memory**. If the counter lives only in context, a `/clear` resets it to zero and the max-iteration
terminating condition silently never fires — future-Claude regenerating the loop would get exactly
the wrong shape (an uncapped loop that *looks* capped). This is the single most important
invariant in the axis. Note the ADR-0033 memory-store validation gate applies if the step-state
persists into the memory snapshot; keep the hot pointer consolidator-owned per ADR-0030's
append-only-journal topology if it lands there.

**How it stays silent at sacred gates.** The handler's default return is `None`. It emits a
continuation `reason` *only* when it can positively identify a determined mechanical next step in
an approved task; every ambiguous or sacred case falls through to `None`. Silence is the safe
default, continuation is the exception — not the reverse.

### Axis 3 — Optional self-pick-next (Phase 2)

**Decision — ratified 2026-07-10**
(decision-log (`../decisions/2026-07-10-adr-0034-axis-3-self-pick.md`)). An **opt-in flag, off by
default**, that lets the loop — when it
exhausts the current task — call `scripts/tasks.py ready` (which already computes unblocked rows),
consult each ready row's **risk tier** (Axis 1), and **auto-advance only `low`-tier rows**; any
`high`/`unknown`-tier or architectural row falls through to the human. This is the resolution of
the ADR's one hard tension: self-pick collides with the sacred resume-step-5 "ask the user which
item" gate. The collision is dissolved by two structural facts, not by handler good behaviour:
(a) the mode is **off by default**, so the default posture is unchanged and step-5 stands; and
(b) even when on, the **risk tier keeps prioritisation-bearing rows sacred** — the loop only ever
self-picks rows the architect has pre-classified as mechanical/low-risk. Self-pick is `ready`
+ a per-row risk tier + the opt-in flag; it builds no new queue.

**Alternatives.** Auto-pick any ready row regardless of tier — *rejected*: erodes resume-step-5
wholesale, exactly the sacred gate the user named. On-by-default with a tier gate — *rejected*:
inverts the safe default; a fresh session would self-pick before the human has said "go".
No self-pick at all (Phase 2 dropped) — *rejected*: it is a user-ratified phase; the risk-tier
gate makes it safe rather than forbidden.

**Agentic-safety lens.** The opt-in flag's *state* and the per-row tier MUST be disk-durable and
legible, or a regenerating Claude cannot tell whether self-pick is armed and will guess. The flag
is a deliberate arming action, never capability-derived (mirrors the SPEC-0019
`personnalise_entry` flag posture — "NEVER capability-derived").

### Axis 4 — Orchestration shape

**Decision — ratified 2026-07-10**
(decision-log (`../decisions/2026-07-10-adr-0034-axis-4-orchestration-shape.md`)). The driver is
the **main thread, sequential**. The nested-spawn limit
is dispositive: sub-agents cannot spawn sub-agents, so an orchestrator that itself needs to fan
out to reviewers must be level-0 — exactly the pivot the project already made for the
review-coordinator (2026-05-31 decision (`../decisions/2026-05-31-review-coordinator-nested-spawn-limit.md`)).
Parallelism is **reserved for the existing reviewer swarm** (ADR-0017 §C) and is not extended to
the core plan → code → review advance, which stays sequential per the *Building effective agents*
caveat that coding is a poor parallelization fit. **Token-budget posture:** the loop is
**bounded and cheap-by-default**. Anthropic's own *approximate, workload-specific self-measurements*
`[unverified for Rainbow's workload]` put multi-agent systems at "about 15x more tokens than chat"
and agents alone at "~4x" — so the ADR's posture is: keep the driver single-threaded, reserve the
15x-class fan-out for the review phase that already earns it, and put a per-run token/turn cap on
any unattended loop (Axis 6).

**Alternatives.** A sub-agent orchestrator that drives the loop — *rejected*: cannot fan out to
reviewers (nested-spawn limit); would re-hit the exact wall the review-coordinator pivot already
documented. Parallelize plan/code/review — *rejected*: sequential-by-nature, and multi-agent
chaining hands off context **lossily** via prompts (not a deterministic state-machine handoff),
so parallelizing the core loop trades determinism for a speedup coding rarely offers.

### Axis 5 — Background operation (Phase 3)

**Decision — ratified 2026-07-10**
(decision-log (`../decisions/2026-07-10-adr-0034-axis-5-background-operation.md`)). True unattended
operation runs via **`claude-code-action@v1` on
`schedule`/`workflow_dispatch`** (GitHub Actions). It runs in deterministic "agent mode" whenever
a `prompt` input is supplied (no `@claude` mention needed) and fires on any GitHub event. The run
**opens a PR and never merges.** Crucially — the deep-research pass could **not verify** the claim
that the Claude GitHub App's permission scope structurally *lacks* merge authority (that claim was
**refuted, 0-3**). Therefore **"never merge" MUST be enforced by branch protection + required
reviews on the default branch — NOT assumed from token scope.** State this as a hard guardrail
(Axis 6), not an assumption. **Finding (2026-07-10):** `main` already reports `protected: true`
(GitHub `list_branches`); the action item is therefore to **verify** the existing ruleset requires
a PR + ≥1 human approval before merge **and bars bypass for GitHub Apps** — not to add protection
from scratch. The detailed ruleset was not readable via the available GitHub MCP tools, so the
verify step is an explicit Phase-3-prerequisite follow-up. The run is bounded by `--max-turns` (default 10), workflow timeouts,
and GitHub concurrency controls. Because a headless run has no interactive human to supply
mid-run context, Phase 3 **leans hard on the disk-anchored resume state** (Axis 2 persistence):
the full task context must be resolvable up-front from `project_resume_protocol.md` + the task row,
or the headless run starts from a wrong premise.

**Alternatives.** A long-lived self-hosted daemon looping `claude -p` — *rejected*: at
ratification time (2026-07-10), `claude -p` was believed to skip hooks entirely
(`feedback_p_mode_no_hooks.md`), so the ADR-0020/0034 Stop-channel substrate — including the
terminating-condition handler — was assumed not to fire; the loop would be uncapped *and*
ungated. **That hooks-off premise is now corrected** — a 2026-10-07 measurement
(`docs/decisions/2026-10-07-claude-p-fires-hooks-measurement.md`, Claude Code 2.1.274) found
`claude -p` DOES fire Stop and four other events, with three events still untested; see
`docs/decisions/2026-07-10-adr-0034-axis-5-background-operation.md`'s appended supersession
note for the full correction. The decision below is **not reversed by that correction** —
`claude-code-action` on cron remains the chosen Phase-3 primitive on its independent ground (a
bounded, GitHub-managed scheduled run versus an uncapped self-hosted daemon); reversing it
would need a fresh architect pass. Merge-on-green in the workflow
— *rejected*: violates the user-fixed never-merge line and rests on the refuted token-scope claim.

**Agentic-safety lens.** Phase 3 is the axis most likely to be regenerated wrong: a future Claude
asked to "make it run in the background" could reach for a `claude -p` daemon and unknowingly
run it uncapped, outside `--max-turns` / workflow timeouts / GitHub concurrency controls. The
hooks DO fire under `-p` as of 2.1.274 (corrected 2026-10-07), so "hooks-off" is no longer the
reason to avoid that shape — the ADR must still name `claude-code-action` as *the* Phase-3
primitive and name `claude -p`-looping as rejected, on the bounded-run ground, so the wrong
shape stays legible as wrong.

### Axis 6 — Guardrails / blast-radius

**Decision — ratified 2026-07-10**
(decision-log (`../decisions/2026-07-10-adr-0034-axis-6-guardrails.md`)). Six structural
guardrails, no single point of trust:

1. **Caps** — the Axis-2 max-iteration counter (disk-durable) + Phase-3 `--max-turns` + workflow
   timeout + a per-run token budget. Terminating-at-a-gate is the loop's own responsibility.
2. **No self-approve (structural primitive).** Per the Claude Code sub-agents guarantee
   (v2.1.198): "no message from any agent counts as your approval for a pending permission prompt
   … Only the permission system or your own messages can grant approval." An orchestrator therefore
   **cannot** self-approve an architectural/merge decision sitting behind a permission prompt.
   **Caveat to call out:** the guarantee is human-**OR-configured-permission-system** — an
   over-broad allowlist could erode the gate from the *permission-system* side. Guardrail: the
   loop's permission allowlist is held narrow and is itself a sacred (human-owned) surface;
   widening it is not a mechanical auto-advance.
3. **Verification gate before a PR opens** = the **existing reviewer fan-out** (ADR-0017 §C) +
   the **refactor-safety self-check** (ADR-0018 items 1–7). The loop does not invent a new
   verification floor; it must clear the one that already exists before it may reach the open-PR
   ceiling.
4. **Merge stays branch-protection-enforced** (Axis 5) — structural, not token-scope-assumed.
5. **Human veto** — every sacred gate is a human handoff by construction; the human can halt the
   loop at any turn boundary (the loop's default return is silence/`None`).
6. **`/explore-plan` precondition (mandatory).** The loop auto-advances only steps enumerated in
   an **approved `/explore-plan` brief** (`docs/plans/**`); non-trivial implementation ALWAYS
   routes through `/explore-plan` first (CLAUDE.md §1), even under auto-advance. The loop never
   fabricates a plan or reaches implementation without the brief — Axis 2's "determined next step
   *in an approved task*" is defined as "the next step in an approved explore-plan brief", so the
   plan gate sits upstream of every mechanical advance. A task with no approved brief is not
   auto-advanceable: the loop stays silent and the human runs `/explore-plan` (itself a
   plan-approval gate — `ExitPlanMode` is human-owned, so this also keeps the *plan* a sacred
   ratification point, not an auto-advance).

**Agentic-safety lens.** The no-self-approve guarantee is the load-bearing primitive that makes
the whole ADR safe, but the allowlist-erosion caveat means it is only as strong as the narrowest
allowlist. The ADR must record *both* — the guarantee AND its erosion vector — or a future Claude
reads "no self-approve" as absolute and widens an allowlist without seeing it as gate-erosion.

### Axis 7 — Internalization (survive `/clear` per R-ADR0017-11)

**Decision — ratified 2026-07-10**
(decision-log (`../decisions/2026-07-10-adr-0034-axis-7-internalization.md`)). Because Claude is the
primary developer across `/clear`, the loop's boundaries must reach a fresh session or they rot.
The channel split, per the standing internalization checklist (`agentic-lens-checklist.md`):

- **CLAUDE.md** — a short always-on awareness line under §1 "How to operate" (pathless,
  first-action-gating): the mechanical/sacred line + never-merge + "self-advance is capped,
  disk-durable, and only within an approved `/explore-plan` brief". Always-on because the sacred
  boundary must be known *before* the loop acts, and a lazy `.claude/rules/*.md` file cannot
  bootstrap awareness of itself (the ADR-0028 D9 self-reference trap).
- **`.claude/rules/*.md`** — a path-gated detail rule (working name `autonomy-loop.md`) firing on
  `.claude/hooks/next_step_advance*.py` + the workflow file, carrying the terminating conditions,
  the persistence-surface invariant, and the risk-tier table. `redundant_with_hook:` points at the
  continuation hook if one is authored (ADR-0028 D4 shape).
- **Feedback memory** — an always-loaded `feedback_*.md` for the substrate-shape rules that escape
  compile-time enforcement (the "counter must be disk-durable" invariant is exactly this class).
- **Erosion class + propagation-registry row** — **ratified: a net-new erosion class**
  `Loop-floor-removed` (NOT riding the existing Class 36 `Rule-floor-removed`). The loop
  establishes a distinct, multi-shaped floor — terminating conditions · disk-durable counter ·
  never-merge · no-self-approve-allowlist-narrowness · the `/explore-plan` precondition — whose
  removal is an erosion event; a generic `Rule-floor-removed` would conflate it. The class number
  is sized at substrate-PR time (next-free — `[illustrative]` Class 52 at time of writing — per the
  ADR-0025 §J.25 / ADR-0033 verify-the-number-at-substrate precedent); the detector in
  `scripts/erosion_check.py` + the `claude`-stack `docs/reference/propagation-registry.md` row land
  with the Phase-1 substrate PR.
- **PreToolUse context-inject, `commit_message_redirect.py`, self-check slash command, sub-agent
  envelope** — evaluated per the six-channel checklist; *recommended* to defer most to
  substrate-PR time and hold the always-on surface minimal per `feedback_context_budget.md`.

**Agentic-safety lens.** This axis IS the lens made structural: an ADR that builds a
self-advancing loop but does not carry its own terminating conditions and sacred boundary into
Claude's operating context has built a loop that a fresh session will regenerate *without* the
gates. Internalization is not optional decoration here; it is the mechanism by which the never-merge
and cap invariants survive the `/clear` that defines this project's posture.

## Alternatives considered

### Per-axis chosen vs rejected

**Axis 1 — taxonomy shape**: *Recommended*: enumerated sacred/mechanical table + per-row risk
tier. *Rejected*: implicit "the agent knows" (no written line → future-Claude re-draws it by feel,
the exact cache-regeneration failure the lens guards); binary auto/manual with no risk tier
(cannot express "self-pick low-risk rows only", collapsing Axis 3).

**Axis 2 — continuation channel**: *Recommended*: new Stop-handler extending ADR-0020's
`Stop+block`, terminating conditions + disk-durable counter. *Rejected*: a bespoke non-Stop loop
(re-invents ADR-0020's channel, violates R-ADR0020-03 per-event dispatcher discipline);
UserPromptSubmit+additionalContext (advisory channel — cannot *force* the next step, wrong shape
per R-ADR0020-02); counter in conversational memory (resets on `/clear`, silently disables the cap
— the load-bearing lens failure).

**Axis 3 — self-pick posture**: *Recommended*: opt-in-off-by-default + risk-tier gate. *Rejected*:
auto-pick any ready row (erodes resume-step-5); on-by-default (inverts safe default). See axis body.

**Axis 4 — orchestration**: *Recommended*: main-thread sequential driver, parallelism reserved for
reviews. *Rejected*: sub-agent orchestrator (nested-spawn limit); parallelized core loop (sequential
by nature, lossy prompt-handoff, poor coding parallelization fit).

**Axis 5 — background primitive**: *Recommended*: `claude-code-action` on schedule/dispatch,
never-merge via branch protection. *Rejected*: `claude -p` daemon (hooks-off → strips the gate
substrate); merge-on-green (violates never-merge + rests on the refuted token-scope claim).

**Axis 6 — trust model**: *Recommended*: five structural guardrails, no single point of trust,
verification = existing reviewer fan-out + refactor self-check. *Rejected*: trust the
no-self-approve guarantee alone (ignores the allowlist-erosion vector); a new bespoke pre-PR
verification floor (duplicates ADR-0017 §C + ADR-0018).

**Axis 7 — internalization**: *Recommended*: CLAUDE.md awareness line + path-rule + feedback
memory + new erosion class, rest deferred. *Rejected*: rules-file only (self-reference bootstrap
trap per ADR-0028 D9 — a lazy rule cannot announce the loop's existence to a fresh session);
no internalization (the loop's gates die at the first `/clear`).

### Structural alternatives

**Do nothing / keep the human typing "next"** — *rejected*: the friction is real and the lever
(ADR-0020 Stop+block) already exists and is proven in production (`main_stop` auto-`/refactor-check`).
The cost of the ADR is bounded; the status quo taxes every step boundary.

**One mega-decision covering all three phases at once** — *rejected*: violates ADR-0005 baby-steps;
Phases 2 and 3 carry materially higher blast radius than Phase 1 and deserve independent
ratification (and independent revisit triggers). The phased rollout is a user-fixed input precisely
so each phase clears its own gate.

**Build a second durable queue for the loop** — *rejected*: `docs/tasks/index.md` + `scripts/tasks.py`
already is the durable cursor with a `ready`-computes-unblocked verb; a parallel queue is a
drift surface and a propagation-registry liability.

## Coding rules — sketched (WIP, finalized at substrate-PR time)

**Deferred to substrate-PR time** (WIP sketch below), per the ADR-0024 `proposed`-ADR precedent
(its `## Coding rules — sketched` heading — the canonical `## Coding rules introduced` section +
the matching `coding-standards-claude.md` rows land together in the substrate diff so
`scripts/check_adr_standards_sync.py` round-trips): the canonical YAML-fenced `## Coding rules introduced` block plus the
matching `coding-standards-claude.md` rows ship **in the same substrate diff** so
`scripts/check_adr_standards_sync.py` round-trips cleanly. Arming the sync-checker from a
`proposed` doc-only draft would demand standards-file rows this ADR is explicitly not authoring.
The rules below are a **recommendation sketch**, not ratified `R-ADR0034-NN` IDs — the walk fixes
count, severity, enforcement, and numbering.

| Sketch ID | Summary (recommended) | Severity | Stack | Enforcement (recommended) | standards_file |
|---|---|---|---|---|---|
| R-ADR0034-01 | The continuation Stop-handler MUST return `None` (turn ends) at every SACRED gate and every terminating condition; a continuation `reason` is emitted only for a positively-identified determined mechanical next step in an approved task. | high | claude | test (published-schema + sacred-gate silence assertions); agent `infra-specialist` | coding-standards-claude.md |
| R-ADR0034-02 | The loop's iteration counter AND current-step pointer MUST persist to a disk-anchored surface that survives `/clear` (resume state / task-row field), NEVER conversational memory. | critical | claude | test (counter-survives-simulated-clear); agent `infra-specialist` | coding-standards-claude.md |
| R-ADR0034-03 | Unattended runs may open PRs but MUST NOT merge; the never-merge floor is enforced by branch protection + required reviews on the default branch, NOT assumed from token/App scope. | critical | claude / infra | branch-protection config check; agent `security-reviewer` | coding-standards-claude.md |
| R-ADR0034-04 | Self-pick-next is opt-in, off by default, and self-advances only `low`-risk-tier ready rows; `high`/`unknown`-tier and architectural/prioritisation-bearing rows fall through to the human (resume-step-5 preserved). The flag is a deliberate arming action, never capability-derived. | high | claude | test (tier-gate + default-off); agent `review-coordinator` | coding-standards-claude.md |
| R-ADR0034-05 | Background operation runs via `claude-code-action` (hooks live), NEVER a `claude -p` loop (hooks-off strips the gate substrate); bounded by `--max-turns` + workflow timeout + token budget. | high | claude / infra | workflow lint; agent `infra-specialist` | coding-standards-claude.md |
| R-ADR0034-06 | The loop's permission allowlist is a human-owned (sacred) surface; widening it is not a mechanical auto-advance. The no-self-approve guarantee is human-OR-permission-system, so an over-broad allowlist erodes the gate. | high | claude | review-gate on allowlist diffs; agent `security-reviewer` | coding-standards-claude.md |

## Coding rules introduced

The Phase-2 substrate ratifies the FIRST canonical rule from the sketch above —
the `next_step_advance` auto-advance channel decided in Axis 2. The sketch rows
R-ADR0034-01..06 remain informal (finalized at their own substrate-PR time); only
R-ADR0034-07 is minted here (the next free id), paired same-PR with its
`coding-standards-claude.md` row so `scripts/check_adr_standards_sync.py`
round-trips.

```yaml
- id: R-ADR0034-07
  summary: "Determined-next-step auto-advance: the ADR-0020 Stop + decision='block' continuation channel gains a FOURTH use beyond R-ADR0020-02's three (hard-gate / advisory-UserPromptSubmit / SessionStart-recap) — advancing work WITHIN an approved task by injecting the next determined mechanical step (what next_step_advance.main_stop does), NOT correcting a workflow violation. Silent by default: every SACRED gate and every terminating condition returns None (the turn ends, control returns to the human); a continuation reason is emitted ONLY for a positively-identified determined mechanical next step."
  severity: high
  stack: claude
  enforcement:
    agent: infra-specialist
  standards_file: coding-standards-claude.md
```

## Consequences

### Easier

- The human stops retyping "next" at every mechanical boundary within an approved task — the
  friction this ADR targets — with the loop advancing plan → code → review → open-PR on its own.
- Phase 1 reuses proven substrate: ADR-0020's `Stop+block` channel and the live
  `main_stop` auto-`/refactor-check` handler mean no new channel architecture; the continuation
  handler is a sibling of an in-production one.
- Self-pick (Phase 2) reuses the existing `scripts/tasks.py ready` unblocked-computation — the loop
  gains a cursor without a new queue.
- Phase 3's `claude-code-action` is a native primitive (agent mode on any GitHub event) — no
  bespoke daemon, and hooks stay live so the gate substrate keeps firing.
- The sacred/mechanical line, once written (Axis 7), gives future-Claude an explicit boundary
  rather than a felt one — the loop is legible across `/clear`.

### Harder

- **A new terminating-condition surface to get exactly right.** Claude Code has no built-in cap;
  every terminating condition (step-exhausted / `gate:` flag / max-iteration / pending-permission /
  PR-opened) is the handler's responsibility, and the max-iteration counter's disk-durability is a
  hard invariant a naive implementation will miss.
- **Two erosion vectors the ADR must keep armed:** the disk-durable counter (remove it → uncapped
  loop that looks capped) and the narrow permission allowlist (widen it → self-approve gate erodes
  from the permission-system side). Both are internalization (Axis 7) obligations.
- **Branch protection becomes load-bearing for a safety invariant.** Never-merge rests on
  branch-protection config, not token scope (refuted claim) — a misconfigured default branch would
  let an unattended run merge. This couples an app-safety property to infra config.
- **Higher token/turn spend on unattended runs.** Even single-threaded, an auto-advancing loop
  consumes turns a human would previously have paced; the per-run budget cap (Axis 6) is not
  optional. (Multi-agent 15x / agent ~4x figures are Anthropic's approximate self-measurements,
  `[unverified for Rainbow's workload]`.)
- **New always-on awareness surface** in CLAUDE.md (Axis 7) — kept minimal per the
  context-budget discipline, but net-new always-loaded content.

### Neutral

- **Channels-not-gates posture inherited from ADR-0018 axis (g):** the CLAUDE.md awareness line
  and the `.claude/rules/autonomy-loop.md` detail are advisory-at-authoring-time; the mechanical
  floor is the terminating-condition tests + the branch-protection check + the reviewer fan-out.
- **Phase 2 and Phase 3 stay dormant** until independently ratified; Phase 1 can land and prove out
  the continuation mechanism before self-pick or background operation is armed. Off-by-default
  self-pick means the default posture is unchanged from today.
- The reviewer swarm (ADR-0017 §C) and refactor-safety self-check (ADR-0018) are *consumed
  unchanged* as the pre-PR verification floor — no change to either, only a new caller.

## Open questions / follow-ups

- **The whole axis walk is pending.** This is a draft; the architect walks Axes 1–7 one-per-turn
  per ADR-0005 and files seven decision-log entries. Recommended positions above are inputs to that
  walk, not outcomes.
- **Max-iteration starting value** (Axis 2 cond. 3) — `[illustrative]` small integer; fix at
  substrate time with a re-tune trigger.
- **Per-run token budget** (Axis 4/6) — concrete cap unset; the 15x/4x figures are Anthropic's
  approximate self-measurements, not measured on Rainbow's workload. Needs a Rainbow-measured
  baseline before a hard number lands.
- **`gate:` flag mechanism** (Axis 2 cond. 2) — does the human checkpoint live as a task-row field,
  a plan-step marker, or both? Reconcile with `scripts/tasks.py` schema at substrate time.
- **Risk-tier authoring** (Axis 1/3) — who sets a queue row's tier, and is `unknown`→`high` the
  right default? (Recommended yes — fail safe.)
- **Erosion class number** (Axis 7) — sized at substrate-PR time per ADR-0025 §J.25 / ADR-0033
  "verify the number at substrate time" precedent; do not hard-code it in this draft.
- **R-ADR0020-02 extension vs read-as-covered** (Axis 2) — the walk ratifies whether
  "determined-next-step auto-advance" is a new explicit clause or already inside the existing
  hard-gate clause.
- **Memory-store interaction** (Axis 2) — if step-state persists into the memory snapshot, ADR-0033
  validation + ADR-0030 append-only-journal/consolidator-ownership apply to the hot pointer.

## Named revisit triggers

(per ADR-0015 axis-7 convention)

| Trigger | Decision to revisit |
|---|---|
| The continuation loop is observed exceeding its max-iteration cap in a real session | Axis 2 terminating conditions + counter disk-durability (the load-bearing invariant failed) |
| An unattended run merges a PR | Axis 5 / R-ADR0034-03 — branch protection was mis-relied-upon; treat as a Sev-1 gate breach, not a tuning issue |
| The loop self-advances something later judged sacred | Axis 1 taxonomy line + Axis 7 internalization (the written boundary was wrong or absent) |
| Anthropic publishes verifiable GitHub-App merge-scope semantics | Axis 5 — revisit whether never-merge can also rest on token scope (currently refuted, branch-protection-only) |
| Claude Code adds a built-in Stop-loop iteration cap | Axis 2 — possibly retire the hand-rolled max-iteration counter |
| Self-pick (Phase 2) auto-picks a row the human would have deprioritized | Axis 3 risk-tier gate + `unknown`→`high` default |
| Per-run token spend materially exceeds a Rainbow-measured baseline | Axis 4/6 budget cap; re-measure vs the 15x/4x approximate figures |
| ADR-0020's Stop channel is amended or Anthropic adds Stop `additionalContext` support | Axis 2 channel choice re-derived against the new substrate |

## Links

- **Related ADRs**: ADR-0005 (`ADR-0005-phased-baby-steps-delivery.md`) (baby-steps, one decision
  per turn — this ADR is itself walked axis-by-axis); ADR-0017 (`ADR-0017-tier-b-c-agentic-development-substrate.md`)
  (agentic substrate, fleet, review-coordination §C, internalization R-ADR0017-11);
  ADR-0020 (`ADR-0020-end-of-turn-reminder-channel.md`) (the `Stop + decision:"block"` channel this
  extends; R-ADR0020-01/-02/-03); ADR-0018 (`ADR-0018-refactor-safety-posture.md`) (refactor-safety
  self-check consumed as the pre-PR floor; channels-not-gates posture axis g);
  ADR-0028 (`ADR-0028-claude-rules-redundancy-channel.md`) (`.claude/rules/*.md` channel shape, D9
  self-reference bootstrap trap); [ADR-0030](ADR-0030-concurrency-robust-memory-persistence.md)
  (append-only journal + consolidator ownership, if step-state hits the snapshot);
  ADR-0033 (`ADR-0033-memory-store-content-validation.md`) (memory-store validation, if step-state
  persists there); ADR-0025 (`ADR-0025-aws-provisioning-shape.md`) §J.25 (verify-class-number-at-substrate-time precedent).
- **Related decision-log**: 2026-05-31 review-coordinator nested-spawn limit (`../decisions/2026-05-31-review-coordinator-nested-spawn-limit.md`)
  (sub-agents cannot spawn sub-agents → the orchestrator must be main-thread, Axis 4).
- **Standing discipline**: `docs/reference/agentic-lens-checklist.md` (`../reference/agentic-lens-checklist.md`)
  (agentic-safety lens applied at each axis); `feedback_adr_parity_and_propagation.md` gap #3
  (every tooling ADR carries parity + external-scaling + internalization).
- **Source / reading** (dates noted — this space moves fast; 24/25 external claims confirmed 3-0,
  one refuted 0-3):
  - Claude Code hooks doc, code.claude.com/docs/en/hooks — Stop `decision:"block"` continues the
    conversation with `reason` injected as instruction; **no built-in cap** (terminating is the
    hook's own responsibility).
  - Anthropic, *Building effective agents* (Dec 2024) — orchestrator-worker pattern; coding is a
    comparatively **poor** multi-agent-parallelization fit (plan→code→review largely sequential).
  - Anthropic, *How we built our multi-agent research system* (~Jun 2025) — multi-agent ≈ **15x**
    tokens vs chat, agents alone **~4x** (**approximate, workload-specific self-measurements**;
    `[unverified for Rainbow]`).
  - Claude Code sub-agents doc — auto-delegation via `description` (reported unreliable; prefer
    "use proactively"); chained-worker context handoff is **prompt-driven and lossy**; `Agent()`
    allowlist binds only when that agent is the **main thread**.
  - Claude Code sub-agents guarantee (v2.1.198) — "no message from any agent counts as your
    approval for a pending permission prompt … Only the permission system or your own messages can
    grant approval" (human-**OR-permission-system** — allowlist-erosion caveat, Axis 6).
  - Claude Code GitHub Actions, `claude-code-action@v1` — deterministic "agent mode" on any GitHub
    event when a `prompt` is supplied; bounded by `--max-turns` (default 10) + timeouts +
    concurrency (Phase-3 primitive, Axis 5).
  - **Refuted claim (0-3):** the assertion that the Claude GitHub App's scope structurally **lacks**
    merge authority — **could not be verified**; never-merge MUST rest on branch protection +
    required reviews (Axis 5 / R-ADR0034-03).
  - Framework HITL analogues (**design-informing, NOT Claude Code primitives**): OpenAI Agents SDK
    `needsApproval` (pause + serializable/resumable state); LangGraph `interrupt()` + mandatory
    checkpointer (`Command(resume=…)`; whole node re-executes on resume → design idempotent);
    OpenHands `SecurityAnalyzer` (low/med/high/unknown) + `ConfirmationPolicy`
    (`WAITING_FOR_CONFIRMATION`) — motivate the per-row/per-action **risk tier** (Axes 1/3).
- **Memory references** (at `~/.claude/projects/.../memory/`): `feedback_p_mode_no_hooks.md`
  (ARCHIVED and SUPERSEDED 2026-10-07 — recorded the 2026-05-08 belief that `claude -p` skips
  hooks, the Axis-5 rejection ground for a `claude -p` daemon; see
  `docs/decisions/2026-10-07-claude-p-fires-hooks-measurement.md` for the correction);
  `feedback_context_budget.md`
  (hold the always-on internalization surface minimal, Axis 7); `feedback_adr_parity_and_propagation.md`
  (gap #3 internalization checklist).
- **Transcripts**: `docs/transcripts/2026-07-10-adr-0034-draft.md` (pending user-side capture; the
  axis-walk transcript lands at ratification).
