# 01 · The harness — Claude Code hooks

> **In one line:** a set of Python **hooks** wired into Claude Code's lifecycle events that
> inject the right discipline at the right moment, hard-block the few illegal actions, auto-run
> follow-up checks, and record telemetry — so a stateless agent behaves consistently.

Everything here lives under `.claude/hooks/`, is wired in `.claude/settings.json`, and implements
ADR-0016 / ADR-0017 / ADR-0020 / ADR-0034 / ADR-0035.

---

## 1 · Lifecycle events and the dispatcher pattern

Claude Code fires hooks on lifecycle events: `SessionStart`, `UserPromptSubmit`, `PreToolUse`,
`PostToolUse`, `Stop` (turn-end), and `SubagentStop`. Its native config only supports a **flat
list** of `(event, matcher, command)` entries, and spawning one OS process per handler hits a
documented ~18–21s "spawn cliff".

Rainbow's rule (R-ADR0017-08 / R-ADR0020-03) is therefore **one `settings.json` entry per event**,
each pointing at a single Python **dispatcher** that fans out to many handlers *in-process*:

| Event | Dispatcher | Roughly what runs |
|---|---|---|
| `PreToolUse` (Bash) | 8 inline shell guards + `commit_message_redirect.py` | hard-block illegal Bash; rewrite commits |
| `PreToolUse` (Bash\|Edit\|Write) | `pre_dispatcher.py` | ~30 handlers: context-inject + guards + advisories |
| `PostToolUse` (Bash\|Edit\|Write) | `post_dispatcher.py` | 5 handlers: lint check, coverage nudges, PBT nudges |
| `Stop` | `stop_dispatcher.py` | 5 handlers: memory nag, refactor-check, ship nudge, loop advance, telemetry |
| `UserPromptSubmit` | `prompt_dispatcher.py` | 4 handlers: branch guard, type check, coverage reminder, infra ctx |
| `SessionStart` | `session_start_dispatcher.py` | 2 handlers: memory staleness, cloud bring-up recap |
| `SubagentStop` | `subagent_run_telemetry.py` | sub-agent run telemetry (wired directly) |

### Every dispatcher has the same shape

1. A module-level handler list + a `register(...)` helper.
2. `_register_handlers()` **late-imports** each handler and registers `(matcher, name, fn)` — a
   late import means one handler's import error can't brick the whole chain.
3. `dispatch(hook_data)` walks handlers in order, times each (warns on `slow handler`), and is
   **fail-open**: a handler that raises is logged to stderr and the chain continues.
4. Results are aggregated and returned through `hook_utils` helpers.

Handlers use the `@claude_hook(event)` decorator (`hook_utils.py`) so the same function works
both as a dispatcher sub-hook **and** as a standalone stdin/stdout CLI (`if __name__ ==
"__main__"`) — which is how you test one in isolation.

---

## 2 · The four hook categories

### (a) Path-gated **context-inject** hooks — *channels, not gates*

These are the heart of the "make the agent remember" story. When the agent first touches a file
matching a discipline's path glob, the hook injects that discipline's rule text into the session.
They **never block** (R-ADR0018-16, "channels not gates") — they return `{"additionalContext":
str}`.

Mechanically (`spec_0009_context_inject.py` is the reference shape):

1. The dispatcher matcher gates the tool (usually `Edit|Write`).
2. The hook normalises the file path via `to_logical_repo_path()` — this strips both
   `CLAUDE_PROJECT_DIR` and any `.claude/worktrees/<branch>/` prefix, so a file is classified by
   its **logical** repo path regardless of which worktree it sits in.
3. A compiled `^…$` path regex tests the normalised path.
4. **First-touch dedup:** `_check_and_mark(session_id, rule_key)` records the injection in a
   per-session state file, so the reminder fires **once per file per session**, not on every edit.
5. The reminder text comes from `generated_reminders.REMINDERS[...]`, which is generated from
   `policies/claude-rules-roster.yaml` — **you edit the roster, not the hook string**.
