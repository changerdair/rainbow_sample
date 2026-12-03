---
id: ADR-0030
title: Concurrency-robust memory persistence — per-session journals, single-writer consolidation, scoped auto-merge
status: accepted   # draft | proposed | accepted | rejected | superseded
date: 2026-06-26
supersedes: []          # supersedes ADR-0029 *Axis E only* (see note) — full-doc supersede field stays empty
superseded_by: []
---

# ADR-0030: Concurrency-robust memory persistence — per-session journals, single-writer consolidation, scoped auto-merge

> Reference copy of the source ADR. Paths and issue numbers in the text refer to the original project. Links to files outside the showcase appear as text.

> **Status: accepted 2026-08-10** (flipped `proposed → accepted` on the first
> substrate PR — the **E.1 journal topology + E.2 consolidator floor** — per the
> ADR-0027 / ADR-0028 / ADR-0029 "accept-on-first-substrate" precedent; task
> #738, brief `docs/plans/2026-08-08-adr-0030-memory-journals.md`, decision-log
> `docs/decisions/2026-08-10-adr-0030-memory-journals-substrate.md`). That PR
> landed the bundled ADR hygiene: this accept-flip, the propagation-registry row,
> and the new erosion class — **Class 62 `Memory-persistence-floor-removed`**
> (sub-shapes `journal-topology-removed` + `consolidator-single-writer-eroded`
> armed; `auto-merge-classifier-gate-removed` minted dormant, arms with the E.3
> follow-on). Substrate-time open-question resolutions: the journal key resolves
> `CLAUDE_CODE_REMOTE_SESSION_ID` (cloud) → `CLAUDE_CODE_SESSION_ID` (terminal) →
> a per-launch uuid fallback; folded journals are **archived** to
> `handoffs/archive/` (not deleted). The **five-file memory sync**
> `session-discipline.md` mandates on ADR accept rides `/sync-memory` at ship
> (kept off the feature diff to avoid `.claude/memory-snapshot/**` conflict
> churn). **E.3** (scoped auto-merge classifier) and **E.5** (branch reaper) are
> deferred to follow-on slices; **E.4** (same-host `flock`) stays deferred behind
> its named-trigger.
>
> **Scope vs ADR-0029.** This ADR **supersedes ADR-0029 Axis E** (per-container
> tracking-PR snapshot) and **closes two of ADR-0029's open questions** (the
> *branch reaper* and the *erosion class*). ADR-0029 Axes A–D (cloud detector,
> SessionStart recap, `gh` CLI, the minimum-scope PAT) are **untouched and remain
> load-bearing** — this ADR consumes the Axis-A `is_cloud()` detector and the
> Axis-C/D `gh`+PAT as Axis E did, except that on cloud `gh` is REST-only
> ([Amendment 2](#amendment-2--2026-10-09-cloud-memory-routing)). Because only
> one axis of ADR-0029 is
> replaced, ADR-0029's top-level `status` stays `accepted`; the supersede is
> recorded axis-scoped in prose, and ADR-0029 Axis E gains a forward-pointer at
> substrate time.
>
> Five-axis architect-relayed walk closed 2026-06-26 (E.1–E.5), following the
> ADR-0024 / 0025 / 0027 / 0028 / 0029 architect-relayed pattern; the
> agentic-safety lens (CLAUDE.md §5 / ADR-0024 §I.3.e) was applied at each
> sub-question. Two prior decisions are **re-opened with new grounding** rather
> than re-litigated — see Context "premises revisited".

## TL;DR

The cross-session memory channel (`~/.claude/projects/<slug>/memory/` ⇄
`.claude/memory-snapshot/`, driven by `scripts/claude-memory.sh`) was built for
*sequential* writers. With parallel cloud containers + multiple same-host
sessions it suffers three distinct races, and the existing substrate
(`2026-06-04-sync-memory-race-prevention.md` + the ADR-0029 Axis-E tracking PR)
covers them unevenly. The structural cause is **one mutable hot file every
writer co-edits** (`project_resume_protocol.md`). This ADR (E.1) decomposes
volatile per-session handoffs into **single-writer per-session journals** under
`memory/handoffs/<session>.md` — one writer per file, disjoint by filename, so
git auto-merges with zero conflict — keeping the canonical "State as of" as a
**single-writer** artifact; (E.2) names `/sync-memory` the **human-gated
consolidator** that folds journals into canonical and prunes them; (E.3) lets
the cloud tracking-PR **auto-merge when (and only when) the diff is journal-only
and add-only** (every change is a git-status `A` add of a new journal file — a
modify / deletion / canonical touch stays auto-merge-OFF), enforced by extending
`memory_snapshot_fastpath_check.py`. Since
[Amendment 2](#amendment-2--2026-10-09-cloud-memory-routing), every other cloud
snapshot goes to a `chore/` PR that the container auto-merges only after a
positive pass, with the human who confirmed `/sync-memory` as the checkpoint;
(E.4) **defers** a same-host `flock` mutex behind a
named-trigger (the residual gap is documented); and (E.5) closes ADR-0029's
*branch reaper* open question with a **snapshot-time sweep**.

## Context

Per the agentic-developed posture (Claude is the primary developer across
`/clear`; CLAUDE.md §1), the cross-session memory channel must survive a fresh
session in *whatever* environment it lands in — and increasingly **several at
once**. Today the user runs Claude Code on the web in **parallel ephemeral
containers** and multiple **WSL sessions** on one host (sometimes across
worktrees). The persistence model — `snapshot` (live→repo), `deploy`
(repo→live), `reconcile` (per-file 3-way merge keyed on the `.memory-base-sha`
marker), and the ADR-0029 Axis-E per-container tracking PR — was designed before
that parallelism was routine.

**Live grounding (this session, 2026-06-26).** Two stale memory-snapshot PRs
(#1375 SPEC-0009 PR-9.10a close-out; #1363 P0 worker-tier runbook) sat open and
`dirty` until manually triaged + closed — both had been wholly superseded by
`origin/main` before anyone reconciled them. Three orphaned
`auto-memory/cloud-container_*` branches (`…daf44f`, `…fa49bd`, `…769925`)
persist with no/closed PRs. These are the *symptom* this ADR addresses, not a
hypothetical.

**The three races (the reframe that drives the decomposition).** "Memory sync
conflicts" is not one failure but three, covered unevenly:

- **R1 — same-host live-dir write race.** Two `claude` sessions on the same
  absolute path share **one** live `memory/` dir; concurrent file writes can
  interleave/corrupt. *Covered by nothing today:* the 2026-06-04 claim-check
  dedupes **PRs**, and `reconcile` is a **cross-machine git** merge — neither
  sits between two writers on a single directory.
- **R2 — local snapshot-PR race.** Two sessions both open snapshot PRs.
  *Covered* by the 2026-06-04 claim-check (option 1) + fresh-`origin/main` base
  (option 4) + whitespace-noop (option 6) — but the claim-check only **skips**,
  relying on "the live memory dir is the shared source for both", which holds on
  **one host**, not across containers.
- **R3 — cross-container reconcile conflict.** A container's snapshot conflicts
  with `main`. *Covered* by `reconcile`'s 3-way merge **for disjoint files**;
  it **true-conflicts on the hot file** (`project_resume_protocol.md`, which
  every session prepends a `## State as of` / `RESUME` block to), and ADR-0029
  Axis E's auto-merge-OFF tracking PR turns each unreconciled container snapshot
  into stale-PR backlog.

The thread through R2-worsening and R3 is one mutable file with many writers.
Decompose it and R3's structural conflict dissolves; R1 still wants a real
mutex.

**Premises revisited (new grounding, not re-litigation).**

1. *`flock` "rejected" for memory races (2026-06-04 option 2).* That rejection's
   stated reason was "needs stale-lock cleanup substrate (timeout + crash
   recovery) — higher floor than 1+4+6 deliver." But that was scoped to the
   **R2 PR-race**, which 1+4+6 already cover, and it assumed a hand-rolled
   pidfile lock. `flock(1)` (util-linux) **auto-releases on process death**, so
   the stale-lock floor that justified the rejection does not apply. The honest
   re-open is therefore for **R1** (the uncovered race), with the correct tool —
   see E.4 (and its *deferral*, which is a cost call, not a tooling one).
2. *ADR-0029 Axis E chose auto-merge-OFF* because "auto-merging memory snapshots
   straight to `main` from an *ephemeral, unreviewed* container erases the human
   checkpoint exactly where the host is least trusted." E.3
   narrows — not removes — it: once E.1 makes the common-case diff **add-only
   journal files only** (git-status `A` adds of new per-session journals; see
   E.3 Amendment 1), that diff is a far smaller trust surface than "snapshot
   rewrites the canonical State-as-of", and *that* sub-class may auto-merge.
   [Amendment 2](#amendment-2--2026-10-09-cloud-memory-routing) (2026-10-09)
   moves the checkpoint for a canonical cloud snapshot from the PR review to the
   human who confirms `/sync-memory`.

Non-goals: the `deploy` / `/cloud-init` restore flow is unchanged; ADR-0029
Axes A–D are unchanged, except that on cloud `gh` is REST-only (Amendment 2);
the `.claude/memory-snapshot/` mirror is retained (its
`git log --follow` audit affordance was explicitly kept in 2026-06-04 option 7);
this ADR does not change the ~5-minute setup-script budget.

## Decision

Five decisions, one at a time per ADR-0005. All consume the ADR-0029 Axis-A
detector + Axis-C/D `gh`+PAT; on cloud, `gh` is REST-only (Amendment 2).

### E.1 — Decompose the hot file: per-session single-writer journals + generated index

Volatile per-session handoff content moves out of `project_resume_protocol.md`
into **per-session single-writer journals**:

- A session writes its handoff to its **own** file
  `memory/handoffs/<session-id>--<host8>-<nonce12>.md` (live), mirrored to
  `.claude/memory-snapshot/handoffs/<session-id>--<host8>-<nonce12>.md` (repo).
  The session id is the natural key (mirrors the ADR-0029 per-container *branch*
  key); the F-A suffix — a hashed host discriminator plus a per-session nonce,
  both minted by `claude-memory.sh journal-path` and never hand-constructed —
  keeps two machines that resolve the *same* session id off the same filename.
  Two sessions therefore do not write the same file unless a host-hash **and**
  the nonce collide simultaneously, so a `snapshot`/`reconcile`/git-merge over
  the handoffs dir is **conflict-free by construction** (disjoint files
  auto-merge). That is a **bound, not a proof**, and the bound is
  **rung-dependent** — 48 bits on the CSPRNG-backed uuid entropy rungs, lower on
  the degraded `$RANDOM`/pid/timestamp last resort. See the F-A discharge note
  under *Open questions / follow-ups*.
- `project_resume_protocol.md` keeps **only** its canonical, consolidator-owned
  content: the single live `## State as of` section (the
  `_assert_resume_protocol_single_state` invariant is retained and now has a
  *single legitimate writer*) plus a **generated index** block listing the
  unconsolidated journals (newest-first). The index is regenerated, never
  hand-merged.
- **Resume-read** = canonical `## State as of` **+** the newest unconsolidated
  journals named by the index. A fresh session orients from the canonical state
  and layers the not-yet-folded handoffs on top.

> **Clarifying note — index regen is a FOLD act, not a WRITE act (option (a),
> ratified 2026-08-12).** The generated handoffs-index is regenerated **only on
> consolidation paths** — the `/sync-memory` fold, `reconcile_memory`, and the
> callable `cmd_regenerate_handoffs_index` — and **never on the journal-WRITE
> path**. A session that writes its own journal touches **zero canonical
> content**: it adds one `handoffs/<session-id>--<host8>-<nonce12>.md` file and
> regenerates nothing.
> The on-`main` index is therefore intentionally **stale between folds**, which
> is harmless because resume-readers glob `handoffs/*.md` directly
> (`start.py:909`, `/cloud-init`), so a stale index never loses a handoff. This
> keeps the journal write canonical-free — which is what makes the E.3
> auto-merge gate **non-inert** (a journal write that re-touched canonical would
> never satisfy the add-only predicate).

The agentic lens: a future session regenerating memory from cache cannot
silently get the wrong shape, because the hot file now has exactly one writer
(the consolidator) and each journal is single-writer / disjoint-by-filename
(one owner overwrites its own file in full; no other session co-edits it) —
there is no co-edit to mis-merge.

### E.2 — Consolidation authority: `/sync-memory` is the single-writer, human-gated consolidator

Folding journals → canonical is owned by the **existing end-of-session
`/sync-memory` ritual**, which becomes the *only* writer of the canonical
`## State as of` and the index:

> **Clarifying note (option (a), ratified 2026-08-12).** "Only writer of … the
> index" is scoped to the **journal-WRITE path**, which regenerates the index
> **not at all** — this is the load-bearing invariant. Index regeneration is a
> *consolidation-side* act shared by more than one path: the `/sync-memory` fold
> **and** `reconcile_memory` **and** the callable `cmd_regenerate_handoffs_index`
> all rebuild it. The fold is therefore **not** the *sole* index writer; the
> real invariant is **"the WRITE path regenerates nothing."** This is what makes
> E.2's "only writer" literally true for the write path and keeps E.3's
> add-only gate non-inert.

- `/sync-memory` reads the unconsolidated journals, folds the accepted handoff
  content into the canonical `## State as of` (and the relevant topic files),
  **archives/prunes** the folded journals (to `memory/handoffs/archive/` or
  deletes — sized at substrate), regenerates the index, and advances the
  `.memory-base-sha` marker.
- Consolidation stays a **deliberate, human-gated act**: a human confirms each
  `/sync-memory` run. Since
  [Amendment 2](#amendment-2--2026-10-09-cloud-memory-routing), that
  confirmation is the checkpoint, and on cloud the container may auto-merge the
  result without a PR review. No automated/idle-time writer is given authority over
  canonical memory (rejected — see Alternatives; the agentic lens flags a silent
  auto-writer over canonical state as exactly the drift surface to avoid).

### E.3 — Scoped auto-merge: journal-only add-only diffs may auto-merge on the tracking branch; everything else goes to `chore/` (Amendment 2)

The ADR-0029 Axis-E cloud tracking PR flips from unconditionally auto-merge-OFF
to **auto-merge-ON iff the diff is journal-only and add-only**:

- `scripts/memory_snapshot_fastpath_check.py` (which already classifies a diff
  into outside-folder vs snapshot paths and flags deletions) is **extended** to
  emit a third verdict: *journal-only-add-only* = the diff is **non-empty** AND
  **every** entry is a git-status `A` (add) of a path strictly under
  `.claude/memory-snapshot/handoffs/`, **not** under `handoffs/archive/`, absent
  on the PR base. Any MODIFY / deletion / rename / copy / archive path /
  canonical-file touch / outside-folder file → **ineligible**.
- That verdict is wired as the **check that gates auto-merge**: a
  journal-only-add-only tracking PR goes green → **auto-merges**, draining the
  backlog without a human; anything else (a canonical State-as-of / topic /
  index touch, a *modify* of an existing journal, a deletion, or an archive
  path) **fails the gate → stays auto-merge-OFF** on the tracking branch.
  Since [Amendment 2](#amendment-2--2026-10-09-cloud-memory-routing), the
  container routes such a diff to a `chore/` PR instead, so it never waits on
  the tracking branch.

This is the payoff of E.1: an additive new journal is safe to self-land;
canonical rewrites — **and journal modifies** — are not, and the classifier
draws the line mechanically.

> **Amendment 1 (2026-08-12) — eligibility narrowed `add/modify` → ADD-ONLY**
> (architect walk + operator ratification; decision-log
> `docs/decisions/2026-08-12-adr-0030-e3-automerge-classifier.md`). The original
> E.3 wording admitted a journal **modify** as auto-mergeable. It must not: a
> **cross-machine journal MODIFY can silently drop another machine's item**. The
> journal filename was, at the time of this amendment, the sanitized session id
> alone — **not provably-unique** across resume / teleport (F-A below has since
> narrowed that; the amendment stands regardless) — and `--session-id` is
> **spoofable**, so a modify-to-`main`
> boundary **cannot trust the filename as an ownership token** — a second-machine
> session that reuses a filename and modifies it overwrites content it does not
> own, and git auto-merges the overwrite cleanly (no conflict to catch it).
> **Own-journal-modify is not soundly determinable at classify time** either: the
> cloud tracking branch is **per-CONTAINER**, accumulating *multiple* sessions'
> journals, so there is no trustworthy "snapshotting session" comparator in the
> diff against which to prove a modify is self-owned. A once-per-session journal
> is a **net ADD** over base, so restricting to add-only forgoes only a rare
> post-landing re-prune (a fold will reclaim it) — **latency, not data**. This
> amendment also resolves E.3's own internal inconsistency (the TL;DR/heading
> said "additive"; this bullet said "add/modify") — both now read **add-only**.
> The precondition for ever safely re-admitting a modify — globally-unique
> journal filenames — is tracked as follow-up **F-A** (**discharged 2026-08-14**
> — see the note below; the add-only predicate is **unchanged**, because
> supplying the precondition is not the same act as re-admitting a modify); the
> residual cross-host fold-vs-fold clean-merge gap as **F-B**.

### E.4 — Same-host mutex (R1): DEFERRED behind a named-trigger

A `flock(1)` mutex around the local snapshot/reconcile/commit + live-dir-write
critical section is the correct fix for **R1** (E.4's tooling re-open in Context
stands), but is **deferred**:

- **Named-trigger to implement:** the first *observed* same-host live-dir
  corruption or interleaved-write incident (e.g. a half-written memory file, a
  marker race, or a `_assert_resume_protocol_single_state` failure traced to two
  concurrent same-host sessions). On that trigger: wrap the critical section in
  `flock` on a lockfile beside the live `memory/` dir (`flock -w <timeout>` for
  writers; `-n` fail-fast for read/deploy), relying on `flock`'s
  process-death auto-release.
- **Rationale for deferring (not building now):** R1 requires two `claude`
  processes on the *same absolute path* writing *simultaneously* — `[unverified:
  not yet observed in this project]`; E.1 also *shrinks* R1's blast radius
  (single-writer journals on distinct per-session filenames don't collide even on
  one dir; only the consolidator and the marker remain shared, and consolidation
  is the human-gated single-writer step). The residual gap is **documented here**
  rather than silently left — a no-silent-cap discipline.

### E.5 — Branch reaper (closes ADR-0029 open question): snapshot-time sweep

`claude-memory.sh pr_snapshot` (which already holds the Axis-C/D `gh`+PAT
credential when it runs) gains a **snapshot-time sweep**: enumerate
`auto-memory/cloud-container_*` branches, and delete any whose tracking PR is
**merged or closed**. No new infrastructure, self-healing, and it runs exactly
when the automation is already authenticated to GitHub — chosen over a standalone
scheduled Action (extra workflow + auth surface) and over the status-quo manual
sweep (which is what let the three orphan branches accumulate). Sized + made
idempotent/​rate-aware at substrate time.

## Amendment 2 — 2026-10-09: cloud memory routing

Operator rulings A1–A12, 2026-10-09. Decision log
`2026-10-09-adr-0030-amendment-2-cloud-memory-routing.md` (`../decisions/2026-10-09-adr-0030-amendment-2-cloud-memory-routing.md`);
brief `docs/plans/2026-10-09-sync-memory-live-run-gaps.md`. Where E.2, E.3 or
ADR-0029 Axis E disagree with this section, this section wins.

**1. Route on CI's own verdict (A1, A5).** In a cloud container, `snapshot --pr`
cuts the snapshot from the `origin/main` commit its reconcile merged
(`RECONCILED_BASE_SHA`), not from a newer tip. An edit that landed after the
reconcile is not in the live dir, and the snapshot copy would revert it. It runs
the checker copy from `origin/main` with `--require-journal-add-only`, the verdict
the required `memory add-only gate` check computes.
- Add-only: push to the `auto-memory/cloud-<id>` tracking branch, as before. The
  gate workflow enables auto-merge there.
- Anything else, a mixed diff included: open a `chore/memory-sync-<id>-<ts>` PR cut
  from the same commit. `<id>` is the container id, lowercased, with `_` turned into
  `-`, and cut to 24 characters. The local path keeps `chore/memory-sync-<ts>`.
- If the tracking branch holds commits not on `origin/main`, the PR's diff is not
  the diff the container checked. That snapshot also goes to `chore/`.

Without a reconciled base (`--no-reconcile`) a `chore/` PR still opens, but the run
has no positive pass (rule 3). That condition is for the `chore/` route only. On the
tracking route the diff is pure adds and CI's gate decides auto-merge. A pure add
cannot revert another machine's edit, so that route is content-safe without it.

Why: a canonical diff on the tracking branch fails the required gate and waits
for a human. That wait is the stale-PR backlog this ADR exists to drain
(Context). A mixed diff goes whole, so a fold never lands in halves. "Mixed" means
journal adds plus canonical edits, all inside the snapshot folder. The `chore/`
pre-flight (`--require-regular-files`, rule 4) refuses any entry outside
`.claude/memory-snapshot/`; `sync_dir` writes only there, so it cannot produce one.

The add-only route is unused today. Every `/sync-memory` snapshot archives the
session's own journal (skill step 9.8.3), and E.3 makes an archive path
ineligible. The route stays for a snapshot that only adds journals.

**2. The container enables auto-merge on exactly two routes (A2, A10).**
- The cloud `chore/` snapshot PR, after a positive pass (rule 3).
- The close-out PR of `/sync-memory` step 6, opened through
  `claude-memory.sh open-pr`. It needs no checker verdict: it is not a memory
  snapshot, and the required checks gate it like any PR.

Everywhere else the container leaves auto-merge off. This overrules ADR-0029
Axis E's "auto-merge is off" and E.3's original "everything else stays
human-gated", for these two routes only.

Why: the human who confirms `/sync-memory` is the checkpoint. A second review on
the PR is the wait that piled up stale tracking PRs. The local path already
enables auto-merge on `chore/memory-sync-*` PRs; cloud now follows the same rule.

**3. Auto-merge needs a positive pass (A8, A12).** On the cloud `chore/` route, a
positive pass means all of:
- the snapshot was cut from a reconciled base (rule 1);
- the add-only checker computed a verdict: exit 0 or 1;
- the plain-mode pre-flight, run before the push, exited 0.

A pre-flight exit 1 refuses: the script deletes the branch, pushes nothing and
exits 1. A missing checker, exit 2 or any other code gives no positive pass. The
PR still opens with auto-merge off, and the script prints why.

The local path follows the same rule. Its positive pass is a reconciled base and a
plain-mode pre-flight exit 0. A missing checker, exit 2 or no reconciled base opens
the PR, skips `gh pr merge --auto` and prints why. Exit 1 still refuses.

Why: on a `chore/` PR the add-only gate reports N/A, and the required plain-mode
check stays green when the checker errors (rule 4). So CI does not stop a merge
the checker never classified; the container must. The PR still opens so the
snapshot is not lost.

**4. A checker error gets its own exit code, on request (A8, A11).** With
`--distinguish-errors`, `memory_snapshot_fastpath_check.py` exits 2 when it
cannot compute a verdict: an unresolvable base, a failed `git diff`, or an
uncaught exception. Only `claude-memory.sh` passes the flag. Without it, the
checker's exit codes are unchanged, and so are both CI workflows.

A run with no opt-in flag is unchanged in every exit code and reads the diff as it
always did. The opt-in flags are `--distinguish-errors` and `--require-regular-files`
(a snapshot holds only regular files under `.claude/memory-snapshot/`);
`claude-memory.sh` passes them and CI passes neither. Full-spelled flags are
unchanged. An abbreviation is not a spelling: `--require` was a unique prefix of
`--require-journal-add-only` and is now ambiguous, so argparse exits 2.

Either flag reads the diff with `git diff -z --ignore-submodules=none`.
- `-z`: a name that git would C-quote (`"`, a backslash, a control character)
  reaches the prefix match whole. The add-only verdict still refuses such a
  `handoffs/` name. It also refuses a name that `splitlines()` cuts (U+0085,
  U+2028, U+2029): git leaves it unquoted, and the default parse cannot read it. The
  aim is that a flagged exit 0 implies a flagless exit 0.
- `--ignore-submodules=none`: a gitlink delete or add stays in the diff, whatever
  `diff.ignoreSubmodules` or a `.gitmodules` `ignore = all` says.

Only `--require-regular-files` adds `--no-renames`, so a deleted file always shows as
a deletion, even when its text lives on in a new file. One deletion passes: a
journal moved unchanged from `handoffs/<n>` to `handoffs/archive/<n>`, or to
`handoffs/archive/<stem>-<k>.md` when `archive-journals` finds that name taken (k counts
up from 2, and only `*.md` files are renamed). That is what the fold (`archive-journals`,
skill step 9.8.3) does to a journal already on `origin/main`, with or without a name
collision. `<n>` must be a direct child of `handoffs/` and a regular file (mode
`100644`). The same diff must add one of those archive names, and the added blob must
equal the deleted one. One add explains one deletion. Every other deletion is refused,
an archive path included.

The checker cannot report its own import-time failure. The launcher in
`claude-memory.sh` maps it to exit 2; the checker run alone exits 1 on it. A
differential test pins the no-flag exits against `origin/main`'s copy.

Why: the required `pre-commit (Tier A enforcement)` check runs plain mode on
every memory-only PR, and its pass-on-error is deliberate: a checker fault must
not block every memory PR. The container needs the opposite reading, so it asks
for it.

**5. On cloud, `gh` is REST-only (A3, A6, A9).** A script running in a cloud
container reaches GitHub only through `gh api` REST paths: no GraphQL, no
`gh pr` subcommand, no MCP.
- `gh api user` checks credentials before any push.
- The duplicate-PR check sends `head=<owner>:<branch>`.
- `POST repos/<o>/<r>/pulls` opens the PR. On failure the script exits 1, leaves
  the branch pushed and prints a compare URL.
- `PUT repos/<o>/<r>/pulls/<n>/ccr/auto_merge` enables auto-merge. The script
  reports it enabled only after reading the PR back with `auto_merge` set.
  Otherwise it warns, leaves the PR open and exits 0.
- `claude-memory.sh open-pr` exposes this helper for the close-out PR. Locally it
  runs `gh pr create` and `gh pr merge --auto`.

Why, measured 2026-10-09 in a cloud container:
- every GraphQL call returned HTTP 403, naming the REST and `ccr` routes instead;
  `gh pr list` returned the same 403;
- `gh api user` returned 200 while `gh auth status` exited 1, so
  `gh auth status` is no credential test there;
- `GET …/pulls?head=<branch>` without the `owner:` prefix ignored the filter.

A script cannot reach MCP (ADR-0029 Context, premise 2). A step that leaves
Claude to turn its `gh` commands into MCP calls runs without the script's guards.
A successful `ccr/auto_merge` call is unmeasured. A PUT on a missing PR returned
404 "Could not resolve to a PullRequest", which does not prove the route works.
Hence the read-back.

**6. The shard stager is covered and fixed separately (A4).**
`scripts/stage_agent_memory_shards.py` falls under rule 5; it still opens its PR
with `gh pr create`. A separate PR moves it to the REST helper. This PR mints
that task row.

**7. A fold keeps other sessions' live streams (A7).** A `/sync-memory` fold
moves to history only what this session supersedes. Other sessions' streams stay
live as `### Thread` subsections of `## State as of`. When a fold drops a thread,
its fold note says why.

Why: a dropped thread is correct when it retired and a loss when the fold forgot
it, and nothing else in the file tells the two apart
(`.claude/memory-snapshot/feedback_thread_retirement_intent_unrecorded.md`).

This decides part of axis iii of the owed ADR-0030 walk ("who declares a topic
folded vs live"): a session declares folded only what it supersedes. Still open:
how a stream nobody supersedes retires, and a retirement record a gate can read.
Rows #1347, #971 and #747 stay open. Kept streams have no expiry, so the resume
file grows until that lands.

**Risk accepted: silent overwrite.** Amendment 1 kept every modify off
auto-merge. A modify can overwrite content another machine wrote, and git merges
the overwrite cleanly, so nothing catches it. A `chore/` snapshot rewrites
canonical files, and rule 2 now auto-merges it. The positive-pass rule bounds the
risk:
- a `chore/` snapshot auto-merges only on a diff the checker classified, cut
  from the commit `snapshot --pr` reconciled. A conflict, or a snapshot or base
  that cannot be read or extracted, ends the run. With no reconciled base
  (`--no-reconcile`) a `chore/` PR opens with auto-merge off. A tracking PR is not
  held back by that: it is pure adds, and CI's gate decides it;
- the pre-flight refuses a memory-file deletion, except the archive move of an unchanged
  journal (rule 4);
- since F-A, two machines resolve different journal filenames (a bound, not a
  proof).

What is left: a clean modify, from a sync a human confirmed, lands without a PR
review.

**Risk not built: stacking.** While a tracking PR that adds `handoffs/X` is open,
a `chore/` PR cut from the commit reconcile merged can land `handoffs/archive/X`. When the
tracking PR merges, X is back in `handoffs/` and reads as unfolded. Stacking
`chore/` on the open tracking branch would prevent it; it is not built. This is
reasoned, never observed. No tracking PR was open on 2026-10-09 (measured), and
rule 1 sends every `/sync-memory` snapshot to `chore/`. Named trigger: the first
folded journal found back in `handoffs/`.

## Alternatives considered

### Axis 0 — off-the-shelf scan (cross-cutting, `feedback_off_the_shelf_first.md`)
Before deciding to build *any* concurrency machinery, the standard solution space was
scanned per the off-the-shelf-first posture — full survey in
`docs/research/2026-06-26-memory-concurrency-off-the-shelf.md` (`../research/2026-06-26-memory-concurrency-off-the-shelf.md`).
Bottom line: this ADR **composes three off-the-shelf primitives** (git's native
disjoint-file 3-way merge for R3; the single-writer-per-file / disjoint-by-filename
(one-file-per-producer) pattern for E.1; `flock(1)` for the
deferred E.4 R1 mutex) and adopts **zero** new bespoke or service dependency. The
heavyweight options a naive read of "memory sync conflicts" reaches for — **CRDT libraries**
(Automerge/Yjs), an **embedded DB** (SQLite WAL), a **distributed lock service**
(etcd/Consul/Redis Redlock), and **file-sync daemons** (Syncthing/Dropbox) — are each
rejected with cause: they solve a harder problem (real-time concurrent rich-text editing,
multi-node consensus, or continuous background sync) at the cost of a binary format, a
service dependency, or loss of the plaintext + `git log --follow` audit affordance the
2026-06-04 option-7 walk deliberately kept. Documented reversal trigger: if handoffs ever
become concurrently-edited shared structured state, re-open the CRDT question — that is the
workload CRDTs are actually for, and the journal+single-writer-consolidator model would be
fighting the grain.

### E.1 — [chosen: journals + generated index] vs. journals-for-handoffs-only vs. one-file-custom-merge
- **Journals for handoffs only** (keep the canonical `## State as of`
  hand-edited as today): a partial fix — adds the disjoint channel for volatile
  notes but leaves the canonical block a multi-writer hot file, so R3 keeps
  true-conflicting there. Rejected: it treats the symptom channel, not the
  hot-file cause.
- **One file + domain-aware union merge** (no new topology; teach `reconcile` a
  custom merge driver that unions `## State as of` blocks): avoids new files but
  keeps every writer on one file and needs a bespoke, well-tested merge driver —
  more machinery for a weaker guarantee than "disjoint files don't conflict".
  Rejected on the project's off-the-shelf-first posture
  (`feedback_off_the_shelf_first.md`): git already merges disjoint files for free.

### E.2 — [chosen: `/sync-memory` human-gated] vs. idle-time auto-consolidator vs. lazy/never
- **Idle-time auto-consolidator** (a Stop-hook / scheduled job auto-folds):
  removes manual effort but hands an *automated* writer authority over canonical
  memory — the agentic lens names a silent auto-writer over the canonical
  State-as-of as a prime drift surface. Rejected.
- **Lazy / never auto-fold** (journals + index *are* the resume surface):
  minimal machinery, but the index grows unbounded and resume-read cost creeps
  `[illustrative: not benchmarked]`; the canonical State-as-of decays into a
  stale header. Rejected; folding at the existing end-of-session ritual is the
  natural single-writer moment.

### E.3 — [chosen: scoped auto-merge via extended classifier] vs. keep-OFF
- **Keep auto-merge OFF entirely** (status quo + rely on E.1/E.5 to drain):
  preserves ADR-0029 unchanged, but the human stays the throughput bottleneck
  for *every* container snapshot — the exact bottleneck that produced today's
  stale-PR pile-up. Rejected once E.1 makes the journal-only sub-class provably
  safe to self-land; the classifier keeps canonical rewrites off the tracking
  branch's auto-merge. Amendment 2 auto-merges them on a `chore/` PR after a
  positive pass.

### E.4 — [chosen: defer behind named-trigger] vs. build-flock-now vs. drop-entirely
- **Build `flock` now:** correct tool, but R1 is `[unverified: not yet observed]`
  and E.1 shrinks its blast radius; building an unexercised mutex ahead of a
  demonstrated need is speculative substrate. Deferred *with* a documented gap +
  named-trigger (not dropped — dropping would hide a real, if rare, corruption
  surface).
- **Drop entirely:** rejected — leaves R1 undocumented; the named-trigger is the
  no-silent-cap compromise.

### E.5 — [chosen: snapshot-time sweep] vs. scheduled Action vs. manual
- **Scheduled GH Action:** decoupled from snapshot timing but adds a standalone
  workflow + its own auth surface. **Manual/documented:** lowest floor and is
  precisely the status quo that let three orphan branches accumulate. Both
  rejected for the in-line, already-authenticated sweep.

## Consequences

**Easier.** Parallel containers + same-host sessions stop colliding on the
canonical resume file (E.1); journal-only snapshots self-land instead of piling
up as stale tracking PRs (E.3 + E.5); the canonical State-as-of has one
legitimate writer, so `_assert_resume_protocol_single_state` drift becomes
structurally hard to produce (E.1/E.2). Today's manual-triage cost (closing
#1375/#1363, reaping orphan branches) is automated away for the journal-only
common case.

**Harder / costs.** A new file topology (`handoffs/<session>.md` + a generated
index) that resume-read, `snapshot`, `deploy`, and `/sync-memory` must all
understand; `/sync-memory` gains a consolidation+prune step it did not have;
`memory_snapshot_fastpath_check.py` gains a third verdict and becomes
auto-merge-gating (a stronger contract — a classifier bug could now auto-merge or
wrongly block); the cloud tracking-PR path gains an auto-merge branch (two
behaviours to keep correct, echoing ADR-0029's "inverted claim-check is the
subtle one" warning). R1 remains a **documented, uncovered** gap until its
named-trigger fires (E.4).

**Registry + memory (CLAUDE.md §3-item-7 / §5).** This establishes a
cross-cutting discipline (concurrency-robust memory persistence), so on accept it
earns a `docs/reference/propagation-registry.md` row and a new erosion class
(guarding the journal topology + the consolidator single-writer invariant +
the auto-merge classifier gate; number sized at substrate — Open question). On
accept this is an **end-of-architect-session** event: the five memory/doc files
(`memory/MEMORY.md`, `memory/project_resume_protocol.md`,
`memory/project_rainbow_overview.md`, `docs/project/roadmap.md`,
`docs/index.md`) must be synced and a decision-log entry written, per
`.claude/rules/session-discipline.md`. ADR-0029 Axis E gains a forward-pointer to
this ADR at substrate time.

## Open questions / follow-ups

- **Erosion class + number.** Sized with the registry row at substrate time
  (per ADR-0025 §J.25 / ADR-0028 D8 precedent). Sub-shapes likely:
  journal-topology-removed / consolidator-single-writer-eroded /
  auto-merge-classifier-gate-removed.
- **Journal lifecycle at consolidation.** Archive folded journals to
  `handoffs/archive/` vs. delete (the `git log --follow` audit affordance argues
  for archive; bound at substrate).
- **Session-id source.** Which grounded primitive keys the journal filename
  (`CLAUDE_CODE_REMOTE_SESSION_ID` on cloud; the local equivalent / a per-launch
  uuid on terminal) — bound at substrate, mirroring ADR-0029's container-id key.
- **E.3 enforcement seam. Resolved.** The gate is a sibling workflow,
  `.github/workflows/memory-automerge-gate.yml` (Amendment 1's decision log).
  Cloud auto-merge wiring is REST from the script, never MCP (Amendment 2).
- **E.4 named-trigger.** Restated for visibility: first observed same-host
  live-dir corruption / interleaved-write / concurrent-session
  `_assert_resume_protocol_single_state` failure → build the `flock` mutex.
- **F-A (from E.3 Amendment 1) — globally-unique journal filenames.
  DISCHARGED 2026-08-14** (tasks-index #762; brief
  `docs/plans/2026-08-14-762-journal-filename-uniqueness.md`; decision-log
  `docs/decisions/2026-08-14-adr-0030-fa-journal-filename-uniqueness.md`).
  `cmd_journal_path` composes the basename through a new `_journal_key()` as
  `<sanitized-session-id>--<host8>-<nonce12>.md`: `<host8>` is a hashed
  discriminator over `CLAUDE_CODE_CONTAINER_ID` → `/etc/machine-id` →
  `boot_id` → `hostname`, `<nonce12>` is minted once per (session, host) and
  cached beside the memory dir so one session keeps one journal. A
  second-machine session resolving the same session id therefore gets a
  different filename. **What is and is not now guaranteed:**
  1. Uniqueness is a **bound, not a proof**, and the bound is **rung-dependent**
     — two writers collide only on a simultaneous host-hash *and* nonce
     collision. The **48-bit** figure holds on the CSPRNG-backed `uuidgen` /
     `/proc/sys/kernel/random/uuid` entropy rungs; it does **not** hold on the
     degraded last-resort rung (`nonce-$(date +%s%N)-$$-${RANDOM}-${RANDOM}`,
     reached only when both uuid sources are absent — 15-bit `$RANDOM`, guessable
     pid, coarse clock, and hashing adds no entropy the inputs lacked), nor on
     the no-sha256-tool fold below it. E.1's "conflict-free by construction" is
     now *substantially* true, not *literally* proven.
  2. The host component derives first from `CLAUDE_CODE_CONTAINER_ID`, which is
     **caller-settable** ⇒ it is a **hint, not an ownership token**. Any future
     ownership-aware E.3 predicate must not trust it; the guarantee rides the
     nonce.
  3. **Legacy suffix-less journals keep their names** (no rename, no backfill —
     the index globs `*.md` and the E.3 classifier is prefix-scoped, so the two
     shapes coexist). A future ownership predicate must treat a suffix-less name
     as **unknown ownership**, never self-owned — three-valued, per the
     R-ADR0037-01 precedent.
  4. `_archive_journals`' collision-rename appends `-N` *after* `.md` is
     stripped, so an archived name may be `<sid>--<host8>-<nonce12>-2.md`; a
     right-parse of the suffix must strip an optional trailing `-<digits>` first.
  5. Deliberate same-host `--session-id` reuse is still undefended (that caller
     already owns the live dir) — the E.4 same-host residual, unchanged.
  6. The nonce cache under `~/.claude/projects/<slug>/.journal-nonce/` is
     **unbounded and never collected** — accepted with rationale (~13 bytes per
     session-host pair), not overlooked. Named trigger for revisiting: a
     home-dir size complaint on a durable box, or a session rate high enough to
     make the entry count visible; the pruning site would be `archive-journals`,
     not the write path (decision-log residual 6).

  **This does NOT re-admit an own-journal-modify into the E.3 add-only
  predicate.** F-A was the *precondition* for that decision; taking it remains a
  separate, un-taken decision, and residuals 2–3 above are the reason it is not
  automatic.
- **F-B (from E.3 Amendment 1) — cross-host fold-vs-fold clean-merge residual.**
  Two trusted hosts folding non-overlapping `## State as of` regions merge
  cleanly but unreviewed (E.4's `flock` is same-host only). Accept-with-rationale
  or a named trigger — documented as a standalone tasks-index row, not silently
  left.

## Links

- **Supersedes (axis-scoped):** ADR-0029 Axis E (per-container tracking-PR
  snapshot); **closes** ADR-0029 open questions *Branch reaper* + *Erosion
  class*. ADR-0029 Axes A–D retained and consumed; on cloud `gh` is REST-only
  (Amendment 2).
- Related decision-log: `docs/decisions/2026-06-04-sync-memory-race-prevention.md`
  (the claim-check / fresh-base / whitespace-noop substrate this builds on, and
  whose `flock` option-2 rejection E.4 re-opens with new grounding);
  `docs/decisions/2026-06-01-memory-snapshot-fastpath.md` (the classifier E.3
  extends).
- Related scripts: `scripts/claude-memory.sh` (`snapshot`/`deploy`/`reconcile`/
  `pr_snapshot` + the `.memory-base-sha` marker), `scripts/memory_snapshot_fastpath_check.py`
  (E.3 classifier), `.github/workflows/lint-memory-snapshot-noop.yml`.
- Related skills: `/sync-memory` (E.2 consolidator), `/deploy-memory` +
  `/cloud-init` (restore half, unchanged).
- Source / reading: Claude Code on the web docs —
  https://code.claude.com/docs/en/claude-code-on-the-web (ephemeral-container /
  parallel-session model).
