---
id: ADR-0053
title: Test impact selection for the scripts/tests pre-push gate — partially supersedes ADR-0049
status: accepted    # draft | proposed | accepted | rejected | superseded
date: 2026-10-16
supersedes: []      # PARTIALLY supersedes ADR-0049 by pointer: the pytest half of R-ADR0049-01 and all of R-ADR0049-06 are withdrawn; R-ADR0049-07 and R-ADR0049-08 stay in force. ADR-0049 stays accepted with a superseded-in-part note that lands with build slice PR-0053.1; the full-doc field stays empty (ADR-0052 → ADR-0015 precedent)
superseded_by: []
---

# ADR-0053: Test impact selection for the `scripts/tests` pre-push gate

> Reference copy of the source ADR. Paths and issue numbers in the text refer to the original project. Links to files outside the showcase appear as text.

> **Status: accepted (2026-10-16).** Written from a closed walk. Every axis was ruled by the
> operator, one decision per turn (ADR-0005), relayed by the session orchestrating the walk.
> Nothing here is re-decided, except the Axis 3 amendment (stat'd files trigger on any change), which
> the operator ruled in the 2026-10-16 fold round, and Amendments 1 to 23.
>
> **Amendment 1 (2026-10-20): the catch-all fails a run that ends without unittest's summary line.** A module that exits at import no longer passes the catch-all unseen. Axis 10's wrapper bullet, R-ADR0053-01, R-ADR0053-02, their sketch rows and the PR-0053.1b Rollout row are edited in place; the full text is in §Amendment 1.
>
> **Amendment 2 (2026-10-27): shadow mode runs in PR CI, not on pre-push.** The pre-push hook is paused until PR-0053.11 (PR-ciaccel.B), so shadow rows come from the `catch-all (scripts/tests)` job instead. The TL;DR, Axis 8 and the PR-0053.5, .7 and .11 Rollout rows are edited in place; the full text is in §Amendment 2.
>
> **Amendment 3 (2026-10-28): a `reads_git` module is selected only by its recorded files.** It is never always-run, on pre-push or on docs-only PRs; the scheduled `main-canary` catch-all covers what it reads through git. An unpicked failure of such a module with no recorded file changed is `routed`, not a miss, in shadow, check 1 and check 3. Class 70 gains an eighth sub-shape, `routed-widened`. Axes 7 and 8, R-ADR0053-03 and the -03/-04/-06/-08 sketch rows, the Class 70 sub-shape list and the PR-0053.5, .7, .8, .9, .10 and .11 Rollout rows are edited in place; the full text is in §Amendment 3.
>
> **Amendment 4 (2026-10-29): the catch-all may run as a deterministic total partition.** PR CI may split the catch-all into shards: each gets a fixed share of the sorted module list, and together they run every module exactly once. That is not selection under R-ADR0053-01, under four conditions. A helper outside the wrapper picks each shard's modules; the wrapper only runs the list it is given. An aggregator keeps the required name `catch-all (scripts/tests)` and holds the shadow step. Class 70 gains a ninth sub-shape, `partition-not-total`. Axis 10's wrapper bullet, Amendment 2's Channel and Shards bullets, R-ADR0053-01 and its sketch and standards rows, the Class 70 sub-shape list and the PR-0053.5 and .7 Rollout rows are edited in place; the full text is in §Amendment 4.
>
> **Amendment 5 (2026-10-31): check 1 is alarm-only until PR-0053.8b.** PR-0053.8 ships check 1 as an alarm: a confirmed miss turns the check run red with one `tia-miss` line per module, and the map is not changed. The automatic untrusting moves to new slice PR-0053.8b. R-ADR0053-06 is canonical now. Axis 7, the -06 sketch row, the Rollout rows for .8, .8b and .11, and Amendments 2 and 3 are edited in place; the full text is in §Amendment 5.
>
> **Amendment 6 (2026-11-01): check 1's write path is built, and ships unarmed.** Check 1 stays read-only. It uploads its miss ids as an artifact, and a scheduled `flag` job in `tia-map-publish.yml` merges them into the published map's `untrusted` list. The job writes only when the operator sets `miss_flag` in `policies/tia-settings.json`; until then it warns. New slice PR-0053.8c arms it. The "On a confirmed miss" paragraph, R-ADR0053-06 and -07, their sketch rows, the Rollout rows for .8b, .8c and .11, and Amendment 2 are edited in place; the full text is in §Amendment 6. (arming moved to PR-0053.8d, 2026-11-05)
>
> **Amendment 7 (2026-11-03): checks 2 and 3 are built; their rulings are fixed.** `scripts/tia_retrace.py` and `tia-check-retrace.yml` land with PR-0053.9. A `reads_git` mismatch between the incremental and full map is red in both directions. Check 2 compares only at the published map's own commit, and skips a map that is itself a full trace. Check 3's `routed` exception applies to every case, and its git-state case is dropped. Axis 7 and the R-ADR0053-06 text are edited in place; the full text is in §Amendment 7. Amendment 19 (built, slice PR-0053.c2-retry, draft PR #7850) adds one serial retrace of a module partial in the full map only, at most 3 per run, which skips the `reads_git` comparison for that module only.
>
> **Amendment 8 (2026-11-04): the catch-all runs as four shards, not three.** Shard jobs are `catch-all shard (i/4)` and the aggregator expects 4 records. The 600 s test-step budget and the 14 min job limit are unchanged. Amendment 4's walk items 4 and 5, its N flip condition and its scaling note are edited in place; the full text is in §Amendment 8. (`lint.yml`: N = 5 since PR #6077, recorded by Amendment 14)
>
> **Amendment 9 (2026-11-05): a shard partitions the run list; the docs-only catch-all runs the pick, sharded and blocking.** The run list is the full module list, or on a PR under R-ADR0053-08 the selector's printed pick (no shard runs on an Amendment 10 or 11 skip; the Amendment 15 mixed-PR skip is withdrawn). A shard's list is a pure function of the sorted run list and i/N (and, since Amendment 14, the committed weights file). The shards are disjoint and their union equals the run list. `lint.yml` stays full-list only; a test pins it in a later step of PR-0053.10. A failing picked test fails the noop's required check, whatever `enforcement` says. Amendment 4's conditions (a), (b) and (d) and walk items 2, 5 and 10, R-ADR0053-01 and -08 with their sketch and standards rows, the `partition-not-total` definition and the PR-0053.10 Rollout row are edited in place. The full text is in §Amendment 9.
>
> **Amendment 10 (2026-11-05): a docs PR wholly under six low-risk folders skips the catch-all shards.** When every change in the PR's own diff is an add or modify under `docs/decisions/`, `docs/tasks/`, `docs/plans/`, `docs/research/`, `docs/transcripts/` or `.claude/memory-snapshot/`, the noop's pick job emits mode `skip`, no shard runs, and the required `catch-all (scripts/tests)` passes only if every shard is `skipped`. The pre-commit job stays blocking. R-ADR0053-08 with its sketch and standards rows, Amendment 9's run-list wording and the "Not covered" paragraph are edited in place. The full text is in §Amendment 10.
>
> **Amendment 11 (2026-11-05): the docs fast path also covers `docs/project/`, `docs/runbooks/` and the one file `docs/index.md`.** Operator ruling after PRs #5466 (a decision close-out that also edited `docs/project/roadmap.md`) and #5470 (a runbook edit). The skip rule, the aggregator and the pre-commit job are Amendment 10's, unchanged. `docs/adrs/`, `docs/specs/` and `docs/reference/` stay off. The full text is in §Amendment 11.
>
> **Amendment 12 (2026-11-06): a missing own file drops its map entry at selection; it no longer fails the whole map to FULL.** `bad-schema` used to fire when any mapped test module was deleted or renamed in the PR tree. The selector now drops that module's entry first, unless the drop would empty the map. Validators, rules and the six FULL reasons are unchanged. The full text is in §Amendment 12.
>
> **Amendment 13 (2026-11-07): a flagged map stays red on every publish run; check 3's probes ignore the flag; check 2's budget is 9000 s.** Operator rulings after nightly `tia-check-retrace.yml` run 42407600644 failed. While `miss_flag` is armed, a new `flag`-job step turns every scheduled `tia-map-publish.yml` run red, with one `tia-map-untrusted` line per id that `cleared_misses` does not name. Check 3 picks from a probe-local copy of the map with `untrusted` set to `[]`; production selection still goes FULL on a flagged map. Check 2's `TRACE_TIMEOUT` is 9000 s, with job `timeout-minutes: 175` (raised 2026-11-13 to 9600 s and 185, see the headroom decision (`../decisions/2026-11-13-tia-publish-trace-headroom.md`)). R-ADR0053-06 with its standards row and Amendment 6's unarmed/armed bullet are edited in place. The full text is in §Amendment 13.
>
> **Amendment 14 (2026-11-10): shards are filled by measured weight, and `lint.yml` keeps five.** `scripts/ci_shard_modules.py` fills shards greedily, heaviest module first, from the committed file of seconds per module `scripts/ci_shard_weights.json`; names break ties and an unknown module gets the median weight computed from the file at assignment time. Built (PR-0053.w4): `ci_shard_weights.py refresh` updates the file from `lint.yml` shadow rows. Built (PR-0053.w5, scheduled weekly in PR-0053.w6): `.github/workflows/ci-shard-weights-refresh.yml` runs `refresh --since` a rolling 3-day window weekly on Wednesday at 14:00 UTC and on `workflow_dispatch`, keys its branch `chore/ci-shard-weights-refresh-<12 hex of the weights file hash>`, and closes superseded refresh PRs but keeps their branches. `lint.yml` runs 5 shards (PR #6077's stopgap, recorded here). `CATCH_ALL_SHARDS = 5` in `scripts/ci_shard_modules.py` is built (PR-0053.w2); `lint.yml` still holds literal 5s, because a static matrix cannot read Python, and a test ties them to the constant. The docs path reads `DOCS_CATCH_ALL_SHARDS`, an alias of it by default (built, PR-0053.w3). The aggregator's existing 1.3 warning (advisory, never red) is kept. The passages listed under Axis 6 of §Amendment 14 are edited in place; measured figures in Amendments 8 to 11 are tagged, not rewritten. Build state: Axis 1, the weights file `scripts/ci_shard_weights.json`, its `compute` script and its shape test are built (PR-0053.w1). `CATCH_ALL_SHARDS` and its equality test `CatchAllShardCountSourceTests` in `scripts/tests/test_lint_catch_all_job_shape.py` are built (PR-0053.w2). `DOCS_CATCH_ALL_SHARDS`, its print flag, the alias-or-override test `DocsCatchAllShardsRuleTests` and the docs path at up to 5 shards are built (PR-0053.w3). The `refresh` entry point, the 10% threshold, the quiet-week skip and the 5xx retry are built (PR-0053.w4). The refresh workflow is built (PR-0053.w5) and runs weekly on Wednesday at 14:00 UTC and on dispatch (PR-0053.w6). The full text is in §Amendment 14.
>
> **Amendment 15 (2026-11-11): on a mixed PR the noop skips its catch-all shards, because `lint.yml` runs the full list.** A mixed PR changes docs and something outside `lint.yml`'s `paths-ignore`, so both workflows fire and both emit `catch-all (scripts/tests)`. When the PR's base is `main`, its own diff reads cleanly, is non-empty, has at most 200 rows and holds at least one add or modify row that certainly matches none of `lint.yml`'s three ignore globs, the noop's pick job emits mode `skip`. R, C, D and T rows never witness; any doubt keeps the pick. Built in PR-0053.mx. R-ADR0053-08 with its standards row, Amendment 9's run-list wording and the "Not covered" paragraph are edited in place. The full text is in §Amendment 15. *Amendment 16 changes the premise: once `pr_ci_enforcement` is on, the skip holds because `lint.yml`'s push-mode pick is a superset of the noop's pick, not because `lint.yml` runs the full list. PR-0053.pr-ci-scope-impl pins that superset.*

> **Amendment 15 is withdrawn (2026-12-01, ADR-0055 PR-0055.7).** After cutover `pr.yml` is the only PR gate and `lint-docs-noop.yml` is deleted, so no second workflow is left to defer to. `lint_runs_full_diff()`, its `no mixed skip (` lines, `scripts/tia_ci_pick.sh`'s `--profile docs` branch and the parity test of `lint.yml`'s `paths-ignore` are gone. R-ADR0053-08 and -09, their sketch and standards rows and `.claude/rules/test-impact-selection.md` are rewritten to the lint-only picker. Docs-only PRs keep their skip through `lint_classify` (`--profile lint`, Amendments 10, 11). A docs-only PR outside the allowlist runs the full lint profile. Decision log: `docs/decisions/2026-12-01-adr-0055-pr-0055-7-cutover.md`. The text below stays as the record.
>
> **Amendment 16 (2026-11-12): PR CI runs the pick behind its own switch; the scheduled canary runs FULL and is the miss detector.** Operator rulings 2026-11-08 to 2026-11-12. It reverses "CI's full run stays as the unscoped backstop" (TL;DR, Axes 11–12) and "`lint.yml` stays full-list only" (Amendment 9). The scheduled `main-canary` catch-all is the canary of record, at any cadence, with its own issue label. A red canary catch-all triggers a bisect over the merges since the previous canary run; a confirmed miss comments on the blamed PR and opens a `tia-miss` issue, and the operator decides whether to flag the map. A new key `pr_ci_enforcement` in `policies/tia-settings.json` switches `lint.yml` PR runs to a push-mode pick, sharded like the docs path; push to main and the canary stay FULL. PR-0053.pr-ci-scope-impl is built (2026-11-19); PR-0053.canary-bisect and PR-0053.pr-ci-enforce are still ruled, not built. The full text is in §Amendment 16. *Amendment 20 adds a required caller profile to `tia_ci_pick.sh`, defines `scoped`, and places the gate checks before the plan's selector only.*
>
> **Amendment 17 (2026-11-12): a directory listed only by the import system picks only the modules that looked up the added or deleted name.** Every module lists `.`, `scripts` and `scripts/tests`, so a file added or deleted directly in one of them picked every module. The recorder will tell import listings from code listings with a `.pth` hook in a throwaway venv, and record each module's import lookups. The map stays schema 2, with three additive keys. Without the keys the pick is unchanged. The Axis 3 table, R-ADR0053-03 and -04 with their sketch and standards rows, and the Rollout table are edited in place. Recorder built (PR-0053.listed-dir-recorder); pick rule built (PR-0053.listed-dir-select). The full text is in §Amendment 17.
> **Amendment 18 (2026-11-15): the recorder traces with two parallel worker processes.** Operator rulings 2026-11-13 to 2026-11-15 (15, one axis per turn). A trace worker is one OS process in its own detached worktree outside the checkout; the parent hands it modules from a shared heaviest-first queue and kills every worker on any failure. `TRACE_WORKERS = 2`. R-ADR0053-03's "alone" now means one module per traced process tree, not one at a time on the machine; it is edited in place with its standards row. Ruled, not yet built. Worktree isolation is unmeasured until the branch-only gate run. The full text is in §Amendment 18.
>
> **Amendment 19 (2026-11-17): check 2 retraces a module partial in the full map only once, serially, before it goes red.** Operator rulings 2026-11-17, after nightly check 2 runs went red on one-map partial flips with no coverage change. At most 3 modules per run, each traced alone by the traced commit's own `tia_map.py` in the plain checkout. Green only when the retrace is not partial and its four path sets equal the incremental entry's; `reads_git` is not compared for a retried module. Amendment 7 R1 and "Partial asymmetry", and Amendment 18's accepted residual, are edited in place. Built (slice PR-0053.c2-retry, draft PR #7850). The full text is in §Amendment 19.
>
> **Amendment 20 (2026-11-19): `scripts/tia_ci_pick.sh` takes a required caller profile, `docs` or `lint`, and `scoped` means the plan's mode was `subset`.** Operator rulings on gaps the build slice hit in Amendment 16. A missing or unknown profile exits 2. Only `docs` (shadow mode) reaches the two skip routes; `lint` (push mode, plus the own-gate, event and switch checks) never does, and `lint.yml`'s aggregator is red on mode `skip`. `lint.yml` keeps its shadow step's own pick, so criterion-2 evidence continues on full runs; the gate checks precede only the plan's selector. The shadow row moves to `tia-shadow-row/2` with required `scoped` and `full_reason`; `/1` rows read as unscoped. The own-gate paths grow to nine (fourth and fifth rounds), and the `lint` profile checks the event before the own-gate diff. Built in PR-0053.pr-ci-scope-impl (2026-11-19). The full text is in §Amendment 20.
>
> **Amendment 21 (2026-11-22): a failure that passed on a later attempt of the same `lint.yml` run is a flake, not a miss.** Operator rulings 2026-11-20. Harvest, not `decide`, applies the test, after a 6 h grace window (`FLAKE_GRACE_HOURS`). It needs positive evidence: the module is in that attempt's shadow-row `module_seconds` and not in its `failures`. A flake is never dropped: it prints a `tia-flake` line and goes to the flaky-test intake; check 1's red run stays. Check 1 and Axis 8 criterion 2 import one predicate, `tia_select.is_flake`. Only the operator turns a flake back into a miss, through `reclassified_misses` in `policies/tia-settings.json`. Class 70 `routed-widened` gains an arm on the predicate's guard lines. Axis 7 item 1, Axis 8 criterion 2 and Amendment 7's check-3 flake note are edited in place. Ruled, not built. The full text is in §Amendment 21.
>
> **Amendment 22 (2026-11-26): push to main no longer runs `lint.yml`; the canary runs up to 8 times a day; check 1 is switched off.** Operator rulings 2026-11-26 (record (`../decisions/2026-11-26-drop-main-push-runs.md`)). `lint.yml`, `backend.yml`, `frontend.yml` and `e2e-local-stack.yml` lose their push trigger. `main-canary` runs at 02:00 UTC plus up to 7 dispatched runs a day, each only when main moved, so the canary window is about 4 h 20 min, not about 24 h. Check 1 reads its main baseline from `lint.yml` push runs, so the operator disables `tia-check-pr-miss.yml` in GitHub before the trigger removal merges; the canary stays the miss detector of record. Amendment 15's push half closes. R-ADR0053-06 and -08 with their standards rows, and the cadence lines, are edited in place. The full text is in §Amendment 22.
>
> **Amendment 23 (2026-11-27): PR CI runs the pick; the three checks and the miss flag are retired.** Operator rulings 2026-11-26 and 2026-11-27 (record (`../decisions/2026-11-27-tia-activate.md`)). The operator commits `pr_ci_enforcement: true`. Axis 8's four criteria, Amendment 16 Axis 3's runner-seconds criterion and the 1/k sample question are waived. Checks 1, 2 and 3, the miss flag and the `flag` job are deleted. The scheduled `main-canary` catch-all and its bisect stay the miss detector of record. Nothing writes the map's `untrusted` list any more, so a confirmed miss no longer stops later PRs from skipping that module. The TL;DR, Axes 7 and 8, Amendment 16 Axis 3, R-ADR0053-05, -06, -07, -09 and -10 with their standards rows, the Class 70 un-gated note, the Rollout table and the Consequences are edited in place. The full text is in §Amendment 23.
>
> **Amendment 24 (2026-12-02): a memory-only PR runs a memory-narrow pick on one shard.** Operator ruling 2026-12-02 (record (`../decisions/2026-12-02-adr-0055-memory-narrow-selection.md`)). On a PR whose own diff is only adds and modifies under `.claude/memory-snapshot/`, the selector (`pick --narrow-paths <file>`) keeps only the modules its `L..HEAD` change rows trigger for the files the PR's own diff changed, by path or listed dir; the always-run set (partial, unmapped and own-file modules) is not added. A non-empty narrow pick runs on one shard; an empty one skips. FULL triggers and the switch are unchanged and win. Carve-out to R-ADR0053-04; R-ADR0053-05, -08 and -09 follow. **Status: built**; the rule text and standards rows carry it. The full text is in §Amendment 24.
>
> **Amendment 25 (2026-12-02): the canary dispatches its own bisect when a bot started it.** Architect ruling under operator delegation 2026-12-02 (record (`../decisions/2026-12-02-canary-bisect-self-dispatch.md`)). GitHub raises no `workflow_run` event for a run started with `GITHUB_TOKEN`, so none of the up to 7 dispatched canary runs a day (Amendment 22) was bisected. `main-canary.yml`'s `canary-status` job gains `actions: write` and a step that runs `tia-canary-bisect.yml` with `dry_run=false` for a bot-started run with a failed job. The bisect workflow does not change. R-ADR0053-10 and its standards row are edited in place. The full text is in §Amendment 25.
>
> On 2026-10-16 the operator explicitly ratified:
> - acceptance;
> - deferring the canonical rule block and the coding-standards rows to the build PRs;
> - moving the ADR-0049 supersession edits to the small-fix slice;
> - keeping the rule file off `scripts/tests/**`;
> - the ADR-0035 telemetry store (superseded for shadow by Amendment 2: artifact only);
> - an amendment to Axis 3: stat-only files trigger on any change.
>
> Rulings, evidence and hazards are in
> `docs/decisions/2026-10-15-adr-0053-test-impact-selection-walk.md` (`../decisions/2026-10-15-adr-0053-test-impact-selection-walk.md`)
> (the walk log). Terms: see "test impact selection" in
> the glossary (`../reference/glossary.md`).

> **Scope vs ADR-0049 and the 2026-06-02 docs decision.** This ADR **partially supersedes
> ADR-0049 (`ADR-0049-import-skip-coverage-gate.md`)**. The pytest switch is dropped; its
> time-budget rules stay. It also **amends
> `2026-06-02-lint-yml-docs-paths-ignore.md` (`../decisions/2026-06-02-lint-yml-docs-paths-ignore.md`)**:
> docs-only PRs now run the selected tests in CI. It **overrides row #1456's note**
> "decision-log only; no ADR" (walk Axis 0).

## TL;DR

Before the PR-ciaccel.B pause, the pre-push hook `unittest-discover` ran about 330 `scripts/tests`
modules on every push, taking about 11 minutes (both as of the 2026-10-16 walk). A 2026-10-21
measurement put the hook at 901.5 s or more (`docs/research/2026-10-21-pre-push-timing.md`), and
the suite has since grown: 399 modules in CI job 121515836149, 410 on `c81056519`.

This ADR makes a push run only the modules that the push can affect:

- **The map.** Each module is run once under `strace -f`, which records every repo file it opens,
  runs, stats or lists, and every repo path it looks for and does not find.
- **Building it.** CI rebuilds the map on each merge to main and publishes the latest copy.
- **Selecting.** A push runs the modules whose recorded files differ between the map's commit and
  `HEAD`. It also runs a derived always-run set.
- **Doubt means FULL.** Anything uncertain runs the full suite.
- **What CI runs** (Amendment 16, reversing "CI's full run stays as the unscoped backstop").
  The scheduled `main-canary` catch-all and push to main run the full list. Docs-only PRs run
  the selected subset; `lint.yml` PR runs do too, once the operator sets `pr_ci_enforcement`.

Three checks (the oracle) watched the selector during shadow mode. Amendment 23 retires them and
the automatic miss flag. The scheduled `main-canary` catch-all and its bisect find misses after
merge; a confirmed miss opens an issue and does not turn the selector off.

It rolled out in shadow mode first: every PR CI catch-all run still ran FULL and recorded what
the selector would have skipped (Amendment 2). The operator switches enforcement on. For PR CI
the operator ruled the switch on 2026-11-27 (Amendment 23); pre-push `enforcement` stays off.

## Context

**Cost.** One full wrapper run took 11 min 10 s for 23,215 tests (668.7 s of unittest time). No
load was recorded for that run. The load samples in the results file, 1.16–3.76, belong to strace
run 2 (walk evidence, measured 2026-10-14/15; raw file
`docs/reference/audits/2026-10-15-tia-prototype-1498/results.json` (`../reference/audits/2026-10-15-tia-prototype-1498/results.json`),
legend in its `README.md`). The same wrapper is CI's catch-all in `lint.yml`, inside the required
job's 27-minute ceiling.

**Why the operator chose impact selection.** The frontend half of row #1456 shipped lane-based
SKIP-or-FULL (`scripts/prepush_scope.py`, `policies/path-lanes.toml`). For the backend half the
operator rejected lane rules such as "backend-only pushes skip". They asked to run the tests
relevant to the code that changed (walk, prior ruling (c)).

**Why the map is recorded, not derived from the code.** These figures are
`[agent-reported, unverified]`. Delegated agents reported them during the walk; they are not in the
results file. The static-analysis census counted 321 modules at the time; the map has 330.

- 147 of 321 modules read non-Python repo files.
- 119 of 321 modules spawn child processes.
- In one strace sample, static analysis found 4 of the 448 files a module touched, and 19 of the
  4,120 files another touched.

Off-the-shelf tools do not fit. testmon, pytest-tia and picked are pytest-only; Codecov ATS needs
a SaaS service; import-graph tools miss runtime dependencies. Design references: Ekstazi,
rstest `--changed`, pytest-tia.

**What the prototype measured.** This is the prototype selector (V3), not the ratified design.
Results file, 2026-10-14/15:

| Measurement | Result |
|---|---|
| Recording cost | `strace -f` per module over 330 modules: 1547.9 s, against 677.5 s without strace (2.3x). Fork-heavy modules slowed up to 10x `[agent-reported, unverified]` |
| Untraceable modules | 1: `test_worktree_cwd_branch_create_block`. Its cause, a 2.0 s timing assertion, is `[agent-reported]` |
| Replay over 200 merged PRs, V3 | 35,371 of 135,500 module-seconds run, about 74% saved |
| Modules per PR, V3 | median 15 modules / 155 s |
| FULL, V3 | 3 of 200 PRs |
| Docs PRs, V3 (44 of the 200) | median 12 modules / 104 s |

**How the ratified design differs from V3**, and which way each difference moves the number:

| Difference | Direction for the ratified design |
|---|---|
| V3 forced FULL on a hand-kept 4-file floor that included `scripts/tests/_sandbox_utils.py`. Axis 4 derives the set instead, and `_sandbox_utils.py` selects only its importers. | **fewer** modules |
| V3 had no Axis 6 always-run set (modules with a skipped test or zero test bodies, about 20–25 before PR-0053.1). | **more** modules |
| V3 used a stat-only shortcut (add/delete only), which amended Axis 3 drops. Proxy: V2 (inferred to equal V3 minus the stat shortcut) against V3: median 18 against 15 modules (+20%), 36,798 against 35,371 ran-seconds (+4%) `[json; V2 ≈ ratified rule inferred]`. The 4 stat-sweep modules will be selected on nearly every push, about 8 s combined `[agent-reported]`. The decision was taken for safety; cost is secondary. | **more** modules |
| The replay predates Axis 3's not-found-path rule. The results file does not say whether the prototype recorded failed lookups. | **more** modules, or none |

The ratified design's own saving is not measured. The shadow phase measures it (Axis 8,
criterion 4).

**Safety.** Three seeded mutations: every newly failing module was selected, 0 misses. The
replay measures cost only, so it has no failures to miss. The safety case therefore rests on the
oracle and the shadow phase (Axes 7–8), not on the replay.

## Decision

### Axis 1 — Recording: `strace -f` per module

The recorder must see two things.
- **Child processes:** bash, git and static Go binaries such as conftest and tofu.
- **stat and exists calls.**

Only strace sees both.

Rejected:
- **Python audit hook (`sys.addaudithook`).** It does see in-process `open` (failed opens
  included), `os.listdir`, `os.scandir` and `glob`. But it misses stat and exists calls, which
  raise no audit event, and every non-Python child process.
- **Hybrid of the two:** two recorders, plus a "who spawns what" list that drifts.

**Flip condition.** ptrace availability on the CI host is UNCHECKED. Slice PR-0053.2 is a probe
for it.

### Axis 2 (as amended by Axis 5) — Changed set: `git diff L..HEAD`

L is the commit recorded in the latest published map. There is no merge-base lookup.

**Why this is sound.** A test whose recorded inputs are byte-identical at L and at HEAD behaves as
it did at L. A new, changed or unmapped test module is always selected. When L is ahead of the
push's base, the diff also contains main's newer changes, so more tests run and none are missed.

The same argument covers the incremental map build. It assumes a test reads the same files on
every run; check 2 (Axis 7) tests that assumption.

**FULL** when there are uncommitted or staged changes, or the pushed ref is not `HEAD`. This
reuses the guard in `scripts/prepush_scope.py`.

**Declined:** per-file checksums. The map is rebuilt at every merge, so checksums would be
over-engineering.

### Axis 3 — Trigger rules (amended 2026-10-16)

What triggers a module, by how the module touched the path:

| How the module touched the path | Triggers on |
|---|---|
| Opened or executed the file | any change |
| Only stat'd the file | any change: add, delete or modify, size and mode included |
| Listed the directory | add, delete or rename inside it (a rename is keyed as a delete of the old path plus an add of the new one, as `parse_changes` splits it). Amendment 17 (built): when only the import system listed it, an add or delete triggers only if the module looked up that name there |
| Looked for it and did not find it | the path being added |

**Why stat-only files trigger on any change** (amended 2026-10-16; the original ruling said add or
delete only). stat returns size and mode, and tests check them. A reviewer's grep found 37
`scripts/tests` modules referencing `st_size`, `st_mode`, `os.access` or `X_OK`
`[unverified per module]`. Cost proxy: V2 (inferred to equal V3 minus the stat shortcut) against V3: median 18 against 15 modules (+20%), 36,798 against 35,371 ran-seconds (+4%) `[json; V2 ≈ ratified rule inferred]`. The 4 stat-sweep modules will be selected on nearly every push, about 8 s combined `[agent-reported]`. The decision was taken for safety; cost is secondary.

Reads outside the repo (tool binaries, site-packages, `$HOME`) are not recorded. Axis 6, the FULL
trigger on `policies/tool-pins.yaml`, and CI cover them.

**Flips:**
- If the shadow run measures too much noise from not-found paths, for example the import system
  probing missing files.
- If an oracle miss traces back to a read outside the repo.

### Axis 4 — The always-run set and FULL triggers are DERIVED, never hand-kept

These force FULL:
- any file the wrapper or the selector itself reads (this yields `policies/tool-pins.yaml`);
- any file read by at least 50% of modules (today only `scripts/tests/__init__.py`).

A module that fails under strace but passes without it always runs. There is no hand-kept floor,
so `scripts/tests/_sandbox_utils.py` selects only its importers.

### Axis 5 — Build, store, find

- **Build.** A separate workflow, not a required check, runs on each merge to main. It re-traces
  the modules that merge selects, plus new modules. A full re-trace (Axis 7, check 2) verifies the
  incremental map.
- **Store.** One rolling map asset on a GitHub Release, fetched with `gh api` (graphify's
  `graph-latest` channel). The host is GitHub-hosted `ubuntu-24.04`.
- **Find.** `.claude/skills/start/scripts/start.py` deploys the map at session start, as it does
  the graphify graph. The push path reads only the local cached map. If it is absent, the push
  makes one fetch attempt, then runs FULL. An older cache is still sound; it just selects more
  tests.
- **Fail-safe FULL, with the reason printed**, on any of: no map; a download error; a bad schema;
  the recorded commit differs from the map's label. If L is not present locally, the push makes
  one fetch attempt, else runs FULL.
- **Declined:** a map per main commit — more storage and lookup logic, and an asset-count limit on
  Releases [unverified].

**Flip conditions:**
- If runner minutes are scarce, re-trace in batches every 2–4 hours instead of per merge.
- Per-commit maps if long-lived branches that lag far behind main become common.

**Flipped 2026-10-25 (PR-0053.4):** the Build cadence above ("runs on each merge to main") became a 2-hourly incremental batch plus a nightly full, under the first flip condition. Operator ruling; measured cost in `docs/decisions/2026-10-25-adr-0053-pr-0053-4-map-publish.md`.

### Axis 6 — When the map is valid on this machine

- **Interpreter.** FULL when the local interpreter's minor version differs from the
  `policies/tool-pins.yaml` pin. Today the wrapper only warns.
- **Always-run modules.** Every module that had at least one skipped test (class-level and
  module-level skips included), or that ran zero test bodies, in the recording run always runs.
  This set is derived from that run.
- **Tool versions** are not fingerprinted.
- **Size of the set.** About 20–25 modules, counted on `lint.yml` run 38858398966 (walk Axis 6).
  That count predates PR-0053.1, which repairs 2 of the 10 zero-body modules. The 10 matches the
  zero-test census on the catch-all's bare interpreter, which has no hypothesis. With hypothesis
  installed that census is 2 (both measured 2026-10-19 at `d32624f20`). Their run time is NOT
  measured.
- **Flip.** If those modules are slow, record a second map with the optional libraries
  installed.

### Axis 7 — Oracle: three checks; a confirmed miss disables the selector

*As amended by Amendment 23.* The three checks below and the automatic miss flag are retired;
their files are deleted. The scheduled `main-canary` catch-all and `tia-canary-bisect.yml` are
the miss detector of record (R-ADR0053-10). A confirmed miss opens a `tia-miss` issue and comments
on the blamed PR. It does not flag the map: nothing writes `untrusted` any more, so later PRs keep
skipping that module until a fix lands as a normal PR. The rest of this axis records the checks as
built.

1. **Check 1, per failing PR.** Its own workflow, triggered by `workflow_run` when `lint.yml` or
   `lint-docs-noop.yml` completes with failure. It is not a step in the required job, so the
   27-minute ladder and R-ADR0049-08 are untouched. It judges the PR run's own pick,
   read from that run's CI shadow row, against the modules that failed. The PR's touched files
   come from GitHub's PR files API, not from the row. It never runs PR code. It skips, and never
   reports a miss, when the PR touches the selector's own paths, when the pick carries a note
   that push mode turns into FULL (`self-read`, `widely-read`, `ignored-path`), or when the PR
   head moved since the judged run (Amendment 5). Modules that also fail on main do not
   count. A `routed` failure (Amendment 3: an unpicked `reads_git` module none of whose recorded
   paths the diff triggers) is printed, is not a miss and does not flag the map. A miss whose
   module passed on a later attempt of the same `lint.yml` run is a `flake` at harvest
   (Amendment 21): it keeps check 1's red run, prints `tia-flake` and does not flag the map.
2. **Check 2, weekly** (daily and on demand during shadow, Axis 8). A full re-trace compared
   against the incremental map, traced at exactly the published map's commit. Every difference is
   signal, a `reads_git` flag mismatch included (Amendment 7).
3. **Check 3, weekly** (daily and on demand during shadow). The break-the-input probe. Cases:
   - a deleted file;
   - a script run only as a child process;
   - a file a test expects to be absent, added;
   - a mode change (`chmod -x` on a script a test checks);
   - the three proven mutations.

   The git-state case was dropped (Amendment 7: it could not break any module when measured).
   Every newly failing module must be selected. One exception (Amendments 3 and 7), applied to
   every case: a newly failing `reads_git` module whose recorded paths the case does not trigger
   is printed as `routed`, and the run does not fail on it.

**On a confirmed miss.** Check 1 prints one `::error title=tia-miss::` line per module and its
run goes red. Check 1 itself does not change the map (Amendment 5). The flag happens in the scheduled
`flag` job of the publish workflow, and only once the operator sets `miss_flag` (Amendment 6). Then
the miss flags the published map untrusted, and every push runs FULL until a fix lands and the flag
is cleared. Unset `miss_flag` to go back to alarm-only if false alarms make it trip too often.
(Amendment 23: the `flag` job is deleted and `miss_flag` is read and ignored; this paragraph is
history.)

**Recorded gap.** Check 1 fires only on red PRs. Green PRs are covered only by checks 2 and 3.
(Amendment 23: with all three checks gone, only the canary catch-all sees a miss, and only when it
is red.)

### Axis 8 — Shadow first, then the operator switches enforcement on

*As amended by Amendment 23.* The operator waived the four criteria below on 2026-11-27 and ruled
the PR CI switch (`pr_ci_enforcement`) on. No audit gates a switch any more; the operator's commit
does. Criterion 3 has no subject: checks 2 and 3 are deleted. The shadow step and its row upload
stay, because the shard-weights refresh and the canary bisect read the rows. The criteria are kept
below as the record of what was waived.

*As amended by Amendment 2.* In shadow mode a step in the PR CI `catch-all (scripts/tests)` job
runs after the full run. It computes the pick and checks it against the run's real failures. It
never fails the job. Pre-push carries no shadow step.

A **sample** is one `lint.yml` run, first `run_attempt` only; each new head commit is a new
sample. A row's outcome is `ran`, `full:<reason>` (missing, download-error, bad-schema,
label-mismatch, untrusted, selector-error; no pick) or `excluded:<reason>` (timeout, no-summary,
no-run, unparsed). A `ran` row also counts its `routed` modules (Amendment 3): a failing
`reads_git` module outside the pick none of whose recorded paths the diff triggers. To switch enforcement
on, all four must hold:

1. at least 3 days in shadow, counted from the first `ran` row;
2. at least 10 `ran` rows that had a failing module, with zero misses. `full:<reason>` and
   `excluded:<reason>` rows do not count. Seeded probe failures count. A failure that passed on a
   later attempt of the same run is a `flake`, not a miss, by the predicate check 1 imports
   (`tia_select.is_flake`, Amendment 21); the audit prints each flake beside the misses, and an id
   in `reclassified_misses` counts as a miss. Any other flaky failure still counts as a miss.
   A `routed` failure is not a miss (Amendment 3); any other unpicked failure is, a
   `reads_git` module whose recorded path the diff triggers included. The audit lists the modules
   behind each miss, prints the number of distinct failing-module sets beside the raw count, and
   prints the `routed` count beside the miss count;
3. checks 2 and 3 run daily and on `workflow_dispatch` during shadow, with at least one green run
   of each, read from those workflows' own run history;
4. the median estimated push saving is at least 300 s, with the always-run set counted
   [judgement value, not measured; basis: the paused hook took at least 901.5 s]. The estimate is
   the time-weighted skip fraction from CI rows multiplied by one local FULL timing on the dev box,
   taken when PR-0053.7 merges. CI seconds are reported beside it. A `full:<reason>` row counts as
   zero saving.

The audit refuses to pass when `full:<reason>` and `excluded:<reason>` red runs together exceed
20% of all red catch-all runs, meaning `lint.yml` PR runs whose `catch-all (scripts/tests)` job
failed [judgement value, not measured; basis: 1 of 15 red catch-all runs, 2026-10-19 to 10-26,
same denominator; those 15 came from 41 failed `lint.yml` runs, context only]. Full rows count
here so a selector that crashes on exactly the diffs it would miss cannot drain the evidence
silently.
It also fails loudly when a run it needs is past artifact retention; it never counts fewer.

**Not covered.** `lint.yml` never runs on a docs-only or memory-only diff. Since Amendment 9 the
docs noop runs the selector's pick on them (memory-only PRs match its `**/*.md` trigger; PR #5431
ran the pick and its shards) and writes a shadow row, but its `unpicked` set is empty, so it can
show no miss. A PR wholly under the Amendment 10 and 11 paths runs no `scripts/tests` module. Only
checks 2 and 3 test the selector on these PRs. On a mixed PR the noop skips its shards (Amendment
15, built in PR-0053.mx) and `lint.yml`'s full-list catch-all and shadow row are the only ones. Agreement between shadow and check 1 is
consistency, not independent confirmation: both run the same selector logic. Criterion 3 is the
independent check. The audit does no run-by-run cross-check between shadow and check 1.

