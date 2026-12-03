# 05 · The agentic loop

> **In one line:** the **session lifecycle** (cloud-init → orient → work → sync) and the
> **self-advancing loop** (ADR-0034) that lets an approved multi-step task carry itself forward one
> mechanical step at a time — capped, disk-durable, and silent by default.

---

## 1 · The session lifecycle

A unit of work in Rainbow is a **session**: one Claude Code context, bounded by `/clear`. Because a
fresh session has no memory ([02 · The context layer](02-context-layer.md)), each one follows the
same arc:

```
   ┌── cold cloud container ──┐
   │  /cloud-init             │  restore memory snapshot into the slug dir, verify env, /clear
   └────────────┬─────────────┘
                ▼
   /start  ──▶ fetch origin/main · graph freshness · computed resume digest
                ▼
   read project_resume_protocol.md  ──▶  "State as of" + Immediate next action
                ▼
   worktree ─▶ /graphify-sync ─▶ /explore-plan ─▶ …code… ─▶ /commit ─▶ /ship
                ▼
   /sync-memory  ──▶ fold session journals into canonical, update orientation files
                ▼
   /clear  (or hand off via /next-slice)
```

- **Resume is deterministic, not vibes.** `/start` prints a ~40-line digest (git state, sibling
  worktrees, ADR status, the live "Immediate next action" pointers, provably-unblocked substrate
  slices) so a fresh session reads a summary instead of re-reading ~670 lines of doc indices.
- **On the cloud runtime**, `CLAUDE_CODE_REMOTE` is set: the container is ephemeral (anything not
  committed + pushed is lost), telemetry ships to a per-container branch, and the branch guard reframes
  its nudge for the harness-pinned `claude/<slug>` entry branch.

---

## 2 · The self-advancing loop (ADR-0034)

Some work is a **sequence of mechanical steps the human has already approved as a whole** — e.g. the
step list in an `/explore-plan` brief. Making the operator re-prompt "next" after every step is pure
friction. The self-advancing loop closes that gap **safely**.

### How it rides the Stop channel (ADR-0020)

Claude Code's `Stop` hook fires at turn-end. `additionalContext` is *not* supported there, so the
Stop channel carries only **hard-gate / continuation** semantics: a handler returns `{"reason": str}
| None`; the dispatcher wraps non-empty reasons as `{"decision": "block", "reason": …}`, which returns
control to the model *with* that reason (the turn doesn't simply end).

`next_step_advance.main_stop` is the handler. When a loop is armed and the next step is mechanical and
approved, it emits the next step as the `reason` — advancing the work — and otherwise stays silent.
This is the **4th, distinct use** of the `Stop + decision:block` channel (R-ADR0034-07).

### The state machine (`autonomy_loop_state.py`)

Loop state is **disk-durable** at `<ledger>/sessions/<sid>/autonomy-loop-state.json`, mutated under an
`flock`:

- `steps` — an **immutable-at-arm** ordered list, each `{text, gate}`.
- `index` — a **bounded** cursor into `steps`.
- `armed`, `iteration_count`.
- `MAX_ITERATIONS` (`25` today — the source marks it a tunable `[illustrative]` default, not a
  fixed architectural constant); caps `_MAX_STEP_LEN = 2000`, `_MAX_STEPS = 100`.

The loop is driven by `loop_driver.py` (`arm --plan <brief> / advance / disarm / status`), invoked from
the `/explore-plan` delegation sequence, which reads the brief's ```loop-manifest``` fenced JSON.

### Silence is the default; five conditions each stop the loop (return `None`)

1. **Steps exhausted** — `current_step()` is `None` (index past the end, or malformed state).
2. **The next step has `gate: True`** — a human checkpoint. Sacred; never auto-crossed.
3. **`iteration_count >= MAX_ITERATIONS`** (the disk-durable cap = 25).
4. **A pending permission prompt** — conservative (not reliably observable on the runtime).
5. **"PR opened"** — represented by the driver **disarming** the loop, not by network probing.

### The safety design — why an auto-advancing agent is still bounded

- **Untrusted-step framing.** The emitted reason wraps the (possibly poisoned) step text as **DATA**
  with a safety preamble, so a malicious `next_step` can't inject instructions.
- **Token blocklist.** Steps naming sacred/destructive actions are refused.
- **Real-brief requirement.** Arming requires the manifest to name an existing `docs/plans/` brief.
- **Structural bound.** `steps` is immutable-at-arm and `index` is bounded — so `current_step()` can
  never resolve *outside* the arm-time enumerated list. The agent cannot invent a new step mid-loop.

### The runaway-prevention invariant (Class 54 `Loop-floor-removed`)

The iteration counter **and** the step pointer must persist to **disk**, never to conversational
memory — otherwise a `/clear` would silently zero the counter and make an uncapped loop *look*
capped. Weakening either floor requires a strict-shape commit-body marker
(`max-iterations-cap-raised` or `counter-persistence-removed`) plus a decision-log entry, mechanically
gated by `scripts/erosion_check.py:_loop_floor_removed`. Awareness is carried by
`.claude/rules/autonomy-loop.md` + CLAUDE.md §4 item 32 — deliberately **no** context-inject hook (the
Stop continuation handler is the only hook).

---

## 3 · How it all fits together

The loop is the last piece of the "stateless agent behaves like a disciplined teammate" story:

- The **[context layer](02-context-layer.md)** tells a fresh session *what to do and why* (memory,
  graphify, ADR/SPEC).
- The **[harness](01-the-harness.md)** injects the right discipline at the right moment and blocks the
  few illegal actions.
- The **[testing strategy](03-testing-strategy.md)** and erosion classes make sure the agent can't
  silently weaken a guarantee.
- The **[skills](04-skills-and-workflows.md)** package the workflows so every session runs the same play.
- The **self-advancing loop** lets an approved plan carry itself forward without re-prompting — while
  staying capped, durable, and gated at every human checkpoint.

Nothing here trusts the agent to *remember*. Everything trusts the *substrate* to remind, gate, and
measure — so that whoever picks up the next session, human or agent, inherits a project that hasn't
drifted.

---

*Back to [00 · Start here](00-start-here.md).*
