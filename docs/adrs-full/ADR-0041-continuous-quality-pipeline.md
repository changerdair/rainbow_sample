---
id: ADR-0041
title: Continuous Quality Pipeline
status: accepted
date: 2026-07-27
supersedes: []
superseded_by: []
---

# ADR-0041: Continuous Quality Pipeline

> Reference copy of the source ADR. Paths and issue numbers in the text refer to the original project. Links to files outside the showcase appear as text.

## TL;DR

Formalise the ad-hoc, operator-driven quality flow —
`explore-plan → self-advancing loop → review fan-out → fold → mutation-tested →
red-teamed → hardened` — into **one governed, bounded, repeatable composition
discipline**. It **composes** five accepted disciplines (ADR-0017 review
coordination, ADR-0026 mutation governance, ADR-0032 PBT, ADR-0034 self-advancing
loop, ADR-0039 efficacy harness) and promotes the two currently-informal stages
(**red-team**, **harden**) to first-class stages with their own erosion floor. The
pipeline is modelled as a **mechanical spine** punctuated by a **closed set of four
sacred gates** (G0 plan-approval · G1 high-crit-finding disposition · G2
property-ratification · G3 PR-open/merge); the spine auto-advances under ADR-0034's
loop, and terminates at a human gate — never auto-merges. Two load-bearing new
positions: (1) a **scoped-inline `mutmut`/Stryker run over just the diff hunks
BLOCKS before PR-open** — a stronger per-PR guarantee than status quo — carried by a
**paired ADR-0026 amendment** that argues the partial reversal of its nightly-only
cadence head-on (the full-corpus cost objection does not apply to a diff-scoped run);
and (2) the coordinator **orchestrates but MUST NOT self-verify** — every
verification stage is a delegated independent agent, because self-verification
structurally cannot deliver the adversarial guarantee. Born **instrumented** via
ADR-0039 (five `(surface, intervention)` pairs), so the pipeline's value — and the
provisional scoped-mutation amendment — is measured, not assumed. Mints **Class 59
`Quality-pipeline-floor-removed`** (eight native sub-shapes; number re-verified at
build). Acceptance is **doc-only** (ADR-0024/0026/0034 precedent) — the substrate
(the rule file, `erosion_check.py` detector, the two agent envelopes, `/pipeline-audit`,
CLAUDE.md line, `R-ADR0041-NN` rules) ships in follow-up PRs.

**Ratified 2026-07-27 — all twelve axes accepted (doc-only).** Walked one axis per
turn per ADR-0005 baby-steps; the agentic-safety lens (ADR-0024 §I.3.e) was applied at
each sub-question and its finding is recorded inline per axis. The single walk
transcript (not one decision-log entry per axis) is this session's architect record;
the ADR-0026 amendment carries its own Class-8 decision-log entry.

## Context

Project Rainbow is agentic-developed: Claude is the primary developer across `/clear`
boundaries, the user is architect / reviewer (CLAUDE.md posture). The project already
runs — informally, driven turn-by-turn by the operator — a recognisable quality flow:
orient with `/explore-plan`, let the ADR-0034 loop advance mechanical steps, fan out a
review swarm (ADR-0017 §C), fold the findings back into the PR, lean on the nightly
mutation run (ADR-0026), and — increasingly — run a *second, adversarial* pass that
tries to **break** the change rather than confirm it, then harden against what it
finds.

A live instance ran during this very ADR's own development sessions:
`/explore-plan → ADR-0034 loop → review fan-out → fold → [nightly mutation, separate] →
a second adversarial "refute-it" fan-out → hardened by widening a regression test`. The
**motivating anecdote**: that second adversarial pass caught a **test false-pass** — a
test that appeared green but was not actually exercising the code path it claimed —
precisely because it was a **fresh agent told to break the work**, not the author
re-reading their own output. That is the empirical seed of this ADR's central
independence requirement (Axis 7).