**Who switches it on.** The operator, in a commit to one committed setting; never a sub-agent.

**Telemetry** (Amendment 2, replacing the 2026-10-16 ADR-0035 store ruling). Each run uploads its
row as a workflow artifact. Nothing writes to the ADR-0035 store. At switch-on the audit reads the
artifacts through the API, and the exact rows it used are copied into PR-0053.11's decision record.

### Axis 9 — Docs-only PRs run the selected subset in CI

`lint-docs-noop.yml` also runs the selector's pick. A missing or untrusted map means FULL. This
closes the `--no-verify` hole for docs, at about 25 runner-minutes a day [inferred: 44 of 200
replayed PRs × 104 s median, scaled to about 60 merges a day].

### Axis 10 — ADR-0049: drop the pytest switch, keep the budget rules

- **Withdrawn:** R-ADR0049-01's pytest half and R-ADR0049-06.
- **The small fix instead:** wrap ADR-0049's 7 bare-function tests in `TestCase`, plus a loader
  test that fails when any catch-all module yields 0 tests. That is the zero-test floor ADR-0049
  itself deferred.
- **Kept:** R-ADR0049-07 and -08.
- **The wrapper** stays one runner. It gains an optional explicit module list (PR-0053.5, or PR-ciaccel.D if that lands first: Amendment 4) and one check (Amendment 1): a run that prints no `Ran N tests in` summary line fails. All selection logic lives in the selector.
- **Row #1498:** this discharges its "ADR-0049 amendment" ruling.

### Axes 11–12 — The canary runs the full list (amended by Amendment 16); the frontend stays lane-based

*As amended by Amendment 16.* The scheduled `main-canary` catch-all is the unscoped backstop and
the miss detector of record. Push to main no longer runs `lint.yml` (Amendment 22). `lint.yml` PR runs
may run the pick (`pr_ci_enforcement`). The backend selector does not read
`policies/path-lanes.toml`. Converging the two is task row #1563.

## Coding rules introduced

R-ADR0053-01 to -10 are canonical. -01 and -02 landed with
PR-0053.1, -03 with PR-0053.3 (amended in PR-0053.4 for map schema 2 and the publishable-path
filter), -07 with PR-0053.4 (stack `claude`, in `coding-standards-claude.md`), -04 and -05
with PR-0053.5, -06 with PR-0053.8 (alarm-only, Amendment 5), -08 with PR-0053.10 (Amendment 9), -09 with PR-0053.pr-ci-scope-impl (Amendments 16, 20), and -10 with PR-0053.canary-bisect. This block is what
`scripts/check_adr_standards_sync.py` reads.