6. The dispatcher merges every handler's context and Claude Code injects it into the session.

The families:

- **ADR-keyed:** `adr_0018` (models/audit/snapshots), `adr_0024` (auth), `adr_0025` (infra,
  axis-keyed A–H), `adr_0027` (admin shell), `adr_clause`.
- **SPEC-keyed** (16 near-identical siblings registered today): `spec_0008` … `spec_0027`, one per
  feature SPEC (BAT, PDP, cart, invoicing, pricing, dispatch, devis, …).
- **Broad-language:** `python_context_inject` (`backend/**/*.py`), `vue_context_inject`
  (`frontend/**/*.{vue,ts}`), `infra_context_inject` (`infra/**/*.tf`) — these fire **once per
  session per stack**, not per file.

> **Not a context-inject hook (despite appearances):** `graphify_context_inject.py` exists on disk
> and *looks* like it would run `graphify query` and inject the graph before you read source — but
> it is **not currently wired** into `pre_dispatcher.py` (no `register()` call) and there is no
> `Read|Glob` entry in `settings.json`. The "graph-first" discipline is carried by CLAUDE.md §1 and
> the `/graphify` skill, **not** by an automatic injection hook. (A stale `_comment` in
> `settings.json` claims otherwise; don't trust it.)

> This is why CLAUDE.md is short: it only needs the **awareness line** for each discipline. The
> detail is injected on-demand by the hook exactly when a matching path is touched.

### (b) **Guard** hooks — the few hard blocks

Most disciplines are channels; a small set are true gates. The **8 inline Bash guards** run before
the dispatcher and `exit 2` (hard block) on:

- `pip install` (use `uv add`), `npm/yarn install` (use pnpm), bare `python script.py` (use `uv run`)
- `terraform` (use tofu), `git commit/push --no-verify`, `git add -A`/`.`, `git push --force` to `main`
- **G-07 branch names** — `git checkout -b <name>` is blocked unless `<name>` matches
  `^(feat|fix|chore|docs|refactor|test|build|ci|infra|perf|revert)/[a-z0-9][a-z0-9-]*$`

Python guards (note they sit at three different wiring points):

- **`commit_message_redirect.py`** — the mutating coordinator (see §3). Wired as a **standalone
  `PreToolUse:Bash` settings entry** that runs *before* `pre_dispatcher.py`, not inside it.
- **`branch_convention_guard.py`** — first-prompt orientation onto a compliant branch (see §3).
  Registered in **`prompt_dispatcher.py` (UserPromptSubmit)**, not the pre-dispatcher.
- **`worktree_cwd_branch_create_block.py`** — one of the few deny-returning dispatcher hooks:
  blocks branch-creating git verbs when the CWD is inside a sibling worktree and the command
  doesn't re-anchor to primary. (Three `pre_dispatcher` handlers can return a `deny` envelope —
  this one, `infra_bash_guard`, and `commit_subject_length_gate`; the dispatcher short-circuits on
  the first `deny`.)
- **`infra_bash_guard.py`** — a refuse-list (`policies/dispatchers/infra_refuse_list.yaml`):
  `deny` on `severity: refuse`, advisory on `severity: warn`.
- **`commit_subject_length_gate.py`** — denies a commit-tempfile write with a subject >72 chars
  (G-06), before commitlint even runs.

Advisories (surface, never block): `worktree_not_in_worktree_advisory`, `worktree_edit_path_advisory`,
`tasks_substrate_nudge`, `gate_coverage_warning`.

### (c) **Discipline telemetry** — measuring the substrate (ADR-0035)

The disciplines themselves are instrumented, so the architect can later ask "is this rule earning
its friction?" (see [03 · Testing strategy](03-testing-strategy.md) and the `/discipline-audit`
skill):

- **`discipline_telemetry.py`** — the producer seam. `emit(kind, event, ref, discipline)` records
  "a discipline fired" as a `DisciplineEvent` row in a per-session `discipline-events.jsonl`. Fully
  fail-open, additive side-car. Also records `/ship` fold/defer/dismiss dispositions.