Today this flow is **not governed**: its stages are not named as a unit, red-team and
harden have no erosion floor, there is no bound on how long a "keep trying to break it"
loop may run, and the per-PR mutation guarantee is weaker than it could be (mutation is
nightly-only per ADR-0026's deliberate CI-budget decision). This ADR formalises the
flow, bounds it, and instruments it.

### Constraints (fixed inputs — not open axes)

Two framings were ratified by the operator before the walk opened and are **not**
re-litigated here:

1. **Vehicle = a NEW standalone ADR**, not an amendment to ADR-0017. It *composes*
   ADR-0017/0026/0032/0034/0039 and adds the two informal links (red-team, harden) as
   first-class stages with their own floor.
2. **Cost posture = scoped-inline mutation blocks per-PR** — a stronger guarantee than
   the nightly-only status quo, which **partially reverses ADR-0026's deliberate
   "mutation is nightly/weekly-only, for CI-budget reasons" decision**. The ADR argues
   that reversal head-on via a paired ADR-0026 amendment (Axis 6).

### Non-goals

- This ADR does **not** replace ADR-0026's nightly/weekly full-corpus mutation — that
  stays, as the scope authority (adjacent, consumed).
- This ADR does **not** relax any ADR-0034 sacred gate: merge, ADR-ratification, and
  high-crit-finding disposition stay human across the whole pipeline.
- This ADR does **not** re-decide review-coordination mechanics (ADR-0017 §C.5/C.6
  stand) or own the telemetry/efficacy substrate (ADR-0035/0039 are consumed, not
  redefined).
- This ADR does **not** adopt the Workflow orchestration tool in v1 (held in reserve
  as a measured-gated forward path, Axis 7).
- Acceptance is **doc-only**; this ADR does not author the rule file, the
  `erosion_check.py` detector, the agent envelopes, the `/pipeline-audit` skill, the
  CLAUDE.md line, or the canonical `R-ADR0041-NN` rules — those ship in follow-up PRs.

## Decision

Stated per axis (one decision at a time per ADR-0005). Axes A1–A4 fix *the pipeline as
a governed unit* (taxonomy, the two/three new stages, termination); A5–A6 the *cost
reversal* (scoped-inline mutation + the ADR-0026 amendment); A7–A8 the *orchestration
and measurement*; A9–A12 the *erosion floor and the mandatory trio* (internalization,
parity, external-scaling). The agentic-safety lens finding is recorded inline per axis.

### Axis 1 — Pipeline taxonomy + composition boundary

**Decision.** Model the pipeline as a **mechanical spine** the ADR-0034 loop
auto-advances — `plan-scaffold → loop-implement → review-fanout-spawn →
scoped-mutation-run → red-team-fanout-spawn → harden-apply(non-sacred) →
re-run-until-dry` — **punctuated by a closed, enumerated set of four sacred gates**,
the only places the loop halts for a human:

| Gate | Meaning | Inherited from |
|---|---|---|
| **G0** | plan approval (`explore-plan` → ExitPlanMode) | ADR-0034 (already sacred) |
| **G1** | high-crit finding disposition (fold + red-team) | ADR-0034 sacred |
| **G2** | property / invariant ratification | ADR-0032 (sacred) |
| **G3** | PR-open + merge (visible / irreversible-on-main) | ADR-0034 no-auto-merge + `/ship` |

The sacred set is a **short closed enumeration = the erosion floor** — future-Claude
cannot silently promote a sacred step because the gate list *is* the named floor. Mixed
stages resolve cleanly: *fold* is spine (mechanical-record) up to G1 (sacred-dispose);
no stage is mislabelled.

**Composition boundary.** IN the ADR-0041 floor: the ordered spine + the four gates, run
per-task, pre-PR (the scoped-inline mutation gate is IN, Axis 5). ADJACENT (consumed,
not governed): nightly/weekly full-corpus mutation (ADR-0026), the telemetry trunk
(ADR-0035), the efficacy read-side (ADR-0039).

**Agentic-safety lens.** Modelled as a flat 7-stage list, future-Claude collapses
red-team+harden into "review" (they rhyme) and drops the adversarial mandate, or
auto-advances through a disposition. The closed spine+gates prevents silent promotion;
*fold* is forced to mechanical-record-only (high-crit → G1); *harden* auto-applies only
when it strengthens; "loop-until-dry" is forced to mean **ready-for-human at G3, never
merged**.

### Axis 2 — The two new stages: implementation red-team + test-harden

**Decision — red-team is a lens, not a new capability.** Implementation red-team is the
review fan-out **re-run under a closed refute-mandate contract** ("default-to-REFUTED;
break the PASS claim, do not confirm it"), reusing the ADR-0017 §C fan-out machinery
with an inverted default disposition — *plus* a named bridge that **escalates
invariant-shaped findings into ADR-0032 PBT** (`extra.escalate_to = "pbt"` →
`/draft-properties`), so genuine fuzzing stays where it is already mutation-proven +
architect-ratified rather than forking a second ungoverned fuzz path.

*I/O contract.* Consumes the folded diff + the review's PASS claims; default disposition
REFUTED; emits Findings with `agent = "red-team"`, `rule_id = R-ADR0041-NN`, `severity`,
optional `extra.escalate_to`. Because `derive_finding_id = short_hash(agent ∥ rule_id ∥
path ∥ line ∥ …)` keys on `agent`, the same defect surfaced by red-team is a **distinct
ledger row** from the review's row *by construction* — that distinctness is the
efficacy signal (it records "red-team caught what review passed"). High-crit → G1.

**Decision — harden is a closed set of strengthen-only moves (four).** Test-harden is
exactly one of: (1) **widen-a-test** (extend an existing test to the new breaking case;
never delete/loosen); (2) **add-a-property** (new PBT — not a verified invariant until
mutation-killed AND architect-ratified → **G2**); (3) **tighten-an-existing-invariant**
(strengthen an assertion/type/ban-rule/schema); (4) **add-a-runtime-guard/assertion in
PRODUCT code** (guard over existing intended behavior — distinct from (3) which
strengthens an assertion that already exists). Each move is monotonic-strengthening. A
change that would **delete or weaken** a snapshot / property / ban-rule / assertion is
*by definition* an erosion class (Class 47 for property-weakening; the item-6
propagation classes otherwise) → it does **not** auto-apply; it routes to a sacred gate +
decision-log. **"Harden" and "erode" are structurally disjoint sets.**

*Harden I/O contract.* Consumes a **must-fix**-dispositioned finding; emits one move +
a provenance binding recording `ref = derive_finding_id(source_finding)` on the change
(so finding → harden is a join, not a guess). Moves (1)/(3)/(4) auto-apply iff
strengthen-only ∧ touching no erosion class; move (2) auto-*drafts* but never
auto-*ratifies* (G2 sacred); anything touching an erosion class → sacred gate.

**Agentic-safety lens.** Regenerated as a fuzzer, red-team forks an ungoverned second
fuzz path that can diverge from PBT; regenerated as "just review again", it loses the
REFUTED default and the false-pass slips through — the lens forces the named
refute-contract + PBT bridge. Never dedup across agents (agent is in the finding-id key
by construction). Regenerated as "widen-until-green", harden masks the defect — the lens
forces the strengthen-only closed set, with weakening structurally an erosion class. An
auto-drafted property must not count as "dry" until G2-ratified.

### Axis 3 — Spec-conformance red-team + code-harden

**Decision — a second, distinct red-team lens.** Where impl-red-team refutes the
*implementation PASS claim*, **spec-red-team** refutes *"the code satisfies the SPEC"* —
it enumerates **required-but-absent / mis-implemented behavior** (an *implementation*
gap: behavior the SPEC mandates that the code does not implement, NOT a test-coverage
gap). Its **oracle is the SPEC's FR/AC roster**, sourced as `/reconcile --spec` sources
it; it runs `/reconcile --spec` first as the cheap mechanical **coverage pre-filter**,
then applies the LLM read only to FRs flagged absent or behaviorally-unverified. This
**is exactly the behavioral half that ADR-0037's `/reconcile --spec` explicitly punts**
(*"the behavioral half — does the code match the SPEC prose — still needs an LLM read
and is not mechanised here"*) — composed, not forked.

*I/O contract.* `agent = "spec-red-team"`, `rule_id = R-ADR0041-NN`, `extra.fr_ref =
"SPEC-NNNN FR-k"`; distinct ledger rows (never-dedup). A spec-red-team finding **never
auto-closes**.

**Decision — code-harden is ALWAYS sacred → G0.** Implementing missing SPEC behavior is
*net-new behavior = a decision*, so spec-red-team is a **detector that HALTS the
pipeline at G0** (`/explore-plan` re-entry) with a "missing required behavior" finding —
it never auto-implements. The crisp line: **test-harden strengthens EXISTING behavior
(may auto-apply); code-harden implements ABSENT behavior (always G0).** Disambiguation
between a test-harden move-(4) guard and a code-harden is read off the finding's
**`agent` provenance** (impl-red-team → test-harden path; spec-red-team → code-harden/G0),
a fixed fact set at detection time by whichever oracle caught it — never a fresh
per-case triviality judgment; genuinely ambiguous → conservative G0.

**Agentic-safety lens.** A single diff-oracle red-team never checks SPEC completeness
(you cannot diff against absent code), so missing-but-never-attempted behavior ships
silently — the lens forces two distinct named lenses with two named oracles.
Auto-implementing missing SPEC behavior is the most dangerous auto-advance in the
pipeline — the lens forces code-harden always-G0 and disambiguation by `agent`
provenance, ambiguous → conservative G0. A live spec-conformance gap **blocks autonomous
termination** (it must land on G0).

### Axis 4 — Termination + the sacred-gate rule

**Decision — "dry" is bounded, the counter is ADR-0034's, the blocking set is closed.**

- **"Dry" = zero-*new*-must-fix** (findings already dispositioned by `derive_finding_id`
  do not recount), sustained for **K consecutive clean rounds**, where **K is a named
  per-loop constant** like `MAX_ITERATIONS`: `K_review = 1` (near-deterministic fold),
  `K_adv = 2` (adversarial passes have false-negatives; two consecutive clean rounds is
  the floor). **Lowering K is the erosion direction.**
- **One shared durable counter.** The pipeline's inner loops (the `review→fold→re-review`
  inner loop, and the adversarial band) are ADR-0034 auto-advances like any other: every
  round increments the **same disk-durable `iteration_count`**, bounded by the **same
  `MAX_ITERATIONS = 25`**. No parallel counter, no raised cap. A `/clear` mid-pipeline
  inherits ADR-0034's carry-forward + malformed→`None` fail-safe. **A gate-clear is a
  re-arm with the counter carried FORWARD, never a reset** — otherwise a task bounces off
  gates indefinitely, the runaway ADR-0034 already guards against. (Token budget is
  **deferred** — the durable iteration cap is the single `/clear`-proof floor; a
  non-durable token early-halt can be added later by amendment if 25 proves too coarse.)
- **Closed NON-autonomous-termination set (N1–N5)** — the loop cannot self-terminate and
  must land on the named gate: **N1** unratified add-a-property harden → G2; **N2** any
  undispositioned spec-red-team finding → G0; **N3** any undisposed high-crit finding →
  G1; **N4** `MAX_ITERATIONS` reached without "dry" → halt-and-surface (terminal); **N5**
  a harden that would touch an erosion class → sacred gate + decision-log. Anything
  outside the set defaults to **halt-and-surface** (fail-safe).
- **Two closed terminal states:** SUCCESS → **G3 ready-for-human (PR-ready, never
  auto-merged)**; LOUD FAILURE → **N4 halt-and-surface** — never a silent "dry"/green.

**Agentic-safety lens.** "Dry = 1 clean round" ends the adversarial loop on a stochastic
pass with a latent false-negative (the motivating anecdote) — the lens forces K named
per-loop, adversarial ≥ 2. Three per-loop caps regenerate as 25-each (75 effective) or
as a fresh in-context counter `/clear` zeroes — the lens forces one shared durable
counter. Treating a gate-clear as a fresh start enables unbounded gate-bouncing — the
lens forces carry-forward. "Ran out of budget → ship it" is the silent-pass trap — the
lens forces N4 loud halt-and-surface as a distinct terminal state.

### Axis 5 — Scoped-inline mutation gate

**Decision — diff-hunk-scoped, blocking-as-a-finding, additive to the nightly.**

- **Scope = diff-hunk.** Mutant scope = changed files ∩ eligible corpus; **must-kill set
  = mutants whose source line falls inside the `git diff origin/main..HEAD` hunks**.
  Backend: mutmut file-execute (respecting the `mutants/` sandbox-CWD quirks) + a
  hunk-line post-filter. Frontend: Stryker `--mutate file:startLine-endLine` native.
  **Cost scales with diff size, not corpus size** — the load-bearing argument the Axis-6
  amendment rests on.
- **Ceiling + fallback.** A named mutant-count ceiling `SCOPED_MUTATION_MAX_MUTANTS`
  (not wall-clock — machine-dependent, non-reproducible). On exceed → **halt-and-surface**
  ("split the PR or explicitly defer to nightly with human sign-off"); **defer-to-nightly
  is a human decision, never an automatic degrade-to-advisory.**
- **"Blocks" = a surviving mutant is a must-fix FINDING**, not a separate hard CI red. A
  survivor (`agent = "scoped-mutation"`) → feeds **test-harden move-1 (widen-a-test)** →
  re-run scoped-mutation until zero new survivors (the Axis-4 "dry" bound). Mutation is
  the **third member of the adversarial band** {impl-red-team, spec-red-team,
  scoped-mutation}, interleaved co-equal under one `K_adv` band-dry bound, with the
  efficiency rule that scoped-mutation only re-runs when a harden since the last run
  touched a mutated file's tests.
- **Additive to ADR-0026.** Scoped-inline **never replaces or weakens** the nightly
  full-corpus run (that would be **Class 31 `Mutation-cadence-decayed-silenced`**). It
  **reuses** the Class-30 coverage-allowlist as its eligibility boundary (mutates diff ∩
  the same ready corpus; new files below the coverage threshold are not scoped-mutated)
  and the Class-52 equivalent-mutant allowlist as survivor-exclusion (an allowlisted
  known-equivalent survivor is NOT a must-fix). Scoped-inline graduates nothing into
  `paths_to_mutate` and carries no score-of-record.
- **Property interaction.** Scoped-mutation is the **"mutation-killed" evidence** an
  add-a-property harden's G2 ratification consumes; it does **not** itself ratify
  (necessary, not sufficient).

**Agentic-safety lens.** Widening scope back to whole-file/corpus (slow → tempts
skipping) or narrowing to skip mutants — the lens forces the deterministic diff-hunk
rule. "Too big → advisory, ship it" evaporates the gate — the lens forces the named
ceiling → halt-and-surface, human-only defer. Rebuilt as a bolt-on CI red, a survivor
hard-blocks with no harden path or gets dismissed — the lens forces survivor = must-fix
finding feeding harden. "We mutate per-PR now, drop the nightly" is Class 31 — the lens
forces additive-only. "Mutate everything in the diff" ignores Class 30/52 (noise +
infinite harden loop on unkillable mutants) — the lens forces reusing both allowlists.

### Axis 6 — Paired ADR-0026 amendment

**Decision — ADR-0041 AMENDS ADR-0026, it does not supersede it.** ADR-0026 stays
`accepted`. Qualified: only its axis-2 cadence ruling *"mutation is nightly/weekly-only,
NOT per-PR"*, narrowed to *"not-per-PR for full-corpus; per-PR for diff-scoped."*
**Stands unchanged:** (1) mutation = sole quality gate; (2) nightly = full-corpus scope
authority over `paths_to_mutate`; (3) coverage = scope-readiness; (4) Class 30; (5)
Class 31; (6) Class 52.

**The head-on budget argument.** ADR-0026's per-PR refusal was **full-corpus-specific**
(cost scales with corpus size). Scoped-diff mutation's cost scales with **diff size**
(Axis 5), hard-bounded by `SCOPED_MUTATION_MAX_MUTANTS` — a **categorically different
cost profile ADR-0026 never evaluated**, because the scoped variant was not on the table
when it ruled. This is **not** "we now accept the cost we rejected": **full-corpus-per-PR
stays rejected**; only diff-scoped is admitted. Per-PR cost figures are `[unverified]`
until measured; **ADR-0039 (Axis 8) is the measurement vehicle**, and the amendment is
admitted **provisional-on-measurement** — the `(scoped-mutation-gate, per-PR)` pair is
the named continuation/retirement evidence.

**Sole-gate strengthened, not contradicted.** Scoped-inline is **still mutation** — an
earlier application of the same sole gate, not a new gate-kind. ADR-0026's core stance is
reinforced (mutation now gates at two cadences, both mutation).

**The canonical two-cadence boundary text** (lands verbatim in both docs): *Nightly
full-corpus (ADR-0026) = scope authority over all `paths_to_mutate`; the sole-quality-gate
corpus of record; graduation and score-of-record live here. Per-PR diff-scoped (ADR-0041)
= diff-hunk-local early-catch, bounded by `SCOPED_MUTATION_MAX_MUTANTS`, feeds the harden
loop. Neither subsumes the other. The per-PR gate graduates nothing, carries no
score-of-record, and never substitutes for the nightly (Class 31). **The nightly remains
mandatory regardless of per-PR pass/fail.***

**Propagation.** Fires **Class 8 `ADR-amended`** (manual strict-shape `# ADR-amended:`
commit-body line per the extension-edit gotcha — a pure-append amendment section may not
trip the detector — + its own decision-log entry). Rides Class 31 (nightly guard) +
Class 59 (scoped-gate guard); mints no new class or registry row.

**Agentic-safety lens.** Read as supersede → drop the nightly. Read as "the cost concern
was wrong" → run the expensive full-corpus-per-PR. Read as "a new per-PR gate = a new
gate-kind" → open coverage/lint as rivals. Read as "per-PR passed → nightly optional".
The lens forces the narrow AMEND + stands-unchanged list, scoped-only reversal, same
mutation gate earlier, and the boundary text's "nightly remains mandatory regardless of
per-PR pass/fail".

### Axis 7 — Orchestration vehicle + orchestrate-not-self-verify

**Decision — extend the ADR-0017 main-thread coordinator; no Workflow in v1.** The main
thread **is** the coordinator (already top-level, already fans out per §C.5 — the
nested-spawn limit does not bite one-level fan-out from the top level). The ADR-0034
Stop-hook loop drives rounds turn-by-turn; each round the main thread fans out the §C.6
roster, collects findings, evaluates N-conditions, halts-or-continues, increments the
durable counter. The decisive observation: **sacred conditions N1–N5 are data-dependent
(discovered mid-round from findings)**, so there is *no gate-free mechanical segment* to
delegate to a run-to-completion primitive — the continue-or-halt decision must live in
the outer loop, which can pause for a human between turns.

*Primitive ownership.* Durable counter, sacred-gate halts, and the loop-until-dry bound
are owned by the **ADR-0034 outer loop**; fan-out is main-thread over the **ADR-0017 §C.6
roster**. The **Workflow tool** is named as the **forward upgrade path (Option 3):** a
narrow per-*round* fan-out+join primitive (deterministic parallelism + 2-level fold
fan-out), adopted only if the Axis-8 measurement shows it earns its keep, and only with
the guardrails that (a) any Workflow takes a budget-*grant* = `MAX_ITERATIONS −
current_count` and holds **no independent iteration budget** (forward-armed Class-59
sub-shape #8), and (b) it *invokes* the §C.6 roster, never replaces it. Workflow-owns-spine
is **rejected** (a run-to-completion background primitive cannot halt-for-human mid-run
nor persist state across `/clear`).

**The orchestrate-not-self-verify requirement (correctness, not efficiency).** The
coordinator **MUST NOT self-verify.** Every verification stage (review lens,
impl-red-team, spec-red-team, and the scoped-mutation survivor-triage) is a **delegated
independent sub-agent**; the coordinator's role is limited to fan-out, finding-collection,
N-condition evaluation, and gate-halting. Self-verification structurally cannot deliver
the adversarial guarantee — an author re-reading its own folded code carries an "it works"
bias and holds the whole pipeline context in-window, so it cannot adopt the fresh, bounded,
hostile stance a refutation's credibility depends on (the motivating false-pass was caught
by a *fresh* agent). This **generalises ADR-0017 §C.5's independence** (which already fans
review out to sub-agents) to the red-team and mutation-triage stages.

**Agentic-safety lens.** A Workflow with its own iteration budget silently shadows the
durable counter; a Workflow hardcoding an agent list bypasses the §C.6 roster; a
background Workflow runs *past* a data-dependent sacred gate. The lens forces v1 to
introduce no primitive that can shadow the counter or swallow a gate, and forces the
delegation contract to be a structural rule (`self-verification-inlined` is the erosion
that dissolves the guarantee, Axis 9).

### Axis 8 — Efficacy instrumentation (born-instrumented)

**Decision — born-instrumented via ADR-0039 L0/L2, consuming not redefining the
substrate.** Two L0 emit sites, both on existing machinery: pipeline entry (the existing
ADR-0039 `explore-plan` Stop emit) + per-round on the **ADR-0034 Stop-hook boundary**
(each mechanical auto-advance already hits a Stop → emit an `efficacy-usage.jsonl` row
`{stage, delegated?, findings_count, tokens, mutants_run, survivors}`). Reuses ADR-0035's
`telemetry-data/_trunk` store + ADR-0039's L0 schema; **pipeline-specifics ride `extra`,
not a rival schema; ADR-0035 vocab untouched.**

**Five `(surface, intervention)` pairs:**

1. `(scoped-mutation-gate, per-PR)` — L0/L2, **provisional-on-measurement** (Axis 6): does
   the per-PR gate catch diff-local weak tests earlier than the nightly at a justified
   cost? **The pair that can justify or retire the ADR-0026 amendment.**
2. `(pipeline, red-team+harden)` — L2: does the adversarial band catch more real defects
   per token than review-alone?
3. `(coordinator, delegate-every-verification)` — the **delegation/independence rate** (L0
   countable from the `delegated?` field; L2 correlated with defect-catch); **doubles as
   the runtime trip-wire for `self-verification-inlined`.**
4. `(spec-red-team, FR/AC-roster)` — L2: the ADR-0037 behavioral-read's real catch-rate
   (the newest/least-proven capability, so the pair most worth born-in; near-free on the
   same per-round emit).
5. `(fold, per-bug-class-fan-out vs single-agent)` — deferred L3 ablation (the Option-1
   leaf-fan-out vehicle exists today, so the experiment is not blocked on the Workflow).

**Guardrail + provisional wiring.** Rides **ADR-0039 Class 58 `Efficacy-measurement-integrity`**
+ **ADR-0035 Class 55** (L0 emit floor); **mints no rival measurement path and no new
measurement class.** The ADR-0026 amendment text names `(scoped-mutation-gate, per-PR)` as
its continuation/retirement evidence — if it measures as not-earning-its-keep, that is the
named grounds for a future re-amendment.

**Agentic-safety lens.** Regenerated without emit points, the value is assumed — the lens
forces the L0 emit onto the Stop-hook boundary as part of the pipeline's definition. A
bespoke pipeline-metrics store dodges Class 58 — the lens forces reuse of `_trunk` +
`efficacy-usage.jsonl`. Instrumenting only the obvious pair drops the provisional pair and
the amendment becomes permanent-by-default — the lens forces the five named pairs.

### Axis 9 — Erosion floor: Class 59 `Quality-pipeline-floor-removed`

**Decision — one native class + a detector over a frozen sub-shape set.** **Class 59
`Quality-pipeline-floor-removed`** (number re-verified at build — 56/57 collided once in
the drift track's parallel walk). Detector `scripts/erosion_check.py:_quality_pipeline_floor_removed`
over a frozen `_QUALITY_PIPELINE_FLOOR_SUBSHAPES` frozenset, checking the frozen constants
`_K_REVIEW`, `_K_ADV`, `SCOPED_MUTATION_MAX_MUTANTS`, `_PIPELINE_LENS_ROSTER`,
`_ADVERSARIAL_BAND`, the scope-derivation reference, and the survivor→harden wiring.

**Eight native sub-shapes:**

| # | Sub-shape | Detection | Axis |
|---|---|---|---|
| 1 | `adversarial-round-count-lowered` | static (`_K_REVIEW`/`_K_ADV`) | A4 |
| 2 | `silent-dry-on-exhaustion` | structural (halt path) | A4 |
| 3 | `scoped-mutation-scope-narrowed` | static (scope rule + eligibility) | A5 |
| 4 | `scoped-mutation-fallback-silent` | static (`SCOPED_MUTATION_MAX_MUTANTS` + fallback) | A5 |
| 5 | `mutation-survivor-loop-dropped` | structural (survivor→harden wiring) | A5 |
| 6 | `spec-conformance-lens-removed` | static (`_PIPELINE_LENS_ROSTER`) | A3 |
| 7 | `self-verification-inlined` | **runtime** (delegation-rate telemetry) + advisory rule | A7/8 |
| 8 | `no-independent-iteration-budget` | **forward-armed** (arms on Workflow adoption) | A7 |

**Two sub-shape-adjacent notes (asymmetric — one rides an existing floor, one is native):**
(1) `never-dedup-across-agents` is **NOT a Class-59 native sub-shape — it rides ADR-0036**
(the guarantee is structural in `derive_finding_id`'s `agent`-in-key derivation; ADR-0041
reaffirms it). The confirmed derivation-guard gap (Open Question 1) is now **closed by the
substrate**: the Step-3 shape-(b) decision made propagation-registry row 251 mechanical via
`scripts/erosion_check.py:_finding_id_derivation_narrowed` (a bare `Finding-id-derivation-narrowed`
label, no new class). (2) `no-independent-iteration-budget` (sub-shape 8) **IS Class-59
native**, but forward-armed (the shadow-budget risk is introduced by the pipeline's forward
Workflow, not by ADR-0034 alone — it cites Class 54 without amending ADR-0034).

**Honest detection split.** Sub-shapes 1/3/4/6 are static (frozen constants); 2/5 are
structural (advisory-leaning); **#7 is runtime-guarded** (the delegation-rate telemetry +
the advisory rule — the static detector **must not claim to cover it**); #8 is
forward-armed (static once Option-3 lands). Substrate: one `claude-stack`
propagation-registry row + CLAUDE.md §4 item 38 + `commit_message_redirect.py`
`# Quality-pipeline-floor-removed: <sub-shape>: <reason>` + `.claude/rules/quality-pipeline.md`
+ the `R-ADR0041-01..08` family (canonical YAML deferred to substrate-PR per ADR-0024).

**Agentic-safety lens.** A narrow-K / widen-scope / drop-lens / inline-verify edit slips
past unless the guarded thing is a frozen constant — the lens forces freezing the
constants so a value/roster change trips the detector; the one that cannot be frozen (#7)
is caught by telemetry; any rule-only guard is labelled advisory-not-blocking.

### Axis 10 — Internalization (mandatory trio #2)

**Decision — five of six R-ADR0017-11 channels used, one N/A-with-reason.** The
load-bearing split: **orchestrate-not-self-verify is pathless + first-action-gating**
(it gates the coordinator's first move, on code *outside* the pipeline substrate), so a
lazy-rule-only home fails structurally — a fresh coordinator self-verifies before the
rule ever loads. It goes **always-on CLAUDE.md §1**, like worktree/ship.

- **(1) CLAUDE.md — USED (both tiers).** §1 always-on: pipeline-exists+shape (extends the
  `/explore-plan` line) + orchestrate-not-self-verify. §4 item 38 lazy-awareness. No new §3
  item (rides items 1/6/7).
- **(2) PreToolUse hook — NO NEW HOOK.** Driver = the ADR-0034 Stop-hook reused+extended;
  awareness = rule + CLAUDE.md (rule-is-the-channel precedent). A new context-inject hook
  would share the rule's lazy-load failure for the delegation gate — which is why that gate
  is §1 and a new hook adds nothing.
- **(3) Feedback memory — USED.** `feedback_quality_pipeline.md`: the delegation-as-
  independence rationale (correctness, not efficiency), the "sacred conditions are
  data-dependent" reframe, the provisional-on-measurement wiring, and the false-pass war
  story.
- **(4) Self-check command — split.** `/pipeline-audit` (new read-side, monthly, mirrors
  `/discipline-audit` / `/efficacy-audit`) reads the delegation rate + the five pairs.
  A `/quality-pipeline` *invocation* skill is **N/A** — the pipeline is **woven through the
  mandatory `/explore-plan` → loop_driver → `/ship` chain**, orchestration extending the
  ADR-0017 main-thread coordinator (a separate invocation skill would be
  opt-in-and-skippable).
- **(5) Sub-agent envelope — USED.** Two new vendored agents (`impl-red-team`,
  `spec-red-team`) carrying the finding-contract + never-self-verify + never-dedup; the
  mutation-survivor triage delegated; existing `code-reviewer`/`security-reviewer` envelopes
  gain an `### ADR-0041 awareness` section.
- **(6) `commit_message_redirect` — USED** (Axis 9).

**Agentic-safety lens.** A lazy-rule-only home for orchestrate-not-self-verify means a
fresh coordinator self-verifies before the rule loads — the lens forces always-on §1. A
`/quality-pipeline` invocation skill is skippable — the lens forces weaving through the
mandatory chain. Without the correctness-not-efficiency rationale in feedback memory,
future-Claude reads delegation as a preference and rationalises inlining — the lens forces
the memory file to carry it.

### Axis 11 — Parallel-stack parity (mandatory trio #1)

**Decision — one discipline, both stacks, two named principled asymmetries.** The
**shared frozen discipline** (diff-hunk scope + `SCOPED_MUTATION_MAX_MUTANTS` +
survivor→test-harden + must-kill-on-hunk-lines + eligibility ∩ ready corpus + Class-52
allowlist + the `_K_*`/`_PIPELINE_LENS_ROSTER` constants) binds identically. Two
**mechanism-only** asymmetries: (1) **hunk-scope derivation** — frontend native Stryker
range vs backend mutmut file-execute + hunk post-filter (mutmut has no native line-range;
runs under the `mutants/` sandbox-CWD quirks); (2) **eligibility-corpus form** —
`paths_to_mutate` allowlist vs `mutate` glob (same Class-30 readiness role). This is
mechanism-asymmetry-under-one-discipline (ADR-0026 frontend-parity precedent of naming
asymmetries rather than mirroring), not a parity break.

The two lenses are **stack-agnostic in mandate** (impl-red-team refutes any PASS claim;
spec-red-team's oracle = the stack-neutral SPEC FR/AC roster), **stack-specialised at
delegation** (§C.6 routes the delegated sub-agent per stack) — no per-stack lens
duplication (which would fragment ledger agent-names + break never-dedup). Class-59
detection: **one `_quality_pipeline_floor_removed` detector guards both** the mutmut and
Stryker scope rules (ADR-0022 "one tool, both stacks, no mirror").

**Agentic-safety lens.** Regenerated mutmut-shaped, frontend PRs skip scoped mutation
silently — the lens forces one discipline both stacks + one detector guarding both scope
rules. A forced 1:1 mirror breaks on the real mutmut/Stryker gap — the lens forces naming
the two mechanism-asymmetries as principled. Per-stack lens duplication fragments
never-dedup — the lens forces one stack-agnostic lens + §C.6 routing.

### Axis 12 — External-scaling / anti-erosion (mandatory trio #3)

**Decision — standing cadences + registered arming + a build-time re-verification list.**
`/pipeline-audit` runs **monthly, co-scheduled with `/discipline-audit`** (no new
Routine — the pipeline is one more discipline in the monthly sweep) + on-demand. A
**pipeline row is added to the ADR-0018 axis-(f) quarterly sweep** (`/quarterly-review`):
is the delegation rate healthy? are the five pairs earning keep? and — **the standing
provisional-on-measurement re-check** — is `(scoped-mutation-gate, per-PR)` still justified
by measurement, or is that grounds for the ADR-0026 re-amendment? The closed enumerations +
frozen constants + the runtime delegation trip-wire hold as throughput grows because they
are mechanical, not reliant on the architect's memory. Forward-armed sub-shape #8 arms when
Option-3 Workflow adoption lands (registered trigger = first Workflow invocation in the
pipeline substrate).

**Agentic-safety lens.** Without a scheduled cadence, `/pipeline-audit` is never run and
the delegation trip-wire goes dark — the lens forces monthly co-scheduling. The amendment
silently becomes permanent without a re-check — the lens forces the standing quarterly
item. Option-3 lands with #8 un-armed → an unguarded Workflow shadows the counter — the
lens forces registering the arming trigger.

## Coding rules introduced

The twelve canonical rules below are the load-bearing invariants of the continuous quality
pipeline, one per Class 59 `Quality-pipeline-floor-removed` sub-shape (Axis 9 + Amendment 1
Axis 17 — R-ADR0041-09..12 land the plan-stage lens + resume path; they live in THIS block, not
the Amendment 1 section, so `scripts/check_adr_standards_sync.py` parses them). Deleting or
weakening any of them fires Class 59 with the matching strict-shape body marker
(`# Quality-pipeline-floor-removed: <sub-shape>: <reason>`) + a decision-log entry. Six are
statically/structurally enforced today by `scripts/erosion_check.py:_quality_pipeline_floor_removed`;
sub-shapes 7 (`self-verification-inlined`) and 8 (`no-independent-iteration-budget`) are
runtime-only / forward-armed and carry a frozen allowlist token with no static predicate (the
detector docstring and `TestQualityPipelineFloorRemovedDetector` pin that neither is ever
statically claimed). The red-team agent envelopes, the `.claude/rules/quality-pipeline.md` rule,
`/pipeline-audit`, and the CLAUDE.md §4 line these rules reference land in the ADR-0041 substrate
follow-up PRs per the doc-only-acceptance posture.

```yaml
- id: R-ADR0041-01
  summary: "The review + adversarial fan-out round count K (the number of independent reviewer / refute-lens passes a pipeline run spawns per bug class) is NAMED in the approved `/explore-plan` brief and frozen as `_K_REVIEW` / `_K_ADV` in `scripts/erosion_check.py`. Lowering or removing either constant fires Class 59 `Quality-pipeline-floor-removed: adversarial-round-count-lowered` — a silently-lowered round count weakens the adversarial pass without any other trip-wire. A deliberate re-tune MUST update the constant AND carry the strict-shape marker + a decision-log entry."
  severity: high
  stack: claude
  enforcement:
    agent: architect
  standards_file: coding-standards-claude.md
- id: R-ADR0041-02
  summary: "The pipeline's loop-until-dry termination reports EXHAUSTION explicitly (K consecutive empty rounds) and never silently drops remaining work; it runs under the SINGLE durable ADR-0034 iteration counter (never a second, parallel budget). Flipping the exhaustion report to a silent stop fires Class 59 `Quality-pipeline-floor-removed: silent-dry-on-exhaustion`. The one-durable-counter invariant composes with — and must not erode — the ADR-0034 Class 54 `Loop-floor-removed` floor (MAX_ITERATIONS cap + disk-durable counter)."
  severity: medium
  stack: claude
  enforcement:
    agent: architect
  standards_file: coding-standards-claude.md
- id: R-ADR0041-03
  summary: "The per-PR mutation pass is DIFF-HUNK-SCOPED — it mutates only the changed hunks of the PR (the scoped-inline posture, distinct from and additive to the ADR-0026 mandatory nightly full run). Narrowing the scope rule below the changed hunks fires Class 59 `Quality-pipeline-floor-removed: scoped-mutation-scope-narrowed`. Scoped-inline is admitted PROVISIONAL-on-measurement per the ADR-0026 amendment; it consumes, and must not erode, ADR-0026's nightly scope-authority (the nightly stays mandatory regardless of per-PR pass/fail)."
  severity: high
  stack: claude
  enforcement:
    agent: architect
  standards_file: coding-standards-claude.md
- id: R-ADR0041-04
  summary: "When a scoped-inline mutation run exceeds `SCOPED_MUTATION_MAX_MUTANTS` (`scripts/erosion_check.py`; starts at 200 `[illustrative]` per Open Question 2b, measurement-provisional), it HALTS-AND-SURFACES — it never silently truncates or skips the excess mutants. Removing the ceiling constant OR changing its halt-and-surface fallback to a silent one fires Class 59 `Quality-pipeline-floor-removed: scoped-mutation-fallback-silent`. A numeric raise/lower of the ceiling is a tunable knob (NOT an erosion — the ADR names only the silent-fallback direction as the hazard) and does not fire."
  severity: high
  stack: claude
  enforcement:
    agent: architect
  standards_file: coding-standards-claude.md
- id: R-ADR0041-05
  summary: "A surviving mutant from either mutation cadence feeds the harden loop: a survivor becomes a strengthen-the-test task (never a silenced allowlist entry without an equivalence proof — the ADR-0026 posture). Dropping the survivor→harden wiring fires Class 59 `Quality-pipeline-floor-removed: mutation-survivor-loop-dropped`. Code-harden ALWAYS routes to gate G0; the harden move is strengthen-only (it may add or tighten a test, never delete or weaken one — deletion is Class 47 / the mutation-allowlist Class 52 posture)."
  severity: high
  stack: claude
  enforcement:
    agent: architect
  standards_file: coding-standards-claude.md
- id: R-ADR0041-06
  summary: "The spec-red-team FR/AC-conformance lens is a REQUIRED review dimension of the pipeline: an independent agent (`agent = \"spec-red-team\"`) reads the SPEC's FR/AC as the oracle and refutes `impl ⊨ spec` (the behavioural SPEC↔impl read ADR-0037 deliberately punted), emitting Findings with `extra.fr_ref`. Removing the `\"spec-red-team\"` member from the pipeline lens roster (`_PIPELINE_LENS_ROSTER` / `_ADVERSARIAL_BAND` in `scripts/erosion_check.py`) fires Class 59 `Quality-pipeline-floor-removed: spec-conformance-lens-removed`. This lens is distinct from the impl-red-team refute-lens (which refutes a specific finding); dropping it blinds the pipeline to `code-does-not-implement-spec`, not just `test-does-not-cover-code`."
  severity: high
  stack: claude
  enforcement:
    agent: architect
  standards_file: coding-standards-claude.md
- id: R-ADR0041-07
  summary: "Orchestrate-not-self-verify: the coordinating agent DELEGATES every verification round (review, red-team, harden) to independent agents and never inlines the verification into the authoring / coordinator head — delegation IS the adversarial-independence guarantee, a correctness rule, not a cost preference. This is a RUNTIME invariant: only the pipeline's own telemetry can observe whether a verification round was actually delegated, so Class 59 `Quality-pipeline-floor-removed: self-verification-inlined` is a frozen allowlist token with NO static predicate (a line-diff cannot see an inlined round); it is never statically claimed. The strict-shape token exists so a deliberate change to the delegation contract carries the marker + a decision-log entry."
  severity: high
  stack: claude
  enforcement:
    agent: architect
  standards_file: coding-standards-claude.md
- id: R-ADR0041-08
  summary: "FORWARD-ARMED (Axis 7/12): the Option-3 `Workflow` upgrade path is dormant in the v1 coordinator-extension design; when it lands, each pipeline iteration MUST get its own independent iteration budget rather than silently sharing the ADR-0034 counter uncapped. Class 59 `Quality-pipeline-floor-removed: no-independent-iteration-budget` is a frozen allowlist token with NO live check today — it ARMS on the first `Workflow` invocation in the pipeline substrate (the registered arming trigger). No static predicate should be added until Option-3 lands; the token reserves the pre-named slot per the Axis 12 decision."
  severity: medium
  stack: claude
  enforcement:
    agent: architect
  standards_file: coding-standards-claude.md
- id: R-ADR0041-09
  summary: "The plan-stage refute lens `plan-red-team` is a REQUIRED member of the plan-stage lens roster: an independent agent (`agent = \"plan-red-team\"`) reads the `/explore-plan` brief and refutes it against surface reality + the discipline-gate map + manifest gate-flag/step-granularity correctness, BEFORE the loop is armed. Removing the `\"plan-red-team\"` member from `_PLAN_STAGE_LENS_ROSTER` in `scripts/erosion_check.py` fires Class 59 `Quality-pipeline-floor-removed: plan-red-team-lens-removed`. This roster is a SEPARATE frozenset object from `_PIPELINE_LENS_ROSTER` / `_ADVERSARIAL_BAND` (the post-code band) so a change to one band never masks the other. Statically enforced (roster membership), mirroring R-ADR0041-06."
  severity: high
  stack: claude
  enforcement:
    agent: architect
  standards_file: coding-standards-claude.md
- id: R-ADR0041-10
  summary: "Resume-forces-delegation: a brief read from `docs/plans/` authored in a prior session MUST be delta-re-explored (verify named seams still exist since the brief `date:`) + have its `## Loop manifest` gate flags re-confirmed against drift, and MUST be executed by ARMING the ADR-0034 loop (delegated sub-agents), NEVER inline in the main agent's session. Executing a resumed brief inline fires Class 59 `Quality-pipeline-floor-removed: resume-executes-inline`. This is a RUNTIME invariant (a line-diff cannot see an inlined resume, mirroring R-ADR0041-07): a frozen allowlist token with NO static predicate, never statically claimed; the token exists so a deliberate change carries the marker + a decision-log entry. Home = CLAUDE.md §1 (first-action gate) + `explore-plan` SKILL step 0."
  severity: high
  stack: claude
  enforcement:
    agent: architect
  standards_file: coding-standards-claude.md
- id: R-ADR0041-11
  summary: "On resume, the `## Loop manifest` gate flags MUST be re-confirmed against the delta BEFORE arming — a step classified `gate:false` against the OLD surface may be a decision now if the surface drifted (the stale-manifest hazard). Arming a resumed loop from an un-reconfirmed manifest fires Class 59 `Quality-pipeline-floor-removed: resume-arms-stale-manifest`. Distinct from `resume-executes-inline`: one can honour never-inline and still erode the human gate by auto-advancing a now-sacred step. Structural/advisory (no static predicate on the re-confirm act); home = `explore-plan` SKILL step 0 + the ADR-0034 `autonomy-loop` rule bullet. This composes with, and must not erode, the ADR-0034 Class 54 sacred/mechanical line."
  severity: high
  stack: claude
  enforcement:
    agent: architect
  standards_file: coding-standards-claude.md
- id: R-ADR0041-12
  summary: "The verbatim-artifact guard: `plan-red-team`'s input is the brief PATH `docs/plans/<slug>.md`, which it Reads itself — the orchestrator MUST NOT feed it a paraphrase/summary of the brief (which would make the orchestrator an unlogged rewrite step between author and refuter — laundering). Feeding a paraphrase instead of the file pointer fires Class 59 `Quality-pipeline-floor-removed: plan-red-team-artifact-laundered`. RUNTIME/advisory (a diff cannot see whether the red-team read the file or a summary, mirroring R-ADR0041-07); a frozen allowlist token with no static predicate, never statically claimed. Home = the `plan-red-team.md` envelope I/O contract + the `explore-plan` SKILL step 10 (the plan-red-team gate)."
  severity: high
  stack: claude
  enforcement:
    agent: architect
  standards_file: coding-standards-claude.md
```

## Alternatives considered

**Axis 1 — taxonomy shape:** *Chosen*: mechanical spine + closed four-gate enumeration.
*Rejected*: flat 7-stage per-stage tag (mislabels mixed stages like fold; future-Claude
collapses red-team+harden into review); per-sub-stage carve-outs (explodes the sacred set
into scattered flags — the opposite of a closed enumeration).

**Axis 2 — red-team shape:** *Chosen*: refute-mandate lens over the ADR-0017 fan-out +
`escalate_to=pbt` bridge. *Rejected*: red-team as a new fuzzer/capability (forks an
ungoverned second fuzz path that can diverge from PBT); "just review again" (loses the
REFUTED default).

**Axis 3 — code-harden placement:** *Chosen*: spec-red-team = detector; code-harden always
sacred → G0. *Rejected*: auto-implement missing behavior (unreviewed net-new behavior from
SPEC-prose interpretation — the most dangerous auto-advance); a two-tier "trivial
auto-implements" (the trivial/substantive line is a fresh judgment cache-regeneration gets
wrong).

**Axis 4 — termination:** *Chosen*: K-named-per-loop "dry" + one shared durable counter +
closed N1–N5. *Rejected*: zero-total / single-clean-round "dry"; per-loop counters summing
under a global (three erosion surfaces + a fresh "sum-under-global" computation); a token
budget as the floor (non-durable — dies at `/clear`).

**Axis 5 — mutation gate:** *Chosen*: diff-hunk must-kill, survivor-as-finding, additive.
*Rejected*: whole-file/corpus scope (not diff-cheap); wall-clock ceiling
(non-reproducible); degrade-to-advisory fallback (silently evaporates the gate);
per-PR-replaces-nightly (Class 31); ignoring the Class-30/52 allowlists.

**Axis 6 — ADR-0026 relationship:** *Chosen*: narrow AMEND, provisional-on-measurement.
*Rejected*: supersede (drops the nightly); admitting full-corpus-per-PR (the expensive
thing ADR-0026 rightly rejected); a new gate-*kind* (opens coverage/lint as rivals).

**Axis 7 — orchestration:** *Chosen*: extend the ADR-0017 main-thread coordinator, no
Workflow in v1, orchestrate-not-self-verify. *Rejected*: Workflow-owns-spine (a
run-to-completion background primitive cannot halt-for-human at a data-dependent gate nor
persist across `/clear`); Workflow-per-mechanical-segment (there is no gate-free segment —
gates are data-dependent); coordinator self-verification (structurally cannot deliver the
adversarial guarantee).

**Axis 9 — erosion floor:** *Chosen*: one native Class 59 (eight sub-shapes; one riding
ADR-0036, one forward-armed). *Rejected*: minting a duplicate class for `never-dedup`
(ADR-0036's contract); a second ADR-0034 amendment to fold `no-independent-budget` into
Class 54 (added surface for a pipeline-introduced risk); a static detector claiming
`self-verification-inlined` (false assurance — it is runtime-only).

**Axis 10 — internalization:** *Chosen*: always-on §1 for orchestrate-not-self-verify +
lazy detail; woven-through-the-chain, no invocation skill. *Rejected*: lazy-rule-only home
for the delegation gate (a fresh coordinator self-verifies before the rule loads); a
`/quality-pipeline` invocation skill (opt-in-and-skippable).

**Structural — do nothing / keep the flow ad-hoc:** *Rejected*: the flow already runs
un-governed; red-team + harden have no floor, the adversarial loop has no bound, and the
per-PR mutation guarantee is weaker than achievable. **One mega-decision:** *Rejected* —
violates ADR-0005 baby-steps; twelve axes each cleared their own gate.

## Consequences

### Easier

- A named, bounded, repeatable quality flow instead of an operator-driven improvisation —
  the same disciplines, now composed with a floor and a stop rule.
- A **stronger per-PR guarantee**: diff-local weak tests are caught before the PR opens,
  not the following night.
- Red-team + harden become legible first-class stages a fresh session regenerates with the
  right shape (the closed spine + gates + the delegation contract).
- Born-instrumented: whether the adversarial band and the scoped-mutation amendment earn
  their keep is a measured question (five ADR-0039 pairs), including a named retirement
  path for the amendment.
- Reuses proven substrate wholesale — ADR-0034's loop + durable counter, ADR-0017's
  fan-out + §C.6 roster, ADR-0035/0039's telemetry — with no new orchestration primitive in
  v1.

### Harder

- **Governance-status change for ADR-0026:** the nightly-only cadence is amended; the
  amendment is provisional-on-measurement and must be re-checked quarterly, and Class 31
  becomes load-bearing against a "drop the nightly" regression.
- **A new bounded-loop surface to get right:** the three inner loops must nest under
  ADR-0034's one durable counter with no shadow budget, and the closed N1–N5 set + the loud
  N4 halt must be implemented exactly (a silent "dry" on exhaustion is the failure mode).
- **A correctness requirement that is only partly statically enforceable:**
  orchestrate-not-self-verify's primary guard is runtime (the delegation-rate telemetry) +
  an advisory rule — it depends on the always-on §1 line surviving `/clear`.
- **New surfaces to maintain:** the rule file, the `erosion_check` detector + frozen
  constants, two agent envelopes, `/pipeline-audit`, a CLAUDE.md always-on line + §4 item,
  a feedback-memory file, a propagation-registry row, and the ADR-0026 amendment.

### Neutral

- **Channels-not-gates posture inherited from ADR-0018 axis (g):** the CLAUDE.md line and
  the rule are advisory-at-authoring; the mechanical floor is the frozen-constant detector +
  the delegation telemetry + the existing ADR-0017/0034 gates.
- The nightly full-corpus run (ADR-0026), the telemetry trunk (ADR-0035), and the efficacy
  read-side (ADR-0039) are consumed unchanged — new caller, no change to any.
- The Workflow tool stays **dormant** (forward-armed) until the Axis-8 measurement justifies
  adopting it; v1's posture is unchanged main-thread orchestration.

## Open questions / follow-ups

1. **ADR-0036 derivation-guard gap — ✅ RESOLVED by the substrate (PR-A, Step 3).** *(At
   walk-time this was CONFIRMED REAL: `scripts/erosion_check.py` had no guard on
   `derive_finding_id` / the `agent`-in-key derivation the `never-dedup-across-agents`
   reaffirmation relies on.)* The Step-3 architect decision chose **shape (b)** — make the
   existing propagation-registry **row 251** mechanical WITHOUT minting a new numbered class:
   `scripts/erosion_check.py:_finding_id_derivation_narrowed` fires a bare
   `Finding-id-derivation-narrowed` label (HEAD-vs-frozen `_FINDING_ID_DERIVATION_FIELDS`,
   host-file-gated) when the `(agent, rule_id, path, line, message)` tuple is dropped /
   reordered / narrowed. Commit provenance is ADR-0036, not ADR-0041 (the guard rides
   ADR-0036's floor; ADR-0041 does not duplicate it). **Honest residual (review, code-reviewer
   MED):** shape (b)'s "no rule" means there is no path-gated *pre-emptive* awareness channel
   for `.claude/hooks/discipline_telemetry.py` (where `derive_finding_id` lives) — an agent
   editing it discovers row 251 / the guard only when the mechanical gate fails post-hoc.
   Discovery still rides three channels once tripped (the violation `detail` names the fix, the
   row-251 `Enforced-by` note, and CLAUDE.md §4 item 38); a full pre-emptive channel would need
   a rule, which shape (b) deliberately declined.
2. **Forward-armed Option-3 Workflow + sub-shape #8.** The narrow Workflow-as-per-round-
   fan-out upgrade (deterministic parallelism + 2-level fold fan-out) is adopted only if the
   Axis-8 measurement earns it; `no-independent-iteration-budget` arms on first pipeline
   Workflow invocation. The `(fold, per-bug-class vs single)` L3 ablation is its trigger.
2b. **`K_review`/`K_adv` + `SCOPED_MUTATION_MAX_MUTANTS` starting values** `[illustrative]`
   — fixed at substrate-PR time with a re-tune trigger; lowering K / the ceiling's silent
   fallback are the erosion directions.
3. **Substrate build deferred to follow-up PRs** (doc-only acceptance, ADR-0024/0034
   precedent): the `.claude/rules/quality-pipeline.md` rule, the
   `_quality_pipeline_floor_removed` detector + frozen `_QUALITY_PIPELINE_FLOOR_SUBSHAPES`,
   the `impl-red-team` + `spec-red-team` envelopes, the `/pipeline-audit` skill, CLAUDE.md
   §1 + §4 item 38, `feedback_quality_pipeline.md`, the `commit_message_redirect` extension,
   the propagation-registry row, and the canonical `R-ADR0041-01..08` YAML + matching
   `coding-standards-claude.md` rows (same-PR so `check_adr_standards_sync.py` round-trips).
4. **Build-time re-verification checklist** (resolved for this draft, re-confirm at
   substrate): ADR number **0041** (ADR-0040 self-hosted-RC-devbox is on `origin/main`);
   Class number **59** (Class 58 is the ceiling); CLAUDE.md §4 item **36** (34/35 taken by
   ADR-0038/0037); the exact substrate paths.

## Links

- **Composes / consumes:**
  ADR-0017 (`ADR-0017-tier-b-c-agentic-development-substrate.md`) (review coordination §C.5/§C.6,
  main-thread coordinator, internalization R-ADR0017-11) ·
  ADR-0026 (`ADR-0026-coverage-and-mutation-governance.md`) (mutation = sole gate; nightly
  full-corpus scope authority; Class 30/31/52 — **amended here**, Axis 6) ·
  ADR-0032 (`ADR-0032-property-based-testing.md`) (PBT; property not verified until
  mutation-killed AND architect-ratified — the G2 sacred gate; Class 47) ·
  [ADR-0034](ADR-0034-self-advancing-agentic-loop.md) (the self-advancing loop, the durable
  `iteration_count` + `MAX_ITERATIONS`, sacred/mechanical line, Class 54 — the outer driver) ·
  ADR-0039 (`ADR-0039-tooling-efficacy-measurement-harness.md`) (efficacy harness L0–L3, the
  five `(surface, intervention)` pairs, Class 58).
- **Reuses substrate:** ADR-0035 (`ADR-0035-discipline-telemetry-permanent-shape.md`)
  (`telemetry-data/_trunk` store, L0 emit floor Class 55) ·
  ADR-0036 (`ADR-0036-canonical-finding-contract-and-finding-id-wiring.md`) (the Finding contract +
  `derive_finding_id` — `agent`-in-key guarantees never-dedup-across-agents; **derivation-guard
  gap flagged, Open question 1**) ·
  ADR-0037 (`ADR-0037-drift-detection-discipline.md`) / `/reconcile --spec` (the behavioral
  SPEC↔impl read it punts = the spec-red-team lens, Axis 3) ·
  ADR-0038 (`ADR-0038-graph-provenance-edge-layer.md`) (provenance layer `/reconcile --spec`
  reads).
- **Channels / precedent:** ADR-0005 (`ADR-0005-phased-baby-steps-delivery.md`) (baby-steps,
  one axis per turn) · ADR-0020 (`ADR-0020-end-of-turn-reminder-channel.md`) (the Stop channel
  the loop driver + L0 emit ride) · ADR-0022 (`ADR-0022-codeql-and-copilot-autofix.md`)
  ("one tool, both stacks, no mirror" detector precedent, Axis 11) ·
  ADR-0024 (`ADR-0024-authn-provider.md`) §I.3.e (the agentic-safety lens;
  doc-only-acceptance precedent) · ADR-0028 (`ADR-0028-claude-rules-redundancy-channel.md`)
  (the six-channel internalization discipline, always-on-vs-lazy rule, Axis 10).
- **Standing discipline:** `docs/reference/agentic-lens-checklist.md` (`../reference/agentic-lens-checklist.md`)
  (lens applied at each sub-question) · `feedback_adr_parity_and_propagation.md` gap #3 (every
  tooling ADR carries parity + external-scaling + internalization — Axes 10/11/12).
- **Transcript:** the twelve-axis architect walk (this session) is the ADR's design record;
  the ADR-0026 amendment carries its own decision-log entry (`../decisions/2026-07-27-adr-0041-continuous-quality-pipeline.md`).

---

## Amendment 1 (2026-08-03) — plan-stage red-team + resume-forces-delegation

Pushes **orchestrate-not-self-verify (Axis 7)** one layer EARLIER — onto the
*plan itself*, before any code exists. The v1 pipeline's first adversarial stage
is post-code (impl-red-team / spec-red-team, Axes 2–3); a flawed plan therefore
burns the entire delegated-implementation loop before anything catches it, and
nothing on the RESUME path stops the main agent from executing a stale
prior-session brief inline (the exact self-verify / inline-drift erosion this
discipline exists to catch). This amendment adds a THIRD refute lens
(`plan-red-team`) at author-time and makes a read-from-disk brief
delta-re-explored + delegated, never inline-executed.

It rides **Class 59** (no new class); it composes with — and must not erode —
the ADR-0034 Class 54 loop floor (MAX_ITERATIONS + disk-durable counter). The
frozen sub-shape set grows **8 → 12** (Axis 17). Six axes, one axis per
sub-question per ADR-0005; the agentic-safety lens (ADR-0024 §I.3.e) applied at
each.

### Axis 13 — `plan-red-team` as the plan-stage refute lens

A THIRD refute lens, distinct from the two post-code lenses: where impl-red-team
refutes the *implementation PASS claim* and spec-red-team refutes *`impl ⊨ spec`*,
`plan-red-team` refutes **the brief itself against surface reality + the
discipline-gate map**, before code exists. Its oracle is three plan-time-measurable
things (none needs code):

1. **Surface reality** — do the seams the brief's `## Surface` / `## Wiring`
   names still exist on disk / in the graph? (The brief *predicts* them; the
   red-team refutes the prediction — the step-6 "prediction to verify" doctrine
   turned adversarial.)
2. **Discipline-gate-map completeness** — does the brief's
   `## Parity / discipline gates` enumerate EVERY Class-N marker /
   `.claude/rules/*.md` / semgrep pack / `*_check.py` that fires on the predicted
   `Touches`? A **missed gate** is the deadliest refutation — a plan that
   under-declares its erosion surface blows a floor mid-execution.
3. **Manifest gate-flag + step-granularity correctness** — is any `gate:false`
   step actually sacred / decision / scope-widening (a wrongly-`false` flag is
   *the single gap between "cuts friction" and "erodes the human gate"*), AND is
   any step coarse enough that its commit would not be **easy to review in one
   pass** (the baby-steps invariant, Axis 13a)?

**Default disposition: REFUTED** (mirror impl/spec-red-team; default-to-refuted-if-
uncertain). **Model: Opus** — and, per Axis 15, the model knob collapses: a plan
that falls below the fire ratio gets NO red-team, not a downgraded one, so when
`plan-red-team` fires it is *always* Opus (mirroring `review-coordinator`, which
gates *whether* to spawn, never *which model*).

**Where it halts.** There is no G0 at plan-time (G0 = `/explore-plan` re-entry,
and we are *inside* explore-plan). Its halt-analog is **"never auto-arm":** it is
a detector that HALTS the arm step (the plan-analog of spec-red-team's
HALT-at-G0-never-auto-implement) and routes findings back to the *planner* for a
re-plan round. It NEVER edits the brief (planner owns authorship; the
orchestrator folds) and NEVER auto-arms.

**The verbatim-artifact guard (non-negotiable, R-ADR0041-11).** The input to
`plan-red-team` is the brief **path** `docs/plans/<slug>.md`, which it `Read`s
itself — NOT the orchestrator's paraphrase. If the orchestrator may hand it a
summary, the orchestrator becomes an unlogged rewrite step between author and
refuter (laundering); any flaw smoothed over in the relay is invisible to the
refuter. This mirrors impl-red-team consuming "the folded diff" as an artifact.
Distinct `agent = "plan-red-team"` → its Findings are a never-dedup ledger row by
construction (ADR-0036).

**Agentic-lens.** A future-Claude running `/explore-plan` *is* the planner and
could inline the plan-check ("I'll just review my own plan") — that is
`self-verification-inlined` (R-ADR0041-07) one layer earlier. The lens forces
`plan-red-team` to be a DELEGATED distinct agent (the requirement lives in
CLAUDE.md §1, so it survives `/clear`), never an inline self-check.

#### Axis 13a — the baby-steps invariant (step = one reviewable commit)

Each `## Plan` step is a delegation packet scoped to **one contained, reviewable
commit** (the SKILL's existing "smallest coherent unit of work", now
load-bearing). The planner authors to it; `plan-red-team` enforces it as the
step-granularity dimension of oracle #3 (it refutes any step whose `Touches`
bundle multiple coherent units / span too many files to review in one pass).
Enforcement is **red-teamed-oracle + authoring-invariant** — no hard numeric cap
(a file count is a blunt proxy for reviewability; the adversarial read judges the
real thing). This composes with the existing per-step `/reconcile --step N` +
one-`/commit`-per-step chain, which already yields one contained commit per
delegated agent; Axis 13a makes the *sizing* the refuted property.

### Axis 14 — the two exits: ship-as-plan vs execute-immediately

After a clean `plan-red-team` fold the brief has two exits, and **both route
through the EXISTING step-10 operator gate** (the manifest gate-flag review + the
`<!-- loop-approved -->` marker + `loop_driver.py arm`):

- **Ship-as-a-plan:** brief committed to `docs/plans/`, no loop armed; a future
  session picks it up via the Axis 16 resume path.
- **Execute-immediately:** arm the loop now, via the unchanged step-10 sequence.

**Load-bearing rule: a clean red-team fold does NOT auto-flip to arming.**
"Red-team clean" ≠ "operator approved to execute." The fold and the arm stay TWO
distinct human acts; the arm is a separate operator action *after* the fold,
never chained off it. The only change to step 10 is a precondition: do not offer
to arm until the plan-red-team stage is clean-or-dispositioned.

**Agentic-lens.** This is the axis most exposed to the "smooth pipeline" hazard —
a well-meaning future-Claude reading "authored → red-teamed → clean" as
"therefore execute", collapsing the two acts. The lens keeps them textually
distinct in the SKILL and keeps the arm gated on `<!-- loop-approved -->`, which
`loop_driver._brief_approved` already enforces from disk (not conversational
memory).

### Axis 15 — the chicken-and-egg: two-gate split + the fire ratio

You cannot cheaply know a plan is trivial *before* paying to plan it, so a
`review-coordinator`-style ratio (which measures an already-existing diff) cannot
gate the planner. Resolution — **split the gate across the two artifacts by WHEN
each becomes measurable:**

- **Skill-entry gate (pre-plan, ALREADY EXISTS):** `/explore-plan`'s `when_to_use`
  ("3+ files / cross-cutting / parity-bearing") filters whether the skill runs at
  all; trivial tasks never enter → never pay the Opus planner. So the planner is
  NOT gated on triviality — pay Opus whenever explore-plan runs.
- **Red-team fire gate (post-plan, NOW MEASURABLE):** when the red-team decision
  is made the plan EXISTS, so measure it `review-coordinator`-style on the plan's
  own `## Loop manifest` + `## Parity/discipline gates` + `∪ Touches`.

The paradox dissolves because the unpredictable thing (plan complexity) is
knowable *exactly* when the fire decision is made. The exact ratio (the
plan-analog of ADR-0017 §C.6's `effective_lines >= 150 OR effective_files >= 5`):

```
FIRE plan-red-team  ⟺   steps ≥ 3                       [illustrative — measurement-provisional, Open Q A1.1]
                     OR  any manifest entry gate:true    [floor: a gated step IS an architect checkpoint]
                     OR  ## Parity/discipline gates names any frozen Class-N floor   [default-deny on erosion surface]
                     OR  effective_files (∪ Touches) ≥ 5 [inherited verbatim from ADR-0017 §C.6, [verified]]
```

The `Class-N-floor-touch` OR-term is the important one: a *short* plan (1 step, 2
files) that touches an erosion floor is precisely the dangerous case a size-only
ratio misses — this is the `gate_default_deny_allowlist` posture (default-fire on
floor-touch beats a size heuristic for correctness; the only failure mode is
loud/mechanical). The four terms are OR-composed so the gate is loud, never a
judgment call.

**Agentic-lens.** A size-only ratio silently skips the short-but-floor-touching
plan; the lens forces the floor-touch OR-term. The ratio is a frozen predicate
the SKILL reads, not a per-run judgment — it survives `/clear`.

### Axis 16 — resume-forces-delegation

A brief read from `docs/plans/` that was authored in a PRIOR session is a
PREDICTION to verify, never ground truth to execute. The resume path (a new
"Resume mode" step 0 in the SKILL, and a new bullet in the ADR-0034
`autonomy-loop` rule):

1. **Delta-re-explore** since the brief's `date:` — `git diff origin/main`, verify
   the named seams still exist. NOT a full graphify re-derive (the brief already
   names the surface + gates); a bounded delta.
2. **Re-confirm the manifest against the delta (HARD step, never skippable)** — a
   step that was `gate:false` against the *old* surface may now be a decision if
   the surface drifted. This is the **stale-manifest hazard** and it is
   load-bearing.
3. **Arm the loop** — delegated sub-agents, MAX_ITERATIONS survives `/clear`
   (Class 54), per-step `/reconcile`. **NEVER inline-execute.**

**Small-plan escape hatch.** The delta *measures drift*: if it crosses the Axis-15
ratio (seams moved / a new floor is now touched / a gate flag flips) → re-run
`plan-red-team` (Opus) before arming; if the delta is empty → skip the *re-red-team*
but STILL re-confirm the manifest (step 2). The escape hatch skips the re-red-team,
never the manifest re-confirm.

**Agentic-lens.** This is the sharpest fresh-session question: future-Claude finds
a plausible brief and — the exact step-6 failure — treats it as ground truth and
executes inline. The lens forces (a) the never-inline rule into CLAUDE.md §1
(first-action gating: a resumed session's FIRST move on a found brief is
delta-re-explore, not edit — a lazy §4 rule would load *after* execution starts),
and (b) the manifest re-confirm as a hard step. Note: honouring "never inline" but
arming a *stale* manifest still erodes the gate — hence `resume-arms-stale-manifest`
is a DISTINCT sub-shape (Axis 17 #11), not folded into `resume-executes-inline`.

### Axis 17 — erosion floor (extends Axis 9; rides Class 59, no new class)

The frozen `_QUALITY_PIPELINE_FLOOR_SUBSHAPES` grows **8 → 12**, honestly split
by detectability (the Axis-9 discipline: a runtime/advisory sub-shape MUST NOT
claim static coverage):

| # | Sub-shape | Detection | Guard |
|---|-----------|-----------|-------|
| 9  | `plan-red-team-lens-removed`         | **STATIC** — roster membership | new frozen `_PLAN_STAGE_LENS_ROSTER` (distinct band from `_PIPELINE_LENS_ROSTER` / `_ADVERSARIAL_BAND`); mirrors #6 |
| 10 | `resume-executes-inline`             | RUNTIME / advisory | CLAUDE.md §1 + SKILL step 0; mirrors #7's honest split (no line-diff sees an inlined resume) |
| 11 | `resume-arms-stale-manifest`         | structural / advisory | resume must re-confirm the manifest against the delta before arming (Axis 16 stale-manifest hazard) |
| 12 | `plan-red-team-artifact-laundered`   | RUNTIME / advisory | the verbatim-file-pointer guard (Axis 13); same non-freezable honesty as #7 |

New static constant `_PLAN_STAGE_LENS_ROSTER` holds `{"plan-red-team"}` — kept a
SEPARATE object from `_PIPELINE_LENS_ROSTER` so a change to the plan-stage band
does not mask the post-code adversarial band (and vice-versa).
`_quality_pipeline_floor_removed` extends to check the new static member (#9); the
three runtime/advisory tokens (#10–12) get detector-docstring + test pinning that
they are NEVER statically claimed (mirroring the #7/#8 treatment).
`commit_message_redirect.py` gains the four new
`# Quality-pipeline-floor-removed: <token>` strings. Adding a sub-shape is an
ADR-0041 amendment + a decision-log entry (the frozen-set posture) — done here.

### Axis 18 — mandatory trio (parity / propagation / internalization)

- **Parity (parallel-stack).** ONE `plan-red-team` lens, both stacks, no mirror.
  The plan is stack-neutral (a brief predicts backend / frontend / infra surface
  + gates alike; the gate-flag + granularity checks are stack-agnostic) — the
  ADR-0022 "one tool, both stacks, no mirror" shape (Axis 11 precedent). One
  detector guards the plan-stage roster for both stacks.
- **Propagation / external-scaling.** The fire ratio is mechanical (measured off
  the manifest), so it holds as plan volume grows without architect memory.
  `/pipeline-audit` gains two reads: the **plan-red-team fire rate** and the
  **resume-arms-not-inline rate**. `/quarterly-review` gains a row
  (provisional-on-measurement, like the scoped-mutation gate): does catching a
  defect at *plan-time* beat catching it *post-code*, or is the earlier stage not
  earning its Opus cost?
- **Internalization (six R-ADR0017-11 channels).**
  1. **CLAUDE.md — USED (both tiers).** §1 always-on: the `/explore-plan` line
     names (a) the plan-red-team stage and (b) resume-forces-delegation. Both are
     first-action-gating → §1, not lazy §4 (the Axis-10 orchestrate-not-self-verify
     precedent). §4 item 38 lazy-awareness extends.
  2. **PreToolUse hook — NONE** (rule-is-the-channel; the ADR-0034/0041 no-hook
     precedent — a resume-inline context-inject hook would share the lazy-load
     failure the §1 gate exists to avoid).
  3. **Feedback memory — USED.** `feedback_quality_pipeline.md` extends
     (verbatim-artifact rationale + a laundering war story + "a resumed brief is a
     prediction to verify, not ground truth").
  4. **Self-check command — `/pipeline-audit` extends** (the two new reads); no
     new invocation skill (the stage is woven through the mandatory
     `/explore-plan → loop_driver → /ship` chain).
  5. **Sub-agent envelope — USED.** One new vendored agent
     `.claude/agents/shared/plan-red-team.md`. The **planner stays a role** (the
     Opus agent running `/explore-plan`), not a new vendored agent.
  6. **`commit_message_redirect` — USED** (the four new tokens).

### Coding rules introduced (Amendment 1)

The four Amendment-1 rules **R-ADR0041-09..12** are appended to the top-level
`## Coding rules introduced` block above (not duplicated here) so
`scripts/check_adr_standards_sync.py` — which parses only that one heading's
fenced YAML — round-trips them against `coding-standards-claude.md`. Summary:
`R-ADR0041-09 plan-red-team-lens-removed` (static, `_PLAN_STAGE_LENS_ROSTER`
membership) · `R-ADR0041-10 resume-executes-inline` (runtime/advisory) ·
`R-ADR0041-11 resume-arms-stale-manifest` (structural/advisory) ·
`R-ADR0041-12 plan-red-team-artifact-laundered` (runtime/advisory).

### Inherited-open residual (NOT closed by this amendment)

The **ADR-0034 Q3 residual stands and the plan layer widens its surface.**
`<!-- loop-approved -->` cannot stop a compromised main-agent that already holds
`docs/plans/` write access: it can author the brief, write the marker, and
self-arm. Pushing the red-team one layer earlier does not close this — it adds two
advisory-only surfaces: paraphrase-laundering the brief to the red-team
(R-ADR0041-12) and skipping the `plan-red-team` spawn to self-attest "clean"
(R-ADR0041-07 at the plan layer). The complete fix remains what ADR-0034 Q3
already names: a **harness-level `ExitPlanMode`-shaped approval the agent cannot
forge** — this amendment explicitly INHERITS that forward item unclosed.
Everything here is defence-in-depth (frozen roster + §1 first-action gates +
delegation-by-distinct-agent) that raises the cost of the bypass and makes the
honest paths auditable; the trust boundary is unchanged: a distinct-agent
delegation is an independence guarantee only as far as the orchestrator honestly
delegates.