```yaml
- id: R-ADR0053-01
  summary: "The `scripts/tests` catch-all runs `python3 -m unittest` on the bare interpreter, at the minor pinned in `policies/tool-pins.yaml`. When that minor is not installed, the wrapper keeps its existing fallback to `python3` and its warning. `scripts/run_pre_push_unittest_discover.sh` is the single source of truth for the CI catch-all and the pre-push hook. It has no second runner, no runner fallback and no selection logic. Its exit status is unittest's, except that a run that prints no `Ran N tests in` summary line never exits 0 (R-ADR0053-02; Amendment 1). That check reads the run's output and runs nothing, so it is not a second runner. This replaces the runner half of R-ADR0049-01. A deterministic total partition is not selection (Amendment 4): CI may run the catch-all as N shards when (a) each shard's list is a pure function of the sorted run list (the full module list, or the R-ADR0053-08 pick; Amendment 9), i/N and the committed weights file (Amendment 14), computed by a helper outside the wrapper and passed as explicit module names; (b) a test proves the shards disjoint and their union equal to the run list, for several N and for both a full and a proper-subset run list; (c) the full-list readers (`scripts/tests/_catch_all_modules.py` and its users) ignore any shard input, proven by a test that sets one; and (d) the aggregator is default-deny on every shard's result and on the count N. PR-0053.5 built the wrapper's side of the explicit list. The wrapper checks each name against its own full list. An unknown or repeated name exits non-zero before any test runs. A narrowed run prints `catch-all: running N of M modules` on stderr. `scripts/tests/_catch_all_modules.catch_all_modules()` passes no names, so it always reads the full list. Class 70 `Test-impact-selection-safety-removed` sub-shape `runner-dispatched` fires when a change adds more non-comment wrapper lines that call `-m unittest` or `pytest` than it removes. Residual (CLAUDE.md §6.3): a second runner spelled another way, or selection logic added to the wrapper, fires nothing. Sub-shape `partition-not-total` is armed (PR-ciaccel.D): it fires when the shard helper, the aggregator or one of their three tests is deleted or renamed. A helper that drops or repeats a module without a deletion fires nothing. Amendment 9 widens the sub-shape's definition to the run list and adds two arms: it also fires when `scripts/tests/test_lint_catch_all_full_list_only.py` or `scripts/tests/test_lint_docs_noop_catch_all.py` is deleted or renamed, and on an added line in a `.github/workflows/*.yml` other than `lint-docs-noop.yml` that carries `ci_shard_modules.py` with `--modules-file`, or `--expected-modules-file`, or `--needs-job`. `shard-record --modules-file` and comment lines do not fire."
  severity: high
  stack: ops
  enforcement:
    agent: infra-specialist
  standards_file: coding-standards-ops.md
- id: R-ADR0053-02
  summary: "Every module the catch-all runs yields at least one test under unittest, and no module ends the run unseen. A skipped test counts. A module that yields 0 tests, fails to import, raises on load or exits at import does not. Two checks enforce this. `scripts/tests/test_catch_all_zero_test_floor.py` asks the real wrapper for its module list, loads each module and names every offender. The wrapper fails a run that exits 0 without unittest's `Ran N tests in` summary line, which is what a module that calls `sys.exit` or `os._exit` at import produces: the process ends before any test runs, the floor test included (Amendment 1). A wrapper test pins that check. The wrapper cannot name the module. The floor test names it when it loads modules in a child interpreter: run alone under pytest, or as a script. Run in-process it catches `sys.exit` but not `os._exit`. Residual: the check passes on any line that matches, so an exit 0 still passes if a summary-shaped line came first, printed by a module itself or by a nested unittest run that shares the output. Class 70 `Test-impact-selection-safety-removed` sub-shape `zero-test-floor-removed` fires when the floor test or `scripts/tests/test_catch_all_modules_import_alone.py` is deleted or renamed, or when the wrapper line that greps for the summary is removed. Residual (CLAUDE.md §6.3): weakening the floor test's body, or deleting the wrapper test that pins the summary check, fires nothing."
  severity: high
  stack: ops
  enforcement:
    agent: infra-specialist
  standards_file: coding-standards-ops.md
- id: R-ADR0053-03
  summary: "The map is recorded by `scripts/tia_map.py`, which runs each catch-all module in its own traced process tree under `strace -f` from a clean tree (one module per tree; trees may run side by side, Amendment 18), with a fresh out-of-repo bytecode cache. `scripts/tia_trace.py` parses the trace into four repo-relative path sets: opened or executed, stat'd, listed directories and not-found. A path sits in one of opened, stat'd or listed (listed beats opened beats stat'd); a not-found path may also appear elsewhere. The repo root is recorded as `.`. The recorder drops an open that has `O_WRONLY` or `O_TRUNC` and an open that failed with `O_CREAT`; any other successful open (`O_RDWR`, and `O_RDWR` or `O_RDONLY` combined with `O_CREAT`, included) is recorded as opened. A failed check that proves the path exists is recorded as stat'd: a stat-class call or an `execve` that failed with `EACCES` or `EPERM`, and an open that failed with `EEXIST`, `EACCES` or `EPERM`, including a write-only, `O_CREAT` or `O_TRUNC` open, whose failure is read before the output-only drop. `ENOENT` and `ENOTDIR` stay not-found. A successful open also records its resolved `-y` path when that is inside the repo: a repo file reached through an out-of-repo symlink, or, for an in-repo symlink, both the link and its target. It drops `__pycache__` paths, `.git` and everything under it, and every path outside the repo. From not-found paths it also drops a git object name and a `file:` clone-URL lookup, neither of which is ever a repo path. It keeps an opened or stat'd path only when git tracks the file, or the directory holds a tracked file; it keeps a listed or not-found path only when git does not ignore it; and it drops every path under a nested worktree. The CLI refuses (exit 2) a root that holds a nested worktree. It tracks each process's working directory, and a thread's `execve` is attributed to its leader. These count as `unresolved`: a line that names a tracked syscall but cannot be read, an unfinished call that another call displaced or that never resumed, a resumed line with no start or a mismatched one, an `AT_FDCWD` annotation that disagrees with the tracked working directory (the annotation is then adopted; a mismatch the trace proves is the same directory, the working directory's own deleted path or a path reached through a symlink the trace itself created, is not counted), and a relative path it cannot resolve. The map (JSON, `.cache/tia/map.json`) carries `schema_version` 2, the `commit`, the interpreter minor, `full_at` (the commit of the last full trace) and `untrusted` (the sorted, de-duplicated ids of uncleared misses), and the CLI refuses to record (exit 2) unless that minor equals the `policies/tool-pins.yaml` pin, `timeout` and `strace` are on PATH and a trivial ptrace probe works. Each run gets its own process group, which is killed on every exit, SIGTERM and SIGHUP to the recorder included (they are turned into an exit so the kill runs), and a git-scrubbed environment. A traced run is bounded at 900 s (Python backstop 1020 s) and the untraced re-run at 600 s (backstop 720 s). The map is written atomically, from a synced temp file, with the mode the umask allows, and the recorder warns if the tree is dirty after the run. Each module entry also records its run outcome: `traced_rc`, `tests_run`, `skipped`, `untraced_rc`, `timed_out`, `unresolved`, `execve_ok`, `execve_failed` and `reads_git`. `reads_git` is true when a successful open, stat-class, exec or getdents call touched the real repo's git data: the paths `git rev-parse --git-dir` and `--git-common-dir` give (a worktree keeps both outside the checkout), or a `<repo>/.git` directory. Git reads its own database, not the code file, so a test that runs `git ls-files`, `git show`, `git grep` or `git log` leaves no dependency in the four path sets. A sandbox repo a test makes under `/tmp` is not those paths and does not set the flag. A `reads_git` module is not partial and is not always run (Amendment 3). Its path sets are a floor, not a full record: the selector picks it only when the diff triggers one of its recorded paths, on pre-push and on docs-only PRs alike, and what it reads through git is covered by the full CI run on code PRs and by the nightly `main-canary` catch-all alone on docs-only PRs. An unpicked failure of such a module with no recorded path triggered is `routed`, not a miss (Axes 7 and 8). A module is **partial** when it timed out, has any unresolved path, exited non-zero under trace, has `tests_run` null or 0 (a failed import is a trace of the import, not of the tests), or skipped any test (a skipped test never ran the code it covers, so Axis 6 always runs the module). The selector must always run partial modules (PR-0053.5). The completeness gate (`tia_map.py check`) fails unless the schema is valid (`reads_git` a bool), every module `scripts/tests/_catch_all_modules.py` lists from the real wrapper is in the map, no extra module is, and each module's own file is in its opened or stat'd set, unless the entry is partial. Amendment 17 (recorder built in PR-0053.listed-dir-recorder; pick rule built in PR-0053.listed-dir-select): each rebuild traces every module through a throwaway venv (`--system-site-packages`) whose `.pth` hook wraps the import path finder. The generated `.pth` embeds a fresh per-rebuild log directory (`mkdtemp`, outside the repo; the venv is outside the repo too), so the hook survives `-I` with an empty environment. The reader accepts only logs whose pid and start time belong to that module's own strace process tree. The hook (`scripts/tia_import_hook.py`, copied into the venv and loaded by the `.pth`) wraps `listdir` and `scandir` on both `os` and `posix`. It classifies each call by the IMMEDIATE caller frame, import-side only when that frame's file starts with `<frozen importlib`: module top-level code runs under importlib frames, so an any-frame-on-the-stack test is wrong. It resolves fd arguments via `/proc/self/fd` and logs each import-side listing as (native thread id, directory) and each lookup as (in-repo path entry, last dotted name component), misses included. A strace listing is one `getdents64` run (consecutive calls by one thread on one fd, ending at the 0 return). A (thread, dir) is import-only when the hook logged exactly as many import listings of it as strace shows runs, no code listing, and at least one run (`scripts/tia_listed.py`). Any torn or unparseable log line marks the whole module unmatched: a non-partial entry then gets `import_only: []` and `lookups: {}` (the pre-Amendment 17 rule, both keys present), a partial entry neither. Any other listing, and an fd-only listing that `/proc/self/fd` cannot resolve, is a code listing. The map stays `schema_version` 2 with additive keys: map-level `import_suffixes`, and per module `import_only` (the dirs proven import-only; absent means every listing counts) and `lookups` (dir to sorted looked-up names, only for `import_only` dirs). Wrong types, or `lookups` keys not in `import_only`, make the selector treat the entry as absent (the pre-Amendment 17 rule); `check` asserts these cases. `_why_full` forces a full rebuild (reason `base-lacks-import-suffixes`, checked after the interpreter-mismatch reason) when the base map lacks `import_suffixes`. When the map has `import_suffixes`, `tia_map.py check` fails a non-partial entry that lacks either key. It also validates the new keys' types, that `lookups` keys equal `import_only`, `import_suffixes` (non-empty; each starts with '.', length 2 or more, no '/' or NUL) and lookup names (non-empty; no '.', '/' or Unicode Cc, Cs, Zl, Zp character). Hook health (operator ruling R-S1, 2026-11-12) runs in the recorder after tracing and before `check` and the map write, not in `check`, which is pure over the map and holds no log evidence: the rebuild fails when a non-partial module has zero hook-logged import listings of `.` (every module lists `.`) or a hook log write failed (a `.failed` marker from any process in the module's strace tree, or no header log from the module's root venv-python process; a child without a header is not a failed write). Class 70 `Test-impact-selection-safety-removed` gates part of this rule. Sub-shape `trigger-narrowed` fires when a row of the `scripts/tia_trace.py` syscall table is removed, or a `scripts/tia_map.py` line that tests a path set (`isdisjoint(entry[...])`) is removed. On the PR-0053.listed-dir-select PR it fires once (strict-shape commit body plus a decision-log entry); the full extension list is in ADR-0053 Amendment 17 Axis 5. Sub-shape `always-run-hand-kept` fires when the `def _is_partial` line is removed, and `untrusted-map-accepted` when the `def carry_untrusted` line is. Residual (CLAUDE.md §6.3): widening the scope past the repo, narrowing the partial rule's body, removing a gate check, dropping the `reads_git` flag or its detection, dropping `untrusted` or `full_at` from the map, or loosening the publishable-path filter fires nothing. Nor does removing the venv or the `.pth` hook: with no hook log every listing counts as code, so the pick falls back to the pre-Amendment 17 rule, and the key-presence check alone does not catch a silent hook failure, which yields valid but empty keys; the recorder's hook-health assertion fails the rebuild on that case and writes no map (reproduced in PR-0053.listed-dir-recorder: a removed `.pth` failed a rebuild, tests `TestHookHealth` in `scripts/tests/test_tia_record.py`) (Amendment 17)."
  severity: high
  stack: ops
  enforcement:
    agent: infra-specialist
  standards_file: coding-standards-ops.md
- id: R-ADR0053-04
  summary: "`scripts/tia_select.py` `select()` picks the catch-all modules a change runs, from the published map and `git diff L..HEAD`, where L is the map's commit. It does no I/O: the caller passes the map, the changes, the current module list and the self-read set. It returns a `Selection`: the sorted pick and the FULL triggers that fired. A module is picked when one of four things holds. The diff triggers one of its recorded paths under the Axis 3 table (`tia_map.change_driven_modules`). Under Amendment 17 (built in PR-0053.listed-dir-select), an add or delete directly in a listed dir d does not trigger m when d is in m's `import_only` and m's `lookups[d]` lacks the change's import key. The import key is the first path component below d: a directory gives its name (regular or namespace package), a file gives its name minus one suffix from the union of the map's `import_suffixes` and the selector's own `importlib.machinery.all_suffixes()`, and a file with no import suffix matches no lookup. Readers use `.get()`, so a map without the keys picks as before. A delete stays covered by `opened`. `select()` and `is_routed` narrow (`tia_select.triggered_modules` passes `narrow_listed=True` to `change_driven_modules`); `affected_modules` (the re-trace set) and `update`'s wide-change count pass `narrow_listed=False` and stay broad, as do created or removed `change.dirs`. The shadow row carries the dirs whose narrowing dropped a module from the final pick as `narrowed_dirs` (shadow stderr `listed-narrowed:<dir>`); it is neither a pick-note nor a push FULL reason. It is absent from the map. Its own file was added or modified. Its entry is partial (`tia_map._is_partial`): that is the Axis 6 always-run set. Exception (Amendment 24): on a memory-only PR, whose own diff is only status `A` or `M` rows under `.claude/memory-snapshot/` (`memory_only_diff` in `scripts/tia_ci_pick.sh`), the pick is the memory-narrow pick, limited to the files the PR's own diff (merge-base to HEAD) changed. The pick script writes those paths to a file and passes `tia_select.py pick --narrow-paths <file>`. The selector computes its change rows on `L..HEAD` as in default mode; the pure `select()` takes a keyword `narrow_paths`, and when it is set the pick is `triggered_modules` over only the `L..HEAD` rows whose path is in that set, under the Axis 3 table and the Amendment 17 listed-dir rule. The pick script never filters the printed pick (R-ADR0053-08). The always-run set is not added: partial modules, unmapped modules and modules whose own file changed. The FULL triggers (`self-read`, `widely-read`, every `PUSH_FULL_REASONS` guard) and `_ignore_reason` read the same `L..HEAD` rows, unchanged, and win; so the narrow-mode `full_triggers` equal the default-mode `full_triggers` by construction. An unreadable narrow-paths file is a selector error: `full:selector-error`, exit 0. In narrow mode every path in the file must match an `L..HEAD` change row, else `full:selector-error`: a path-format mismatch between the picker and the selector would otherwise empty the pick into a green skip. The pick script's own-gate and `pr_ci_enforcement` checks run first: switch off is FULL. Residual (CLAUDE.md §6.3): a partial module whose untraced or skipped path reads `.claude/memory-snapshot/` content is not picked; the scheduled `main-canary` catch-all (R-ADR0053-10) is the only detector, within its window of about 4 h 20 min (Amendment 22). A `reads_git` module is picked only by these same rules; the flag alone picks nothing, and partial wins (Amendment 3). `is_routed` is the one predicate for a `routed` failure; callers import it and never re-derive it. The always-run set and the FULL triggers are derived on every run, never hand-kept. Two FULL triggers come from the diff. `self-read`: a changed path is in the selector's self-read set. `widely-read`: a changed path is in the `opened` or `stat` set of at least 50% of the map's modules; `listed` and `not_found` do not count. `derive_self_read` builds the self-read set from three sources: the in-repo files of every module in `sys.modules`; the in-repo files the selector opens while its `sys.addaudithook` recorder is on; and the in-repo paths in a spawned child's argv, plus the repo path literals in that child script's text. Residual: a child read not spelled as a literal in the script is invisible. `scripts/tests/_sandbox_utils.py` and `.claude/scripts/git_env_keep.py` reach the selector through `scripts/tests/_catch_all_modules.py`, so they are self-read: a change to either forces FULL in push mode and a pick-note in shadow (R-ADR0053-05). This clarifies Axis 4: in the map, `_sandbox_utils.py` selects only its importers, but a push that changes it runs FULL. Class 70 `Test-impact-selection-safety-removed` sub-shape `always-run-hand-kept` fires when a selector line naming `_is_partial`, `WIDELY_READ_FRACTION` or `widely_read_paths` is removed, or the `def _is_partial` line of `scripts/tia_map.py` is. Sub-shape `trigger-narrowed` fires when a `tia_map.py` line that tests a path set (`isdisjoint(entry[...])`) or a row of the `scripts/tia_trace.py` syscall table is removed. On the PR-0053.listed-dir-select PR `trigger-narrowed` fires once (strict-shape commit body plus a decision-log entry); that PR extends it; the full extension list is in ADR-0053 Amendment 17 Axis 5. Sub-shape `routed-widened` fires when a selector line reading `[\"reads_git\"]` or the `class IsRoutedTest` line is removed, or `scripts/tests/test_tia_select.py` is deleted or renamed. Residual (CLAUDE.md §6.3): narrowing the self-read derivation (`derive_self_read` or its three sources) fires no arm. Nor does a hand-kept list added beside the derived set, a dropped absent-from-map or own-file rule, or a hollowed body under a surviving `def`."
  severity: high
  stack: ops
  enforcement:
    agent: infra-specialist
  standards_file: coding-standards-ops.md
- id: R-ADR0053-05
  summary: "The selector fails to FULL, never to a subset, and prints the reason. `scripts/tia_select.py pick` prints the sorted pick or exactly one `full:<reason>` line, and exits 0 either way; any internal error is `full:selector-error`. Shadow mode (`--mode shadow`, the PR CI step of Amendment 2) has six reasons: `missing`, `download-error`, `bad-schema`, `label-mismatch`, `untrusted` and `selector-error`. The CI shell around `scripts/tia_fetch_map.sh` emits `download-error`; the CLI never does. A stale map is not a reason, because an older map only selects more, with one exception: in narrow mode (R-ADR0053-04, Amendment 24) a test module added on main after L is unmapped, and the narrow pick drops it. The `main-canary` catch-all (R-ADR0053-10) is the only detector. In shadow, the `self-read`, `widely-read` and `ignored-path` triggers do not replace the pick. Each prints a `pick-note:<kind>:<path>` line on stderr and the pick is still printed, so a PR that edits the selector still counts its misses (Amendment 2 edge table). Push mode (`--mode push`) adds eight reasons to the six: `dirty` (staged or unstaged changes); `not-head` (the pushed ref is not `HEAD`); `base-absent` (the map's commit is still missing after one fetch attempt); `not-ancestor` (the map's commit is not an ancestor of `HEAD`); `interpreter` (the minor the wrapper would run differs from the map's; the selector's own minor is never used); `self-read`; `widely-read`; and `ignored-path` (a `.gitignore` changed, or an added path matches the ignore rules, so the recorder may have dropped it: `tia_map._ignore_reason`). When several diff triggers fire, the first prints and the rest go to stderr as `full-also:` lines. The `untrusted` reason stays but is dormant since Amendment 23: once the `flag` job is deleted nothing writes the map's `untrusted` list, so the reason fires only on an id already in that list and not named by `cleared_misses`. Class 70 `Test-impact-selection-safety-removed` sub-shape `fail-to-full-narrowed` fires when `scripts/tests/test_tia_select_cli.py` is deleted or renamed, or when a selector line is removed that names a `full:` output, `SHADOW_FULL_REASONS` or `PUSH_FULL_REASONS`, or lists one of the fourteen reason strings in those tuples, or when a selector line quoting one of the fourteen reason strings, or naming `KIND_SELF_READ`, `KIND_WIDELY_READ`, `_ignore_reason`, `full_triggers` or the recorder's incomplete flag, is removed. Sub-shape `untrusted-map-accepted` fires when a selector line naming `untrusted` is removed. Residual (CLAUDE.md §6.3): a guard whose condition is weakened while its reason string stays fires nothing."
  severity: high
  stack: ops
  enforcement:
    agent: infra-specialist
  standards_file: coding-standards-ops.md
- id: R-ADR0053-06
  summary: "Checks 1, 2 and 3 and the automatic miss flag are retired (Amendment 23; check 1 was already switched off by Amendment 22). A later commit of the same plan deletes their files: check 1 (`.github/workflows/tia-check-pr-miss.yml` and the `decide` and `harvest` code in `scripts/tia_check.py`), checks 2 and 3 (`.github/workflows/tia-check-retrace.yml` and `scripts/tia_retrace.py`), and the miss flag (`tia_map.py flag` and the `flag` job of `tia-map-publish.yml`, with its `tia-map-untrusted` alarm step). The scheduled `main-canary` catch-all and its bisect are the only miss detector (R-ADR0053-10). A green or absent PR run is not evidence of no misses (CLAUDE.md §6.4). Kept: the CI shadow step and its row upload in `lint.yml` (`scripts/tia_shadow.py`), because the shard-weights refresh and the bisect read the rows; every `scripts/tia_check.py` symbol a kept file reads (`_MODULE_RE`, `_MISS_ID_RE` and `_miss_reason` in `scripts/tia_bisect.py`, `_PUSH_FULL_KINDS` in `scripts/tests/test_tia_select.py`, `row_skip_reason` in `scripts/tests/test_tia_shadow_mutants.py`); `cleared_misses`, which the bisect reads; and `.github/workflows/tia-ptrace-probe.yml`. Code reads a `miss_flag` key in `policies/tia-settings.json` and ignores it, so no agent has to edit that file (R-ADR0053-07). Nothing writes the map's `untrusted` list any more. `carry_untrusted` and the selector's `untrusted` FULL route stay, dormant: a miss the bisect confirms does not stop later PRs from skipping that module, and the fix lands as a normal PR. A `routed` failure (an unpicked `reads_git` module with no recorded path triggered) is not a miss (R-ADR0053-04). A shadow row's `scoped` is true iff the plan's mode was `subset`. The row schema is `tia-shadow-row/2` with required `scoped` (a bool) and `full_reason` (a token or null); readers take a `/1` row as `scoped: false` (Amendments 16, 20). Class 70 `Test-impact-selection-safety-removed` sub-shape `oracle-removed` watches `.github/workflows/tia-canary-bisect.yml`, `scripts/tia_bisect.py` and `.github/workflows/main-canary.yml`: it fires when one is deleted or renamed, and on a net removal of non-comment lines carrying `main-canary-catch-all-failure` in `main-canary.yml` (R-ADR0053-10). It also watches the retired check files until they are deleted; the commit that deletes them carries `# Test-impact-selection-safety-removed: oracle-removed: <reason>` citing Amendment 23. Sub-shape `routed-widened` is armed (R-ADR0053-04). Residual (CLAUDE.md §6.3): a hollowed bisect body, or a weakened miss rule in the bisect, under a surviving file fires nothing."
  severity: high
  stack: ops
  enforcement:
    agent: infra-specialist
  standards_file: coding-standards-ops.md
- id: R-ADR0053-07
  summary: "Only the operator switches test-impact enforcement on, or clears an untrusted map flag, and does so by editing `policies/tia-settings.json` (`enforcement`, `cleared_misses`; `pr_ci_enforcement` switches scoped PR CI picks on; `miss_flag` is retired by Amendment 23: code reads and ignores it, and the operator removes it), which reaches main only through a human-merged PR. No agent edits that file, the published `tia-map-latest` Release asset (`tia-map.json`, `tia-map.sha`) or a local cached map (`.cache/tia/map.json`). On a suspected miss an agent reports it to the operator and leaves the map alone. An absent `pr_ci_enforcement` key reads false, and no agent sets it true. No run of the publish workflow clears an `untrusted` id on its own: `scripts/tia_map.py` `carry_untrusted` and `prepare-publish` drop an id only when `cleared_misses` names it, and an unreadable published map exits 1 rather than dropping ids. Residual, accepted as in ADR-0050 Axis 14 (walk-close ruling 1): a repo-token holder can bypass this; the flip condition is branch protection or CODEOWNERS on the settings file. Class 70 `Test-impact-selection-safety-removed` sub-shape `untrusted-map-accepted` fires when `policies/tia-settings.json` is deleted or renamed, when the `def carry_untrusted` line of `scripts/tia_map.py` is removed, or when a `scripts/tia_select.py` line naming `untrusted` is removed. Residual (CLAUDE.md §6.3): an agent edit of the settings file's values, or a body change under a surviving `def carry_untrusted` that drops an uncleared id, fires nothing; the propagation registry holds the prose rows."
  severity: high
  stack: claude
  enforcement:
    agent: infra-specialist
  standards_file: coding-standards-claude.md
- id: R-ADR0053-08
  summary: "`lint.yml`'s `catch-all-pick` job runs the selector's pick on every PR it covers (R-ADR0053-09), and runs FULL when the map is missing or untrusted. One exception (Amendments 10, 11): when every change in the PR's own diff (merge-base with `origin/main` to HEAD) is an add or modify under `docs/decisions/`, `docs/tasks/`, `docs/plans/`, `docs/research/`, `docs/transcripts/`, `docs/project/`, `docs/runbooks/` or `.claude/memory-snapshot/`, or of the one file `docs/index.md`, `lint_classify` writes lint profile `docs` and the pick job emits mode `skip` and no shard runs; the aggregator then passes only when every shard is `skipped` and the pick job succeeded. A delete, a rename or any other path keeps the pick. A memory-only diff (only `A` or `M` rows under `.claude/memory-snapshot/`) is classified `memory` first, and runs the memory-narrow pick of R-ADR0053-04 on exactly one shard: `n=1`, mode `subset`, whatever its size. An empty narrow pick emits mode `skip` through `route_skip`. Only docs or memory diffs may skip. An oversize narrow pick can pass the 600 s single-shard test budget and go red; that is accepted. The folder list and the one file live in two tested constants (`docs_only_diff()`), and `docs/adrs/`, `docs/specs/` and `docs/reference/` stay off it. A docs-only diff outside that allowlist runs the full lint profile. The mixed-PR skip (Amendment 15) is withdrawn: `lint_runs_full_diff()` is deleted, because no second workflow is left to defer to (ADR-0055, PR-0055.7). `lint-docs-noop.yml` and the picker's `--profile docs` are gone. A `reads_git` module gets no always-run treatment there (Amendment 3). A failing picked test fails the required `catch-all (scripts/tests)` check, whatever `enforcement` says in `policies/tia-settings.json` (operator ruling R1, 2026-11-04); `enforcement` keeps governing pre-push selection only (PR-0053.11). The job shards the pick (operator ruling R2, 2026-11-05; Amendment 9): the run list is the selector's printed pick, unmodified, and the pick script validates it and routes anything bad to FULL; it never filters, sorts, truncates or appends. N comes from the pick job, `min(DOCS_CATCH_ALL_SHARDS, len(run list))` on a subset run and `DOCS_CATCH_ALL_SHARDS` on FULL, and is never derived from the records, the matrix results or `needs`. An `if: always()` aggregator keeps the required name `catch-all (scripts/tests)`. It stays default-deny on every shard's result and on N, and on a subset run it checks the union against the pick file and every name against a fresh `catch_all_modules()`. `scripts/tia_ci_pick.sh` takes `--profile lint` only (R-ADR0053-09); a `subset` row is tagged `scoped` (R-ADR0053-06). Class 70 sub-shape `fail-to-full-narrowed` (R-ADR0053-05) covers the pick's routing to FULL: it fires when a diff net-removes a `route_full` line or the `full` mode write from `scripts/tia_ci_pick.sh`, or the job-level `if: always()` of the `catch-all` job. A route that bypasses `route_full` fires nothing. Residual (CLAUDE.md §6.3): the union check proves the shards cover the pick, not that the pick is right, so the scheduled `main-canary` catch-all is the backstop for an unpicked failure on a docs-only or memory-only PR; a flaky picked test blocks a docs PR (accepted under R1); an allowlisted-folder PR that breaks a test reading its folder merges green, and the canary or the next full run catches it within about 4 h 20 min (Amendments 10, 22). A skip route added outside `route_full` fires no Class 70 sub-shape, so adding a skip outside `docs_only_diff()` fires nothing."
  severity: high
  stack: ops
  enforcement:
    agent: infra-specialist
  standards_file: coding-standards-ops.md
- id: R-ADR0053-09
  summary: "`lint.yml` PR runs run the selector's pick through the pick → plan → shards → aggregator pipeline of R-ADR0053-08, only behind the operator switch (Amendments 16, 20). The operator ruled the switch on, with every switch-on criterion waived (Amendment 23). `scripts/tia_ci_pick.sh` takes a REQUIRED `--profile lint` before the plan dir; a missing or any other profile, `docs` included, exits 2. The `lint` profile reaches two skip routes. A docs-class diff writes `profile=docs` and mode `skip` (`lint_classify`, PR-0055.4), after the event check and the diff read and before the own-gate and switch checks. An empty memory-narrow pick writes mode `skip` through `route_skip` (Amendment 24). Every other `lint` diff goes on, in this order: `GITHUB_EVENT_NAME == pull_request` first, before any diff read (else reason `event-not-pull-request`), then the own-gate list (an equality match on the pick's own files plus every repo file they import, and `scripts/ci_shard_weights.json`; `scripts/tests/test_tia_own_gate_closure.py` keeps the list complete, on the path or the rename source; an unreadable or empty diff, or any non-blank row without a status and a path, is FULL too, reason `diff-unreadable`), then `pr_ci_enforcement` true in `policies/tia-settings.json` (read by `tia_map.py pr-ci-switch`; false, absent or unreadable is FULL), then `tia_select.py pick --mode push`, with `--narrow-paths own-paths.txt` on a memory-only diff, so every `PUSH_FULL_REASONS` value is FULL. A `selector-full-<kind>` reason carries the selector's kind. Every FULL route writes a `full-reason` file through `route_full`, one token from a closed regex that equals `tia_shadow.FULL_REASON_RE` (a test pins the two); a token outside it makes `route_full` exit 1 before anything is published. `lint.yml` has the jobs `catch-all-pick`, `catch-all-shard` (`needs: catch-all-pick`; it is skipped when the pick's mode is `skip`) and the aggregator `catch-all`. The aggregator is red on mode `skip` unless its `profile` input is `docs` or `memory`, where it runs `ci_aggregate.py skip-verdict`; that is its only `skip-verdict` branch. If `pr.yml` `detect` forces profile `full` while the pick emits an empty-pick `skip`, the aggregator goes red: it fails closed. The aggregator's shadow step keeps its own map fetch and shadow-mode pick, and adds `scoped` and `full_reason` read from the plan, so criterion-2 evidence on FULL runs does not stop. It passes `--narrow-paths "$plan/own-paths.txt"` through only when the downloaded pick plan holds that file, so the shadow row records the pick that ran. The picker writes the file only on a memory-narrow run, and `route_full` and `route_skip` remove it, so a FULL plan never carries it. The step never reads `inputs.profile`, which `pr.yml` `detect` may force to `full`. Push to main and the `main-canary` catch-all run the full list only. Class 70 arms: net removal of the profile guard from `tia_ci_pick.sh`, or an added non-comment `skip-verdict` line in `lint.yml` (a new skip route in lint's aggregator), fires `fail-to-full-narrowed`; net removal of the event or `pr_ci_enforcement` check, or of the event/switch test file `scripts/tests/test_tia_ci_pick_lint_profile.py`, fires `partition-not-total`. Canary parity: the `lint.yml` canary's shard job differs from the PR one only in the plan download and the run step's modules-file branch, plus the single job-level key `needs: catch-all-pick` on the lint shard job; the pick job is classified exempt and is PR-only. The build does not edit `policies/tia-settings.json`; the operator flips `pr_ci_enforcement` (R-ADR0053-07). Residual (CLAUDE.md §6.3): a workflow that passes `docs` to `lint.yml` gets the aggregator's skip verdict, and no arm watches `own_gate_paths`, the closed regex or the callers' profile values; a new `route_full` reason missing from the regex fails loudly, not silently."
  severity: high
  stack: ops
  enforcement:
    agent: infra-specialist
  standards_file: coding-standards-ops.md
- id: R-ADR0053-10
  summary: "The scheduled `main-canary` catch-all is the miss detector of record, at any cadence; since Amendment 23 it is the only one. Its failure issue carries the label `main-canary-catch-all-failure` and has its own dedup, so another canary job's open issue cannot hide it. `.github/workflows/tia-canary-bisect.yml` runs on `workflow_run` of `main-canary` (completed), and on `workflow_dispatch` with inputs `canary_run_id` and `dry_run` (default true). GitHub raises no `workflow_run` event for a canary run started with `GITHUB_TOKEN`, so since Amendment 25 `main-canary.yml`'s `canary-status` job, which alone holds `actions: write`, dispatches it live (`dry_run=false`) when a needed job failed and both `github.actor` and `github.triggering_actor` are `github-actions[bot]`; the input names `canary_run_id` and `dry_run` are a contract between the two files. Its gate validates the path and the branch, and bisects only when the canary job `scripts/tests catch-all canary` concluded `failure`. It has two jobs. `bisect` has `contents: read` and `actions: read`. It re-runs the failing modules at older SHAs in the docs fast-path PR environment, with the API tokens scrubbed from the test child environment, and writes `verdicts.json` (`scripts/tia_bisect.py`). `report` has `issues: write` and `pull-requests: write`. It checks out main, runs no tests, validates every field of `verdicts.json`, and builds each body from validated module ids, SHAs, PR numbers, enum tokens and numbers only, never a PR-authored string (title, branch, body); a test plants such a string and asserts it reaches no post. The verdicts are `miss`, `miss-routed`, `skip-selected`, `combined-merge`, `canary-only`, `flake-suspect`, `unattributable-retention`, `unattributable-no-row`, `pr-ci-not-green`, `failing-at-base` and `not-bisected`. A `miss` needs five things: the blamed PR's selection record is `scoped: true` (the docs fast path writes scoped records, and `lint.yml` PR runs do once `pr_ci_enforcement` is true), its pick excluded the module, its attempt-1 catch-all CI was green, the module also fails alone at the PR head (merge^2; a pass there is `combined-merge`), and the failure is not `routed` (R-ADR0053-06). Blame needs two FAILs at the merge and a fresh non-FAIL at its first-parent predecessor, else `flake-suspect`. On a `miss` it posts live: a comment on the blamed PR and a `tia-miss` issue keyed by the miss id `<pr>:<pr-head-sha>:<module>`, each with a marker-line dedup. It always posts a summary on the open `main-canary-catch-all-failure` issue. Misses post before the summary, and a summary failure cannot block them. Marker dedup trusts only `github-actions[bot]` posts. `not-bisected` carries reason `error` for a per-module failure. Its history is the `tia-miss` issues created within the last 30 days, plus `cleared_misses`, read only. It never writes the map or `policies/tia-settings.json`, and never reverts. The flagging threshold in its summary is advisory text only; flagging stays the operator's call (R-ADR0053-07). The first build deferred the missing map edge, the exposure report and the check-2 agreement to PR-0053.bisect-edge, PR-0053.bisect-exposure and PR-0053.bisect-check2; Amendment 23 drops the first two. Class 70 sub-shape `oracle-removed` also fires on deleting or renaming `tia-canary-bisect.yml`, `scripts/tia_bisect.py` or `main-canary.yml`, and on a net removal of non-comment lines carrying `main-canary-catch-all-failure` in `main-canary.yml`. Residual (CLAUDE.md §6.3): a hollowed bisect body under a surviving file fires nothing."
  severity: high
  stack: ops
  enforcement:
    agent: infra-specialist
  standards_file: coding-standards-ops.md
```

The table below is the sketch for all ten rules. Rows 01 to 10 restate the block above
in short form; the block is canonical.

This follows the ADR-0047, ADR-0050, ADR-0051 and ADR-0052 precedent. The canonical rule block
lands in each build slice together with its standards row, so
`scripts/check_adr_standards_sync.py` sees the ADR block and the row in the same PR. Final
wording, severity and numbering are set at build.

Weakening any rule fires **Class 70 `Test-impact-selection-safety-removed`**. PR-0053.5
numbered it when it built the detector in `scripts/erosion_check.py`. The commit body carries the
strict-shape marker `# Test-impact-selection-safety-removed: <sub-shape>: <reason>`, plus a
decision-log entry. All nine sub-shapes are armed. `oracle-removed` watches six oracle files, `main-canary.yml` and its issue label.
**Un-gated, said in place (CLAUDE.md §6.3):**
- `oracle-removed` watches `tia-check-pr-miss.yml`, `tia-check-retrace.yml`, `scripts/tia_check.py`
  and `scripts/tia_retrace.py` (all live since PR-0053.9), plus `tia-canary-bisect.yml` and
  `scripts/tia_bisect.py` (PR-0053.canary-bisect). It fires on deleting or renaming any of them,
  and on deleting `main-canary.yml`. It also fires on a net removal of non-comment lines carrying
  `main-canary-catch-all-failure` in `main-canary.yml`. Weakening a file in place fires nothing.
  Amendment 23 retires checks 1, 2 and 3, so the commit that deletes their files fires it by
  design and carries the strict-shape marker citing that amendment.
- The armed sub-shapes watch named files and lines, not behaviour. A hollowed body under a
  surviving `def` fires nothing.
- Each rule above names what its sub-shape misses.

| Rule | Gist | Stack | Lands in |
|---|---|---|---|
| **R-ADR0053-01** | The catch-all runs `python3 -m unittest` on the bare interpreter at the pinned minor. When that minor is missing, the wrapper keeps its fallback to `python3` with a warning. `run_pre_push_unittest_discover.sh` stays the single source of truth for CI and pre-push. No second runner, no runner fallback, no selection logic in the wrapper. A run with no `Ran N tests in` summary line never exits 0 (Amendment 1). A deterministic total partition into CI shards is not selection, under four conditions: pure function of the sorted run list, i/N and the committed weights file (Amendments 9, 14), a union-and-disjoint test, full-list readers that ignore shard input, and a default-deny aggregator (Amendment 4). Replaces the runner half of R-ADR0049-01. The wrapper validates and announces an explicit list but never chooses it (PR-0053.5). Sub-shape `runner-dispatched` (armed: an added second `-m unittest` or `pytest` line); `partition-not-total` (armed: deleting or renaming the shard helper, the aggregator or their three tests; Amendment 9 adds the two pin tests and an added run-list flag line outside `lint-docs-noop.yml`; Amendment 14 adds arms on `scripts/ci_shard_weights.json`, `scripts/ci_shard_weights.py` and `scripts/tests/test_ci_shard_weights.py`, built in PR-0053.w1, and `scripts/tests/test_lint_catch_all_job_shape.py`, the constant-equality test, built in PR-0053.w2; and the alias-or-override test `DocsCatchAllShardsRuleTests`, built in PR-0053.w3; and the refresh workflow `.github/workflows/ci-shard-weights-refresh.yml` and its shape test `scripts/tests/test_ci_shard_weights_refresh_workflow.py`, built in PR-0053.w5). | ops | PR-0053.1 (runner contract, in the same PR that removes R-ADR0049-01); the summary-line clause in PR-0053.1b; the wrapper's optional explicit module list in PR-0053.5; the partition clause in this amendment's text now, its tests in PR-ciaccel.D |
| **R-ADR0053-02** | Every catch-all module yields at least one test under unittest, and none ends the run unseen; a skipped test counts. `scripts/tests/test_catch_all_zero_test_floor.py` names offenders. The wrapper's summary check fails a run that a module ended at import (`sys.exit`, `os._exit`); run as a script or alone under pytest, the floor test names that module (Amendment 1). Residual: an exit 0 after any summary-shaped line, printed by a module itself or by a nested unittest run. Sub-shape `zero-test-floor-removed` (armed: the floor test or the import-alone test deleted, or the wrapper's summary grep removed). | ops | PR-0053.1; the summary check in PR-0053.1b |
| **R-ADR0053-03** | `scripts/tia_map.py` records the map by `strace -f`, one module per traced process tree (trees may run side by side, Amendment 18). It holds opened/executed files, stat'd files, listed directories and not-found repo paths, and drops `.git`, `__pycache__`, output opens (`O_WRONLY` or `O_TRUNC`) and every path outside the repo; from not-found paths it also drops a git object name and a `file:` clone-URL lookup, neither of which is ever a repo path. It carries its commit, the interpreter minor, a schema version and each module's run outcome. A failed check that proves a path exists (EACCES or EPERM on a stat-class call or exec; EEXIST, EACCES or EPERM on an open) is recorded as stat'd. A `reads_git` flag marks a module that touched the real repo's git data, so its path sets are incomplete: it is selected only by its recorded paths, never always run, and the canary covers its git reads (Amendment 3). A module that timed out, has an unresolved path, exited non-zero under trace, ran no test (`tests_run` null or 0) or skipped any test is partial and always runs. `record` kills its run group on every exit, SIGTERM and SIGHUP included, writes the map atomically with the umask mode, and refuses to run (exit 2) without `timeout`, `strace` or ptrace. `tia_map.py check` is the completeness gate. Amendment 17 (recorder built, pick rule not): a venv `.pth` hook marks each directory listing as import-only or code, and the map gains `import_suffixes`, `import_only` and `lookups`; `check` requires both per-module keys once the map has `import_suffixes`, and the recorder fails the rebuild on a lost hook (R-S1: before `check` and the write). Sub-shape `trigger-narrowed` (armed: a syscall-table row or a path-set test removed; fires once on the PR-0053.listed-dir-select PR, extension list in ADR-0053 Amendment 17 Axis 5); most of the rule stays un-gated (§6.3). | ops | PR-0053.3; Amendment 17 in PR-0053.listed-dir-recorder |
| **R-ADR0053-04** | Changed set is `git diff L..HEAD`, with the Axis 3 trigger rules (stat'd files on any change). New, changed or unmapped test modules and partial modules are always selected, except on a memory-only PR (Amendment 24): its pick is limited to the PR's own files, with no always-run set, and the selector fails to `full:selector-error` when a given path matches no change row. The always-run set and the FULL triggers (`self-read`, `widely-read`) are derived on every run. The self-read set is derived at run time, so `_sandbox_utils.py` forces FULL on a push (clarifies Axis 4). A `reads_git` module is selected only when the diff triggers one of its recorded paths; it joins no always-run set, on pre-push or on docs-only PRs (Amendment 3). Amendment 17 (built): an add or delete in a dir proven import-only for a module picks it only when it looked up the change's import key there. Sub-shapes `always-run-hand-kept`, `trigger-narrowed` (fires once on the PR-0053.listed-dir-select PR; extension list in ADR-0053 Amendment 17 Axis 5), `routed-widened` (all armed); narrowing the self-read derivation fires none. | ops | PR-0053.5 (canonical in the block above; this row is the gist); Amendment 17 in PR-0053.listed-dir-select |
| **R-ADR0053-05** | Fail to FULL, never to a subset, printing the reason, on every Axis 2/5/6/7 condition, the untrusted flag included (dormant since Amendment 23: nothing writes `untrusted`). An older map only selects more, except in the Amendment 24 narrow mode, which drops a test module added on main after L; `main-canary` is the only detector. Shadow uses the six Amendment 2 reasons and turns the diff triggers into `pick-note:` lines; push adds `dirty`, `not-head`, `base-absent`, `not-ancestor`, `interpreter`, `self-read`, `widely-read` and `ignored-path`. Sub-shapes `fail-to-full-narrowed`, `untrusted-map-accepted` (both armed). | ops | PR-0053.5 (canonical in the block above; this row is the gist) |
| **R-ADR0053-06** | Checks 1, 2 and 3 and the automatic miss flag are retired, and a later commit deletes their files (Amendment 23; check 1 was already off, Amendment 22). The scheduled `main-canary` catch-all and its bisect are the only miss detector. Kept: the CI shadow step and row upload (the shard-weights refresh and the bisect read the rows), every `scripts/tia_check.py` symbol a kept file reads, `cleared_misses` and `tia-ptrace-probe.yml`. `miss_flag` is read and ignored. Nothing writes `untrusted`, so a confirmed miss does not stop later PRs from skipping that module. A `routed` failure is not a miss. A row's `scoped` is true iff the plan's mode was `subset` (schema `tia-shadow-row/2`; `/1` reads unscoped). Sub-shapes `oracle-removed` (the bisect workflow and script, `main-canary.yml` and its label; the retired check files until their deletion commit, which carries the marker), `routed-widened` (armed by PR-0053.5 on `is_routed`, see R-ADR0053-04). | ops | PR-0053.8 (alarm-only) / .8b (ids artifact, unarmed `flag` job) / .8c (job-log diagnostic) / .8d (arming); canonical in the block above / .9; retired by Amendment 23 |
| **R-ADR0053-07** | Only the operator switches enforcement on or clears an untrusted flag (`miss_flag` is retired, read and ignored: Amendment 23), through the committed settings file, which reaches main only by a human-merged PR. `pr_ci_enforcement` is operator-only too; an absent key reads false and no agent sets it true. No agent edits the local cached map; on a suspected miss an agent reports and leaves the map alone. | claude | PR-0053.4 (canonical in the block above; this row is the gist) |
| **R-ADR0053-08** | `lint.yml`'s `catch-all-pick` job runs the selector's pick, and runs FULL when the map is missing or untrusted. Amendments 10, 11: a PR that only adds or modifies files under eight allowlisted folders, or the one file `docs/index.md`, skips the shards (`lint_classify`, profile `docs`), and the aggregator passes only when all are `skipped`; pre-commit stays blocking. Amendment 24: a memory-only PR runs a narrow pick on exactly one shard, and an empty narrow pick skips; only docs or memory diffs may skip. A docs-only diff outside the allowlist runs the full lint profile. Amendment 15's mixed-PR skip is withdrawn (`lint_runs_full_diff()` deleted; ADR-0055, PR-0055.7), as is the noop's `--profile docs`. A `reads_git` module gets no always-run treatment there (Amendment 3). A failing picked test blocks whatever `enforcement` says (R1); sharded like `lint.yml` (R2); Amendment 9. Its `subset` rows are scoped (Amendments 16, 20). Sub-shape `fail-to-full-narrowed`. | ops | PR-0053.10 (canonical in the block above; this row is the gist); the mixed-PR skip withdrawn in PR-0055.7 |
| **R-ADR0053-09** | `lint.yml` PR runs run the selector's pick through the pick → plan → shards → aggregator pipeline of R-ADR0053-08, behind the operator switch, which the operator ruled on with every criterion waived (Amendment 23). `tia_ci_pick.sh` requires `--profile lint` (missing or any other, `docs` included, exits 2); `lint` reaches two skip routes (a docs-class diff, PR-0055.4, and an empty memory-narrow pick, Amendment 24) and otherwise checks, in order, `GITHUB_EVENT_NAME == pull_request`, the own-gate list (the pick's own files plus everything they import in the repo), `pr_ci_enforcement`, then `tia_select.py pick --mode push`. Every FULL route writes a `full-reason` from a closed regex; a token outside it makes `route_full` exit 1. `lint.yml`'s aggregator is red on mode `skip` unless the `profile` input is `docs` or `memory` (then `skip-verdict`); the shadow step keeps its own pick and passes `--narrow-paths` only when the pick plan holds `own-paths.txt`, which `route_full` removes; canary parity exempts only the plan download, the modules-file branch and `needs: catch-all-pick`. Class 70 arms: `fail-to-full-narrowed` and `partition-not-total` (Amendments 16, 20). The build does not edit `policies/tia-settings.json`. | ops | PR-0053.pr-ci-scope-impl (canonical in the block above; this row is the gist) |
| **R-ADR0053-10** | Canonical (Amendment 16; built in PR-0053.canary-bisect). The scheduled `main-canary` catch-all is the miss detector of record, at any cadence; since Amendment 23 it is the only one. PR-0053.bisect-edge and PR-0053.bisect-exposure are dropped (Amendment 23). It has its own failure-issue label and dedup, so another canary job's open issue cannot hide it. A red catch-all triggers a bisect over the merges since the previous canary run. A canary run started by `main-canary-dispatch.yml` raises no `workflow_run` event, so `main-canary.yml`'s `canary-status` job dispatches the bisect live itself (Amendment 25). The bisect re-runs only the failing modules, in the `lint.yml` PR environment. A `miss` (the blamed PR's own pick excluded the module, and its PR CI was green) comments on that PR and opens a `tia-miss` issue carrying a degradation report. A miss past the pick's retention is reported with the PR unknown. It never reverts, never flags the map and never edits the settings file; flagging stays the operator's call (R-ADR0053-07). Write paths: its `GITHUB_TOKEN` is scoped to `issues: write` and `pull-requests: write` only; comment and issue bodies carry only module ids, SHAs, PR numbers and numbers, never a PR-authored string (title, branch, body); it never checks out PR head code with write scope; a body test asserts that a PR-title string does not appear. Architect-proposed, not operator-ruled, and settled in PR-0053.canary-bisect: the other verdicts (`combined-merge`, `canary-only`, `flake-suspect`, `unattributable-retention`), the first-parent window walk, and the report's contents. Sub-shape `oracle-removed` gains the bisect workflow and script. | ops | PR-0053.canary-bisect |

**Withdrawn from ADR-0049**, all landing in build slice **PR-0053.1**, with a strict-shape
justification there (§3 item 6):
- the pytest half of R-ADR0049-01 and all of R-ADR0049-06, removed from ADR-0049's block and
  from `coding-standards-ops.md`;
- a superseded-in-part banner on ADR-0049;
- the matching propagation-registry triggers retired;
- the Class 65 `Catch-all-runner-contract-removed` sub-shape edits wherever the class is named:
  ADR-0049, `propagation-registry.md`, `coding-standards-ops.md`, the ADR-0049 row of `docs/adrs/index.md`, `docs/project/roadmap.md` and `docs/tasks/index.md`. It is not in
  `refactor-safety-index.md`. `strict-xfail-disabled` is retired, and
  `runner-reverted-or-dispatched` moves here as `runner-dispatched`.

`budget-ladder-unpinned` and `shadow-step-unbounded` stay in Class 65.

## Standing tooling-ADR axes

- **Parallel-stack counterpart:** the frontend keeps lane-based SKIP-or-FULL (Axis 12).
  Convergence is row #1563.
- **External scaling / anti-erosion:** Class 70 with nine sub-shapes (`fail-to-full-narrowed`,
  `always-run-hand-kept`, `trigger-narrowed`, `oracle-removed`, `untrusted-map-accepted`,
  `runner-dispatched`, `zero-test-floor-removed`, `routed-widened` from Amendment 3, and
  `partition-not-total` from Amendment 4, widened to the run list by Amendment 9), plus ten propagation-registry rows (walk
  §Axis 13 planned nine; the tenth, for R-ADR0053-01/-02, lands with PR-0053.1 per operator
  ruling 4 in
  `docs/decisions/2026-10-18-adr-0053-pr-0053-1-build-rulings.md` (`../decisions/2026-10-18-adr-0053-pr-0053-1-build-rulings.md`)),
  an eleventh, for `routed-widened`, added by Amendment 3, and a twelfth, for
  `partition-not-total`, added by Amendment 4.
  **Un-gated, said in place (§6.3):** the shadow rows (workflow artifacts, Amendment 2) are gated
  only by the criterion audit. It counts schema-valid rows only, fails on zero valid rows, fails
  loudly when a run it needs is past retention, and refuses above 20% full or excluded red runs.
- **Internalization** (walk §Axis 14):

| Channel | Decision |
|---|---|
| Path-gated rule | New `.claude/rules/test-impact-selection.md` plus a roster entry. It loads on the selector, the recorder, the wrapper, the settings file, `start.py`, the shard helper `scripts/ci_shard_modules.py`, the aggregator `scripts/ci_aggregate.py`, and the four workflows: map publish (PR-0053.4), miss check (PR-0053.8), re-trace and probe (PR-0053.9), and `lint-docs-noop.yml`. It does NOT load on `scripts/tests/**` (operator, 2026-10-16); check 2 catches a test whose reads vary |
| PreToolUse hooks | No new handler; `/ship` forbids `--no-verify` and CI backstops a bypass |
| Feedback memory | One file: a skipped module is the map's decision; never edit the cached map; flag and switch are operator-only |
| Sub-agent envelopes | None. The path-gated rule `.claude/rules/test-impact-selection.md` reaches sub-agents whenever they read a selector, wrapper or map file. `check_agent_tail_regrowth.py` keeps agent tails free of per-ADR sections. PR-0053.5 ruled this 2026-10-29. |
| `commit_message_redirect.py` | No change |
| Self-check / `CLAUDE.md` | `/refactor-check` unchanged; `CLAUDE.md` §4 gains one index row |

**Agentic-safety lens** (walk §Axis 14):
1. A sub-agent edits the local cached map. Detection only, an accepted residual (ADR-0050
   Axis 14); the rule, the feedback memory and check 1 cover it.
2. The untrusted flag is cleared, and enforcement switched on, only through the human-merged
   settings file (R-ADR0053-07).
3. A sub-agent bypasses the hook with `--no-verify`: `/ship` forbids it, and CI backstops it.
4. Shadow rows are un-gated (§6.3): the criterion audit counts schema-valid rows only, fails on
   zero valid rows or a run past retention, and refuses above 20% full or excluded red runs.
5. Check 1's write token never checks out or executes PR code.
6. A planted miss only forces FULL, the safe direction.
7. "Simplifying" the selector from cached knowledge (hand-listing modules, reading outside the
   repo) is caught by sub-shapes 1–3.

## Rollout

One PR per slice, in dependency order. `gate:true` means the ADR-0034 loop stops before the slice
for an operator checkpoint.

| Slice | What | Prerequisites | Gate |
|---|---|---|---|
| PR-0053.0 | Accept this ADR: the ADR index row, the 2026-06-02 amendment, task rows, this queue | — | true |
| PR-0053.1 | ADR-0049 small fix: wrap the 7 bare-function tests; zero-test loader test (R-ADR0053-02); the runner contract (R-ADR0053-01). Also carries the ADR-0049 supersession edits: the banner; removing R-ADR0049-01 and -06 from its block and from `coding-standards-ops.md`; retiring the registry triggers; the Class 65 sub-shape edits in ADR-0049, `propagation-registry.md`, `coding-standards-ops.md`, the ADR-0049 row of `docs/adrs/index.md`, `docs/project/roadmap.md` and `docs/tasks/index.md`; strict-shape markers. Lands before any recording, so the map does not record these modules as dormant. | .0 | true (amends ADR-0049) |
| PR-0053.1b | Close the hole the red-team found in PR-0053.1 (Amendment 1): the wrapper fails a run that exits 0 without unittest's `Ran N tests in` summary line, which is what a module that calls `sys.exit(0)` or `os._exit(0)` at import produces. It edits R-ADR0053-01 and -02, their standards rows and the registry trigger | .1 | false |
| PR-0053.2 | ptrace probe workflow on GitHub-hosted `ubuntu-24.04`: `strace -f` over one fork-heavy module. A failure reopens Axes 1 and 5. | .0, .1b | true |
| PR-0053.3 | Recorder, map schema, completeness gate (R-ADR0053-03); local only | .1, .2 | false |
| PR-0053.4 | Publish workflow: incremental per merge plus full; Release asset with commit, interpreter and untrusted fields. The committed settings file (enforcement on/off, cleared-miss list), changed only by a human-merged PR (R-ADR0053-07) | .3 | false |
| PR-0053.5 | Selector (R-ADR0053-04/05); the wrapper's optional module list (R-ADR0053-01 clause; if PR-ciaccel.D lands first, it has already pinned the shape: module names before the unittest flags, an empty list means the full list, Amendment 4); the shared failure parser (Amendment 2); the `reads_git` routing and the shared "no recorded path triggered" test that .7 and .8 reuse (Amendment 3); rule file, no envelopes (see Axis 14), `CLAUDE.md` row; Class 70 detector arms, `routed-widened` and `partition-not-total` included | .4 | false (Amendment 2 moved the gate to .7) |
| PR-0053.6 | `start.py` map deploy, alongside the graphify auto-sync | .4 | false |
| PR-0053.7 | CI shadow step in the `catch-all (scripts/tests)` job (Amendment 2), or in its aggregator once PR-ciaccel.D shards the job (Amendment 4; whichever of the two lands second places or moves the step): timestamped tee, pick, parse, artifact upload, never fails the job; the switch-on criterion audit over the artifacts, printing the `routed` count beside the miss count (Amendment 3), with a break-the-input test that a non-`reads_git` failure, or a `reads_git` failure whose recorded path changed, stays a miss; one local FULL timing in its decision log | .5 | true (changes a required check) |
| PR-0053.8 | Check 1 workflow, alarm-only (R-ADR0053-06, Amendment 5): a confirmed miss turns the run red with `tia-miss` lines and does not change the map. A `routed` failure is printed and is not a miss, with break-the-input tests that a non-`reads_git` unpicked failure, and a `reads_git` failure whose recorded path changed, each still count as a miss (Amendment 3) | .4, .5, .7 | false |
| PR-0053.8b | Check 1's write path, built unarmed (`ci/tia-miss-flag`, Amendment 6): check 1 uploads its miss ids as an artifact and stays read-only; a `flag` job in `tia-map-publish.yml` harvests them and merges them into the map's `untrusted` list. It writes only when `miss_flag` is true in the settings file, which the committed file does not set; unarmed it warns | .8 | true (the job can write the published map) |
| PR-0053.8c | Check 1 job-log diagnostic and `/start` byte-refresh (`ci/tia-miss-flag-arm`): print the error behind `job-logs-failed`; `/start` refreshes `.cache/tia/map.json` when its bytes differ, which supersedes ruling 2 of `docs/decisions/2026-10-26-adr-0053-pr-0053-6-start-tia-map.md` (operator ruling R1, 2026-11-05). Arming moved to .8d; record `docs/decisions/2026-11-05-adr-0053-pr-0053-8c.md` | .8b | false |
| PR-0053.8d | Arming (`ci/tia-miss-flag-arm-8d`, Amendment 6): cure `job-logs-failed`; measure the would-flag rate as distinct ids once check 1 has judged picks (each id re-warns every 2-hourly run for 30 days); decide the first-parent walk bound (task row #1745 bucket B); then the operator sets `miss_flag: true`. `outcome:full:bad-schema` is resolved by Amendment 12 and its record (`../decisions/2026-11-06-adr-0053-own-file-missing-drop.md`) | .8c | true (arms a map write) |
| PR-0053.9 | Checks 2 and 3 workflow, daily plus `workflow_dispatch` during shadow; the probe includes the mode-change case and drops the git-state case; `routed` modules print rather than fail in every case; a `reads_git` flag that differs between the incremental and full map is red (Amendments 3, 7) | .4, .5 | false |
| PR-0053.10 | `lint-docs-noop.yml` sharded, blocking pick run (R-ADR0053-08; R1, R2; Amendment 9), with no always-run treatment for `reads_git` modules (Amendment 3); check 1 triggers on it | .5, .8 | true (changes a required check) |
| PR-0053.11 | Enforcement: the operator's commit to the setting once the Axis 8 criterion holds; checks 2 and 3 move to weekly; feedback memory. Amendment 2: ends the PR-ciaccel.B pause and wires the selector into pre-push, with break-the-input tests (no map, dirty tree, interpreter mismatch: each runs FULL) and one live interactive push with enforcement off before the switch-on commit; keeps the CI shadow-row upload (check 1's required input, R-ADR0053-06) and deletes only the audit; snapshots the audit's rows into its decision record. Amendment 3: its rewrite of `test_prepush_catch_all_pause.py` keeps the canary assertions (the `main-canary` `schedule`, its `catch-all` job and `catch-all` in `canary-status` `needs`), the only backstop for `reads_git` git reads. Amendment 16: pre-push only; PR CI has its own switch (`.pr-ci-enforce`) | all above, .8c and .8d included | true |
| PR-0053.mx | Landed: mixed-PR skip (Amendment 15): `lint_runs_full_diff()` in `scripts/tia_ci_pick.sh` beside `docs_only_diff()`, mode `skip` reused, prefix `tia_ci_pick: no mixed skip (`; a parity test pinning both `lint.yml` `paths-ignore` blocks to the three globs; a failing test per agentic-lens pitfall; the `lint-docs-noop.yml` "Mixed-PR semantics" comment. Its own CI is the proof of execution | .10 | true (changes a required check) |
| PR-0053.pr-ci-scope | This amendment (Amendment 16): the four axes, R-ADR0053-09 and -10 as sketch rows, the queue slices below | — | true (amends this ADR) |
| PR-0053.saving-dedupe | The PR-CI runner-seconds measure for the Amendment 16 Axis 3 gate: dedupe shadow rows by head SHA, split stale-map from fresh-map rows, report the FULL-reason distribution, exclude noop rows | .pr-ci-scope | false |
| PR-0053.listed-dir-add | This amendment (Amendment 17), docs only: Axes 1 to 7, the Axis 3 table, R-ADR0053-03 and -04 with their sketch and standards rows, the Class 70 extension text, the two queue rows below. It lands first; PR-0053.pr-ci-scope-impl rebases on it, and the shared spots (TL;DR list, this table) take appends only | — | true (amends this ADR) |
| PR-0053.listed-dir-recorder | Amendment 17 Axes 1, 3, 4: a throwaway venv per rebuild with the `.pth` import hook, the evidence match, the `import_suffixes`, `import_only` and `lookups` keys, the `check` gate and the `_why_full` reason; the rule file's roster paths and a propagation-registry row. Precondition: an untraced run of every module with the hook on and off gives the same outcome | .listed-dir-add | false |
| PR-0053.listed-dir-select | Amendment 17 Axes 2, 5, 6: the pick rule, the `trigger-narrowed` extension, the 14 fixture tests, 4 real-run probes and the ADR-0032 property; the narrowed dirs on the shadow row (`narrowed_dirs`), not a push FULL reason. Precondition (operator ruling 2026-11-12): from the first published map that has the new keys, for each of `.`, `scripts` and `scripts/tests`, count the modules whose listing of that dir is not proven import-only. Proceed if at least one dir is under 50% of modules; if all three are at or above 50%, close .listed-dir-select as not worth it and keep the recorder | .listed-dir-recorder | false |
| PR-0053.pr-ci-scope-impl | `lint.yml` PR pick behind `pr_ci_enforcement`, unset (Amendment 16 Axes 3, 4; R-ADR0053-09). The `scoped` shadow-row tag (R-ADR0053-06). A pin test that, for the same diff and map, the push-mode pick is a superset of the shadow-mode pick (`_push` only adds guards over `_shadow` today), so a later push-mode change cannot silently break Amendment 15's mixed skip. An own-gate FULL list (`policies/tia-settings.json`, `scripts/tia_ci_pick.sh`, `scripts/ci_shard_modules.py`, `scripts/ci_aggregate.py`, `.github/workflows/lint.yml`) with a break-the-input test (Amendment 20, fourth round: plus `scripts/tia_map.py`, and an empty diff is FULL, widened in the sixth round to any non-blank row without a status and a path; fifth round: plus `scripts/tia_select.py`, `scripts/tia_fetch_map.sh` and `scripts/tests/_catch_all_modules.py`, nine paths, and the event check runs first). Amendment 20: the required `docs|lint` caller profile, the aggregator red on `skip`, the shadow step's own pick kept, and shadow-row schema `/2` (`scoped`, `full_reason`). Built 2026-11-19 with `pr_ci_enforcement` unset: the build did not edit `policies/tia-settings.json`, and an absent key reads false. The operator's `.pr-ci-enforce` commit flips it | .pr-ci-scope | true (changes a required check) |
| PR-0053.canary-bisect | Canary catch-all label and dedup, bisect, verdicts, degradation report, PR comment and `tia-miss` issue (Amendment 16 Axes 1, 2; R-ADR0053-10) | .pr-ci-scope | false |
| PR-0053.pr-ci-enforce | The operator's commit that sets `pr_ci_enforcement`. Amendment 23 waives the Amendment 16 Axis 3 gate, so only the built pipeline and the bisect remain as prerequisites; the same commit removes `miss_flag` | .pr-ci-scope-impl, .canary-bisect, .activate | true |
| PR-0053.flake-not-miss | This amendment (Amendment 21), docs only: the six axes, the in-place edits to Axes 7 and 8 and Amendment 7, the glossary terms | .8b | true (amends this ADR) |
| PR-0053.activate | This amendment (Amendment 23), docs only: the eight rulings, the in-place edits to the TL;DR, Axes 7 and 8, Amendment 16 Axis 3, R-ADR0053-05, -06, -07, -09 and -10 with their standards rows, and ADR-0055's PR-0055.6s precondition. The deletions of checks 1, 2 and 3, the miss flag and the `flag` job land in later commits of the same plan | — | true (amends this ADR) |
| PR-0053.flake-not-miss-impl | Amendment 21 build: `tia_select.is_flake`, the run-id artifact member, harvest's pending / flake / miss split with `FLAKE_GRACE_HOURS`, the `reclassified_misses` reader, criterion 2's flake count, the flake filing, the Class 70 arms and their per-token detail in `docs/reference/test-impact-selection.md` §4 (where the `erosion_check.py` docstring points); `reclassified_misses` in `_OPTIONAL_SETTINGS_KEYS` with the `TiaSettings.reclassified_misses` field, load-time `_MISS_ID_RE` check and the both-lists `ValueError`; the `tia-miss-run.json` member; the R-ADR0053-04, -06 and -07 rows with their standards rows; one rule-file bullet. Commit body carries the Class 70 marker | .flake-not-miss | false |

**Cost of shadow-phase checks** [inferred, not measured]:
- Check 2 is one traced full run: about 26 min at the measured 1547.9 s.
- Check 3 needs a full run per probe case to know which modules newly fail: about 8 × 11 min (pre-Amendment 7, with the git-state case; seven cases after it, about 7 × 11 min).
- Both run daily during shadow, then weekly.

## Alternatives considered

Each was declined at the axis named.

- **Lane-based SKIP rules for the backend** (Axis 0 context): the operator chose impact selection
  instead.
- **Static import or read analysis** (Context): it misses child-process reads and directory walks.
- **Python audit-hook recorder, or a hybrid** (Axis 1).
- **Per-file checksums** (Axis 2): over-engineering once the map is rebuilt every merge.
- **Diff from origin/main's merge-base** (Axis 2): unsound, because it is blind to dependencies
  added after the map was recorded.
- **Stat-only files trigger on add or delete only** (Axis 3, amended): tests read size and mode.
- **Per-commit maps with an ancestor lookup** (Axis 5).
- **Alarm-only oracle** (Axis 7): kept only as the flip condition.
- **Keep the docs-only CI gap** (Axis 9).
- **Land ADR-0049's pytest switch** (Axis 10): its whole measured value was 7 tests plus
  per-test skip reporting, at about 12% more wall time and provisioning in 3 places (ADR-0049).

## Consequences

**Easier.**
- The V3 prototype ran about a quarter of the suite per PR: a median of 155 s against 677.5 s in
  the replay. The ratified design's figure is not measured (see Context for the direction of each
  difference).
- Docs-only PRs get real test coverage in CI.
- The always-run set cannot rot, because it is derived.

**Harder.**
- Five new moving parts: recorder, publish workflow, selector, three checks, `start.py` deploy.
- A main merge now costs a background re-trace, about 6 runner-min a merge [inferred].
- The selector's correctness depends on tests reading the same files every run; check 2 is the
  only guard on that assumption.
- A confirmed miss puts every push back on FULL until the operator clears it. (Amendment 23: no
  longer. Nothing writes `untrusted`, so a confirmed miss leaves later PRs skipping that module
  until a fix lands as a normal PR.)

## Walk-close rulings (2026-10-16)

1. **"Operator only" is enforced by one committed settings file** (enforcement on/off, plus the
   cleared-miss list).
   - Changes reach main only through a human-merged PR.
   - The publish workflow keeps a flagged map untrusted until main carries a clearance for that
     miss.
   - Residual, accepted as in ADR-0050 Axis 14: a repo-token holder can bypass it.
   - Flip condition only: add branch protection or CODEOWNERS on that file.
2. **The rule file does not load on `scripts/tests/**`.** Check 2 catches a test whose reads vary.

## Open questions / follow-ups

1. **Erosion class number** — closed. PR-0053.5 numbered it Class 70 when it built the detector
   in `scripts/erosion_check.py`; 68 and 69 had been taken by then. It had stayed unnumbered until
   that slice (operator, 2026-10-18; ruling 2 in
   `docs/decisions/2026-10-18-adr-0053-pr-0053-1-build-rulings.md` (`../decisions/2026-10-18-adr-0053-pr-0053-1-build-rulings.md`)).
2. **ptrace on the CI host** is unchecked. PR-0053.2 decides it, and a failure reopens Axes 1
   and 5.
3. **The always-run set's run time** and the ratified design's saving are unmeasured. The shadow
   phase measures both (switch-on criterion 4).

## Acceptance-time actions (PR-0053.0)

1. `docs/adrs/index.md`: an ADR-0053 row, accepted. The ADR-0049 row is marked "superseded in
   part by ADR-0053 (lands with build slice PR-0053.1)".
2. An amendment block appended to `docs/decisions/2026-06-02-lint-yml-docs-paths-ignore.md`
   (Axis 9); `docs/decisions/index.md` rows for the walk log and that amendment.
3. Task rows via `scripts/tasks.py`:
   - #1498 → this ADR;
   - #1456 → its "no ADR" note is overridden;
   - #1530 → its ADR-0049 pytest-rollout trigger is superseded;
   - #1563 for frontend/backend selector convergence (Axis 12);
   - the `adr-0053` queue minted from the Rollout table.
4. `docs/reference/glossary.md`: "test impact selection", FULL, shadow mode, oracle.
5. The walk log is the decision-log entry. No transcript: the walk was relayed (ADR-0052
   precedent).
6. At merge: the five end-of-architect-session sync files, and `/graphify-docs`.

## Amendment 1 — 2026-10-20: the catch-all fails a run that ends without unittest's summary

Operator ruling, 2026-10-20: option A of PR-0053.1b's design. Decision log `2026-10-20-adr-0053-amendment-1-summary-check.md`. Edited in place to match: Axis 10's wrapper bullet, R-ADR0053-01 and -02, their sketch and standards rows, the ADR-0053 registry row, and the PR-0053.1b Rollout row.

**Ruling.** `scripts/run_pre_push_unittest_discover.sh` fails when `python3 -m unittest` exits 0 without printing its `Ran N tests in …` summary line.

**Why.** unittest imports every named module before it runs any test. A module that calls `sys.exit(0)` or `os._exit(0)` at import ends the process with status 0 and no output. No test runs, the floor test included, and a failing test elsewhere is hidden (reproduced 2026-10-19, PR-0053.1 red-team). A launcher that loads the modules itself cannot see `os._exit`, because no handler runs.

**How it works.**
- The run's output, stdout and stderr merged, streams through `tee` to a temp file. pre-commit merges a hook's stderr into stdout anyway.
- The check passes if any line matches `^Ran [0-9]+ tests? in `. unittest writes this line to stderr, and it is not the last line.
- No summary line and status 0: the wrapper exits 1. No summary line and any other status: the wrapper keeps that status. In both cases it prints the command that names the module (the floor test, run as a script).
- One wrapper test feeds it a run that exits 0 with no summary and expects a failure. A second test pins that the hint's test id exists.

**Also caught.** A test that calls `os._exit(0)` mid-run also skips the summary, so it fails too. The hint names only a module that exits at import; it does not find a test that exits mid-run.

**Not caught, said in place (§6.3).**
- An exit 0 that follows any `Ran N tests in` line, printed by a module itself or by a nested unittest run that shares the output (latent: the real full run prints exactly one such line, measured 2026-10-22). The check targets accidental exits.
- The wrapper cannot name the module. The floor test can, run as a script or alone under pytest. Run in-process it catches `sys.exit` but not `os._exit`.

| Edge | Behaviour |
|---|---|
| `-h` / `--help` | unittest prints help and exits 0 with no summary, so the wrapper fails. No caller passes it. |
| No test ran (Python 3.12+) | Exit 5 with `NO TESTS RAN`; the 5 propagates. Under an older fallback interpreter, exit 0 with `Ran 0 tests`; the floor test flags the empty module. |
| All tests skipped | Exit 0 with the summary; passes. |
| `tee` fails | The run fails. |

**Unchanged.** One runner: the check runs nothing. No selection logic. PR-0053.5's module list works with it. Class 70 keeps seven sub-shapes. No Class 70 marker, because this tightens both rules.

**Standing axes.**
- **Parallel stack:** no frontend change. Vitest 4.1.11 replaces `process.exit` in its workers with a throw (read in `startModuleRunner`). A hard kill that bypasses it is the `os._exit` equivalent, not measured.
- **Scaling:** the registry trigger names the invocation and the check by what they do, not by line.
- **Agentic lens:** the likely regression is restoring `exec` from memory of the old wrapper. The wrapper test catches that today, and the header comment says why there is no `exec`. PR-0053.5's rule file, which loads on the wrapper, names the check. No change to CLAUDE.md, hooks, memory, envelopes or the redirect script.

## Amendment 2 — 2026-10-27: shadow mode runs in PR CI, not on pre-push

Operator rulings, 2026-10-26 to 10-27, one sub-question per turn. Decision log `2026-10-27-adr-0053-amendment-2-shadow-in-ci.md`. Edited in place to match: the TL;DR, Axis 8, and the PR-0053.5, .7 and .11 Rollout rows.

**Why.** Axis 8 assumed every push runs FULL. PR-ciaccel.B paused the pre-push `unittest-discover` hook until PR-0053.11 (`stages: [manual]`, pinned by `test_prepush_catch_all_pause.py`). A push now runs no suite, so criterion 2 could never be met and enforcement could never switch on.

**Ruling.**
- **Channel.** A step in the PR CI `catch-all (scripts/tests)` job, after the full run. It never fails the job. Its home is "the job holding the whole run's failing-module list": the aggregator, if PR-ciaccel.D shards the job (Amendment 4: a separate step after the verdict step). No selection logic goes in the wrapper (R-ADR0053-01).
- **Pick.** `git diff L..` the merge ref, the tree the job tested. L is the published map's commit, read once at step start. The pick uses the PR's own selector. A selector crash gives `full:selector-error`.
- **FULL rows.** `full:<reason>`, with no pick, for six reasons: missing, download-error, bad-schema, label-mismatch, untrusted, selector-error. Excluded from criterion 2; zero saving in criterion 4; counted, with excluded rows, toward the 20% limit. A stale map is not a reason: an older map only selects more (Axis 5).
- **Failures.** The step tees the wrapper's output, with a timestamp on each line, to a file. One shared parser in the selector module (check 1 reuses it) reads two header forms: `FAIL:` / `ERROR:` naming `scripts.tests.<module>`, and the import-error form naming `unittest.loader._FailedTest.<module>`. The header count must equal the `FAILED (…)` summary's count, or the row is `excluded:unparsed`. A timeout (124/137), a missing summary line (Amendment 1) or a job that failed before the suite started gives `excluded:<reason>`.
- **Shards** (if PR-ciaccel.D lands; as amended by Amendment 4). Each shard attaches its timestamped raw log to its record. The aggregator parses all N logs with the shared parser and unions the failing sets. The worst outcome wins: any excluded shard taints the row.
- **Row.** Outcome, pick, failing modules with kind (`fail` / `error` / `import`), per-module seconds, map sha, merge sha, head sha, run id, `run_attempt`.
- **Telemetry.** A workflow artifact per run. No write token, no new workflow, ADR-0035 store untouched.
- **Check 1** (PR-0053.8) is unchanged. A check 1 miss does not reset criterion 2. No run-by-run cross-check between the two. Check 1 is alarm-only until the operator arms `miss_flag` (PR-0053.8d; Amendments 5, 6).
- **Slices.** The gate moves from PR-0053.5 to PR-0053.7. PR-0053.11 wires pre-push for the first time and deletes the audit. It keeps the CI shadow-row upload, which check 1 needs (Amendment 5).

**Not caught, said in place (§6.3).**
- Docs-only and memory-only diffs (no full run).
- A blind spot shared by shadow and check 1, since both run the same selector logic. Criterion 3 is the independent check.
- The local push path (cached map, Axis 2 and Axis 6 FULL guards) never runs in shadow. PR-0053.11's break-the-input tests and live push cover it.
- The push-saving estimate assumes CI's per-module time ratios hold locally [unverified].

| Edge | Behaviour |
|---|---|
| Re-run of the same commit | Only the first `run_attempt` counts |
| Same failure repeated across PRs while main is red | Each run counts; the audit prints the distinct-set count beside it |
| A PR that edits the selector | Its misses count, the safe direction |
| A run past artifact retention (90 days) | The audit fails loudly |
| Noop twin `catch-all (scripts/tests)` jobs | Upload nothing; the audit lists `lint.yml` runs only |
| The tee'd pipe's exit code | A forced-failing run must still turn the job red (PR-0053.7 test) |

**Unchanged.** One runner; no selection logic in the wrapper. Axes 1–7 and 9–12. R-ADR0053-01 to -08. Check 1, 2 and 3 designs, except that check 1 reuses the shared parser.

**Standing axes.**
- **Parallel stack:** no frontend change.
- **Scaling:** the audit is transitory and PR-0053.11 deletes it; the row upload stays as check 1's input (Amendment 5). On the ADR-0051 home CI boxes the time-weighted fraction still holds.
- **Agentic lens:** the likely regression is re-wiring shadow onto pre-push from the original Axis 8 text. `test_prepush_catch_all_pause.py` fails if the hook leaves `stages: [manual]` before PR-0053.11. Axis 8, the TL;DR and the glossary's "shadow mode" are edited in place. PR-0053.5's rule file names the CI channel. No change to CLAUDE.md, hooks, memory, envelopes or the redirect script.

## Amendment 3 — 2026-10-28: how the selector routes `reads_git` modules

Operator rulings, 2026-10-24 (direction, row #1679) and 2026-10-28 (axes 1–5, one per turn). Decision log `2026-10-28-adr-0053-amendment-3-reads-git-routing.md`. Edited in place to match: Axis 7 check 3, Axis 8, R-ADR0053-03 and its standards row, the -03/-04/-06/-08 sketch rows, the Class 70 sub-shape list, and the PR-0053.5, .7, .8, .9, .10 and .11 Rollout rows.

**Why.** A `reads_git` module (R-ADR0053-03) learns tracked files or their contents through git, which reads its own database, so its path sets miss part of what it depends on. R-ADR0053-03 left its routing to this amendment.

**Ruling.**
- **Selection (axis 1).** A `reads_git` module is selected like any other, by its recorded paths, which are a floor. It joins no always-run set, on pre-push or on docs-only PRs (PR-0053.10). A partial `reads_git` module still always runs. The git-only blind spot goes to the full PR CI run on code PRs, and to the scheduled `main-canary` catch-all alone on docs-only PRs, which get no full run (`lint.yml` `paths-ignore`).
- **Accounting (axis 2).** A failing `reads_git` module outside the pick, none of whose recorded paths the diff triggers, is `routed`. It is not a miss in criterion 2 and is not a miss in check 1. The audit prints the `routed` count beside the miss count. Any other unpicked failure is a miss, a `reads_git` module whose recorded path the diff triggers included. PR-0053.7 and PR-0053.8 each carry a break-the-input test for this.
- **Check 3 (axis 3a).** A newly failing `routed` module is printed and does not fail the run. Amendment 7 applies this to every case and drops the git-state case.
- **Canary backstop (axis 3).** PR-0053.11's rewrite of `test_prepush_catch_all_pause.py` keeps its canary assertions (`schedule`, the `catch-all` job, `catch-all` in `canary-status` `needs`). The canary parity census pins the catch-all step body against `lint.yml`.
- **Erosion (axis 4).** A new eighth sub-shape, `routed-widened`: `routed` applied to a module without the flag, or without the "no recorded path triggered" test. The selector skipping a `reads_git` module whose recorded path changed fires `trigger-narrowed`. Losing the canary backstop stays with the ci-accel gates above.

**Grounds** (measured 2026-10-27 unless marked).
- **Count.** The deployed map (`.cache/tia/map.json`, schema 2, commit `279200ba0`) holds 412 modules: 55 carry `reads_git`, 8 of them partial, so 47 are routed by this amendment. The PR-0053.3 red-team's 66 of 391 came from scratch clones and was not re-measured.
- **Cost of always-run, declined.** The 47 took 161.8 s run one by one with `python3.12 -m unittest` on the dev box (one run, load 0.5–1.6, all exit 0).
- **Exposure.** Of the 200 first-parent merges to main ending at `1de500ce1` (2026-10-25 to 10-27), 140 change only files under `docs/` or ending `.md` (`git diff --name-only M^1 M` per merge `M`). 3 of those have an empty diff; excluding them leaves 137, the figure the sub-counts in the walk record use. That is exposure, not breakage.
- **What the git reads see.** Under `strace` execve, 14 of the 47 make a whole-tree git call on the real repo (`ls-files`, `status`, `diff` or `log` over a ref range). Only `test_tasks_validator` reads `docs/**` through git, and only at fixed historical SHAs [delegated measurement, not re-derived here].
- **Docs-only probe.** One commit adding a task row and a docs `.md` and editing `README.md`, 15 of the 47 re-run: 14 unchanged. The one that flipped, `test_tasks_validator`, flipped through a working-tree read the map records (`listed` holds `docs/tasks/rows`, re-checked against the map), so the selector picks it anyway [probe delegated; 1 commit, N=1].
- **Rate in CI.** In 8 of the 25 red `catch-all (scripts/tests)` jobs among the last 40 failed `lint.yml` PR runs (2026-10-20 to 10-27), a failing module carries `reads_git` (a log regex, not the shared parser). How many the selector would have picked is unknown until PR-0053.5. That is why `routed` is counted, not dropped.

**Not caught, said in place (§6.3).**
- A docs-only PR that breaks a `reads_git` module through git alone merges. The next code PR's full run (blamed on that PR) or the scheduled canary, up to about 4 h 20 min later (Amendment 22: nightly at 02:00 UTC plus up to 7 dispatched runs a day), catches it. Check 1 does not: it ignores modules that also fail on main.
- Git scoped by environment (`GIT_DIR` and kin) is invisible to the strace method, and 32 of the 47 were not probed.
- The `routed` test reads the same map with the same set logic as the selector, so a blind spot in that logic is shared by both (§6.1). Checks 2 and 3 (criterion 3) are the independent backstop.

**Flip conditions** (the walk's, not operator rulings).
- A docs-only miss caught on any `reads_git` module, or a `routed` count that is common in shadow: always run the 47 on docs-only PRs (about 162 s a run; walk axis 1 option B).
- The operator wants the blind spot's CI rate to block switch-on: count `routed` as a miss.

| Edge | Behaviour |
|---|---|
| Module both partial and `reads_git` | Partial wins: always runs |
| `reads_git` module whose own file changed | Selected (Axis 2: a changed test module) |
| `reads_git` module fails, a recorded path changed, not picked | Miss; check 1 alarms, and the `flag` job flags the map once the operator arms `miss_flag` |
| `reads_git` flag differs between incremental and full map | Check 2 reports it as a map difference, red in both directions (Amendment 7, R1) |

**Unchanged.** Axes 1–6 and 9–12. One runner; no selection logic in the wrapper. R-ADR0053-05 and -07. The FULL conditions.

**Standing axes.**
- **Parallel stack:** no frontend change; the frontend stays lane-based.
- **Scaling:** one new sub-shape, `routed-widened`, and one propagation-registry row. PR-0053.5's detector arms `routed-widened` (R-ADR0053-04).
- **Agentic lens:** the likely regression is a selector written from cache that treats `routed` as "any unpicked module" or reads the flag as a defaulted lookup. The map gate already requires `reads_git` as a bool. `routed-widened` names the act, so its marker is hard to miss. PR-0053.5's rule file names the routing. No change to CLAUDE.md, hooks, memory, envelopes or the redirect script.

## Amendment 4 — 2026-10-29: the catch-all may run as a deterministic total partition

Operator rulings, 2026-10-27 to 10-29, one walk item per turn (queue row PR-ciaccel.D0). "Walk item N" below numbers those items, matching the decision log's rows; "Axis N" keeps meaning this ADR's own axes. Decision log `2026-10-29-adr-0053-amendment-4-catch-all-shard.md`. Edited in place to match: Axis 10's wrapper bullet, Amendment 2's Channel and Shards bullets, R-ADR0053-01 and its sketch and standards rows, the Class 70 sub-shape list, and the PR-0053.5 and .7 Rollout rows.

**Why.** The catch-all is PR CI's slowest required job. Measured 2026-10-28 over the 9 full-suite runs among the 12 latest green `lint.yml` runs: job 786–1211 s, test step 737–1149 s, everything else 49–66 s. Splitting it across parallel jobs is the obvious speed-up. R-ADR0053-01 forbids selection logic in the wrapper, so the operator first had to rule whether a split is selection.

**Ruling.**
- **Not selection (walk item 1).** R-ADR0053-01 keeps the backstop from shrinking by accident. A total partition still runs every module once, so it is allowed when four conditions hold:
  - (a) each shard's list is a pure function of the sorted run list (the full module list, or the R-ADR0053-08 pick; Amendment 9), i/N and the committed weights file (Amendment 14);
  - (b) a test proves the shards disjoint and their union equal to the run list, for several N and for both a full and a proper-subset run list;
  - (c) the full-list readers (`scripts/tests/_catch_all_modules.py` and its users: the floor test, `tia_map.py check`) ignore any shard input, proven by a test that sets one;
  - (d) the aggregator is default-deny on every shard's result and on the count N; on a subset run, it also checks the union against the pick file and each name against a fresh `catch_all_modules()`; N comes from the plan, never from the records (Amendment 9).
- **Where the split lives (walk item 2).** A Python helper builds shard i's list from the run list. Each matrix job passes it to the wrapper as explicit module names. The wrapper has no shard variable and no shard logic. Module names come before the unittest flags; an empty list means the full list. PR-ciaccel.D lands this shape ahead of PR-0053.5 and pins it with a test.
- **How to split (walk item 3).** Greedy by committed weight (Amendment 14, built in PR-0053.w1; first ruled round-robin, module k to shard (k mod N) of the sorted list). Modules go heaviest first, name breaking ties, each to the currently lightest shard (ties to the lowest index); a module the weights file lacks gets the median weight computed from the file at assignment time. Timings read at CI time stay out: they would break (a). The heavy-module pin (never adopted) is superseded.
- **N and budgets (walk item 4).** N = 5, `CATCH_ALL_SHARDS` in `scripts/ci_shard_modules.py` (Amendment 14, built in PR-0053.w2: `lint.yml` mirrors it as literal 5s, tied to the constant by `CatchAllShardCountSourceTests` in `scripts/tests/test_lint_catch_all_job_shape.py`; N = 4 by Amendment 8, first ruled N = 3), after slice PR-ciaccel.Dpc splits the `pre-commit (Tier A enforcement)` job. Per shard: a 600 s test-step budget and a 14 min job limit, both judgement values. The arithmetic behind 14 min: 600 s test + 60 s kill grace + 66 s setup (the measured maximum) + 60 s margin = 786 s. Tripwire: `scripts/ci_aggregate.py` `_tripwire()` (`_SLOW_RATIO = 1.3`, added in `b125b39ca`) compares each ran shard's record `duration_s`, the whole seconds of its test step (`timeout` plus the wrapper plus the `stamp` tee), and prints `::warning::` when the slowest exceeds 1.3 times the mean of at least two shards; it never changes the verdict. Both workflows call it through `shard-verdict` (built; kept by Amendment 14). Whether N is still right is a separate re-check, once the split `pre-commit` time is measured.
- **Aggregator (walk item 5).** No plan job. `lint.yml`'s shard jobs are named `catch-all shard (i/5)` (since PR #6077, recorded by Amendment 14; `(i/4)` by Amendment 8, first `(i/3)`). The names track N: a later change of N renames the shard jobs and changes the count the aggregator expects. Each runs the existing fast-path detect step, calls the helper and uploads a record: its shard id, then either `fast_path` or the module list it ran plus the wrapper's exit code. The aggregator `catch-all (scripts/tests)` runs with `if: always()`. Its logic lives in a tested script, `scripts/ci_aggregate.py` (working name). It is green only if all N records say `fast_path`, or if there are exactly N records with ids 1 to N, all ran, all exited 0, the lists are pairwise disjoint and their union equals the run list: a fresh `catch_all_modules()`, or on an R-ADR0053-08 subset run the pick file (Amendment 9). Anything else is red: mixed records, a missing or duplicate record, a cancelled shard. The script and the pattern land first in PR-ciaccel.Dpc, which keeps the single required name `pre-commit (Tier A enforcement)`.
- **Shadow step (walk item 6).** Each shard attaches its timestamped raw log to its record. The aggregator parses all N logs with PR-0053.5's shared parser; the worst outcome wins. It computes the pick once. It writes the shadow row in a separate step after the verdict step, so the shadow never changes the verdict. The shard records the wrapper's own exit code, not that of `tee` or the timestamper. A run where every shard took the fast path writes no row. Whichever of PR-0053.7 and PR-ciaccel.D lands second places or moves the step into the aggregator.
- **Floor test and map gate (walk item 7).** No move. The floor test stays a catch-all module: it runs once, in its shard, and reads the full list through the wrapper with no module names. `tia_map.py check` stays in `tia-map-publish.yml`, which is not sharded.
- **Canary (walk item 8, for now).** The `main-canary.yml` catch-all stays unsharded. In the canary parity census, the PR shard job is `Mirror("catch-all")` with `RENAMED` and `BODY_DIFFERS("sharded")` on its run step, and the aggregator is `Exempt("aggregator")`. Accepted rationale (presented to and accepted by the operator, not a separate ruling): the canary's single unsharded run is the independent check on the union, since it uses neither the helper nor the aggregator; the new noop job ids get `noop-twin` census rows (Amendment 9).
- **Erosion and order (walk item 10).** A new ninth Class 70 sub-shape, `partition-not-total`: the helper drops or repeats a module, takes an input beyond the sorted run list, i/N and the committed weights file (Amendment 14), a run list other than the full list reaches a call outside the R-ADR0053-08 job, or N is derived from the shards' own output, or the aggregator's union or count check is removed or weakened. Order: PR-ciaccel.Dpc, then PR-ciaccel.D. PR-S3.C is done.

**Not caught, said in place (§6.3).**
- `partition-not-total` is armed (PR-ciaccel.D). It fires only when the shard helper, the aggregator or one of their three tests is deleted or renamed. A helper that drops a module, or an aggregator that stops being default-deny, fires nothing. Amendment 9 adds two arms: it also fires when `scripts/tests/test_lint_catch_all_full_list_only.py` or `scripts/tests/test_lint_docs_noop_catch_all.py` is deleted or renamed, and on an added line in a `.github/workflows/*.yml` other than `lint-docs-noop.yml` that carries `ci_shard_modules.py` with `--modules-file`, or `--expected-modules-file`, or `--needs-job`. `shard-record --modules-file` and comment lines do not fire.
- The aggregator's union check and the helper both read `catch_all_modules()`, so a module that list misses is missed by both. The canary's single unsharded run uses the same wrapper, so it shares that blind spot too. The floor test's own checks of the list are the guard.
- A module the partition drops in PR CI still runs in the unsharded scheduled canary, up to about 4 h 20 min later (Amendment 22: nightly at 02:00 UTC plus up to 7 dispatched runs a day).
- No GitHub `needs` field is known to give per-leg matrix results [unverified]; PR-ciaccel.D confirms this before relying on records.
- The slowest single module's runtime is unmeasured. It sets the floor for any shard's time.

**Flip conditions** (the walk's, not operator rulings).
- The canary catch-all nears its job time limit: shard the canary too (walk item 8). PR-ciaccel.D reads its wall time and limit first.
- ~~A shard measures above the 1.3 tripwire: adopt the heavy-module pin (walk item 3).~~ Superseded by Amendment 14: the pin was never adopted and is dropped. The tripwire itself is the existing advisory warning in `scripts/ci_aggregate.py`, unchanged.
- The split `pre-commit` time, once measured, makes the current N wrong (walk item 4). N went from 3 to 4 on shard test steps reaching the 600 s budget (Amendment 8).
- Record artifacts measurably slow the aggregator: shards parse their own logs instead (walk item 6).

Edge cases (walk notes, not operator rulings):

| Edge | Behaviour |
|---|---|
| A stray shard variable in a developer's shell | No effect: nothing reads one (condition (c) test) |
| One shard re-run alone | The aggregator re-runs; only the first `run_attempt` counts for shadow (Amendment 2) |
| A shard hits its 600 s budget | Non-zero exit code in its record: red |
| A shard hits its 14 min job limit | No record: red |
| Docs-only PR | The noop runs the pick as up to `DOCS_CATCH_ALL_SHARDS` shards, 5 by default, blocking (Amendments 9, 14) |

**Unchanged.** One runner; no selection logic in the wrapper. This ADR's Axes 1–9 and 11–12. R-ADR0053-02 to -08. The floor test, the map gate and the canary's catch-all job.

**Standing axes (walk item 9).** Parallel stack and scaling are walk notes, not rulings; the internalization channel is ruled.
- **Parallel stack (walk note):** no frontend change. Vitest's own `--shard=i/N` is the same kind of split, if `frontend.yml` ever needs it.
- **Scaling (walk note):** `lint.yml`'s N = 5 takes five runners per PR at once (since PR #6077, recorded by Amendment 14; four by Amendment 8, first three); the docs path runs 4 until Amendment 14's build slice. On GitHub-hosted runners that is fine; if CI moves to the ADR-0051 home boxes, re-check N against the box count.
- **Agentic lens:** the likely regression is a "smarter" split: balancing by timings, or feeding the selector's pick into `lint.yml`'s shards to save time (the R-ADR0053-08 job is the one sanctioned subset run, Amendment 9). That is selection under a shard label. Condition (a)'s test pins the helper's inputs and its output for a fixed list. Ruled (internalization option (ii)): PR-ciaccel.D ships a small path-scoped rule file on the helper and `scripts/ci_aggregate.py` that names the partition invariant; PR-0053.5's rule file absorbs it later. No change to CLAUDE.md, hooks, memory, envelopes or the redirect script.

## Amendment 5 — 2026-10-31: check 1 is alarm-only until PR-0053.8b

Operator ruling, 2026-10-30, after three plan-red-team rounds on the PR-0053.8 brief. Decision log `2026-10-31-adr-0053-pr-0053-8-alarm-only.md`. This follows the Amendments 2 to 4 precedent: the passages it changes are edited in place, and this section records why.

**Why.** The red-team's high findings (2, 3, 3 over the three rounds) sat mostly in the path that writes the published map. A check that only alarms cannot poison the map.

**Ruling.**
- **PR-0053.8 ships alarm-only.** `tia-check-pr-miss.yml` runs on a failed PR `lint` run with a read-only token, checks out main only, and runs no PR code. A confirmed miss turns the run red, with one `::error title=tia-miss::` line per module. The map is not changed.
- **PR-0053.8b** adds the automatic untrusting flag (`ci/tia-miss-flag`, prerequisite PR-0053.8). PR-0053.11 now requires it (Amendment 6 moves that to PR-0053.8c).
- **Judged pick.** Axis 7 item 1 first said "runs main's selector against the PR's diff". The check judges the PR run's own pick from its CI shadow row. Its touched files come from GitHub's PR files API. It skips when the PR touches the selector's own paths or the pick carries a push-FULL note kind, so a row that PR code may have built is never judged.
- **Missing data is never a miss.** A rerun, a moved PR head, an absent row, a row that did not run, unknown PR files and unknown main failures all skip.
- **CI shadow-row upload stays.** It is check 1's required input. PR-0053.11 deletes only the audit.
- **Class 70.** `oracle-removed` is armed for all four oracle paths: check 1's two, `tia-check-retrace.yml` and `scripts/tia_retrace.py` (Amendment 7). Amendment 16 / PR-0053.canary-bisect adds the two bisect files, `main-canary.yml` and the label arm (§Coding rules introduced).

**Not caught, said in place (§6.3).**
- A miss on a PR that touches the selector's paths is skipped, so it raises no alarm.
- The alarm is the `tia-miss` lines. A run that turns red from an internal error carries `tia-check-internal` instead, and no one is paged by either.
- A weakened skip rule under a surviving file fires nothing.

**Unchanged.** Axes 1–6 and 8–12. R-ADR0053-01 to -05, -07 and -08. The published map and the untrusted flag's operator-only clearance (R-ADR0053-07).

**Standing axes.** Parallel stack: no frontend change. Scaling: one workflow, no new store. Agentic lens: the likely regression is wiring a map write into check 1 before PR-0053.8b, or treating a skip as a pass. The `tia-miss` line is the only alarm. No change to CLAUDE.md, hooks, memory, envelopes or the redirect script.

## Amendment 6 — 2026-11-01: check 1's write path is built and ships unarmed

Operator approved the design and all plan steps, 2026-11-01. Decision log `2026-11-01-adr-0053-amendment-6-miss-flag.md`. The passages it changes are edited in place, as in Amendments 2 to 5; this section records why.

**Why.** Amendment 5 split the map write out of check 1 because most red-team findings sat in that path. R-ADR0053-06 also requires check 1's token to be read-only. The writer therefore cannot live in check 1.

**Ruling.**
- **Check 1 stays read-only.** `tia_check.py decide --ids-out` writes the miss ids as JSON on exit 1 only, after it prints the `tia-miss` lines; a write failure prints `::warning title=tia-ids-out-failed::` and still exits 1. `tia-check-pr-miss.yml` uploads them as artifact `tia-miss-ids-<run_id>` (`if: failure()`, retention 35 days; the harvest window stays 30 days). Its permissions do not change.
- **The writer is the publish workflow.** New job `flag` in `tia-map-publish.yml` needs trace and publish, and runs on main even when publish is skipped as idle. It has `contents: write` and `actions: read`, and joins job group `tia-map-publish-release`.
- **Harvest, then flag.** `tia_check.py harvest` lists `tia-check-pr-miss.yml` runs with `status=failure` from the last 30 days, downloads each run's ids artifact and writes the sorted unique ids. A miss id names a module that matches `tia_check`'s `_MODULE_RE`, or the placeholder `<invalid-module>`. A gh or API error, or the page cap, exits 2: the step prints the error and the job fails. A malformed artifact, an invalid id or an expired artifact is skipped with an `::error title=tia-harvest-bad-artifact::` or `tia-harvest-expired` line; the good ids are still flagged. A final step of the `flag` job fails the run when `skipped` is non-zero. A failed check-1 run with no artifact (an internal error, or a failed ids write) stays a `tia-harvest-no-ids` warning; that check-1 run is itself red. `tia_map.py flag` validates only the object, `commit` and `untrusted`, not the module files. It merges the ids into the map's `untrusted` list, minus ids already there and minus `cleared_misses`. It never changes `commit`. Exit 0 changed, 3 nothing new, 1 invalid input, 2 error.
- **Unarmed by default.** `policies/tia-settings.json` gains the optional bool `miss_flag`, read by `load_settings`, false when absent. The committed file does not contain it. The operator arms it by adding `"miss_flag": true` in a human-merged PR, the same channel as `enforcement` and `cleared_misses` (R-ADR0053-07). Unarmed, the job prints one `::warning title=tia-miss-flag-unarmed::<id>` per id it would flag and uploads nothing. Armed, it uploads the map with `scripts/graphify_publish_assets.sh`, prints one `::error title=tia-map-flagged::<id>` per new id and exits 1. That red run is the first-flag alarm. Nothing new means no upload. While armed, the later step "Alarm while the map stays untrusted" keeps every scheduled run red with one `::error title=tia-map-untrusted::<id>` per uncleared id (Amendment 13).
- **Ids are durable.** They are pulled from artifacts on every scheduled run (about every 2 hours), so a cancelled or replaced `flag` job loses nothing. Whole main runs are serialised by workflow group `tia-map-publish-main`. The writer runs in schedule context, so Dependabot's read-only token never reaches it.
- **PR-0053.8c arms it** (`ci/tia-miss-flag-arm`, prerequisite PR-0053.8b, gate flag true). It measures the would-flag rate as distinct ids, decides the first-parent walk bound (task row #1745 bucket B), and makes `/start` refresh `.cache/tia/map.json` when its bytes differ. That last step supersedes ruling 2 of `docs/decisions/2026-10-26-adr-0053-pr-0053-6-start-tia-map.md` and is an operator ruling taken in .8c, not here. Then the operator sets `miss_flag: true`. PR-0053.11 depends on .8c instead of .8b.

**Correction 2026-11-05 (PR-0053.8c record):** arming moved to PR-0053.8d; .8c ships the job-log diagnostic and the /start byte-refresh. See the record (`../decisions/2026-11-05-adr-0053-pr-0053-8c.md`).

**Not caught, said in place (§6.3).**
- A red check-1 run that is re-run by hand to a green attempt 2 drops out of the `status=failure` listing, so its ids are not harvested.
- A miss older than 30 days is not harvested. An expired artifact is skipped loudly (`tia-harvest-expired`) and fails the run.
- While unarmed, each id re-warns on every scheduled run for 30 days.
- A weakened `flag` rule under a surviving file fires nothing.

**Unchanged.** Axes 1 to 6 and 8 to 12. R-ADR0053-01 to -05 and -08. The operator-only clearance of the untrusted flag (R-ADR0053-07). Check 1's skip and miss rules.

**Standing axes.** Parallel stack: no frontend change. Scaling: one extra job on an existing workflow, one 35-day artifact per red check-1 run. Agentic lens: the likely regression is giving check 1 a write token, or an agent setting `miss_flag`. No change to CLAUDE.md, hooks, memory or envelopes.

## Amendment 7 — 2026-11-03: checks 2 and 3 are built; their rulings are fixed

Operator rulings R1 to R5, 2026-11-03. Decision log `2026-11-03-adr-0053-pr-0053-9.md`. The passages it changes are edited in place, as in Amendments 2 to 6; this section records why.

**Why.** PR-0053.9 builds checks 2 and 3 (`scripts/tia_retrace.py` with verbs `compare`, `apply`, `probe`; `.github/workflows/tia-check-retrace.yml` with jobs `retrace` and `probe`, daily cron `41 19 * * *` and `workflow_dispatch`; no `pull_request` trigger, operator ruling 2026-11-04). Amendment 3 left two edges open: a `reads_git` flag that differs between the incremental and the full map, and check 3's `routed` scope.

**Ruling.**
- **R1: a `reads_git` mismatch is red in both directions.** `select()` never reads the flag. It has two effects: `tia_map.affected_modules` re-traces every module whose base entry has it set, and `tia_select.is_routed` excuses an unpicked failure of a flagged module as `routed`. Full true, incremental false: the incremental update carried a stale `false` it should have re-traced, which is the stale carry check 2 exists to catch. Incremental true, full false: a flagged module is always re-traced, so both values were measured fresh at the same commit and disagree, which is nondeterminism. It is also the quiet direction, because `is_routed` would excuse that module's real misses in every oracle. The Amendment 3 edge-table row is resolved: check 2 reports it as a map difference, red. Amendment 19 carves out one case: a module retried after being partial in the full map only is retraced in the plain checkout, not a worktree, so its `reads_git` is not compared. Every other module keeps R1 in full.
- **R2: a matching commit is necessary and sufficient for comparison.** The interpreter is pinned (ADR-0052) and the runner label is the same. Check 2 traces at exactly the published map's `commit`. Every remaining difference counts as signal. A commit or interpreter mismatch is an input error, not a difference.
- **R3: check 2 skips a map that is itself a full trace** (`full_at == commit`). It exits 3 and prints why. A skip, not a pass.
- **R4: check 3's `routed` exception applies to every case.** Every case lands as a commit, and a commit is itself a git-state change. This follows Axis 7's text and matches check 1 (R-ADR0053-06). Amendment 3 axis 3a, the R-ADR0053-06 summary, the sketch row, the Rollout row and the propagation-registry row scoped it to "the git-state case" only; that contradiction is removed.
- **R5: check 3 drops the git-state case.** Measured 2026-11-03 at map commit `613219788`: all 60 `reads_git` modules passed at baseline, and more than 20 git-only changes (tags, branch and notes refs, moving `origin/main`, local config, hooks, an extra worktree, merge commits, commit subjects) made 0 of them newly fail. Caveat: measured on local Python 3.12; the map was traced on 3.14. A case that cannot break anything would be `vacuous-case` red every day, and under R4 a future git-sensitive test would mostly print as `routed` anyway. Check 3 keeps seven cases: deleted file, child-process-only script, expected-absent file added, mode change, and the three proven mutations.
- **Partial asymmetry.** `select()` always runs partial modules. A module that is partial or timed out in the full map but not in the incremental map is red: the selector under-selects. The reverse, or both, is a note. Amendment 19 (built, slice PR-0053.c2-retry, draft PR #7850): a module partial, not timed out, in the full map only is first retraced once, serially, at most 3 per run (more is red with no retry). It is green, with a `::notice`, only if the retrace is not partial and its four path sets equal the incremental entry's; anything else is red. A timed-out module stays red with no retry.

**Implementation decisions** (not rulings).
- **No flake filter in check 3.** The Axis 8 line "a flaky failure counts as a miss" stands. (Amendment 21 narrows that line for check 1 and criterion 2 only; check 3 still has no flake filter.)
- **`vacuous-case`.** A probe case with zero newly failing modules is red.
- **`probe-unreadable`.** Any `full:` pick line, or an unparseable or timed-out catch-all run, is red.
- **Push-FULL `pick-note:`.** A note kind that push mode turns into FULL is a note-pass with a warning.
- **Second checkout.** The recorder and selector run from a second checkout at the map's commit, so they are the code that built the published map.

**Not caught, said in place (§6.3).**
- The R5 measurement ran on Python 3.12; the map was traced on 3.14. Whether a 3.14 run changes it is `[unverified]`.
- Check 3 without a git-state case cannot see a module that breaks through git alone; the scheduled `main-canary` catch-all is the backstop (Amendment 3).
- Class 70 `oracle-removed` watches `tia-check-retrace.yml` and `scripts/tia_retrace.py` by path (PR-0053.9 step 6); a hollowed `compare` or `probe` under a surviving file fires nothing.

**Unchanged.** Axes 1 to 6 and 8 to 12. R-ADR0053-01 to -05 and -07 to -08. Check 1's skip and miss rules. The published map and the untrusted flag's operator-only clearance (R-ADR0053-07).

**Standing axes.** Parallel stack: no frontend change. Scaling: one workflow, no new store; cost of check 3 drops from 8 to 7 probe runs (about 7 × 11 min, `[inferred, not measured]`). Agentic lens: the likely regression is re-adding a git-state case that prints `routed` every day, or treating a `reads_git` mismatch in one direction as noise. No change to CLAUDE.md, hooks, memory, envelopes or the redirect script.

## Amendment 8 — 2026-11-04: the catch-all runs as four shards

Operator decision, 2026-11-04. Decision log `2026-11-04-adr-0053-catch-all-four-shards.md`. The passages it changes are edited in place, as in Amendments 2 to 7; this section records why.

**Why.** Shard test steps reached the 600 s budget. Measured 2026-11-04 with `gh`:
- Twelve latest `lint.yml` runs on main, non-cancelled shard test steps: 214–599 s. Run 41794982858 (`3f20764b2`) shard 1/3 took 599 s.
- PR #5308 adds two test modules, which moves modules between shards. Its run 41799458149 hit the budget on shard 3/3 in both attempts (wrapper exit 124; jobs 669 s and 681 s), with no failing test in the log.

**Ruling.**
- **N = 4** (`lint.yml`: N = 5 since PR #6077, recorded by Amendment 14). Shard jobs are `catch-all shard (i/4)`; the aggregator expects 4 records. Round-robin at `--of 4` gave 117 modules per shard (measured 2026-11-04 on branch `ci/catch-all-four-shards`). The workflow and its shape test change in the same PR (`lint.yml`, `scripts/tests/test_lint_catch_all_job_shape.py`, `SHARDS = 4`).
- **Budgets unchanged.** 600 s per shard test step, 14 min per shard job.
- **Conditions (a) to (d) of Amendment 4 unchanged.** Round-robin stayed at the time; since Amendment 14 (PR-0053.w1) the split is greedy by weight and round-robin is superseded. It is still a pure function of the sorted list and i/N, now with the committed weights file.

**Not caught, said in place (§6.3).**
- The 1.3 tripwire (walk item 4; the pin is walk item 3) was already over when this was ruled: 599 / 423 s mean ≈ 1.42 in run 41794982858, and at least 600 / 373 s ≈ 1.61 in run 41799458149 attempt 1. The heavy-module pin stays the escape hatch, not adopted (superseded by Amendment 14). A fourth shard lowers every shard's load but does not fix the imbalance.
- Nothing checks the count against the budget. A later module addition can push one shard back to 600 s; the symptom is a red shard with wrapper exit 124.
- `lint.yml` states N in four places (the matrix list, `SHARDS` three times). The shape test pins them all to 4; a change of N must edit both.

**Unchanged.** Axes 1 to 12. R-ADR0053-01 to -08. Amendment 4's walk items 1 to 3 and 6 to 10. The canary catch-all stays unsharded.

**Standing axes.** Parallel stack: no frontend change. Scaling: four GitHub-hosted runners per PR, not three (`lint.yml`: N = 5 since PR #6077, recorded by Amendment 14); if CI moves to the ADR-0051 home boxes, re-check N against the box count. Agentic lens: the likely regression is a cached N = 3, for example a job name `catch-all shard (i/3)` or a 3-record expectation. The shape test fails on either. `scripts/tia_check.py` matches the shard name for any N. No change to CLAUDE.md, hooks, memory, envelopes or the redirect script.

## Amendment 9 — 2026-11-05: a shard partitions the run list

Operator rulings R1 (2026-11-04) and R2 (2026-11-05) on the PR-0053.10 brief, and the axes of `docs/decisions/2026-11-05-adr-0053-amendment-9-partition-of-the-run-list.md`. The passages it changes are edited in place, as in Amendments 2 to 8. This section records why.

**Why.** R-ADR0053-08 makes the noop's `catch-all (scripts/tests)` run the selector's pick (Axis 9). Run in one job, every test takes about 1225 s of module time. That cannot fit one 600 s shard budget, so the pick must be sharded (R2). Amendment 4 (a) allowed only the full list as a shard's input.

**Ruling.**
- **Run list.** It is either the full module list, or, in the R-ADR0053-08 job of `lint.yml` (`lint-docs-noop.yml` until PR-0055.7), the selector's printed pick, unmodified. On an Amendment 10 skip there is no run list and no shard runs. The pick script validates the pick and routes anything bad to FULL. It never filters, sorts, truncates or appends.
- **Partition.** Shard i's list is a pure function of the sorted run list and i/N, filled greedily by weight over the committed weights file since Amendment 14 (PR-0053.w1); the round-robin this bullet first ruled is superseded. The shards are disjoint and their union equals the run list. Every name in the run list is in a fresh `catch_all_modules()`.
- **N.** N comes from the pick job: `min(DOCS_CATCH_ALL_SHARDS, len(run list))` on a subset run, `DOCS_CATCH_ALL_SHARDS` on FULL, read by `scripts/tia_ci_pick.sh` through the `--print-docs-shards` flag of `scripts/ci_shard_modules.py` (5 by default; Amendment 14, built in PR-0053.w3; the 4 was hardcoded before). The matrix and the aggregator's `--of` read that one value. N is never derived from records, matrix results or `needs`.
- **Aggregator.** It stays default-deny on every shard's result and on N. On a subset run it checks the union against the pick file, and every name in that file against a fresh `catch_all_modules()`. On FULL it reads no file. Extra `needs` jobs add to `catch-all-shard`; they never replace it.
- **`lint.yml` stays full-list only.** A test (later step of PR-0053.10) pins that its shard and verdict calls carry no run-list flag. Selection still happens only in the selector. *Reversed by Amendment 16 for `lint.yml` PR runs once `pr_ci_enforcement` is on; push to main stays full-list only. PR-0053.pr-ci-scope-impl inverts the pin; it does not delete it.*
- **Blocking (R1).** A failing picked test fails the noop's required check, whatever `enforcement` says in `policies/tia-settings.json`. `enforcement` keeps governing pre-push selection (PR-0053.11). This is not enforcement under Axis 8: the noop ran no `scripts/tests` module before, so the pick only adds coverage.
- **Sharded (R2).** The noop shards like `lint.yml`: same setup, budgets and record shape. An `if: always()` aggregator keeps the required name.
- **Class 70.** `partition-not-total` now also covers a run list other than the full list reaching a shard or verdict call outside the R-ADR0053-08 job, a run list that differs from the printed pick, and an N derived from the shards' own output. Its two added arms: it also fires when `scripts/tests/test_lint_catch_all_full_list_only.py` or `scripts/tests/test_lint_docs_noop_catch_all.py` is deleted or renamed, and on an added line in a `.github/workflows/*.yml` other than `lint-docs-noop.yml` that carries `ci_shard_modules.py` with `--modules-file`, or `--expected-modules-file`, or `--needs-job`. `shard-record --modules-file` and comment lines do not fire.

**Not caught, said in place (§6.3).**
- The union check on a subset run proves the shards cover the pick, not that the pick is right. Check 1 sees no miss on a noop row (`row.unpicked` is empty), so the scheduled `main-canary` catch-all is the backstop for an unpicked failure on a docs-only PR, up to about 4 h 20 min later (Amendments 4, 22).
- A run-list flag on a YAML continuation line, in an env var or in a reusable workflow fires no line arm. The `lint.yml` pin test covers `lint.yml` itself.
- A flaky picked test blocks a docs PR (accepted under R1).

**Unchanged.** One runner; no selection logic in the wrapper or the shard helper. Amendment 4 condition (c) and walk items 1, 3, 4, 6 to 9. `lint.yml` N = 4 (Amendment 8) (`lint.yml`: N = 5 since PR #6077, recorded by Amendment 14). R-ADR0053-02 to -07. The canary stays unsharded.

**Standing axes.** Parallel stack: no frontend change. Scaling: up to 4 shard runners (docs path: now up to 5; Amendment 14, built in PR-0053.w3) plus 2 jobs per docs PR, cost unmeasured. Agentic lens: the likely regression is a cached "the pick saves time" applied to `lint.yml`. The `lint.yml` pin test and the Class 70 arms land with later steps of PR-0053.10; the rule file names it. No change to CLAUDE.md, hooks, memory, envelopes or the redirect script.

## Amendment 10 — 2026-11-05: a fast path for low-risk docs PRs

Operator ruling 2026-11-05, Option A of `docs/decisions/2026-11-05-adr-0053-amendment-10-docs-fast-path.md`. The passages it changes are edited in place, as in Amendments 2 to 9. This section records why.

**Why.** A docs-only PR takes about 8 to 9 minutes of CI (PRs #5431 and #5432, `gh pr checks`). The pick selects every module: it diffs from the map's commit L (Axis 2), and any file main added under `scripts/` or `scripts/tests/` since L touches a directory all 473 modules list. Most docs PRs only touch folders few tests read.

**Ruling.**
- **Skip rule.** If every change in the PR's own diff (merge-base with `origin/main` to HEAD) is an add or a modify under `docs/decisions/`, `docs/tasks/`, `docs/plans/`, `docs/research/`, `docs/transcripts/` or `.claude/memory-snapshot/` (Amendment 11 adds `docs/project/`, `docs/runbooks/` and the exact file `docs/index.md`), the pick job emits mode `skip`. Any delete, any rename or any other path keeps the R-ADR0053-08 pick.
- **One tested constant.** The folder list and the skip check live in one tested function. Its test pins the folder list. `docs/adrs/`, `docs/specs/` and `docs/reference/` stay off it: many sync tests read them.
- **Aggregator.** On `skip` the required `catch-all (scripts/tests)` stays default-deny: it passes only when every shard is `skipped` and the pick job is `success`.
- **Pre-commit.** The `pre-commit (Tier A enforcement)` job, `tasks.py validate` and the memory-link gate included, stays required and blocking.

**Not caught, said in place (§6.3).**
- An allowlisted-folder PR that breaks a test reading that folder merges green. The scheduled `main-canary` catch-all or the next full run catches it, within about 4 h 20 min (Amendment 22), and the failure first shows there. Amendment 3 accepts the same residual for `reads_git` modules.
- Class 70 `fail-to-full-narrowed` watches net-removed `route_full` lines; a new skip route beside them fires nothing. The pinned test on the one skip function is the guard.

**Rejected.** B (diff from the merge-base) reverses Axis 2. C (ignore main's directory-listing noise) saves about half as much at a cost close to B's and amends Axes 2 and 3. A plus B: A covers the frequent PRs; ADR, SPEC and reference PRs keep L..HEAD coverage.

**Unchanged.** The selector and its diff base (Axis 2), `lint.yml`, the run-list partition (Amendment 9), N = 4 (`lint.yml` 5 since PR #6077; docs path 4 until Amendment 14's build slice), R-ADR0053-01 to -07. Until the build PR lands, the noop runs the pick as before.

**Standing axes.** Parallel stack: no frontend change. Scaling: saves about 25 runner-minutes per allowlisted PR [measured on #5431/#5432: four shards at about 4 to 8 min each] (docs path: now up to 5; Amendment 14, built in PR-0053.w3). Agentic lens: the likely regression is widening the list "because it is just docs" to `docs/adrs` or `docs/reference`; the pinned constant and R-ADR0053-08 name that. No change to CLAUDE.md, hooks, memory, envelopes or the redirect script.

## Amendment 11 — 2026-11-05: the docs fast path also covers index, project and runbooks

Operator ruling 2026-11-05: "docs/index.md in #5466, a decision close-out that also edited docs/project/roadmap.md. docs/runbooks/, in #5470. Must go the fast path as well." Decision log: `docs/decisions/2026-11-05-adr-0053-amendment-11-docs-fast-path-widen.md`. The passages it changes are edited in place.

**Ruling.**
- **Wider list.** The Amendment 10 skip rule now also accepts an add or modify under `docs/project/` or `docs/runbooks/`, and of the exact file `docs/index.md`. The file match is equality, not a prefix: `docs/index.md.bak` and `docs/indexes/x.md` keep the pick.
- **Two tested constants.** The folder list and the one-file list live in `scripts/tia_ci_pick.sh`, and `docs_only_diff()` decides. Their tests pin both as exact sets.
- **Still off.** `docs/adrs/`, `docs/specs/` and `docs/reference/`: many sync tests read them.

**Measured, not used to change the scope.** From the published map (commit `e8b6b1d`), modules that open, stat or list the new paths: `docs/index.md` 5 (4 stat, 1 open), `docs/project` 8, `docs/runbooks` 9. Same accepted risk as Amendment 10: a PR that breaks one of those readers merges green, and the scheduled canary or the next full run catches it within about 4 h 20 min (Amendment 22).

**Unchanged.** The aggregator, the pre-commit job, the selector and its diff base, `lint.yml`, N = 4 (`lint.yml` 5 since PR #6077; docs path 4 until Amendment 14's build slice), R-ADR0053-01 to -07.

## Amendment 12 — 2026-11-06: a missing own file drops its entry, not the map

Operator rulings 2026-11-06: shape A (drop at selection, no new reason code), and record it as Amendment 12. Decision log: `docs/decisions/2026-11-06-adr-0053-own-file-missing-drop.md`.

**What changed.** `scripts/tia_select.py:_full_reason` now applies `tia_map.drop_missing_own_files` (pure) to the published map before `tia_map.parse_map`. A module whose own file is missing under the PR tree loses its entry. Fix commit `6ec78c3da`.

**Why.** `parse_map` rejects the whole map when any listed module's own file is missing (`scripts/tia_map.py:_own_file_problems`), so the selector printed `bad-schema` and ran FULL. PR #5422 deleted 7 mapped test modules. The map from publish run 42044894519 had 0 problems at its own commit `e8b6b1d92` and 7 at the #5422 merge tree `0c3b9940d`, with `scripts/tia_map.py` unchanged between them. All 5 `outcome:full:bad-schema` check-1 skips since 2026-10-31 trace to PRs #5422, #5448 and #5439 on 2026-11-05. The effect was safe (FULL) but wasted CI and blinded check 1 for about 2h15m per merge plus the deleting PR's life [measured 2026-11-06 by the coordinator's delegated investigation].

**All-dropped guard.** If the drop would remove every entry, nothing is dropped, so a wrong root or an empty checkout still reports `bad-schema`.

**Safety.** A module absent from the map is picked (R-ADR0053-04): a rename's new name runs, and a deleted module has nothing to run.

**Unchanged.** The publisher (`update`, `prepare_publish`), `check` and the retrace validators. No `R-ADR0053-NN` meaning changes, and the six shadow FULL reasons (R-ADR0053-05) stay. `bad-schema` no longer fires for a missing own file, unless every entry would drop (then the map is left unchanged and `bad-schema` still fires). Accepted residual: a malformed entry or garbage key whose own file is also missing is now dropped silently, where it used to give `bad-schema`.

**Open.** Dropping entries shrinks the `widely_read_paths` 50% denominator, which can change which paths count as widely read [inferred from code, not measured].

## Amendment 13 — 2026-11-07: a flagged map stays loud; check 3 probes ignore the flag; check 2's budget is 9000 s

Operator rulings 2026-11-07, after nightly `tia-check-retrace.yml` run 42407600644 failed. Decision log: `docs/decisions/2026-11-07-adr-0053-amendment-13-persistent-flag-alarm.md`.

**R1: split the signals.**
- **(a) The flagged state stays red.** While `miss_flag` is armed, every scheduled `tia-map-publish.yml` run goes red until the operator clears the id via `cleared_misses`. New `flag`-job step "Alarm while the map stays untrusted" prints one `::error title=tia-map-untrusted::<id>` per id in the published map's `untrusted` list that `cleared_misses` does not name. Unarmed, it is silent. The first-flag alarm (`tia-map-flagged`, per new id) is unchanged. Commit `446c8dc5e`.
- **(b) Check 3 probes ignore the flag.** The step "Pick tests for the modified tree" in `tia-check-retrace.yml` selects against a probe-local copy of the published map with `untrusted` set to `[]`. The Judge step still reads the original. Production selection still goes FULL on a flagged map (R-ADR0053-05). The published map and `cleared_misses` are untouched, and clearing stays operator-only (R-ADR0053-07). Commit `282f86b40`.

**R2: check 2's budget.** `TRACE_TIMEOUT` is 9000 s, with job `timeout-minutes: 175`. Commit `d68d908ff`. Raised 2026-11-13 to 9600 s and 185 min (decision (`../decisions/2026-11-13-tia-publish-trace-headroom.md`)).

**Evidence** (measured 2026-11-07 by the coordinator from the cited run logs).
- Run 42407600644 printed `trace exceeded its 5400 s budget (rc=124)` at module 468/479. On the 455 modules shared with run 42057759719 (2026-11-05), total time went from 3964 s to 5147 s.
- All 7 probe jobs printed `selector returned full:untrusted` after the PR 5771 check-1 miss flagged the map.
- The first-flag alarm fires only on the flagging run (`if: changed == 'yes' && armed == 'yes'`). Publish runs 42401253056 and 42410979750 were green while the map was still flagged.

**Why R1(b) is not Class 70 `untrusted-map-accepted`.** That sub-shape protects production selection. Production selection still goes FULL on a flagged map, and R1(a) keeps the flagged state loud.

**Unchanged.** `tia_map.py flag`, harvest, the publish job, the production selector, the six FULL reasons, `TRACE_KILL_AFTER` (300 s) and R-ADR0053-07. No `R-ADR0053-NN` is added or removed.

## Amendment 14 — 2026-11-10: shards are filled by measured weight; `lint.yml` keeps five

Operator rulings 2026-11-10, one axis per turn (ADR-0005), task rows #1854 and #1855. Decision log: `docs/decisions/2026-11-10-adr-0053-amendment-14-weighted-shards.md`. The passages it changes are edited in place, as in Amendments 2 to 13; measured figures in Amendments 8 to 11 keep their values and carry scoped tags: "(`lint.yml`: N = 5 since PR #6077, recorded by Amendment 14)" where `lint.yml` is meant, "(docs path: still 4; Amendment 14 rules 5, not yet built)" for the docs path, and a combined tag where a line covers both.

**Why.** Round-robin by sorted name moves every later module to a new shard when one module is added. On PR #6077 (2026-11-09) shard 4/4 passed its 600 s budget (runs 42691816037 and 42691815644, as cited in commit `1da40032e`; not re-measured here). Reproduced: replaying round-robin at N = 4 on the 28 passed rows' measured module times gives a worst shard of 602 s (Evidence). The 600 s budget caught it loudly, so no test was missed; the cost was a blocked PR and an unplanned change of N, the second after Amendment 8. The 1.3 tripwire is measured: `scripts/ci_aggregate.py` `_tripwire()` (`_SLOW_RATIO = 1.3`, added in `b125b39ca`) compares each ran shard's record `duration_s`, the whole seconds of its test step (`timeout` plus the wrapper plus the `stamp` tee), and prints `::warning::` when the slowest exceeds 1.3 times the mean of at least two shards; it never changes the verdict. Both workflows call it through `shard-verdict`. It is advisory only, so Amendment 8's readings of 1.42 and 1.61 warned and changed nothing; the pin they were meant to trigger was never adopted.

**Recorded retroactively.** PR #6077 raised `lint.yml` to 5 shards as a stopgap, with no amendment: commits `1da40032e` (matrix `[1..5]`, `SHARDS: 5`, job name `(i/5)`, `SHARDS = 5` in `scripts/tests/test_lint_catch_all_job_shape.py`) and `8d87661f1` (canary census re-pin). `lint-docs-noop.yml` and `scripts/tia_ci_pick.sh` stayed at 4.

**Ruling.** Build state: Axis 1, the weights file `scripts/ci_shard_weights.json`, its `compute` script and its shape test are built (PR-0053.w1). `CATCH_ALL_SHARDS` and its equality test `CatchAllShardCountSourceTests` in `scripts/tests/test_lint_catch_all_job_shape.py` are built (PR-0053.w2). `DOCS_CATCH_ALL_SHARDS`, its print flag, the override test `DocsCatchAllShardsRuleTests` and the docs path at up to 5 shards are built (PR-0053.w3). The `refresh` entry point, the 10% threshold, the quiet-week skip and the 5xx retry are built (PR-0053.w4). The refresh workflow `.github/workflows/ci-shard-weights-refresh.yml` is built (PR-0053.w5) and runs weekly on Wednesday at 14:00 UTC and on dispatch (PR-0053.w6; 2026-11-11 and 2026-11-12 rulings, decision log).
- **Axis 1, assignment.** `scripts/ci_shard_modules.py` fills shards greedily: modules sorted by weight, heaviest first, name breaking ties, each to the currently lightest shard. Weights come from a committed file of seconds per module, `scripts/ci_shard_weights.json`. A module the file lacks gets the median weight computed from the file at assignment time; no separate default is stored. Condition (a) of Amendment 4 now reads: a pure function of the sorted run list, i/N and the committed weights file. The heavy-module pin list (Amendment 4 walk item 3) is superseded.
- **Axis 2, weights source and refresh.** Built (PR-0053.w1): `scripts/ci_shard_weights.py compute` takes, per module, the median of `module_seconds` over the newest K = 7 qualifying `lint.yml` shadow rows (`tia-shadow-<run>-1`): first attempt, not excluded, wrapper exit 0, no failures, and timing at least 90% of the catalog, its test for a full-list row. Weights are rounded to 0.1 s with a 0.1 s floor. It finds the rows by walking `lint.yml` pull-request runs through `tia_shadow.collect`, not through the repo artifact listing, which stops at 1000 entries of all kinds. With fewer than 7 qualifying rows `compute` exits 1 and writes nothing. Built (PR-0053.w4): the `refresh` entry point skips that week's refresh and logs why, and retries `gh` on 5xx; the seed walk died once on `gh: HTTP 503` after about 33 min [reported by the w1 run, not re-measured], and the seed ran through a wrapper that added retries. The file is `scripts/ci_shard_weights.json`: under `docs/` its refresh PR would take the `lint-docs-noop.yml` fast path and never run the full list. Built (PR-0053.w5; scheduled weekly on Wednesday at 14:00 UTC in PR-0053.w6, after one dispatched run measured the token's rate limit, 2026-11-12 ruling in the decision log): a workflow runs the script over a rolling 3-day `--since` window, on a branch named `chore/ci-shard-weights-refresh-<12 hex>`, closes superseded refresh PRs without deleting their branches, and opens a PR only when the new weights cut the predicted heaviest shard by more than 10% (built in `refresh`, PR-0053.w4). The test is a balance test: the current split and the new split are both timed with the new weights, and `refresh` writes iff (T_cur - T_new) / T_cur > 0.10. A uniform slowdown that leaves the split unchanged writes nothing. The workflow follows `.github/workflows/tasks-index-compose.yml`: the job runs in the `reconcile-app` environment, mints a GitHub App token (`actions/create-github-app-token`, `RECONCILE_APP_ID` / `RECONCILE_APP_PRIVATE_KEY`) and opens the PR as the App, because a PR opened with `github.token` fires no `pull_request` CI; the in-job `github.token` then enables `gh pr merge --auto --merge`, so the PR merges on all-green CI. The gate is a shape unit test, built: the `_comment` key first and exact, the other keys sorted, values positive and finite, and `load_weights` succeeds; catalog coverage and stale keys are printed, never failed. The `_comment` key says in place how the file changes (JSON has no comments).
- **Axis 3, N for `lint.yml`.** N = 5, constant `CATCH_ALL_SHARDS` in `scripts/ci_shard_modules.py` (built, PR-0053.w2); `lint.yml` mirrors it as literal 5s, tied by a test. The operator chose headroom over saving a runner. The existing 1.3 warning in `scripts/ci_aggregate.py` stays as built: advisory, never red.
- **Axis 4, docs path.** Same weighted helper. A second constant, `DOCS_CATCH_ALL_SHARDS = CATCH_ALL_SHARDS` (an alias, not a literal), drives both routes of `scripts/tia_ci_pick.sh` through a print flag: FULL runs `DOCS_CATCH_ALL_SHARDS` shards, a subset run `min(DOCS_CATCH_ALL_SHARDS, len(run list))`. Either constant can change alone in an incident. A test holds `DOCS_CATCH_ALL_SHARDS` to the bare name `CATCH_ALL_SHARDS`, or to an integer literal with a same-line `# override: <reason, task row>` comment. `CatchAllShardCountSourceTests` in `scripts/tests/test_lint_catch_all_job_shape.py` (built, PR-0053.w2) ties `lint.yml`'s static matrix, its `SHARDS` env values, the shard job name and `SHARDS` in that test file to `CATCH_ALL_SHARDS`. N is still never derived from records (Amendment 9). An unreadable or non-positive N exits the pick job 1, which reds `catch-all (scripts/tests)`; there is no fallback literal (operator ruling 2026-11-11).
- **Axis 5, Class 70 `partition-not-total`.** The helper may read the committed weights file; any other input (timings read at CI time, an artifact, the network, an env var, a weights-path flag) is still the erosion. On delete or rename, the arm list adds `scripts/ci_shard_weights.json`, `scripts/ci_shard_weights.py` and `scripts/tests/test_ci_shard_weights.py` (built, PR-0053.w1), and `scripts/tests/test_lint_catch_all_job_shape.py`, the constant-equality test (built, PR-0053.w2); the alias-or-override test `DocsCatchAllShardsRuleTests` is built (PR-0053.w3); the arm list also adds `.github/workflows/ci-shard-weights-refresh.yml` and its shape test `scripts/tests/test_ci_shard_weights_refresh_workflow.py` (built, PR-0053.w5). The existing 1.3 warning tests (`test_tripwire_warns_above_ratio`, `test_tripwire_silent_at_ratio`) are already covered: their file, `scripts/tests/test_ci_aggregate.py`, is an armed path. Editing a constant's value or the weights file's content does not fire: both are routine operator edits.
- **Axis 6, text drift (row #1855).** Current-state text is edited in place: Amendment 4 condition (a) and walk items 3 to 5, 7 and 10, its edge table and scaling note, Amendment 9's Partition and N bullets, R-ADR0053-01 with its sketch and standards rows, and the "Not covered" paragraph.

**Evidence** (measured 2026-11-10 by the walk, from `tia-shadow` artifacts via `gh`).
- Artifact retention is 90 days (repo setting; each artifact's `expires_at` is 90 days after creation).
- A green full-list row times every module: run 42770163960, 492 modules (the catalog's 492), 1466.5 s in total. A row whose shard timed out times none (`build_row` skips the logs on a timeout exit code). The `main-canary` catch-all runs unstamped, so it gives no per-module time.
- Run-to-run spread, over 8 full-list `ran` rows: total 1143 to 1498 s; the heaviest module, `test_memory_closeout_pr`, 64 to 105 s. Reasoning, not a measurement: that spread is why K is 7, not 1.
- Out-of-sample check: 76 attempt-1 rows listed (the artifacts API stops at 1000 artifacts of all kinds, so the sample spans only 2026-11-09 to 11-10), 30 full-list `ran`, 28 passed (`wrapper_rc` 0, no failures). Weights from the older 14, tested on the newer 14: worst slowest shard 396 s (max/mean 1.10) at N = 4 and 341 s (1.14) at N = 5. Round-robin on the same rows: 602 s at N = 4 and 445 s at N = 5.

**Not caught, said in place (§6.3).**
- The out-of-sample gap was about one day. A week-old weights file, the refresh cadence, is untested.
- Nothing expires a literal override of `DOCS_CATCH_ALL_SHARDS`. Its reason names a task row, so review sees it when that row closes.
- The shape test does not check that the weights are current. The refresh workflow (built, PR-0053.w5; weekly on Wednesday at 14:00 UTC and on dispatch, PR-0053.w6) and the existing 1.3 warning are the only signals; a stale file still ends at the 600 s budget, as before.
- A content edit to the weights file that zeroes or skews weights fires no erosion arm. The partition stays total; only balance suffers, and the warning shows it.

**Unchanged.** The 600 s test-step budget and the 14 min job limit. Amendment 4 conditions (b) to (d) and walk items 1, 2, 6, 8 and 9. Amendment 9's run list and blocking rules. Amendments 10 and 11's fast path. The canary stays unsharded. R-ADR0053-02 to -08. No `R-ADR0053-NN` is added or removed.

**Standing axes.** Parallel stack: no frontend change. Scaling: five runners per PR in `lint.yml` today; the docs path runs up to five, up from 4 (PR-0053.w3, built); if CI moves to the ADR-0051 home boxes, re-check N against the box count. Agentic lens: the likely regression is "read the latest shadow artifact at CI time for fresher weights", which turns the partition into an input the review never saw. The helper's `PurityTests` (PR-0053.w1) pin no weights-path flag and no network or env read; `.claude/rules/test-impact-selection.md` names it. No change to CLAUDE.md, hooks, memory, sub-agent envelopes or the commit-message redirect script.

## Amendment 15 — 2026-11-11: the noop skips its catch-all on a mixed PR

Operator rulings 2026-11-11, one axis per turn (ADR-0005). Decision log: `docs/decisions/2026-11-11-adr-0053-amendment-15-mixed-pr-skip.md`. The passages it changes are edited in place, as in Amendments 2 to 14. Built in PR-0053.mx.

**Why.** A mixed PR changes docs and at least one path outside `lint.yml`'s `paths-ignore` (`.claude/memory-snapshot/**`, `docs/**`, `**/*.md`). Both workflows fire, and both emit `catch-all (scripts/tests)`. `lint.yml` stays full-list only (Amendment 9), so whenever it runs it covers every module the noop could pick; the noop's shards add no coverage. *Amendment 16 lets `lint.yml` PR runs run a push-mode pick once `pr_ci_enforcement` is on. That pick is a superset of the noop's [inferred from code], so the skip still holds; see §Amendment 16, "Interaction with Amendment 15".* Reported by the coordinator on 2026-11-11 and not re-measured here: PRs #6312 and #6288 each ran 5 shards in both workflows, and over 21 hours mixed PRs were 24 of 60 noop runs but 671 of 920 billed noop minutes. The weekly saving, about 2,500 to 5,000 billed minutes, is an estimate [unverified]. The operator wants this lean: CI run count becomes the bottleneck once CI moves to the ADR-0051 home boxes. The noop beside full lint on mixed PRs was first measured as an unintended duplicate in `docs/decisions/2026-10-21-stream-ci-lint-job-split.md`; nothing records it as deliberate.

**Ruling.**
- **Axis 1, the witness (Option A).** The noop's pick job emits mode `skip` when one A or M row of the PR's own diff (merge-base with `origin/main` to HEAD) is a witness: a path that certainly matches none of `lint.yml`'s three `paths-ignore` globs. The matcher errs toward "ignored": a path ending `.md` in any letter case, or under `docs/` or `.claude/memory-snapshot/`, never witnesses. One witness is enough, which is how GitHub's `paths-ignore` fires a workflow.
- **Axis 2, doubt (Option A).** All five must hold, or the pick runs: (1) `GITHUB_BASE_REF` is `main`, and absent counts as doubt; (2) the diff read without a git error; (3) it is non-empty; (4) it has at most 200 rows; (5) one witness exists. R, C, D and T rows never witness and never block. Each failed condition prints its own `tia_ci_pick: no mixed skip (<reason>)` stderr line. Condition (1) closes a stacked PR: GitHub tests `paths-ignore` against the PR's base branch [unverified: from GitHub's docs, not measured here], the script diffs against `origin/main`, so a witness that lives in the parent branch would skip the noop while `lint.yml` stays silent. Condition (4) keeps a margin under GitHub's documented 300-file limit on path filters [unverified: from GitHub's docs, not measured here].
- **Axes 3 to 7, defaults accepted.**
  - The rule is `lint_runs_full_diff()` in `scripts/tia_ci_pick.sh`, beside `docs_only_diff()`, run after it.
  - A parity test pins both `paths-ignore` blocks of `lint.yml` (`pull_request` and `push`) to exactly the three globs the matcher was written for. It is a pin, not a glob emulator: a trigger change turns it red and re-opens this amendment. *Amendment 22 closes the push half: `lint.yml` has no push trigger, so the test pins the `pull_request` block only. The mixed-PR skip reads only the `pull_request` block and is unchanged.*
  - Mode `skip` is reused, so the aggregator's `skip-verdict` is unchanged. A distinct stderr line, `tia_ci_pick: SKIP (lint.yml runs full: <witness path>)`, tells the two skip routes apart; its wording is an implementation default, not part of the operator's ruling. *Under Amendment 16, "runs full" reads as "runs the full list, or a push-mode pick that is a superset of the noop's pick"; PR-0053.pr-ci-scope-impl decides whether the wording changes.*
  - No throwaway PR first. A red `lint.yml` beside a green noop already happens today for `pre-commit (Tier A enforcement)`, so the skip adds no new exposure of that kind. PR-0053.mx is itself a mixed PR; its own CI run is the proof that the route executed (CLAUDE.md §6.4).
  - No new Class 70 arm.

**Not caught, said in place (§6.3).**
- Deleting the parity test, or adding a skip outside the two functions, fires no Class 70 sub-shape. The pinned tests are the guard.
- The ruleset's handling of a red `lint.yml` beside a green noop of the same name is unmeasured. The pending case is measured once (memory `reference_github_required_check_waits_for_all_same_named_runs.md`, n = 1).
- GitHub's path-filter treatment of renamed and copied files is unverified; excluding R and C rows from witnessing is what makes it not matter.
- A PR whose base is changed after it opens re-runs neither workflow (default `pull_request` types).

**Flip conditions.** Withdraw the mixed-PR skip if a mixed PR merges without a `lint.yml` run, or if a canary red traces to a skipped mixed PR. Re-walk it if `lint.yml`'s triggers change; the parity test makes that loud.

**Unchanged.** `docs_only_diff()` and its two constants (Amendments 10, 11). `route_full`, the `full` mode write and the aggregator's job-level `if: always()`. The `partition-not-total` pins. `lint.yml` full-list only (Amendment 9; *reversed by Amendment 16 for `lint.yml` PR runs once `pr_ci_enforcement` is on*). The noop's `pre-commit (Tier A enforcement)` job. R-ADR0053-01 to -07. No `R-ADR0053-NN` is added or removed.

**Standing axes.** Parallel stack: no frontend change. Scaling: removes the noop's shard jobs from every mixed PR with base `main`; that is the point of the amendment. Agentic lens: the likely regressions are an "every row" predicate copied from `docs_only_diff()`, a prefix match standing in for `**/*.md`, the noop's two `paths:` globs used instead of `lint.yml`'s three, a renamed path or a `--no-renames` A row counted as a witness, an unset `GITHUB_BASE_REF` read as `main`, and a skip on an unreadable diff. PR-0053.mx pins each as a failing test. `.claude/rules/test-impact-selection.md` names the rule. No change to CLAUDE.md, hooks, memory, sub-agent envelopes or the commit-message redirect script.

## Amendment 16 — 2026-11-12: PR CI runs the pick; the scheduled canary is the miss detector

Operator ruling 2026-11-08 ("Canary will do full; local and PR CI will decrease scope based on selection"), then one axis per turn (ADR-0005): Axis 1 on 2026-11-08, Axes 2 and 3 on 2026-11-09, Axis 4 on 2026-11-12. Decision log: `docs/decisions/2026-11-12-adr-0053-amendment-16-pr-ci-scope.md`. The passages it changes are edited in place, as in Amendments 2 to 15. PR-0053.pr-ci-scope-impl is built (2026-11-19); PR-0053.canary-bisect and PR-0053.pr-ci-enforce are still ruled, not built.

**What it reverses.** The TL;DR line "CI's full run stays as the unscoped backstop", Axes 11–12, and Amendment 9's "`lint.yml` stays full-list only". The canonical R-ADR0053-08 text still says "`lint.yml` stays full-list only". It is edited, with its standards row, in PR-0053.pr-ci-scope-impl, so that `scripts/check_adr_standards_sync.py` sees both in one PR. Until then, and until the operator sets `pr_ci_enforcement`, `lint.yml` PR runs stay full.

**Why.** Once PR CI runs only the pick, unpicked modules never run on a PR. Check 1 and Axis 8 criterion 2 both detect a miss as an unpicked module that ran and failed, so they lose their input on scoped runs. Something on main must take over per-change miss detection, and PR CI needs a gate of its own, because pre-push may stay unenforced for a while (operator note, 2026-11-09).

**Axis 1 — the canary of record.** The scheduled `main-canary.yml` `catch-all` job is the canary. The ruling does not depend on cadence: it ran nightly when ruled, and since Amendment 22 it runs nightly plus up to 7 dispatched runs a day. It runs the full list, stricter than `lint.yml` (`RAINBOW_EXPECT_CATCHALL_PREREQS=1`), and it is the only full run that follows every merge. Docs and memory merges get no `lint.yml` push run (`paths-ignore`). The job gets its own failure-issue label and dedup, so an open issue from another canary job cannot hide a catch-all failure. Push-to-main `lint.yml` stays full but best-effort: it has no miss-detection role. *Amendment 22 removes the push trigger.*

**Axis 2 — a canary-found miss.** A red canary catch-all starts a bisect.

*Operator-ruled (2026-11-09):*
- **Window and re-run scope.** The bisect covers the merges on main since the previous canary run. It re-runs only the failing modules, in the `lint.yml` PR environment.
- **Miss.** A module is a miss when the blamed PR's own pick excluded it and that PR's CI was green.
- **On a miss.** The bisect comments on the blamed PR and opens a `tia-miss` issue. It never auto-reverts.
- **Past retention.** A miss older than the pick's retention (90 days: the shadow row's repo default) is still reported, with the PR shown as unknown.
- **The `untrusted` flag is not automatic.** Running FULL across the fleet costs too much CI, so the operator, or later an agent the operator names, decides from the level of degradation. The bisect never writes the map or `policies/tia-settings.json` (R-ADR0053-07). A miss found by check 1 on a full PR run still goes through Amendment 6's `flag` job, unchanged.
- **Report.** The `tia-miss` issue carries a degradation report. Any threshold for flagging is advisory text only; no code reads it.

*Architect-proposed, not operator-ruled; settled in PR-0053.canary-bisect:*
- **Window walk.** First-parent.
- **Verdicts.** One per failing module:
  - `miss` (as ruled above; the pick is read from the PR's shadow row);
  - `combined-merge`: passes at each single merge and at the PR head alone, and fails only once they are combined;
  - `canary-only`: passes in the `lint.yml` environment;
  - `flake-suspect`: passes when re-run at the blamed merge, or fails at its first-parent predecessor on a fresh run;
  - `unattributable-retention`: the ruled "PR unknown" case, never read as "no miss".
- **Report contents:**
  - per run: the canary run id, the window's merge SHAs and their count, and the failing modules;
  - per failing module: the verdict, the blamed PR and merge SHA, whether its pick excluded the module, and whether its PR CI was green;
  - the missing map edge: the changed path the module actually reads, from one `strace -f` run of that module at the blamed merge;
  - exposure: later PRs in the window, and open PRs, that touch the same path;
  - over 30 days: distinct misses and distinct missing edges, misses per merged PR, whether this edge or module missed before (from the `tia-miss` ids and `cleared_misses`), and whether check 2 reported a difference on the same edge.
- **Advisory threshold wording** [judgement value, not measured]: consider flagging `untrusted` when an edge misses a second time, or when 2 or more distinct misses fall within 7 days.

**Axis 3 — the gate for PR CI.** *Amendment 23 waives the four conditions below, the runner-seconds criterion included; the operator ruled the switch on 2026-11-27.* A separate key, `pr_ci_enforcement`, in `policies/tia-settings.json`, operator-only under R-ADR0053-07. Pre-push keeps `enforcement`. Either can be switched on alone. Switch-on (PR-0053.pr-ci-enforce) needs all four:
1. Axis 8 criterion 1, as written.
2. Axis 8 criterion 2, met on full `lint.yml` runs **before** the switch, because the switch ends that evidence. It still waits on PR-0053.flake-not-miss and PR-0053.c2-false-positive.
3. Axis 8 criterion 3, as written.
4. In place of criterion 4 for PR CI, a runner-seconds criterion. It is measured over `lint.yml` rows with full timings only, excluding noop rows, whose timings cover only the pick. Per-shard setup is counted, because a pick does not shrink it. PR-0053.saving-dedupe builds the measure: it dedupes by head SHA and splits stale-map rows from fresh-map rows. The threshold is set when that measure exists [not yet ruled].

After the switch, the canary bisect is the miss monitor. A scoped `lint.yml` shadow row is tagged `scoped` and excluded from criterion-2 evidence. Check 1 still judges a PR run that went FULL. Pre-push criterion 4 (median push saving at least 300 s, 0 s over 480 rows on 2026-11-08) does not gate PR CI. (`scoped` = the plan's mode was `subset`; row schema `/2`: Amendment 20 Axis 3)

**Axis 4 — sharding a pick in `lint.yml`.**
- `lint.yml` reuses the docs path's pick → plan → shards → aggregator pipeline (Amendment 9, R-ADR0053-08).
- The `lint.yml` pick runs `tia_select.py pick --mode push`, so every `PUSH_FULL_REASONS` value goes FULL. The docs path keeps `--mode shadow`.
- `scripts/tia_ci_pick.sh` checks the event and the switch itself, default-deny: mode `subset` only on `pull_request` with `pr_ci_enforcement` true. Anything else goes through `route_full`. One job serves PR and push-to-main runs, so the check lives in the tested script, not in a YAML `if:`.
- Each record carries its FULL reason.
- N is `min(CATCH_ALL_SHARDS, len(run list))` (operator ruling 2026-11-12). `CATCH_ALL_SHARDS` (5 today) reaches `tia_ci_pick.sh` through its alias `DOCS_CATCH_ALL_SHARDS` (Amendment 14).
- `scripts/tests/test_lint_catch_all_full_list_only.py` is inverted, not deleted. It asserts that a run-list flag appears in `lint.yml` only behind the pick job's plan.
- Break-the-input tests on `tia_ci_pick.sh`: each of these must give mode `full`: `GITHUB_EVENT_NAME=push`, `GITHUB_EVENT_NAME=schedule`, an unset event, `pr_ci_enforcement` false or absent, every `PUSH_FULL_REASONS` value, and a `full-also:` line.
- **Own-gate changes run FULL.** A PR's own CI reads `policies/tia-settings.json` and `scripts/tia_ci_pick.sh` from the PR head. So a PR that flips `pr_ci_enforcement` (the `.pr-ci-enforce` PR itself, or an accidental edit) or edits the pick machinery would otherwise be judged by its own scoped run. This is an accidental case under CLAUDE.md's gate threat model, not an adversarial one. The rule: a PR whose diff touches any of these runs FULL:
  - `policies/tia-settings.json`. Already a push-mode `self-read` FULL trigger: `load_settings` opens it inside `_recording`, and it was a top push-FULL trigger in the 2026-11-08 audit (16 picks).
  - `scripts/tia_ci_pick.sh`, `scripts/ci_shard_modules.py`, `scripts/ci_aggregate.py` and `.github/workflows/lint.yml`. These are **not** self-read: the selector process never loads, opens or spawns them [inferred from `derive_self_read` in `scripts/tia_select.py`, not measured].
  - The selector's own Python files are already self-read through `_loaded_sources`.
  The list is an explicit, tested constant in `tia_ci_pick.sh`, checked before the selector runs, so it does not depend on the derived set. (Amendment 20: before the plan's selector only, not the shadow step's; `lint` profile only; the noop is unchanged on these paths. Its fourth round adds `scripts/tia_map.py` as a sixth path and routes an empty diff to FULL; its fifth round adds `scripts/tia_select.py`, `scripts/tia_fetch_map.sh` and `scripts/tests/_catch_all_modules.py`, nine paths in all, and moves the event check before the diff read. Amendment 23 note: the list now holds the pick's own files plus everything they import in the repo, and `scripts/ci_shard_weights.json`; `scripts/tests/test_tia_own_gate_closure.py` keeps it complete) A break-the-input test gives each listed path a one-line diff and asserts mode `full`.
- The pick job checks out with `fetch-depth: 0` and sets up the pinned interpreter. Otherwise `base-absent` or `interpreter` goes FULL on every run: safe, but the saving silently disappears.

**Class 70.** `partition-not-total`: the added-line arm's exception (`_TIA_NOOP_WORKFLOW` in `scripts/erosion_check.py`) becomes a two-file allowlist, `lint-docs-noop.yml` plus `lint.yml`. A run-list flag in `main-canary.yml` still fires. New arms fire:
- when the event and switch test is deleted or renamed;
- when the event check or the `pr_ci_enforcement` check is net-removed from `tia_ci_pick.sh`, the same pattern as the `route_full` arm.

`oracle-removed` gains the bisect workflow and its script, and a net removal of the catch-all canary's own label step. All of these land with their build slices.

**Evidence** (measured 2026-11-08 to 11-09 by the walk, with `gh`).
- Push-to-main `lint.yml` runs, 2026-11-03 to 11-08: 84 of 200 `cancelled`. The cause is `concurrency: lint-${{ github.ref }}` with `cancel-in-progress: true`. Whether their catch-all shards had already finished is not measured.
- `tia-check-pr-miss.yml` acts only when `workflow_run.event == 'pull_request'`. The lint shadow step runs only on `pull_request`.
- The catch-all canary's issue step skips whenever any `main-canary-failure` issue is open. Issue #5880 (backend) was open on 2026-11-08. The canary run was red on 7 of the 8 nights to 2026-11-08 from other jobs, and the catch-all job was green on all 8.
- Catch-all canary job time over 14 nightly runs, 2026-10-26 to 11-08: 786 to 1524 s, all green. The job's budget comment gives 1560 s.
- Merged PRs per day, 2026-10-25 to 11-08: 20 to 124, median 62. A bisect over 124 merges takes at most 7 steps (arithmetic: ⌈log2 124⌉ = 7, not measured). Each step runs only the failing modules; its cost is not measured.
- `/fix-nightly` does not diagnose a red catch-all canary. `_classify_canary` in `scripts/nightly_fix_intake.py` matches no prefix for `scripts/tests catch-all canary`, so it returns `CLS_UNKNOWN_JOB` / `ESCALATE` (read from the code, not run against a red job). **Fixed since** (PR #8275): `_classify_canary` now handles the catch-all job and returns a fixable class when the log names failed modules; the text above is the evidence at the time.
- `lint.yml` catch-all shard setup before the test step: 47 to 86 s per shard. Measured by the walk from the job timings of 6 recent green `lint.yml` PR runs (24 shard jobs, 2026-11-08/09); no in-repo record holds it.
- The `lint.yml` shadow upload sets no `retention-days`, so a PR's pick lives for the repo default of 90 days (Amendment 14). The walk's earlier "7 days" was the record and log artifacts' retention, not the shadow row's.
- The 2026-11-09 sample of 17 full `lint.yml` rows: 8 picked all 491 modules. Reproduced as a stale map (diff base = map commit) plus adds under `scripts/` and `scripts/tests/`, which every module lists: expected behaviour and a design gap, queued as PR-0053.listed-dir-add and PR-0053.saving-dedupe.
- The saving from running the pick in `lint.yml` is not measured. The 2026-11-08 estimate of about 13% of runner time, about 260 runner-min/day, is INFERRED.

**Interaction with Amendment 15.** The mixed-PR noop skip rests on `lint.yml` covering every module the noop could pick. After this amendment `lint.yml` runs a push-mode pick over the same map and diff. Push mode only adds FULL routes to `select()`, so its pick is a superset of the noop's [inferred from code, not measured]. Amendment 15's flip conditions stand.

**Not caught, said in place (§6.3).**
- The canary bisect runs only when the canary catch-all is red. A miss in a module the canary skips, or one hidden by a canary-only failure in the same module, is not seen.
- Detection lags by up to one canary interval. A PR merged with a miss is caught after merge, never before.
- A scoped run that goes FULL for an avoidable reason (`dirty` from an earlier step, `interpreter`) stays green and saves nothing. Only the runner-seconds measure shows it.
- Check 1 is dormant on scoped runs. A green or absent check 1 after the switch is not evidence of no misses (CLAUDE.md §6.4).

**Open question, not decided** (*closed by Amendment 23: waived, no sample*). Whether a deterministic 1/k sample of PR runs (for example, PR number mod k) stays FULL after the switch, to keep check 1 and criterion 2 alive at a cost of 1/k of the saving. The operator holds it.

**Unchanged.** R-ADR0053-01 to -05, and -06's checks. One row-schema change: a scoped `lint.yml` shadow row is tagged `scoped` and excluded from criterion-2 evidence. That touches the Axis 8 row schema and check 1's input (R-ADR0053-06), and PR-0053.pr-ci-scope-impl builds it, with -06's text and standards row. Amendment 6's `flag` job and `miss_flag`. The docs path's mode, N and skip rules (Amendments 9 to 11, 14, 15). The 600 s shard budget. Pre-push selection and `enforcement` (PR-0053.11). The canary stays unsharded and full.

**Standing axes.**
- **Parallel stack:** no frontend change.
- **Scaling:** a scoped PR run saves test time but keeps every shard's setup. The bisect adds a few small jobs per red canary. If the canary moves to several runs a day, its cost scales with N.
- **Agentic lens.** The likely regressions:
  - copying the docs path's `--mode shadow` into `lint.yml`, so a selector edit gets a scoped run;
  - an event guard written as a YAML `if:` that a refactor drops, so push to main goes scoped;
  - flipping `pr_ci_enforcement` by citing the pre-push audit, or `enforcement` by citing the PR-CI audit;
  - reading a green check 1 after the switch as "no misses";
  - setting `untrusted` because the advisory threshold tripped;
  - computing the CI saving over noop rows.

  R-ADR0053-09's tests and the separate key cover the first three. The ADR text and `.claude/rules/test-impact-selection.md` (updated in the build slices) cover the rest.
- **Internalization:** the rule file names R-ADR0053-09 and -10 at build. No change to CLAUDE.md, hooks, memory, sub-agent envelopes or the commit-message redirect script.

## Amendment 17 — 2026-11-12: an import-only listing picks only the modules that looked up the name

Operator rulings 2026-11-12, one axis per turn (ADR-0005). Decision log: `docs/decisions/2026-11-12-adr-0053-amendment-17-listed-dir.md`. Queue row: PR-0053.listed-dir-add (this docs-only PR). The passages it changes are edited in place: the Axis 3 table, R-ADR0053-03 and -04 with their sketch and standards rows, and the Rollout table. **Status: the recorder is built (PR-0053.listed-dir-recorder, 2026-11-13); the pick rule is built (PR-0053.listed-dir-select, 2026-11-19). Axes 2, 5 and 6 describe the built design.**

**Problem.** Axis 3 picks a module when a file is added or deleted in a directory it listed. Every module lists `.`, `scripts` and `scripts/tests`, so any add or delete directly in them picks every module. Those listings come from Python's import system scanning `sys.path`, not from test code. They are still a real dependency: a new file there can shadow an import.

**Axis 1 — what the recorder records.** An injected hook wraps the import path finder. Per module it records:
- each lookup as (in-repo path entry, name), misses included;
- the directories that non-importlib frames listed (the IMMEDIATE caller frame decides; round-2 finding C1).

**Axis 2 — the pick rule.** An add or delete in directory d picks module m when either holds:
- d is not proven import-only for m; or
- m looked up the change's import key in d.

The import key is the first path component below d. A directory gives its name; this covers regular and namespace packages. A file gives its name minus one suffix from `importlib.machinery.all_suffixes()`. Strip the longest matching suffix. A shorter match leaves a '.' in the key, which no lookup name holds. A file with no import suffix matches no lookup. A delete stays covered by `opened`: a module that imported the file opened it. `select()` and `is_routed` narrow; `affected_modules` (the re-trace set) and `update`'s wide-change count pass `narrow_listed=False` and stay broad, as do created or removed `change.dirs`. `is_routed` builds a one-entry probe map without `import_suffixes`, so it matches with `all_suffixes()` alone, which can only match FEWER keys than the union (every suffix starts with `.`, lookup names hold none); on one machine its verdict equals the union-based one, but `tia_check`, `tia_retrace` and the shadow audit run `all_suffixes()` on their own machine, so across machines the asymmetry errs to a miss, the safe side.

**Axis 3 — mechanism.**
- *Hook.* Each map rebuild makes a throwaway venv (`--system-site-packages`) with a `.pth` hook, and traces every module through the venv's python. The generated `.pth` embeds a fresh per-rebuild log directory (`mkdtemp`, outside the repo), so the hook still survives `-I` with an empty environment. Log files are named by pid plus start time, and the reader accepts only logs whose pid and start time belong to that module's own strace process tree (operator revision R1, 2026-11-12: parallel worktrees and self-hosted runners could otherwise leave stale or reused-pid logs that inflate counts and narrow the pick wrongly). The venv and the log directory live outside the repo tree.
- *Evidence match* (replaces a per-pid marker). The hook logs (native thread id, dir) for each real import-side `os.listdir` event, not cached lookups. A strace listing (t, d) is import-only when the hook logged exactly as many import listings of (t, d) as strace shows, and no code listing (operator revision R2, 2026-11-12: a surplus could hide a code listing of the same (t, d)). Any torn or unparseable log line marks the whole module unmatched. An unmatched non-partial module gets `import_only: []` and `lookups: {}` (no dir proven import-only, today's rule), so it still carries both keys and passes `check`; a partial entry gets neither key. Anything unmatched counts as code. A listing seen only through an fd resolves via `/proc/self/fd`, or counts as code.

**Axis 4 — schema.** The map stays `schema_version` 2; the new keys are additive.
- Map level: `import_suffixes`.
- Per module: `import_only`, the dirs proven import-only. Absent means today's rule. And `lookups`: dir to sorted names, only for `import_only` dirs.
- Readers use `.get()`. Wrong types, or `lookups` keys not in `import_only`, make the selector treat the entry as absent, which gives today's rule; `check` asserts these cases. The selector matches against the union of the map's `import_suffixes` and its own `all_suffixes()`.
- `_why_full` forces a full rebuild (reason `base-lacks-import-suffixes`, checked after the interpreter-mismatch reason) when the base map lacks `import_suffixes`.
- `tia_map.py check`: when the map has `import_suffixes`, every non-partial entry needs both keys. Partial entries are exempt. Hook health (operator ruling R-S1, 2026-11-12) is not in `check`, which is pure over the map and holds no log evidence. The recorder asserts it after tracing, before `check` and the map write: the rebuild fails when a non-partial module has zero hook-logged import listings of `.` (every module lists `.`), or when a hook log write failed. `check` validates the new keys' types and that `lookups` keys equal `import_only`. It also checks `import_suffixes` (a non-empty list; each entry starts with '.', is at least 2 characters, and has no '/' or NUL) and each lookup name (non-empty; no '.', no '/', no Unicode Cc, Cs, Zl or Zp character).
- Hook health, root-process rule (operator ruling, 2026-11-13). "A hook log write failed" means a `.failed` marker from any process in the module's strace tree, or the module's ROOT traced venv-python process (the first venv-python `execve` without `-S`) has no header log. A child venv-python process with no header (`python --version`, or a child killed before `site` loads) is not a failed write: its listings have no hook counterpart, so the per-(thread, dir) count rule evicts those dirs from `import_only`. A silently lost hook is lost in the root process too (same venv), so the root check still catches it. A child-wide header rule failed rebuilds on `subprocess.run([sys.executable, '--version'])`.

**Axis 5 — Class 70.** The select PR narrows the listed-set test in `change_driven_modules`. That removes an `isdisjoint(entry[...])` line, so `trigger-narrowed` fires once. The PR carries a strict-shape commit body and a decision-log entry. The same PR then extends `trigger-narrowed` to the net removal of:
- a line naming the quoted key `import_only` or `lookups` (subscript or `.get()` form: `["']import_only["']`, `["']lookups["']`) or `\bimport_suffixes\b`, in `scripts/tia_map.py` or `scripts/tia_select.py` (accepted cost: recorder and `check` lines in `tia_map.py` also trip it);
- the `def` line of the name-match helper;
- the `all_suffixes()` union line;
- the count-match line (`match_listings`, `if runs[(tid, d)] != imported[(tid, d)]:`) in `scripts/tia_listed.py`, not the hook; or the hook's `<frozen importlib` immediate-caller frame check in `scripts/tia_import_hook.py` (not an any-frame-on-the-stack test).

No arm covers removing the venv or the `.pth` hook; see the residual below. Built in `.listed-dir-select` (`scripts/erosion_check.py`, `_tia_selection_safety_removed`).

Residual (operator ruling A, 2026-11-19): no arm watches the fallback clauses that keep the narrowing safe: the `key is None` and `d not in lookups` tests in `narrowed_out` / `_listed_hit` (`scripts/tia_map.py`), and the `set(lookups) == set(import_only)` and `isinstance` checks in `import_lookups`. Removing one fires nothing in Class 70. The guard is the ratified ADR-0032 property `scripts/tests/test_tia_select_properties.py` (both bounds), which fails in CI.

**Axis 6 — tests.**
- *Selector fixture tests (14).* A glob reader is still picked. A shadowing add. An `import_module` lookup. An `-I` child listing stays unmatched (here: a CODE listing made by an `-I` child, logged side code; the selector fixture is an entry whose `import_only` lacks d; twins: `scripts/tests/test_tia_record_e2e.py::ImportHookProbes::test_venv_python_child_listing_keeps_dir_out` and the `-I` default listing fixture in `scripts/tests/test_tia_listed.py`; the hook survives `-I`, since `tia_listed._has_no_site` tests only `S`). A file with no import suffix picks only code listers. A package dir add. A namespace dir add. A foreign-arch `.so`, matched through the suffix union. No keys gives today's pick. A truncated `import_only` restores the broad pick. A delete of a resolved import, picked through `opened`. One import listing plus one code listing of the same (t, d) stays unmatched. A torn log line gives today's rule. A malformed-key entry gives today's rule.
- *Recorder and check test.* Per R-S1 the hook-health assertion runs in the recorder, before `check` and the write, and fails the rebuild on zero import listings of `.`. Built and tested in PR-0053.listed-dir-recorder (`TestHookHealth`); `.listed-dir-select` adds none.
- *Real-run probes (4).* A namespace `__init__` add, picked via `not_found`. Listings from an fd, a fork, an exec and a thread count as code. The `check` gate. Repo paths touched are identical with the hook on and off.
- *Property (ADR-0032).* The new pick is a subset of today's pick, and equal to it when the keys are absent. It needs architect ratification and a mutation proof. `change_driven_modules` is in `scripts/tia_map.py`, which the root `pyproject.toml` `[tool.mutmut] paths_to_mutate = ["scripts/", ".claude/"]` covers (read 2026-11-12); that config is the authoring-time property-proof stub with no weekly mutation run (`pyproject.toml:1-7`).

**Axis 7 — bookkeeping.** Amendment 17 lands first, as the docs-only PR-0053.listed-dir-add. PR-0053.pr-ci-scope-impl rebases on it; the shared spots (the TL;DR list, the Rollout table) take appends only. Two build slices follow:
- `.listed-dir-recorder`: venv, hook, keys, `check` gate, the recorder's hook-health assertion (R-S1), `_why_full` reason, a propagation-registry row (built 2026-11-13; the roster glob `scripts/tia_*.py` already covers the new files). Precondition: an untraced run of every module, hook on against hook off, gives the same outcome.
- `.listed-dir-select`: pick rule, Class 70 extension, tests, and the narrowed dirs on the shadow row. They are not a push FULL reason. Precondition (operator ruling 2026-11-12): from the first published map that has the new keys, for each of `.`, `scripts` and `scripts/tests`, count the modules whose listing of that dir is not proven import-only. Proceed if at least one dir is under 50% of modules; if all three are at or above 50%, close `.listed-dir-select` as not worth it and keep the recorder.
  - `select()` applies the narrowed rule in both shadow and push mode; only the shadow row's `narrowed_dirs` field is shadow-only. The narrowed dirs are that field (sorted, deduplicated, written only when narrowing removed at least one module from the final pick, carried on `Selection.narrowed_dirs`), never in `full_triggers` or `pick_notes`: a pick-note would zero criterion 4's saving (`tia_shadow._saving` returns (0,0) for any row with `pick_notes`). Amendment 16's pin that the push pick is a superset of the shadow pick, owned by PR-0053.pr-ci-scope-impl, still holds, because both modes share `change_driven_modules`.

**Evidence** (measured by the walk on 2026-11-12, on the deployed 2026-11-12 map; probe outputs are not committed).
- Every module (501 to 502) lists `.`, `scripts` and `scripts/tests`. An add or delete directly in them picks all. A control add under `docs/` picks 6.
- The three listings come from importlib's `FileFinder`: an audit hook saw one `os.listdir` each, called from an importlib frame (the immediate caller, not merely a frame somewhere on the stack). About 8 test modules also glob `scripts/tests` from code, for example `scripts/tests/test_catch_all_modules.py:26` [count approximate].
- The import listing is a real dependency. `sys.path` is [`scripts`, repo root, stdlib, site-packages]. Adding a raising `scripts/hypothesis.py` turned `test_mutation_pragma_grew_properties` from OK (skipped) to failing.
- A failed import lookup leaves no syscall naming the module (strace: 0 hits), so `not_found` cannot capture it. That is why Axis 1 records lookups in-process.
- Payoff, over 59 days and 2592 first-parent merges: 182 had an add or delete directly in the three dirs. Of those, 159 (6.1% of all merges) were not FULL for another reason and picked all 501 solely through this trigger; with it off, 153 of those 159 drop below half the modules. The pick sizes of the `select()` run with the trigger off, over those 159, have a median of 18% of modules and a p90 of 26% of modules. Measured from the payoff run's raw rows. Approximate: today's map applied to historical diffs.
- No map reader rejects unknown keys. `tia_map check`, `tia_select pick` and `tia_shadow._load_map` gave identical results with injected keys.
- Hook probe. A venv with a `.pth` keeps the repo's `sys.path` order. Repo paths touched were identical with the hook on and off: 529 = 529 distinct paths for `test_catch_all_modules`, re-counted 2026-11-12 from the strace outputs. The hook survives `-I` with an empty environment. It does not load under `-S`. Creating the venv took 0.11 s [illustrative — one run, dev container].

**Not caught, said in place (§6.3).**
- *Removing the venv or the `.pth` hook fires no Class 70 arm.* It fails safe: with no hook log every listing is unmatched, counts as code, and the pick falls back to today's broad rule. The key-presence check alone does not catch a silent hook failure, which yields valid but empty keys. The recorder therefore asserts hook health before `check` and the write (see Axis 4, R-S1). Reproduced in PR-0053.listed-dir-recorder: a removed `.pth` failed the rebuild and wrote no map.
- A child run with `-S` loads no `.pth`, so it logs no import listings. Its listings count as code: safe, but they save nothing.

**Consequences.**
- About 6% of merges stop picking every module; with the trigger off, those runs pick a median of about a fifth of the suite (6 of the 159 stay above half) [inferred from the payoff figures above, not measured in CI].
- The recorder gains a venv and a hook per rebuild. The trace cost is not measured.
- An older map, or one built without the hook, keeps today's pick. Nothing narrows until a map with the keys is published.

**Unchanged.** Schema version 2. Axis 3's other three rows. The re-trace set (`affected_modules`). The FULL triggers and their reasons (R-ADR0053-05). Every other rule.

**Standing axes.**
- **Parallel stack:** no frontend change.
- **Scaling:** the saving grows with the share of merges that add files under `scripts/`. The hook's cost scales with the module count.
- **Agentic lens.** The likely regressions:
  - "simplifying" the pick to the `lookups` match alone, so a code lister in an import-only dir is no longer picked;
  - matching the key with only the selector's own `all_suffixes()`, so a foreign-arch `.so` matches nothing;
  - treating an absent `import_only` as "no listing" instead of "today's rule";
  - adding `listed-narrowed` to the push FULL reasons, or to a kind list that auto-passes a check: `tia_check._PUSH_FULL_KINDS`, `tia_retrace._NOTE_KINDS`, `SHADOW_FULL_REASONS`, `PUSH_FULL_REASONS` hold no `listed-narrowed`, and a listed kind would auto-pass check 3.

  The fixture tests, the subset property and the Class 70 extension cover the first three; the selector tests cover the fourth.
- **Internalization:** `.claude/rules/test-impact-selection.md` gains the new paths and keys at build (`.listed-dir-recorder`). No change to CLAUDE.md, hooks, memory, sub-agent envelopes or the commit-message redirect script.

## Amendment 18 — 2026-11-15: the recorder traces with two parallel worker processes

Operator rulings 2026-11-13 to 2026-11-15, one axis per turn (ADR-0005). Decision log: `docs/decisions/2026-11-15-adr-0053-amendment-18-trace-workers.md`. Queue row: none yet; the build is one PR on branch `perf/tia-trace-shards`. R-ADR0053-03 and its sketch and standards rows are edited in place. **Status: ruled, not yet built. Worktree isolation (Axis 2) is unmeasured; the branch-only gate run (Axis 14) measures it.**

**Problem.** A full trace is serial. On GitHub-hosted runners it took 2575 to 6523 s over four runs of the same runner type, against a 9600 s budget. A CI probe (run 43434305846; 2 vCPU AMD EPYC 7763, 7.7 GiB) traced 20 modules in 583 and 567 s serial against 358 and 355 s with two isolated processes, with 0 entry differences. 509 modules untraced took 1841 s against 1428 s, with 0 outcome differences. That probe isolated its workers with `git clone --local` (`tia_parallel_probe.py:107` on branch `origin/ci/tia-parallel-probe`), not with worktrees.

**Axis 1 — topology.** Isolated processes on one runner, not separate jobs.

**Axis 2 — isolation unit.** A trace worker is one OS process, not a thread. The parent starts each worker as a separate Python process in its own detached `git worktree add` outside the checkout. It also gives each worker its own `TMPDIR`/`TMP`/`TEMP`, `HOME` (with `.gitconfig`), XDG cache and config dirs, and `PYTHONPYCACHEPREFIX`. Runtime asserts: every worktree is at the same HEAD and clean; the dirs are distinct; shared refs and config are unchanged afterwards. Any failed assert fails the run. R-ADR0053-03's "alone" means one module per traced process tree, not one at a time on the machine. Clones are rejected: three `reads_git` modules fail in a fresh clone (origin/main remap) [inferred, not reproduced]. **Worktree isolation is unmeasured.** The probe used clones. Until the gate run (Axis 14) traces every module serial against K=2 with worktree workers, this is a ruling, not a result.

**Axis 3 — worker count.** Constant `TRACE_WORKERS = 2`. The run uses `min(TRACE_WORKERS, os.cpu_count(), len(retrace))` and prints it.

**Axis 4 — partition.** One shared queue, heaviest first by `ci_shard_weights.json`. The weights affect speed only. The weights file stays out of `TRACER_INPUTS`.

**Axis 5 — hook venv.** One per worker. The run fails if the workers' `import_suffixes` differ.

**Axis 6 — merge.** In-process, through `update`'s existing assembly. It refuses unless the workers' module lists are disjoint, their union is the retrace list, every worktree is at the checkout HEAD, hook health holds over all modules, and the full `check` passes.

**Axis 7 — incremental.** Unchanged. The parent decides mode, affected set and carry. Only the retrace list is queued.

**Axis 8 — process control and failure.** The parent talks to each worker over stdin and stdout: it sends one module, reads one result, and sends the next. On any failure it sends SIGTERM to every worker's process group, then SIGKILL, and writes nothing. Failures are a hook-health failure, a crash, a signal and an isolation assert. A module timeout stays a partial entry, not a failure. All or nothing.

**Axis 9 — budgets.** `TRACE_TIMEOUT` stays 9600 s and the job stays 180 min, with the per-module bounds. The gate run measures per-worker peak RSS. If it exceeds about 80% of RAM, stop and revisit K.

**Axis 10 — retrace parity.** Retrace runs the published map's own `tia_map.py`. It goes parallel once a worker-built map is published. No workflow change; the budgets are already equal.

**Axis 11 — cost and concurrency.** No change. No new jobs or runners; concurrency groups are unchanged. Runner minutes fall about 1.6x on full traces [measured in the probe, clones]. Workers make no API calls.

**Axis 12 — erosion and tests.**
- Serial-against-K=2 differential on a fixture repo, with real `strace`: identical entries.
- One test per merge refusal: overlap, missing module, wrong-commit worktree, hook health, `check`.
- One test per isolation assert: non-distinct dirs, shared refs or config changed, dirty worktree.
- Kill one worker: both stop, no map.
- `TRACE_WORKERS == 2` and the min rule.
- Class 70: new arms under the existing `partition-not-total` sub-shape. They fire on removing the merge's disjoint-and-complete check, an isolation assert, the kill-all logic or the differential test. No new sub-shape. The new worker code joins `TRACER_INPUTS`; the weights file stays out.

**Axis 13 — internalization.** `.claude/rules/test-impact-selection.md`, through `policies/claude-rules-roster.yaml` only. No CLAUDE.md line. It states: "alone" is one module per traced process in its own worktree and dirs; worktrees, not clones, and why; all or nothing; weights affect speed only and stay out of `TRACER_INPUTS`.

**Axis 14 — rollout.** One PR with `TRACE_WORKERS = 2`: code, tests, this amendment and its decision record, and the rule lines. The gate workflow is branch-only and is removed before merge. Before merge it runs on a real runner and traces all modules serial, then K=2. Merge only if there are 0 entry differences, per-worker peak RSS is below about 80% of RAM, and the K=2 run finishes inside 9600 s. After merge, watch the first publish; retrace follows (Axis 10).

**Not caught, said in place (§6.3).** Probe 43434305846 measured clones, not worktrees. Until the gate run, no number here covers worktree workers.

**Gate finding, 2026-11-15 (operator-accepted).** Tracing in a detached worktree changes `reads_git` for some modules against a plain checkout. In a worktree `.git` is a file, and `rainbow_paths.py:_linked_worktree_primary` resolves it into the common git dir, so 8 modules gain the flag (it only over-selects); `test_refactor_check_ledger.py` walks `.git` only when it is a directory, so 1 module loses a false-positive flag. The operator accepted (2026-11-15) that the merge criterion is 0 entry differences other than `reads_git`, `execve_ok` and `unresolved` counts, with partial verdicts still required to match; the gate lists those separately. The recorder now checks ignore status with and without a trailing slash, so git-ignored dir paths drop out of `listed` and `not_found` whether or not the dir exists (a dir-only pattern such as `.claude/worktrees/` ignores an absent dir only with the slash). This also changes the serial map slightly; such paths can never appear in a diff, so selection is unaffected. Separately, the shared-refs isolation assert can fail a local K=2 run on a busy multi-session box (observed); it has not failed on a CI runner.

**Final gate run, 2026-11-15 (operator-accepted).** CI run 43751887805, head 80c9bf362, traced serial and then K=2 on one 2-vCPU runner and passed. 1 of 525 modules differed beyond the accepted fields: `scripts.tests.test_telemetry_dashboard_workflow` recorded 1 unresolved path under K=2 and 0 serially, so it became partial. The cause was not reproduced locally (7 loaded runs, 0 differed). A partial module is always picked (the selection loop in `scripts/tia_select.py`), so the effect is extra test runs, never lost coverage. The operator accepted this residual on 2026-11-15. It recurred in nightly check 2 (run 43942305943) as "partial in the full map only"; Amendment 19 answers it with one serial retrace in check 2, not by excusing the flip. Measured on that runner: K=2 took 1841 s against 2617 s serial; per-worker peak RSS was at most 11% of RAM. The gate workflow was removed before merge, so nothing compares K=1 with K=2 after merge.

**Unchanged.** Schema version 2. The pick rules and FULL triggers. `affected_modules`. Every module's trace content.

**Standing axes.**
- **Parallel stack:** no frontend change.
- **Scaling:** K is a constant. A larger K is a new ruling.
- **Agentic lens.** The likely regressions:
  - reading "alone" as "one at a time on the machine" and serialising again;
  - swapping worktrees for clones, or threads for processes;
  - letting a failed worker leave a partial map;
  - putting the weights file into `TRACER_INPUTS`.

  The differential, kill-one and `TRACER_INPUTS` tests and the Class 70 arms cover these.
- **Internalization:** see Axis 13. No change to CLAUDE.md, hooks, memory, sub-agent envelopes or the commit-message redirect script.

## Amendment 19 — 2026-11-17: check 2 retraces a "partial in the full map only" module once, serially

Operator rulings 2026-11-17, after nightly `tia-check-retrace.yml` runs #17 and #21 went red on a module partial in the full map only, each on a different module, with no real coverage change. Decision log: `docs/decisions/2026-11-17-tia-check-2-serial-retrace.md`. Amendment 7 R1 and "Partial asymmetry", the Amendment 7 summary and Amendment 18's "Final gate run" residual are edited in place; this section records why. **Status: built (slice PR-0053.c2-retry, draft PR #7850).**

**Why.** Both maps are traced on K=2 worktree workers (Amendment 18). A one-map partial flip has at least two causes: an unresolved path under K=2 (run 43942305943, `scripts.tests.test_telemetry_dashboard_workflow`, `unresolved: 1`, the same module Amendment 18's gate run accepted once), and a test that sometimes fails only under strace (`scripts.tests.test_homelab_ci_patch_reboot`, traced_rc 1 in one of two K=2 traces of the PR #7625 branch, 0 in the other). One retry answers both.

**R1 — retry once, serially, with the traced commit's own tracer.** For each module partial in the full map only (any cause) and not timed out in the full map, check 2 runs `python3 <traced-tree>/scripts/tia_map.py record --modules <m> --out <tmp> --workers 1` as a subprocess, never the tool tree's tracer. At most 3 modules per run; more than 3 is red with no retry (systemic, not jitter). A module timed out in the full map stays red with no retry.

**R2 — verdict.** Red if the retraced entry is still partial, if its `opened`, `stat`, `listed` or `not_found` differ from the incremental entry, if the retrace fails, or if the budget is exceeded. Not partial and paths equal: green, with a `::notice` naming the module. The retrace fails on any exit other than 1: exit 2, a `RecordError`, and exit 0 too, because a one-module `record` cannot pass the completeness gate. Exit 1 is expected but proves nothing on its own: `record` returns 1 for ANY gate FAIL (`tia_map.py` `_check_command`). So the retracer reads the output map and is red unless its `schema_version` equals the full map's, its `commit` equals the full and published map's commit, and the retraced module is in its entries.

**R3 — where the retry runs: the plain checkout.** A one-module `record` gets k=1 and traces in the plain checkout, while both maps were traced in worktrees, which changes `reads_git` for 9 modules (Amendment 18, "Gate finding"). On the retry path only, `reads_git` is not compared; that is the complete exclusion list. `execve_ok`, `unresolved` and `execve_failed` need no exclusion: `_compare_module` never compares them. This narrows Amendment 7 R1 for retried modules only. It is acceptable because `reads_git` only widens selection (a set flag re-traces the module and excuses its misses as `routed`), the worktree-only flag is already accepted, and a non-retried module keeps R1 in full. Rejected: a one-module retrace in its own worktree, which keeps `reads_git` comparable but needs a new k=1 worktree path in `record`.

**R4 — budget.** The compare step gets `timeout-minutes: 12`; the retracer's total wall clock is 10 minutes, and exceeding it is red with an `::error`. About 16 min remain after the trace and setup. The retraces share that 10-minute budget. When it runs out, the retracer sends SIGTERM to the `record` process group, waits a 30 s grace, then sends SIGKILL. One worst-case module can exceed 10 minutes: it can run up to 1020 s traced plus 720 s untraced at the Python backstops, or 960 s plus 660 s at `timeout`'s TERM plus kill-after. It then goes red: fail closed. A typical serial module takes about 5 s [derived: 2617 s over 525 modules, Amendment 18 "Final gate run"].

Runner retry path not yet executed on CI (dispatch 44372627990 had no candidate); first nightly with a candidate is the proof.

**Not caught, said in place (§6.3).** The retry hides a flip that recurs only under K=2 and never serially: check 2 goes green on it every night. The `::notice` per retried module is the only trace; nothing counts notices across runs. Whether the telemetry module's unresolved path is K=2-only is `[unverified]` (not recurred in 2 traced runs).

**Out of scope (pre-existing, not ruled here).** `_compare_module` never compares the Amendment 17 keys `import_only` and `lookups`, on any path, retried or not. A stale carry of either is unseen by check 2. It needs its own decision; pointer: `_compare_module` and `_SET_FIELDS` in `scripts/tia_retrace.py`, and §Amendment 17.

**Unchanged.** Check 2's normal path, R2 and R3 of Amendment 7, check 3, the published map, `TRACE_TIMEOUT`, `TRACE_WORKERS`, schema version 2 and every module's trace content. No `R-ADR0053-NN` is added or removed.

**Standing axes.**
- **Parallel stack:** no frontend change.
- **Scaling:** the cap of 3 and the 10-minute wall clock bound the retry's cost; a larger cap is a new ruling.
- **Agentic lens.** The likely regressions:
  - reading "partial in the full map only" as noise and dropping the red;
  - widening the retry path's exclusions past `reads_git`, or applying them to a module that was not retried;
  - treating exit 1 alone as success, or running the tool tree's tracer instead of the traced commit's.

  Each is held by this text, the rule bullet and the tests: `scripts/tests/test_tia_retrace_compare.py` (classes `RetryTest`, `SerialRetracerTest`, `RetracePartialCliTest`, `BudgetTest`) and `scripts/tests/test_tia_check_retrace_workflow.py`.
- **Internalization:** one bullet in `.claude/rules/test-impact-selection.md`, through `policies/claude-rules-roster.yaml` only. No change to CLAUDE.md, hooks, memory, sub-agent envelopes or the commit-message redirect script.

## Amendment 20 — 2026-11-19: the pick script takes a caller profile; `scoped` is defined

Operator rulings 2026-11-19, one axis per turn (ADR-0005), on gaps the build slice PR-0053.pr-ci-scope-impl hit in Amendment 16 Axes 3–4. Decision log: `docs/decisions/2026-11-19-adr-0053-amendment-20-pr-ci-caller-profile.md`. It lands on the build slice's own branch (`perf/tia-pr-ci-scope`), and that slice builds it. Amendment 16's text gets cross-reference notes only (at its summary line in the header, Axis 3's closing paragraph and the Axis 4 own-gate bullet); this section is the authority. The build slice still carries all of Amendment 16's other work. **Status: built in PR-0053.pr-ci-scope-impl (2026-11-19).**

**Problem.** Amendment 16 Axis 4 has `lint.yml` reuse the noop's pick → plan → shards → aggregator pipeline. Run as-is from `lint.yml`, `scripts/tia_ci_pick.sh` would reach both skip routes before any fetch: `docs_only_diff` (`:95`, called `:156`) and `lint_runs_full_diff` (`:130-152`, called `:163`). `lint_runs_full_diff` is true on any base-`main` PR with a non-docs A or M row that does not touch `lint.yml`. `lint.yml`'s `pull_request` `paths-ignore` (`lint.yml:62-65`) means `lint.yml` fires only when such a non-docs path changes. So the shared script would skip nearly every `lint.yml` PR, and the required `catch-all (scripts/tests)` would go green with nothing run [inferred from code, not run]. The exceptions are a base other than `main`, more than 200 rows, a PR touching `lint.yml`, and a diff whose only non-docs rows are R, C, D or T.

**Axis 1 — caller profile (ruled).**
- `scripts/tia_ci_pick.sh` takes a REQUIRED caller profile from the closed set `docs|lint`. A missing or unknown value exits 2. Derived: the pick job then goes red, and so does the required check [inferred from code, not run].
- Only `docs` may reach `docs_only_diff` and `lint_runs_full_diff`. `docs` runs `--mode shadow`, as today (`:191`).
- `lint` runs `--mode push`, plus the own-gate, event and `pr_ci_enforcement` checks. It never reaches either skip route.
- Belt: `lint.yml`'s aggregator treats mode `skip` as red, and has no `skip-verdict` branch (that verdict lives in `scripts/ci_aggregate.py:331` and is called only from `lint-docs-noop.yml:569`).
- Class 70: new arms fire when the profile guard around the skip routes is net-removed from `tia_ci_pick.sh` (the same net-count pattern as the `route_full` arm, `_tia_noop_full_route_removed`, `scripts/erosion_check.py:16130`), and when a line carrying `skip-verdict` is added to `.github/workflows/lint.yml`.
- Break-the-input tests:
  - `lint` + a docs-only diff gives mode `full`;
  - `lint` + a mixed diff with a witness row gives mode `full`;
  - a missing profile, and an unknown one, each exit 2;
  - `docs` keeps both skips;
  - `lint.yml`'s aggregator given mode `skip` is red.

**Axis 2 — the shadow row keeps its own pick (ruled).**
- `lint.yml` keeps its existing aggregator shadow step: its own map fetch plus a shadow-mode pick (`lint.yml:1017-1061`, pick at `:1042`). The step only adds `scoped` and `full_reason`, read from the plan.
- The own-gate, event and switch checks run before the PLAN's selector, not before the shadow step's. This amends Amendment 16 Axis 4's "checked before the selector runs".
- Why: criterion 2 must be met on FULL `lint.yml` runs before the switch (Amendment 16 Axis 3 item 2). A row built from a pre-gated plan would carry no pick, so criterion-2 evidence would stop on the day the build slice merges [inferred from code, not run].
- Cost: the one extra selector run the step already pays today.

**Axis 3 — what `scoped` means; the row schema (ruled).**
- `scoped` is true iff the plan's mode was `subset`. A run under the switch that went FULL stays unscoped, so check 1 still judges it (Amendment 16 Axis 3, closing paragraph).
- The row schema moves from `tia-shadow-row/1` (`scripts/tia_shadow.py:42`) to `/2`, with two REQUIRED keys, `scoped` and `full_reason`. Their types are application: `scoped` is a bool; `full_reason` is a token, or null.
- Readers accept `/1` rows as `scoped: false`. For `lint.yml` rows that is true by construction: `lint.yml` was full-list only while `/1` was written. The schema check at `tia_shadow.py:637-638` accepts both.
- `tia_check.row_skip_reason` (`scripts/tia_check.py:76-87`) returns `scoped` first. Criterion 2 (`tia_shadow.evaluate`, `:445`; qualifying rows at `:468`) excludes scoped rows.
- Noop `subset` rows written as `/2` are tagged `scoped` too, because `tia-check-pr-miss.yml` also listens to the noop.
- *Application: noop `/1` rows.* The noop also writes `/1` rows (`lint-docs-noop.yml:601-639`), and it ran subset picks (Amendments 9 to 11). Read as `scoped: false`, those existing rows keep today's treatment: check 1 judges them as it does now. That is no change from today. They age out with the 90-day shadow-row retention.
- `full_reason`: `route_full` also writes `$dir/full-reason`. The token is checked against a closed token regex that allows `fetch-failed-rc-<n>`. Application: a `::notice` names it for humans.

**Application, not new rulings.**
- *Reconcile fast path.* The per-shard `Reconcile fast-path detect` step (`lint.yml:821-830`) stays unchanged inside the pick-driven matrix. Carried over: the shadow step's `fast_path != 'true'` guard (`:1018`, `:1064`); the `!= 'schedule'` guards (`:788`, `:976`), which the new pick job needs too; and `SHARDS` taken from the pick's `n`, replacing the literal `SHARDS: 5` (`:892`, `:933`, `:1012`).
- *Own-gate FULL* applies to the `lint` profile only, first in its order (second since the fifth round, after the event check, below). The noop is byte-unchanged on the five own-gate paths (nine since the fourth and fifth rounds, below). This is the one-line clarification of Amendment 16 Axis 4's own-gate bullet.

**Rule rows the build slice must touch** (canonical block and standards rows, same PR, per Amendment 16's same-PR rule; not edited here). Which row carries what is derived application, not a ruling:
- R-ADR0053-06: `scoped` defined by plan mode; schema `/2`; `row_skip_reason` returns `scoped` first; criterion 2 excludes scoped rows; `/1` read as unscoped.
- R-ADR0053-08: the noop passes profile `docs`; only `docs` reaches the skip routes; noop `subset` rows are scoped.
- R-ADR0053-09: profile `lint` (push mode, the own-gate, event and switch checks, never a skip route); missing or unknown profile exits 2; aggregator red on `skip`; the shadow step keeps its own pick; the new Class 70 arms.

**Not caught, said in place (§6.3).**
- A third workflow that calls `tia_ci_pick.sh` with `docs` gets the skip routes. No arm watches the callers' profile values.
- The `full_reason` regex is closed; a new `route_full` reason not added to it makes `route_full` exit 1, and the pin test fails. That is loud, not silent [inferred from the ruling; not built].
- Existing noop `/1` rows from subset picks read as unscoped, so check 1 keeps judging them as it does today until they age out (90-day retention). Known residual, no behaviour change.

**Ruled 2026-11-19 (second round).** Operator rulings after a `plan-red-team` pass on the build brief. They close the three items this section left open and add a fourth.
- *Profile passing.* A required `--profile docs|lint` argument, before the plan dir, visible in each calling workflow's YAML. Missing or unknown exits 2.
- *Class 70 sub-shapes.* Existing frozen tokens; no new token.
  - Profile-guard net removal from `tia_ci_pick.sh` → `fail-to-full-narrowed`.
  - `skip-verdict` added to `lint.yml` → `fail-to-full-narrowed`.
  - Event or `pr_ci_enforcement` check net removal from `tia_ci_pick.sh` → `partition-not-total`.
  - The event/switch test file deleted or renamed → `partition-not-total`.
- *`full_reason` token set.* A closed regex holding every literal reason `route_full` emits, plus `fetch-failed-rc-<n>` and `select-failed-rc-<n>` (`tia_ci_pick.sh:193`). A token outside the set makes `route_full` exit 1 before publishing, so the pick job goes red. A test pins the set to the literals in the script. This replaces Axis 3's "allows `fetch-failed-rc-<n>`".
- *Canary parity.* `scripts/tests/_canary_parity_census.py` mirrors `lint.yml` `catch-all-shard` to the `main-canary` `catch-all` job; `test_main_canary_parity.py` checks their step bodies are equal. The canary stays FULL (Amendment 16).
  - StepExempt ONLY the `catch-all-shard` steps that differ because of the pick: the plan download, and the run step's modules-file branch. Each carries a written reason.
  - Every other step stays checked for equality.
  - The new `lint.yml` `catch-all-pick` job gets a census classification: exempt, reason "PR-only pick; the canary is FULL".

**Ruled 2026-11-19 (third round).** Operator ruling after a second `plan-red-team` pass. `test_main_canary_parity.py` also checks job-level keys: `LINT_JOB_IF` pins the shard job's `if:`, and `_lint_side_problems` requires every non-`JOB_KEYS` key on the shard job to be mirrored on the canary's `catch-all` job. Once the shards read the pick, the shard job needs `needs: catch-all-pick`, which the canary (no pick job) cannot mirror. The second round exempted steps only.
- *Job-level exemption.* Exempt exactly `needs: catch-all-pick` on `lint.yml` `catch-all-shard` from the mirror rule. Nothing else: not another `needs` value, not another key.
- *Shard `if:` unchanged.* It stays `github.event_name != 'schedule'`, so `LINT_JOB_IF` is not edited. Lint never skips, and its aggregator is red on mode `skip`, so the shard needs no skip condition.
- *Break-the-input test.* A different `needs` value, or any other unmirrored job-level key, on the shard job still fails the canary check.

**Ruled 2026-11-19 (fourth round).** Operator ruling from code review of PR #8130. `scripts/tia_map.py` joins the `lint` profile's own-gate list as its sixth path, matched by equality like the other five. It holds the `pr-ci-switch` reader; without the entry, a PR that broke that reader would be judged by its own broken reader. The other five paths are unchanged. `scripts/tia_select.py` is not added (not ruled; the fifth round adds it).
- *Application, not a ruling: empty diff.* In the `lint` profile an empty own diff routes to FULL with reason `diff-unreadable`, instead of counting as no own-gate hit. This is fail-closed per R-ADR0053-05. The sixth round below widens it.

**Ruled 2026-11-19 (fifth round).** Operator ruling from the security review of PR #8130. The `lint` profile's own-gate list grows from six to nine paths, matched by equality like the others: `scripts/tia_select.py` (the selector), `scripts/tia_fetch_map.sh` (the map fetch) and `scripts/tests/_catch_all_modules.py` (the module catalog). Without them, a PR that accidentally broke one would run its own broken copy to choose its own subset. The other six paths are unchanged. Built in 76a416b26.
- *Application, not a ruling: event first.* The `lint` profile now checks `GITHUB_EVENT_NAME` first, then the own-gate diff, then the switch, then the select. Before, the diff was read first, so a push to main, whose own diff is empty, recorded `diff-unreadable` instead of `event-not-pull-request`. Both routes are FULL, so safety is unchanged; only the recorded reason is corrected. Built in 76a416b26.

**Ruled 2026-11-20 (sixth round).** Operator ruling 2026-11-20, a follow-up to the fourth round's empty-diff application. Since PR #8130 (merged, commit 9b41c7824), `lint_gates()` in `scripts/tia_ci_pick.sh` also routes FULL, reason `diff-unreadable`, on any non-blank diff row that lacks a status or a path, and on a non-empty diff with no `status<TAB>path` row. The ADR said only "an unreadable or empty diff", so the code was stricter than the text. The rule now reads: an unreadable or empty diff, or any non-blank row without a status and a path, is FULL. Fail-closed per R-ADR0053-05; no other meaning changes. Decision log: `docs/decisions/2026-11-20-adr-0053-diff-unreadable-row.md`.

**Application: `policies/tia-settings.json` is not edited by the build.** The rollout row PR-0053.pr-ci-scope-impl says `pr_ci_enforcement` is "unset"; R-ADR0053-07 makes the file operator-only; an absent key reads as false. The task row's "(added false)" conflicts with all three and is superseded: the build adds no key.

**Unchanged.** Amendment 16's other rulings: the switch, push mode, N, the inverted full-list pin, the push-superset pin, the own-gate list (until the fourth and fifth rounds above), `fetch-depth: 0` and the pinned interpreter. The noop's mode, skip rules and N (Amendments 9 to 11, 14, 15). R-ADR0053-01 to -05, -07 and -10.

**Standing axes.**
- **Parallel stack:** no frontend change.
- **Scaling:** no new selector run; the shadow step's run already exists. A third caller needs a new profile value, which is a new ruling.
- **Agentic lens.** The likely regressions:
  - calling `tia_ci_pick.sh` from `lint.yml` without a profile, or with `docs`, "because the noop does";
  - copying the noop's `skip-verdict` step into `lint.yml`'s aggregator;
  - moving the own-gate check in front of the shadow step's selector, which ends criterion-2 evidence;
  - reading `scoped` as "ran under the switch" instead of "the plan's mode was `subset`".

  The exit-2 test, the Class 70 arms, the aggregator test and the `row_skip_reason` test cover these.
- **Internalization:** `.claude/rules/test-impact-selection.md` gains one bullet at build (profile set, `scoped` definition), through `policies/claude-rules-roster.yaml` only. No change to CLAUDE.md, hooks, memory, sub-agent envelopes or the commit-message redirect script.

## Amendment 21 — 2026-11-22: a failure that passed on a later attempt of the same run is a flake, not a miss

Operator rulings 2026-11-20, six axes, one per turn (ADR-0005), relayed by the coordinating session; the recommended option won on every axis except 4. Decision log: `docs/decisions/2026-11-22-adr-0053-amendment-21-flake-not-miss.md`. Queue row `PR-0053.flake-not-miss` (this docs amendment); build slice `PR-0053.flake-not-miss-impl`. Axis 7 item 1, Axis 8 criterion 2 and Amendment 7's "No flake filter in check 3" are edited in place; this section is the authority. **Status: ruled, not built.**

**Why.** `miss_flag` is armed (`policies/tia-settings.json`), so every check-1 miss flags the published map and every push runs FULL until the operator clears it. Three ids have been cleared by hand as flakes, all listed in `cleared_misses` [measured at `b49409f75`]:

| PR | Module | `lint.yml` run |
|---|---|---|
| 5771 | `scripts.tests.test_homelab_live_check` (ps-timing flake, fixed by PR #5816) | 42388823827 |
| 7700 | `scripts.tests.test_homelab_ci_patch_reboot` (1 s budget against whole-second `SECONDS`) | 44152023771 |
| 8174 | `scripts.tests.test_ci_apt_install_retry` (cleared in `9e9a198ee`) | 44600636651 |

In each, the module failed on attempt 1 and passed on attempt 2 while the pick was correct [measured 2026-11-22 by a delegated agent; 8174 re-measured by the coordinator: 570 modules in both attempts, the module in attempt 1's `failures` only, attempt 2 `wrapper_rc` 0].

**Corrections to the queue row** (it is edited by the operator, not here):
- `decide` classifies; harvest only collects. Today `tia_check.py decide` marks a miss and `harvest` copies the ids from the artifacts (`_harvest_cmd`, no classification). This amendment puts the flake test in harvest because `decide` runs on attempt 1, before any re-run exists.
- Run 42391225709 is a `tia-map-publish.yml` run, not a lint run. The 5771 lint run is 42388823827.
- There are three instances, not two: 8174 is the third.

**Axis 1 — what "passed later" means (ruled).**
- A later attempt (`run_attempt` ≥ 2) of the SAME `lint.yml` workflow run, on the same head SHA. Not any run on that SHA; not k-of-k re-runs.
- Positive evidence only: the module is a key of that attempt's shadow-row `module_seconds` and is not in its `failures`. A module absent from the row is not evidence.
- *Application: the predicate.* `tia_select.is_flake(module: str, head_sha: str, run_id: str, later_rows: Sequence[Mapping[str, Any]]) -> bool`, pure. True iff some row in `later_rows` has that `run_id` and `head_sha`, `run_attempt` ≥ 2, an outcome of `ran` or `full:<reason>`, `module` as a key of its `module_seconds`, and no entry of its `failures` (a list of `{module, kind}` dicts) whose `module` equals `module`, whatever its `kind`. The caller fetches the rows and applies the row-schema check.
- *Application, not ruled.* The attempt's row must pass the existing row-schema check, carry the same `run_id` and `head_sha`, and have an outcome that is `ran` or `full:<reason>` (both parse the logs). An `excluded:<reason>` row, an expired or missing artifact, or an unreadable row is not evidence. Any attempt from 2 to the run's latest may supply it.
- *Measured, the build question this axis depended on.* "Re-run failed jobs" leaves positive evidence in the attempt-2 row: on all three runs above, the re-run module is in `module_seconds` and not in `failures`. Mechanism [read at `b49409f75`]: the re-run covers the failed shard and the aggregator `catch-all` (`lint.yml:1054`); the aggregator downloads every `catch-all-log-*` artifact (`:1086-1089`); the re-run shard's log replaces its own (`overwrite: true`, `:1052`), and the other shards' logs persist from attempt 1; the row is `tia-shadow-<run_id>-<attempt>` (`:1205`). *Residual, unverified:* shard logs keep `retention-days: 7` (`:1050`). A re-run more than 7 days after attempt 1 may find the other shards' logs gone. The 6 h grace window sits far inside that, and an absent module is never evidence, so the failure mode is a miss, not a pass.

**Axis 2 — where and when (ruled).**
- At harvest, in the `flag` job of `tia-map-publish.yml`. `decide` is unchanged: it runs no PR code and holds a read-only token (R-ADR0053-06).
- Grace window: an id is pending while the `created_at` of its newest failed check-1 run is less than `FLAKE_GRACE_HOURS` old. *Application:* the clock is the check-1 run's `created_at`, because harvest already lists those runs by it and needs no extra call. When several check-1 runs carry one id, the newest governs the window, and the id is a flake only if every lint run behind it has positive evidence; one run without it keeps the id a miss (fail closed). A pending id is not written to the flag list, and harvest prints `::notice title=tia-miss-pending::<id>`. `FLAKE_GRACE_HOURS = 6` is a named constant in `scripts/tia_check.py` [judgement value, not measured]. The publish cron runs every 2 h (`23 */2 * * *`), so a miss flags 6 to 8 h after its check-1 run [derived from the cron, not run].
- Rejected: a new workflow triggered by the re-run, and doing both.
- *Application: the lint run id.* A miss id (`<pr>:<head-sha>:<module>`) does not name the lint run. `decide --ids-out` adds a second artifact member, `tia-miss-run.json`, holding the JSON object `{"run_id": <int>, "run_attempt": 1}` for the judged lint run. The reader keeps accepting an artifact with only `tia-miss-ids.json` (every one written before the build); its ids get no evidence, so they stay misses. A present but malformed member is a `tia-harvest-bad-artifact` skip, as today.
- Order per harvested id: pending → `reclassified_misses` (miss) → `is_flake` (flake) → miss.

**Axis 3 — what a flake records (ruled).**
- A **flake id** has the miss-id shape `<pr>:<head-sha>:<module>`. It never enters the flag list or the map's `untrusted` list.
- Check 1's red run and its `tia-miss` lines stay.
- Harvest prints `::warning title=tia-flake::<id> run=<lint-run-id> attempt=<n>`, its own audit line, and files the flake to the flaky-test intake. A flake is never dropped silently.
- An id already flagged stays flagged when later evidence arrives (`carry_untrusted` keeps it until `cleared_misses` names it). Harvest still prints `tia-flake` for it, which helps the operator decide whether to clear it.

**Axis 4 — where laundering is refused (ruled; the operator departed from the recommendation).**
- By operator override only. No automatic rule (such as N flakes of one module in 30 days) turns a flake back into a miss.
- Mechanism: a new key `reclassified_misses` in `policies/tia-settings.json`, a list of miss ids. Harvest and criterion 2 treat a named id as a miss whatever `is_flake` says. An absent key reads as `[]`. *Application:* `load_settings` validates each entry at load time against `_MISS_ID_RE` (`tia_map.py:2171`), and rejects an empty string or a duplicate, into a new field `TiaSettings.reclassified_misses: tuple[str, ...] = ()`. Load time, not the flag step, because harvest and the audit both read the list and a bad id must fail before either uses it. (`cleared_misses` gets no regex at load: `load_settings`, `tia_map.py:200-206`, checks only non-empty unique strings; `_MISS_ID_RE` applies at the flag step, `:2203`.)
- *Application: how criterion 2 matches an id.* Shadow rows carry `head_sha` and `run_id`, not a PR number, so criterion 2 matches a `reclassified_misses` id on `(head_sha, module)`, ignoring its PR part. This needs no API call and keeps `evaluate` pure. A head SHA that sits on two PRs matches both, which counts more misses (fail closed). Harvest matches the full id. An id in both `cleared_misses` and `reclassified_misses` is a `load_settings` `ValueError`, like the existing duplicate rejection. Otherwise the flag step's `new = raw - untrusted - cleared` (`tia_map.py:515`, `:2207`) would drop it silently. To reclassify a cleared id (all three ids above are cleared today), the operator first removes it from `cleared_misses`.
- It is an operator act under R-ADR0053-07: the file reaches main only through a human-merged PR, and no agent edits it. The build does not write the key into the settings file. It does add `reclassified_misses` to `_OPTIONAL_SETTINGS_KEYS` in `scripts/tia_map.py`, because `load_settings` rejects unknown keys (`tia_map.py:186-188`).
- Backstops: check 2's nightly full retrace and the scheduled `main-canary` catch-all (Amendment 22). Check 2 compares the incremental map with a full trace, so it sees a map gap whatever the test's outcome. The canary catches a test that fails only sometimes by chance only, and its bisect (PR-0053.canary-bisect) is unbuilt.

**Axis 5 — criterion 2 (ruled).**
- Check 1 and Axis 8 criterion 2 import one predicate, `tia_select.is_flake`, beside `is_routed` (the R-ADR0053-04 precedent: callers import it and never re-derive it). `tia_shadow evaluate` keeps first attempts as its samples, and also reads later attempts' rows of a run that has a miss.
- The Axis 8 text "a flaky failure counts as a miss" is amended in place. A flaky failure with no later passing attempt still counts.
- The grace window is harvest's scheduling and does not apply to the audit. A run with no re-run yet counts its miss, which fails closed.
- The audit verdict is therefore not monotonic: a miss counted before its re-run lands can later become a flake. It is fail-closed in between.
- After this, PR-0053.c2-false-positive rules only on diagnosed false positives that are not flakes.

**Axis 6 — Class 70 (ruled).**
- The implementing commit carries `# Test-impact-selection-safety-removed: routed-widened: <reason>`, naming check 2 and the canary as backstops, plus a decision-log entry.
- New arm (ruled), in `scripts/erosion_check.py`: a net-removed non-comment line of `scripts/tia_select.py` that reads the quoted key `module_seconds` or `failures`. These are the predicate's two positive-evidence guard lines. *Application:* the arm matches both read forms, a subscript (`["module_seconds"]`) and `.get("module_seconds"` (either quote), because existing code uses `.get` (`tia_shadow.py:449`, `:672`) and a subscript-only arm would miss a guard rewritten that way. `tia_select.py` has neither today [measured by grep at `b49409f75`], so the arm sees only the predicate. A byte-identical re-add is exempt (the existing idiom).
- *Application, not ruled.* The token is the existing `routed-widened`, because a flake excuses an unpicked failure as `routed` does. No tenth token (the Amendment 20 precedent). A second arm on the `class IsFlakeTest` line follows the `class IsRoutedTest` arm. Deleting or renaming `scripts/tests/test_tia_select.py` already fires `routed-widened`.
- The build also updates `docs/reference/test-impact-selection.md` §4, which the `erosion_check.py` Class 70 docstring names as the home of per-token arm detail.