- **`discipline_capture.py`** — a `Stop` subscriber that pushes telemetry: a detached fire-and-forget
  push every turn, a blocking checkpoint every 3rd turn. Silent, cloud-only.
- **`telemetry_push.py`** — durable transport: ships the jsonl to a per-container
  `telemetry-data/cloud-<cid>` branch via `git push` (no PR, no merge). Per-container lock, timeouts,
  fail-open.

> **Landing (ADR-0036, `accepted`; substrate follows):** the canonical `findings_schema.Finding`
> becomes the single Finding shape (the `SubagentStop` validator enforces it, the `records.Finding`
> dataclass retires), each finding gains a derived-view `finding_id`
> (`derive_finding_id(row) = short_hash(agent ∥ rule_id ∥ path ∥ line ∥ message)`, authored by nobody),
> and the `findings` telemetry emit relocates onto a `flock`-guarded `findings.jsonl` line-cursor that
> drains each row exactly once (attribution-agnostic → concurrent reviewers harmless). Rides the same
> **Class 55** emit floor; build = tasks #555 / #557.

### (d) **Self-advancing loop** hooks (ADR-0034)

Covered in full in [05 · The agentic loop](05-the-agentic-loop.md). In short:
`autonomy_loop_state.py` holds disk-durable loop state (immutable step list, bounded cursor, a
`MAX_ITERATIONS` cap — `25` today, marked tunable in-source), and `next_step_advance.py` is the
`Stop` handler that auto-advances the next *mechanical, already-approved* step.

---

## 3 · Two guards worth understanding in detail

### `commit_message_redirect.py` — why raw commits still behave

Sub-agents (and stray tool calls) emit raw `git commit -m "..."` with no knowledge of the
`/commit` skill. This PreToolUse hook **captures and rewrites** the command:

- Writes the message to a `/tmp/` tempfile and rewrites to `git commit [-a] -F <tempfile> && rm
  <tempfile>` — so the body goes through `-F`, not `-m`. This sidesteps the Bash ban-regexes that
  would otherwise false-fire on the words "pip install" / "npm install" *inside a commit body*, and
  gives one uniform audit path.
- Handles 5 invocation variants (`-m`, `-am`, `-m"s"`, `--message=`, multi-`-m`). `git -C <path>
  commit -m` is deliberately **not** matched — that's the escape hatch.
- **Worktree absorption:** a leading `cd <path> && git commit …` is rewritten to `git -C <path>
  commit …` so git's worktree resolution stays explicit.
- Appends **advisory** surfacings to the permission reason (still `allow`): a `fix(...)` without a
  staged test, a `refactor(...)` without a snapshot touch, claim-vocabulary phrases. The *mechanical*
  enforcement lives in separate pre-commit gate scripts; the hook only surfaces the discipline at
  write-time.

### `branch_convention_guard.py` — early orientation, not late rejection

On the **first** `UserPromptSubmit` of a session it reads the active branch. If it's `main` or
violates G-07, it injects `additionalContext` steering the agent onto a compliant worktree branch
*before* the first edit — turning a late pre-commit hard-block into early orientation. It's
cloud-aware: on the harness-pinned `claude/<slug>` entry branch it reframes toward the worktree
flow (never `git branch -m`, which would break the web session's branch/PR mapping). Fires at most
once per session; fail-open. This is the advisory layer — the inline G-07 Bash guard and the
pre-commit gate are the hard backstops.

---

## 4 · The mental model

- **CLAUDE.md** says *what disciplines exist* (awareness).
- **Hooks** deliver *the detail of a discipline* exactly when a matching path is touched, block
  the handful of illegal actions, auto-run follow-ups, and measure it all.
- **`.claude/rules/*.md`** carry the same discipline text natively (see
  [02 · The context layer](02-context-layer.md)) so that if the best-effort hook doesn't fire, the
  rule still does. Redundancy is deliberate (ADR-0028).

Continue → [02 · The context layer](02-context-layer.md).