**Rule rows the build slice touches** (canonical block and standards rows, same PR; not edited here, the Amendment 20 precedent). No `R-ADR0053-NN` is minted.
- R-ADR0053-04: `is_flake` is the one flake predicate; the new `routed-widened` arms.
- R-ADR0053-06: harvest's pending, flake and miss split; `FLAKE_GRACE_HOURS`; the run-id artifact member; the `tia-flake` line and filing; criterion 2's flake count.
- R-ADR0053-07: `reclassified_misses` is operator-only; absent reads `[]`.

**Filing (ruled), and the open filer.**
- Rule: every flake is filed to the flaky-test queue, the `pr-flake` issue label, upserted by `scripts/pr_flake_issues.py` in `pr-flake-issues.yml` (`issues: write`).
- Open at build: which job files it. The `flag` job holds `contents: write` and `actions: read` only. The daily intake lists `lint.yml` runs that failed and then passed on a re-run, so it may already file these flakes [unverified for the three runs above]; the build measures that first (§6.4). If it does not, the filer, and any `issues: write` scope, needs an operator ruling before the build lands.

**Not caught, said in place (§6.3).**
- A real miss on a test that also flakes: if a re-run passes by chance, it is recorded as a flake. Only check 2 (a map gap it can see) or the operator's `reclassified_misses` turns it back.
- A gap check 2 cannot see (what a `reads_git` module reads through git) on such a test is left to the canary, by chance.
- A hollowed `is_flake` body under surviving guard lines, a second excuse path in `tia_check.py`, a raised `FLAKE_GRACE_HOURS` and a removed `reclassified_misses` reader each fire nothing.
- `is_flake` is dormant until a re-run lands on a failed run after the build. The three runs above predate the run-id artifact member, so they cannot exercise it. The first real harvest flake is the proof.

**Unchanged.** `decide` and its skips, check 1's alarm, check 2, check 3 (no flake filter), the 30-day harvest window, `carry_untrusted`, `cleared_misses`, `miss_flag`, the map schema and every R-ADR0053 rule until the build slice.

**Standing axes.**
- **Parallel stack:** no frontend change.
- **Scaling:** harvest reads up to one extra row per later attempt for each miss with a run id. Cost is bounded by misses, not by runs [inferred, not measured].
- **Agentic lens.** The likely regressions:
  - reading a module absent from the later row as "passed";
  - accepting any run on the same SHA, a push run or a noop run included;
  - dropping a flake with no line and no filing;
  - adding an automatic N-in-30-days rule, or an agent editing `reclassified_misses`;
  - re-deriving the predicate in `tia_shadow.py` or `tia_check.py` instead of importing it;
  - writing `6` as a literal at the call site.

  The guard-line arm, the import, and break-the-input tests hold these: an absent module stays a miss; another run on the same SHA stays a miss; an `excluded:` attempt row stays a miss; a reclassified id stays a miss; a pending id is not flagged.
- **Internalization:** `.claude/rules/test-impact-selection.md` gains one bullet at build (positive evidence only, same run only, operator-only reclassification), through `policies/claude-rules-roster.yaml` only. No change to CLAUDE.md, hooks, memory, sub-agent envelopes or the commit-message redirect script.

## Amendment 22 — 2026-11-26: push to main no longer runs `lint.yml`; check 1 is switched off

Operator rulings 2026-11-26. Decision log: `docs/decisions/2026-11-26-drop-main-push-runs.md` (`../decisions/2026-11-26-drop-main-push-runs.md`), which holds the evidence and all seven rulings. The passages it changes are edited in place, as in Amendments 2 to 21. **Status: ruled, not built.** The workflow edits land in a later commit of the same plan.

**Why.** Amendment 16 Axis 1 already took every miss-detection role from push-to-main `lint.yml` and gave it to the canary. The post-merge runs of `lint.yml`, `backend.yml`, `frontend.yml` and `e2e-local-stack.yml` cost about 11,000 hosted billed min/week [estimate, 7-day job census 2026-11-18..24] and, over 2026-11-19..25, found one real cross-PR break in 21 failures (measured by the coordinator from the Actions API; detail in the decision log).

**Ruling 1 — no push runs.** The four workflows lose their `push` trigger. `lint.yml` keeps its Monday cron. This closes Amendment 15's push half: its parity test keeps only the `pull_request` block.

**Ruling 2 — canary cadence.** `main-canary` runs at 02:00 UTC, plus up to 7 runs a day started by a small dispatcher at 05:20, 08:20, 11:20, 14:20, 17:20, 20:20 and 23:20 UTC, each only when main moved since the newest canary run. Every "nightly … about 24 h" line in this ADR now reads "scheduled … about 4 h 20 min". That figure is the longest slot gap (3 h 20 min) plus the measured start lag, queue and wall time of the catch-all job over the last 30 canary runs; the dispatcher's own start lag is unmeasured. Amendment 16's ruling holds at this cadence, because it never depended on one. The bisect window (merges since the previous canary run) shrinks with it.

**Ruling 3 — check 1 is switched off, not repointed.** `main_failing_at` walks up to `MAX_HOPS = 25` first-parent commits for a `lint.yml` push run. Without push runs it would not go dormant: for about the first 25 merges it would judge PRs against an older and older baseline, and a cross-PR break merged then becomes a false miss that harvest carries to the map flag (`miss_flag` is armed). So the operator runs `gh workflow disable tia-check-pr-miss.yml` before the trigger-removal PR merges. Nothing in the repo changes now; a later plan deletes check 1's files and its machinery. From that day:
- check 1 judges no PR, and a green or absent check 1 is not evidence of no misses (CLAUDE.md §6.4);
- the scheduled `main-canary` catch-all and its bisect stay the miss detector of record (R-ADR0053-10);
- Amendment 6's `flag` job finds no new check-1 runs to harvest, so the map is flagged only by ids already harvested.

A deferred re-judge against the next canary run (option B) was refuted. A break fixed before the next canary run becomes a false miss, and its verdicts could not reach the harvest, which reads only the artifacts of failed `tia-check-pr-miss.yml` runs (`_MISS_WORKFLOW`, `_run_ids` in `scripts/tia_check.py`).

**Ruled, not built, and now without input** (for the operator; not re-ruled here):
- PR-0053.flake-not-miss-impl (Amendment 21) classifies check-1 misses at harvest. With check 1 off, its harvest half has no input; its criterion-2 half (`tia_shadow.py evaluate`) still reads PR shadow rows.
- Amendment 16's open question (a 1/k sample of full PR runs to keep check 1 alive) loses its premise.

**Rule rows edited here** (canonical block and standards rows, same PR):
- R-ADR0053-06: check 1 is switched off; the rest of the rule describes it as built.
- R-ADR0053-08: the residual's canary window reads "scheduled" and "about 4 h 20 min".

No `R-ADR0053-NN` is added or removed. R-ADR0053-03 still says "nightly `main-canary` catch-all"; it stays true (the canary still runs nightly) and is not edited.

**Not caught, said in place (§6.3).**
- The order "disable, then merge" is an operator step, not a gate. If the trigger-removal PR merges first, check 1 judges against stale baselines until it is disabled.
- A disabled workflow leaves no trace in the repo. Until the later plan deletes it, `tia-check-pr-miss.yml` reads as live; this amendment, R-ADR0053-06 and the propagation registry row say it is off.
- Class 70 `oracle-removed` does not fire, because no file is deleted or renamed (measured: `scripts/erosion_check.py` on a scratch commit of this change fired only `ADR-amended`). The commit body carries `# Test-impact-selection-safety-removed: oracle-removed: <reason>` by choice, because the oracle is removed in effect.

**Unchanged.** Checks 2 and 3 and their schedules. The canary's full, unsharded run and its label. The docs path and the mixed-PR skip (both read `pull_request` only). Amendment 16's `pr_ci_enforcement` switch and its four switch-on conditions. R-ADR0053-01 to -05, -07, -09 and -10.

**Standing axes.**
- **Parallel stack:** `frontend.yml` loses its push trigger in the same ruling; the frontend canary jobs run at the same new cadence.
- **Scaling:** about 11,000 hosted min/week saved, against at most about 3,700 hosted and 2,450 box min/week for the 7 dispatched canary runs and about 370 hosted min/week for the daily `backend.yml` schedule run [estimates and arithmetic; inputs in the decision log]. The dispatcher's skip when main did not move keeps quiet days cheap.
- **Agentic lens.** The likely regressions:
  - re-adding a push trigger "so main stays green", or reading the missing push runs as a regression;
  - re-enabling `tia-check-pr-miss.yml` without a baseline it can trust;
  - quoting a green check 1 as evidence;
  - citing "about 24 h" from an older passage.

  This amendment, the rule text and `.claude/rules/test-impact-selection.md` (updated at build) cover them.
- **Internalization:** `.claude/rules/test-impact-selection.md` gains one bullet at build (no push runs; check 1 off; canary cadence), through `policies/claude-rules-roster.yaml` only. No change to CLAUDE.md, hooks, memory, sub-agent envelopes or the commit-message redirect script.

## Amendment 23 — 2026-11-27: PR CI runs the pick; the three checks and the miss flag are retired

Operator rulings 2026-11-26 and 2026-11-27, ratified 2026-11-27. Decision log: `docs/decisions/2026-11-27-tia-activate.md` (`../decisions/2026-11-27-tia-activate.md`), which holds the eight rulings. The passages it changes are edited in place, as in Amendments 2 to 22. **Status: ruled, not built.** The deletions and the operator's settings commit land in later commits of the same plan.

**Why.** Amendment 22 switched check 1 off, and the scheduled canary with its bisect already finds misses (R-ADR0053-10). The switch-on criteria still waited on evidence check 1 no longer produces, and on a runner-seconds measure that was never built. The operator chose to switch selection on now and to stop running the checking machinery.

**Ruling 1 — the switch.** The operator commits `pr_ci_enforcement: true` in `policies/tia-settings.json`. R-ADR0053-07 is unchanged: no agent edits that file. From that commit, `lint.yml` PR runs run the push-mode pick (R-ADR0053-09). Push to main runs no `lint.yml` (Amendment 22). The canary stays full and unsharded. Pre-push `enforcement` (PR-0053.11) is not switched here.

**Ruling 2 — waived.** Axis 8's four switch-on criteria, Amendment 16 Axis 3's runner-seconds criterion, and Amendment 16's open question on a 1/k sample of full PR runs. The operator's commit is the only gate.

**Ruling 3 — deleted.**
- Check 1: `tia-check-pr-miss.yml` and the check-1 code in `scripts/tia_check.py` (`decide`, `harvest`). It is already off (Amendment 22).
- Checks 2 and 3: `tia-check-retrace.yml` and `scripts/tia_retrace.py`.
- The miss flag: `tia_map.py flag` and the `flag` job of `tia-map-publish.yml`, with its `tia-map-untrusted` alarm step (Amendment 13).

`miss_flag` is not removed by an agent. Code keeps reading the key and ignores it. The operator removes it from `policies/tia-settings.json` in the switch commit.

**Ruling 4 — kept.**
- `scripts/tia_shadow.py` and the shadow step in `lint.yml`. The shard-weights refresh and the bisect read its rows.
- Every `scripts/tia_check.py` symbol a kept file reads: `_MODULE_RE`, `_MISS_ID_RE` and `_miss_reason` in `scripts/tia_bisect.py`; `_PUSH_FULL_KINDS` in `scripts/tests/test_tia_select.py`; `row_skip_reason` in `scripts/tests/test_tia_shadow_mutants.py` [measured by `grep` at `f1dc79c92`, 2026-11-27].
- `carry_untrusted`, the map's `untrusted` key and the selector's `untrusted` FULL route.
- `cleared_misses`, which the bisect reads.
- `.github/workflows/tia-ptrace-probe.yml`, the host proof the homelab move needs.

**Consequence: the `untrusted` route is dormant.** Once the `flag` job is deleted, nothing writes `untrusted`. So a miss the canary bisect confirms does **not** stop later PRs from skipping that module's tests. The module stays skippable until its fix lands as a normal PR. Before this amendment, an armed flag forced FULL on every selection until the operator cleared the id. Now the bisect's `tia-miss` issue and its comment on the blamed PR are the only response.

**Ruling 5 — queue.** `PR-0053.bisect-edge` (it reuses `tia_retrace.py`) and `PR-0053.bisect-exposure` (it depends on bisect-edge and reuses `tia_check._pr_files`) are dropped. Open task rows 1776 and 1836, about `tia-check-retrace.yml`, close as obsolete. `PR-GITMIR.1e` drops its `tia-check-retrace` job and keeps its other jobs. A later step of the plan makes these edits with `scripts/tasks.py`.

**Ruling 6 — the homelab move is separate.** Moving the ptrace probe, the `catch-all-pick` and `catch-all` jobs (in `lint.yml` and `lint-docs-noop.yml`), and `tia-map-publish.yml`'s `trace` and `publish` jobs to a homelab box is its own brief and PR. It needs a box-speed measurement first. ci-5 is about 2.3x slower than ci-2 on one core (3.67 s against 1.58 s, one loop test: `2026-11-17-homelab-lint-precommit-early-move.md` (`../decisions/2026-11-17-homelab-lint-precommit-early-move.md`), citing `2026-11-17-homelab-large-slots-cpu-cap.md`). One hosted full trace took 6523 s (headroom decision (`../decisions/2026-11-13-tia-publish-trace-headroom.md`)). If the trace is bound by one core, 6523 s × 2.3 is about 15,000 s, over the 9600 s budget [unverified: whether the trace is single-core bound is not measured].

**Own-gate list, 2026-11-27.** Security review of PR #8817 found an accident-only gap that the switch made live: a PR could edit a file the pick imports and still be picked a subset. The own-gate list now holds the pick's own files plus everything they import in the repo (commit e9b44b24b), and `scripts/tests/test_tia_own_gate_closure.py` keeps it complete. No new ruling.

**Ruling 7 — naming.** Renaming "shadow row" to "selection record" is deferred.

**Ruling 8 — `detect` disagrees with `lint.yml` until PR-0055.6s.** ADR-0055's report-only `detect` job in `pr.yml` runs `tia_ci_pick.sh --profile lint` on a depth-2 checkout. That checkout cannot see the map commit. So once the switch is on, its push-mode pick goes FULL through `tia_select._push_base_guard`, while `lint.yml` picks a subset, and `scripts/ci_pr_shadow_soak.py` prints `pick=mismatch`. The operator accepts this until PR-0055.6s, the first job that reads `detect`'s pick.

No small fix exists (plan-red-team round 4 on the activation brief, 2026-11-27; not re-measured here):
- Fetching the map commit leaves it unreachable through the shallow cut.
- `fetch-depth: 0` gives a blob-less partial clone. There `tia_map.parse_changes`' `git diff -M` needs a credentialed lazy fetch, and exits 128 on a content-changing rename, which happened in 6 of the last 10 daily main windows.

So before PR-0055.6s, `detect` must get a full, non-partial clone, or the shards must stop reading its pick. Otherwise 6s proves the handoff vacuously and every PR runs FULL. ADR-0055 records this precondition at its PR-0055.2 oracle and its PR-0055.6s row.

**Rule rows edited here** (canonical block and standards rows, same PR):
- R-ADR0053-05: the `untrusted` reason is dormant.
- R-ADR0053-06: rewritten. The checks and the flag are retired; what is kept; the dormant `untrusted` route; `oracle-removed` and the deletion commit's marker.
- R-ADR0053-07: `miss_flag` is retired, read and ignored. "No agent edits that file" stands.
- R-ADR0053-09: the operator ruled the switch on, criteria waived.
- R-ADR0053-10: the only miss detector; `lint.yml` PR runs write scoped records; bisect-edge and bisect-exposure dropped.

No `R-ADR0053-NN` is added or removed.

**Not caught, said in place (§6.3).**
- The PR-0055.6s precondition is ADR prose. No gate checks it. `ci_pr_shadow_soak.verdict()` never reads the pick, so `pick=mismatch` is advisory and cannot turn a soak red.
- A miss is seen only after merge, when the canary catch-all is red, up to about 4 h 20 min later (Amendment 22). A module the canary skips, or one that also fails for a canary-only reason, hides a miss (Amendment 16).
- A repeat miss in the same module is not stopped, because nothing writes `untrusted` (above).
- Until the deletion commits land, the retired files read as live.
- `scripts/tests/test_tia_select.py` also reads `tia_retrace._NOTE_KINDS` in a parity test [measured by `grep` at `f1dc79c92`]. Ruling 4 keeps no `tia_retrace.py` symbol, so the commit that deletes `tia_retrace.py` rewrites that pin against a literal (plan Step 4).

**Left for the operator, not ruled here.** The "checks 2 and 3 move to weekly" item of PR-0053.11 loses its purpose; PR-0053.11 itself stays open. `PR-0053.bisect-check2`, `PR-0053.saving-dedupe`, `PR-0053.c2-false-positive` and `PR-0053.flake-not-miss-impl` were already dropped by the 2026-11-26 queue trim (PR #8737).

**Unchanged.** R-ADR0053-01 to -04 and -08. The canary's full run, its label and the bisect. The docs path and its skip routes. Pre-push selection and `enforcement`.

**Standing axes.**
- **Parallel stack:** no frontend change.
- **Scaling:** a scoped PR run saves the test time of the modules it skips; each shard's setup stays. Deleting checks 2 and 3 stops their scheduled runs; their current cost is not measured here. The PR-CI saving is not measured either.
- **Agentic lens.** The likely regressions:
  - re-adding a check or a `flag` job "for safety" without a ruling;
  - reading a green PR run, or a quiet canary, as "no misses";
  - treating the `untrusted` route as live protection;
  - an agent removing `miss_flag` or setting `pr_ci_enforcement` (R-ADR0053-07);
  - reading `pick=mismatch` from the `detect` soak as a selector bug before PR-0055.6s;
  - deleting a `tia_check.py` symbol the bisect still imports.

  The rule text, the decision log and `.claude/rules/test-impact-selection.md` (one bullet at build) cover the first five. The last fails loudly once a test reaches the call: `tia_bisect.py` reads those symbols as attributes of `tia_check`, so a deleted one raises `AttributeError` [inferred from the code, not run].
- **Internalization:** `.claude/rules/test-impact-selection.md` gains one bullet at build (checks retired; `untrusted` dormant; canary plus bisect is the only detector), through `policies/claude-rules-roster.yaml` only. No change to CLAUDE.md, hooks, memory, sub-agent envelopes or the commit-message redirect script.

## Amendment 24 — 2026-12-02: a memory-only PR runs a memory-narrow pick on one shard

Operator ruling 2026-12-02 (record (`../decisions/2026-12-02-adr-0055-memory-narrow-selection.md`)), with ADR-0055 Decision 3's `memory` bullet. **Status: built.** The rule text of R-ADR0053-04, -05, -08 and -09 and their `coding-standards-ops.md` rows carry it, as Amendment 23 did.

**Why.** On PR #9222 (3 markdown files under `.claude/memory-snapshot/`) CI picked 72 modules over 5 shards. A local reproduction at HEAD `135a3d82a6` against map commit `4709b57c20` (33 `L..HEAD` rows) gives a default pick of 72 modules, matching CI, and no FULL trigger. Filtered to #9222's 3 own-diff paths (1 add under `handoffs/archive`, 2 modified resume files; 3 rows), the narrow pick is 7 modules: `test_check_python_coverage`, `test_claude_hooks_integration`, `test_full_turn_state` and `test_payload_recorder` (stat hits on the two modified files plus the `handoffs/archive` listed dir), `test_erosion_check` (opened hit on the two modified files), `test_commentbudget` and `test_refactor_check_ledger` (listed dir only). The rest of the default pick comes from the always-run set (partial, unmapped and own-file modules, mostly partials from skipped tests) plus rows main changed since the map commit. (Shape A for 72 and 7: coordinator and plan-red-team re-measure, 2026-12-02, scratchpad script `narrow2.py`; CI's map may differ.) The operator wants the tests a memory change can break to keep running, and the always-run set to stop riding along.

**Ruling.**
- **Carve-out to R-ADR0053-04** (the sentence the build PR adds after "that is the Axis 6 always-run set."): "Exception (Amendment 24): on a memory-only PR, whose own diff is only status `A` or `M` rows under `.claude/memory-snapshot/` (`memory_only_diff` in `scripts/tia_ci_pick.sh`), the pick is the memory-narrow pick, limited to the files the PR's own diff (merge-base to HEAD) changed. The pick script writes those paths to a file and passes `tia_select.py pick --narrow-paths <file>`. The selector computes its change rows on `L..HEAD` as in default mode; the pure `select()` takes a keyword `narrow_paths`, and when it is set the pick is `triggered_modules` over only the `L..HEAD` rows whose path is in that set, under the Axis 3 table and the Amendment 17 listed-dir rule. The pick script never filters the printed pick (R-ADR0053-08). The always-run set is not added: partial modules, unmapped modules and modules whose own file changed. The FULL triggers (`self-read`, `widely-read`, every `PUSH_FULL_REASONS` guard) and `_ignore_reason` read the same `L..HEAD` rows, unchanged, and win; so the narrow-mode `full_triggers` equal the default-mode `full_triggers` by construction. An unreadable narrow-paths file is a selector error: `full:selector-error`, exit 0. In narrow mode every path in the file must match an `L..HEAD` change row, else `full:selector-error`: a path-format mismatch between the picker and the selector would otherwise empty the pick into a green skip. The pick script's own-gate and `pr_ci_enforcement` checks run first: switch off is FULL. Residual (CLAUDE.md §6.3): a partial module whose untraced or skipped path reads `.claude/memory-snapshot/` content is not picked; the scheduled `main-canary` catch-all (R-ADR0053-10) is the only detector, within its window of about 4 h 20 min (Amendment 22)."
- **Ruled with it:** the pick limited to the PR's own files, the selector flag, and the switch (memory obeys it; switch off is FULL, as PR-0055.4 ruling N8 already said). A widely-read or self-read path changed on main between L and the merge-base still routes FULL. A unit test pins the `full_triggers` equality; no ADR-0032 property is authored. The `lint.yml` shadow step re-runs `pick --mode shadow` and passes `--narrow-paths` only when the downloaded pick plan carries `own-paths.txt`. The picker writes that file only on a memory-narrow run, and `route_full` removes it, so a FULL plan never carries it. The step does not read `inputs.profile`, which `pr.yml` `detect` may force to `full`. So the shadow row records the pick that ran.
- **Why not a second diff.** A selector-side `merge-base..HEAD` diff was drafted and dropped (plan-red-team, 2026-12-02): it resolved listed dirs against the merge-base tree while the map's dirs were recorded at L, and it needed a separate own-base input.
- **One shard when non-empty.** A non-empty memory-narrow pick runs as `n=1` whatever its size, mode `subset` (no new mode); R-ADR0053-08's N clause gains this case, with no rule of its own. Accepted residual: the widely-read rule only keeps a pick below 50% of the modules, so an unusually large narrow pick can exceed the 600 s single-shard test budget and go red; the fix is a rerun or a follow-up, not a green pass. Context: #9222's narrow pick is 7 modules weighing about 26 s in `ci_shard_weights.json` (shape B: plan-red-team re-measure, 2026-12-02).
- **Empty pick.** An empty memory-narrow pick emits mode `skip`, `n=0`; the aggregator's `skip-verdict` branch accepts profile `memory` as well as `docs` (R-ADR0053-09). Every other profile keeps `empty-pick` as a FULL route.
- **Residual, profile disagreement.** If `pr.yml` `detect` forces profile `full` on doubt while `lint.yml`'s own pick classifies the diff `memory` and emits an empty-pick `skip`, the aggregator reads the input profile `full` and goes red. It fails closed; this red path is new for memory PRs.
- **Residual, unmapped modules (R-ADR0053-05).** The rule's premise "an older map only selects more" does not hold in narrow mode: a test module added on main after L is unmapped, default mode picks it, and narrow mode drops it. Like the partial-module residual above, the `main-canary` catch-all (R-ADR0053-10) is the only detector. The build PR's rule-text step amends -05's wording to say so.
- **Not changed.** The soak report (`scripts/ci_pr_shadow_soak.py`). Amendment 10's folder list still names `.claude/memory-snapshot/`, but a memory-only diff is classified `memory` first, so that folder takes the docs skip only on a docs + memory PR.

**Class 70 at build.** `always-run-hand-kept` fires if the `_select_base` line naming `_is_partial` (`scripts/tia_select.py:159`) is removed or rewritten (an identical re-add is exempt). `fail-to-full-narrowed` fires if the `empty-pick` `route_full` line is net-removed, or a `skip-verdict` line is added to `lint.yml`. Each needs a strict-shape commit-body marker, `Test-impact-selection-safety-removed: <sub-shape>: <reason>`, citing this amendment and its record. Prefer the shapes that fire nothing: a new keyword on `select()` and an added guard before the existing `empty-pick` line.

## Amendment 25 — 2026-12-02: the canary dispatches its own bisect when a bot started it

Architect ruling 2026-12-02, made under the operator's delegation. Decision log:
`docs/decisions/2026-12-02-canary-bisect-self-dispatch.md` (`../decisions/2026-12-02-canary-bisect-self-dispatch.md`).
**Status: built.** The `canary-status` step and `scripts/tests/test_main_canary_bisect_dispatch.py` landed on this branch.

**Why.** `main-canary-dispatch.yml` starts `main-canary.yml` with `GITHUB_TOKEN`. GitHub raises no `workflow_run`
event when such a run completes, so `tia-canary-bisect.yml` never fires for it. Since 2026-11-27, 0 of the 7
bot-dispatched canary runs whose job `scripts/tests catch-all canary` failed were bisected (measured by the coordinator
2026-12-02 from the Actions REST API). Scheduled and human-dispatched runs were. R-ADR0053-10's "a red catch-all triggers a bisect"
was false for up to 7 of 8 runs a day.

**Ruling.** `main-canary.yml`'s `canary-status` job gets a step `Dispatch TIA canary bisect`:

- it runs `gh workflow run tia-canary-bisect.yml --ref main -f canary_run_id=<this run id> -f dry_run=false`;
- it runs when any needed job failed, and `github.actor` and `github.triggering_actor` are both
  `github-actions[bot]`;
- the job's own `permissions:` block gains `actions: write`; the workflow-level block does not change.

The actor guard is the dedup. A scheduled run's actor is a human, and a human re-run's triggering actor is a human;
both raise `workflow_run` `[unverified for re-runs]`, so the step skips them. The guard does not read `github.event_name`, which the main-canary
parity test bans in `if:` lines. Dispatching on any failed job, not only the catch-all, is safe: the bisect's gate
re-checks that the catch-all job failed and otherwise posts nothing.

**Why an amendment, not only a record.** R-ADR0053-10 is the text an agent reads before touching either file, and it
called the dispatch trigger a manual path with `dry_run` true by default. Left alone, it invites three wrong edits: dropping
`actions: write` from `canary-status` as excess scope, deleting the step as a duplicate of `workflow_run`, or renaming
a bisect input without updating its one machine caller. The rule now names the caller and the input contract.

**Rule rows edited here** (canonical block and standards row, same commit): R-ADR0053-10. No `R-ADR0053-NN` is added
or removed.

**Not caught, said in place (§6.3).**
- `scripts/tests/test_main_canary_bisect_dispatch.py` `problems()` (proven by `test_input_renamed_in_bisect_workflow_only`) asserts every `-f <name>=` input in the step is a
  `workflow_dispatch` input of `tia-canary-bisect.yml`, so a renamed `canary_run_id` or `dry_run` fails that test.
- If `main-canary-dispatch.yml` ever moves to a PAT or a GitHub App token, its runs raise `workflow_run` and the actor
  changes, so the step stops firing and the event path takes over. No run is lost, but this amendment then
  describes a dead step.
- Class 70 `oracle-removed` watches deletion of `main-canary.yml`, not a removed step. Deleting the step fires nothing.

**Unchanged.** `tia-canary-bisect.yml`, its triggers, its default `dry_run: true` for a human dispatch, its
`bisect`/`report` permission split and every verdict rule. The canary cadence (Amendment 22).

**Standing axes.**
- **Parallel stack:** no frontend change; the canary's frontend jobs only feed the "any needed job failed" condition.
- **Scaling:** at most 7 extra bisect runs a day, one per failed bot-started canary run; a run whose catch-all passed
  stops at the gate.
- **Agentic lens:** the three wrong edits above. The rule text covers them.
- **Internalization:** `.claude/rules/test-impact-selection.md` already loads on both workflow files; it gains one
  bullet at build (bot-started canaries self-dispatch the bisect), through `policies/claude-rules-roster.yaml` only.
  No change to CLAUDE.md, hooks, memory, sub-agent envelopes or the commit-message redirect script.

## Links

- Walk log: `docs/decisions/2026-10-15-adr-0053-test-impact-selection-walk.md` (`../decisions/2026-10-15-adr-0053-test-impact-selection-walk.md`)
- Amendment 2 walk log: `docs/decisions/2026-10-27-adr-0053-amendment-2-shadow-in-ci.md` (`../decisions/2026-10-27-adr-0053-amendment-2-shadow-in-ci.md`)
- Amendment 3 walk log: `docs/decisions/2026-10-28-adr-0053-amendment-3-reads-git-routing.md` (`../decisions/2026-10-28-adr-0053-amendment-3-reads-git-routing.md`)
- Amendment 6 decision log: `docs/decisions/2026-11-01-adr-0053-amendment-6-miss-flag.md` (`../decisions/2026-11-01-adr-0053-amendment-6-miss-flag.md`)
- Amendment 5 decision log: `docs/decisions/2026-10-31-adr-0053-pr-0053-8-alarm-only.md` (`../decisions/2026-10-31-adr-0053-pr-0053-8-alarm-only.md`)
- Amendment 4 walk log: `docs/decisions/2026-10-29-adr-0053-amendment-4-catch-all-shard.md` (`../decisions/2026-10-29-adr-0053-amendment-4-catch-all-shard.md`)
- Amendment 8 decision log: `docs/decisions/2026-11-04-adr-0053-catch-all-four-shards.md` (`../decisions/2026-11-04-adr-0053-catch-all-four-shards.md`)
- Amendment 9 walk log: `docs/decisions/2026-11-05-adr-0053-amendment-9-partition-of-the-run-list.md` (`../decisions/2026-11-05-adr-0053-amendment-9-partition-of-the-run-list.md`)
- Amendment 10 decision log: `docs/decisions/2026-11-05-adr-0053-amendment-10-docs-fast-path.md` (`../decisions/2026-11-05-adr-0053-amendment-10-docs-fast-path.md`)
- Amendment 11 decision log: `docs/decisions/2026-11-05-adr-0053-amendment-11-docs-fast-path-widen.md` (`../decisions/2026-11-05-adr-0053-amendment-11-docs-fast-path-widen.md`)
- Amendment 12 decision log: `docs/decisions/2026-11-06-adr-0053-own-file-missing-drop.md` (`../decisions/2026-11-06-adr-0053-own-file-missing-drop.md`)
- Amendment 13 decision log: `docs/decisions/2026-11-07-adr-0053-amendment-13-persistent-flag-alarm.md` (`../decisions/2026-11-07-adr-0053-amendment-13-persistent-flag-alarm.md`)
- Amendment 14 decision log: `docs/decisions/2026-11-10-adr-0053-amendment-14-weighted-shards.md` (`../decisions/2026-11-10-adr-0053-amendment-14-weighted-shards.md`)
- Amendment 15 decision log: `docs/decisions/2026-11-11-adr-0053-amendment-15-mixed-pr-skip.md` (`../decisions/2026-11-11-adr-0053-amendment-15-mixed-pr-skip.md`)
- Amendment 16 decision log: `docs/decisions/2026-11-12-adr-0053-amendment-16-pr-ci-scope.md` (`../decisions/2026-11-12-adr-0053-amendment-16-pr-ci-scope.md`); ruling record `docs/decisions/2026-11-08-adr-0053-canary-full-pr-ci-scoped.md` (`../decisions/2026-11-08-adr-0053-canary-full-pr-ci-scoped.md`)
- Amendment 17 decision log: `docs/decisions/2026-11-12-adr-0053-amendment-17-listed-dir.md` (`../decisions/2026-11-12-adr-0053-amendment-17-listed-dir.md`)
- Amendment 18 decision log: `docs/decisions/2026-11-15-adr-0053-amendment-18-trace-workers.md` (`../decisions/2026-11-15-adr-0053-amendment-18-trace-workers.md`)
- Amendment 19 decision log: `docs/decisions/2026-11-17-tia-check-2-serial-retrace.md` (`../decisions/2026-11-17-tia-check-2-serial-retrace.md`)
- Amendment 20 decision log: `docs/decisions/2026-11-19-adr-0053-amendment-20-pr-ci-caller-profile.md` (`../decisions/2026-11-19-adr-0053-amendment-20-pr-ci-caller-profile.md`)
- Amendment 20 sixth-round decision log: `docs/decisions/2026-11-20-adr-0053-diff-unreadable-row.md` (`../decisions/2026-11-20-adr-0053-diff-unreadable-row.md`)
- Amendment 21 decision log: `docs/decisions/2026-11-22-adr-0053-amendment-21-flake-not-miss.md` (`../decisions/2026-11-22-adr-0053-amendment-21-flake-not-miss.md`)
- Amendment 22 decision log: `docs/decisions/2026-11-26-drop-main-push-runs.md` (`../decisions/2026-11-26-drop-main-push-runs.md`)
- Amendment 23 decision log: `docs/decisions/2026-11-27-tia-activate.md` (`../decisions/2026-11-27-tia-activate.md`)
- Amendment 25 decision log: `docs/decisions/2026-12-02-canary-bisect-self-dispatch.md` (`../decisions/2026-12-02-canary-bisect-self-dispatch.md`)
- Pre-push pause: `docs/decisions/2026-10-23-pause-prepush-catch-all.md` (`../decisions/2026-10-23-pause-prepush-catch-all.md`), `scripts/tests/test_prepush_catch_all_pause.py`
- Evidence: `docs/reference/audits/2026-10-15-tia-prototype-1498/results.json` (`../reference/audits/2026-10-15-tia-prototype-1498/results.json`) and its `README.md`
- ADR-0049 (`ADR-0049-import-skip-coverage-gate.md`) (partially superseded)
- 2026-06-02 docs paths-ignore decision (`../decisions/2026-06-02-lint-yml-docs-paths-ignore.md`) (amended)
- Frontend half: 2026-10-12-prepush-frontend-gate-skip.md (`../decisions/2026-10-12-prepush-frontend-gate-skip.md`)
- ADR-0035 (`ADR-0035-discipline-telemetry-permanent-shape.md`), ADR-0043 (`ADR-0043-refactor-check-efficacy-instance.md`) (telemetry store precedent; superseded for shadow by Amendment 2: artifact only)
- ADR-0050 (`ADR-0050-local-minipc-remote-control-devboxes.md`) Axis 14 (accepted token risk)
- ADR-0051 (`ADR-0051-self-hosted-ci-runners-home-ci-boxes.md`) (home CI boxes; not this ADR's
  host, which is GitHub-hosted `ubuntu-24.04` per Axis 5. If CI moves there, PR-0053.2's ptrace
  probe must re-run on those boxes)
- Task rows #1498, #1456, #1530, #1563; `scripts/run_pre_push_unittest_discover.sh`,
  `scripts/prepush_scope.py`, `.github/workflows/graph-publish.yml`, `.github/workflows/lint.yml`,
  `.github/workflows/lint-docs-noop.yml`
