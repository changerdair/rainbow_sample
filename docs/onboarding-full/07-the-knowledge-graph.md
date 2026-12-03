# 07 · The knowledge graph (graphify)

> **In one line:** graphify compiles the *whole repo* — Python/TS/Vue ASTs **and** every ADR,
> SPEC, decision-log and markdown doc — into one persistent, queryable graph of ~50k nodes, so a
> memoryless agent can ask "where does X live and what touches it?" and get a drift-proof answer
> instead of guessing or grepping blind.

This is the deep-dive behind the "graphify first" mandate in [CLAUDE.md §1](../../CLAUDE.md) and
the one-paragraph summary in [02 · The context layer](02-context-layer.md#3--graphify--the-knowledge-graph-graphify-first).
Of the [seven internalization channels](02-context-layer.md), graphify is the **only one that
stays correct as the code drifts** — the rules, hooks and CLAUDE.md text describe *intended*
shape; the graph describes *actual* shape. That is why it comes before grep.

---

## 1 · What the graph is built from

graphify does not index code alone. It ingests the **entire corpus** and extracts nodes (files,
classes, functions, Pydantic/TS types, HCL vars, ADR/SPEC headings) and edges (`contains`,
`calls`, `references`, `uses`, `rationale_for`, …) from two very different source kinds:

- **Code** — parsed to an AST. Backend `.py` (FastAPI / SQLAlchemy 2 / Celery), frontend
  `.vue`/`.ts` (Nuxt 3), and the `.claude/hooks/**` harness itself.
- **Prose** — the markdown structure of `docs/adrs/**`, `docs/specs/**`, `docs/plans/**`,
  `docs/decisions/**`, `docs/reference/**`, the memory snapshot, and the task queues. Headings
  become nodes; a doc that names another ADR/SPEC gets a `references` edge to it.

Three grep-verified, LLM-free `references` layers stitch these source kinds together (added by
`/graphify-docs` and the `graph-publish.yml` enrich step, §4):

- **doc→doc** — a doc that cites another ADR/SPEC → its root node (`extract_doc_crossrefs.py`).
- **code→doc** — a code file that names an ADR/SPEC anywhere in its body → that document's root
  node (`extract_code_crossrefs.py`). This is what turns `ADR-0024 → the source files that
  implement it` into a real, traversable edge instead of the dangling per-file
  `<file>_docref_*` stub `graphify update` leaves behind (PR #2026). Scope is deliberately
  **broad** — implementation, tests and guard-marker citations alike; narrow at query time.
- **plan→doc** — a `docs/plans` exploration brief that names an ADR/SPEC → that document's root
  node (the **same** `extract_code_crossrefs.py`, run with `--code-dir docs/plans`; its citing
  side is any file-root, with no ADR/SPEC-label requirement, so a brief qualifies exactly as a
  code file does). This wires the plans — previously ingested as inert nodes with **zero**
  citation edges — into the network, so `graphify affected "SPEC-0016-…md"` surfaces the *plans
  that designed* a decision, not only the code that realises it. Plan edges carry the same
  `grep-verified-code-ref` origin as code→doc but stay distinguishable by `source_file` prefix
  (`docs/plans/`) — the *planned vs implemented* split a drift check needs. Measured: 800 edges
  → 59 docs, 0 unresolved (PR #2061; `docs/decisions/2026-07-22-graphify-plans-citation-edges.md`).

> **This whole citation layer is now a governed discipline (ADR-0038, `accepted`).** The grep-verified
> `references` edges — `doc↔doc` + `code→doc` + `plan→doc`, and now `.claude/{hooks,skills,rules,agents,
> scripts}` tooling as a first-class *implementation* citing source — are floored as one retroactive
> layer under erosion **Class 56 `Provenance-layer-floor-removed`**: the enrich derivation is locked
> **zero-LLM ∧ idempotent ∧ re-run every 2 hours on a schedule (no longer on each merge)** (the `graph-publish.yml` step in §4), so the edges
> stay trustworthy by construction rather than by convention. That trustworthy floor is the whole point —
> it is what lets the **drift-detection discipline (ADR-0037, `accepted`)** read the layer and flag
> plans / specs / ADRs that have drifted from the code implementing them, without the graph itself being
> a moving target. The advisory pilot is `scripts/graph_drift_report.py`; drift stays advisory-first
> (loud is per-check earned), never a hard gate.

![Project Rainbow citation network: 63 ADR/SPEC decision nodes (violet = ADR, teal = SPEC), each sized by how many source files cite it, drawn over their inter-decision citation edges](07-knowledge-graph-citation-network.png)

*The citation layer at a glance — every ADR/SPEC decision sized by its **code→doc** in-degree. The largest hubs (ADR-0024 authn · 323 files, SPEC-0001 catalog · 261, SPEC-0009 BAT · 228) are the most-implemented decisions. (This figure renders the **code→doc** layer only — it predates the **plan→doc** layer added 2026-07-22; a re-render would add the plan briefs as a second citing side.)*

![Ego-graph for ADR-0024: the decision at the centre expanded into the modules whose files cite it, each module node sized by its file count](07-knowledge-graph-ego-adr0024.png)

*The traversal the code→doc layer unlocks — one decision (ADR-0024, authn) expanded into its implementing files grouped by module (`app/models`, `app/admin`, `tests/unit`, …). This is the `graphify affected "ADR-0024-…md"` answer, made visible.*

> **`infra/**` HCL is grammar-gated — and currently absent.** `.tf` files are extracted *only when
> the `tree-sitter-hcl` grammar is installed in the build*: it's a bring-your-own grammar, not a
> bundled default. The currently-published asset was built grammar-less, so `infra/**` contributes
> **0 nodes** — infra is effectively not in the shipped graph until a grammar-enabled graph is
> rebuilt and published (see `docs/decisions/2026-07-20-graphify-hcl-grammar-provisioning.md`). The
> failure mode to know: a `graphify query` on an infra symbol (an `aws_*` resource, a `var.x`)
> returning nothing may mean the local graph was built grammar-less, **not** that the symbol is
> missing — the same "don't conclude *not in the graph*" caveat as the seed-collapse trap in §2.

The current graph (`graphify-out/GRAPH_REPORT.md`, built from commit `aa3868d2`) is roughly:

| Metric | Value (verify against `GRAPH_REPORT.md`) |
|---|---|
| Files in corpus | ~3,448 files · ~15.9M words |
| Nodes | ~49,972 |
| Edges | ~84,013 |
| Communities | ~2,843 (~2,405 shown · ~438 thin omitted) |
| Extraction confidence | ~91% `EXTRACTED` · ~9% `INFERRED` (~7,467 inferred edges, avg conf ~0.69) |

> **`EXTRACTED` vs `INFERRED`** — an `EXTRACTED` edge came straight off the AST/parser (a real
> `import`, a real call site); an `INFERRED` edge is a heuristic guess (name co-occurrence, a
> "this type is probably used here") carrying a confidence score. Treat `INFERRED` as a *lead*,
> not a fact — confirm it by opening the file the node points to.

```mermaid
flowchart LR
    subgraph SRC["Sources — the whole repo"]
        C["Code AST<br/>backend .py · frontend .vue/.ts<br/>.claude/hooks"]
        A["ADRs<br/>docs/adrs/**"]
        S["SPECs<br/>docs/specs/**"]
        D["Docs and memory<br/>decisions · reference · tasks"]
    end
    C --> B
    A --> B
    S --> B
    D --> B
    B["graphify build<br/>extract · infer · cluster"] --> G["graph.json (~62 MB)<br/>+ GRAPH_REPORT.md<br/>+ manifest.json"]
    G --> Q["query · path<br/>explain · affected"]
    Q --> CTX["additionalContext<br/>into the live session"]
```

---

## 2 · How to read a query result (the single most useful skill)

Every `graphify query` prints a header line, then `NODE` rows, then `EDGE` rows. Learn to read the
header — it tells you whether your question even *landed*:

```
Traversal: BFS depth=2 | Start: ['ADR-0025', 'ADR-0025-aws-provisioning-shape.md', …] | 667 nodes found

NODE ADR-0025-aws-provisioning-shape.md [src=docs/adrs/ADR-0025-aws-provisioning-shape.md loc=L1 community=completed.md]
NODE ADR-0021-audit-and-soft-delete-posture.md [src=docs/adrs/… loc=L1 community=index.md]
EDGE help --references [EXTRACTED context=generic_arg]--> enable()
```

- **`Traversal: BFS depth=2`** — the search walked breadth-first, two hops out from the seed.
  (`--dfs` switches to depth-first; `--budget N` caps the token output.)
- **`Start: [...]`** — *this is the line to read first.* It shows which node(s) your text actually
  anchored on. When it lists your ADR title / class name, the seed landed. When it collapses to a
  bare generic word, your seed missed — **re-anchor, don't conclude "not in the graph".**
- **`N nodes found`** — the size of the 2-hop neighbourhood.
- **`NODE name [src=… loc=… community=…]`** — a node, where it lives (`src`+`loc`), and which
  **community** (cluster) it was assigned to. A node with an empty `src=` is a synthetic/argument
  node, not a file.
- **`EDGE a --relation [EXTRACTED|INFERRED context=…]--> b`** — a directed relationship, its
  provenance, and (for calls/refs) the syntactic context.

### The seed-collapse trap (CLAUDE.md §1's central warning)

Seed on **ONE exact name that exists in the code** — a class, file, function, HCL `var.x`, or an
ADR title. A **prose phrase** collapses: the extra words drag the seed onto a generic, high-degree
node and you get a neighbourhood that has nothing to do with your question. A real example — asking
graphify for its own `--help` text collapses onto a random argument node:

```
Traversal: BFS depth=2 | Start: ['help'] | 9 nodes found
NODE help [src= loc= community=operational_toggles.py]      ← collapsed onto a CLI arg
```

Nine nodes, all in `operational_toggles.py`, none relevant. Compare the `ADR-0025` query above:
`Start:` names the real ADR node and finds ~667 nodes of the governance cluster. **A collapsed
`Start:` is not evidence the thing is missing — it is evidence your seed was too vague.** Re-seed
on a single concrete identifier (`graphify query "ADR-0025-aws-provisioning-shape.md"`).

### The other verbs

| Verb | Use it for |
|---|---|
| `graphify query "<seed>"` | the default — a 2-hop neighbourhood around a node |
| `graphify explain "<node>"` | one node's ID, source, community, **degree**, and every connection with direction (`<--` / `-->`) |
| `graphify path "<A>" "<B>"` | the shortest route between two nodes — or `No path found` (they're in disjoint components) |
| `graphify affected "<X>"` | *reverse* traversal — "what depends on X" (blast radius before a refactor) |

`explain` is the quickest way to spot a hub — e.g. `graphify explain "ResolvedActor"` reports
`Degree: 597` and starts listing its ~597 neighbours (`get_current_actor()`, `require_staff()`,
every admin `…Payload` schema). And the code and docs halves are **no longer disjoint**: the
code→doc citation layer (§1, PR #2026) wires every code file to the ADR/SPEC docs it names, so
`graphify affected "ADR-0024-authn-provider.md"` — the *reverse* traversal — now lists the source
files that implement that decision, the answer to "which code realises this ADR?". The bridge is
anchored at the **file root**, though: a seed on a fine-grained *symbol* (`AuditedMixin`) still may
not reach a doc node, so keep seeding a code question on a symbol and an ADR question on a doc
title — that lands you on the right start node, and the citation edges carry you across from there.

---

## 3 · God nodes & communities — the navigation anchors

The whole graph, aggregated to its 45 largest communities — the repo's real seams at a glance:

![Project Rainbow knowledge graph — the 45 largest communities, coloured code vs docs, over real inter-community links](07-knowledge-graph-map.svg)

*Each disc is one community (of ~2,843), sized by membership and coloured **code** (violet) vs **docs/ADR/SPEC** (amber); lines are real cross-community links. Rendered by a force layout from `graphify-out/graph.json` — the code communities (`ResolvedActor`, `ProductFamily`, `SupplierOffering`, `AuditedMixin`) and the docs communities (`ADR-0024`, the `index.md`/`completed.md` hubs) fall into visibly distinct regions, the same two-island structure §2's `No path found` result describes.*

Two structural features the build surfaces make the graph navigable.

**God nodes** are the highest-degree hubs — the core abstractions everything leans on. The top of
the current `GRAPH_REPORT.md`:

| God node | ~Edges | What it is |
|---|---|---|
| `ResolvedActor` | ~597 | the auth actor resolved for every request — the backend's true centre of gravity |
| `TestCheckBranchComposite` | ~237 | a heavily-parametrised harness test |
| `per_product_image_counts` | ~189 | a catalog aggregation touched across admin surfaces |
| `Order` | ~184 | the order aggregate root |
| `assertNever()` | ~184 | the frontend exhaustiveness guard, called at every enum switch |
| `get_current_actor()` · `Customer` · `SemgrepFinding` | ~133 each | request-auth entry · customer aggregate · policy-scan record |

If you don't know where to start, start on a god node — a query seeded on `ResolvedActor` or
`Order` reaches most of the backend within two hops.

**Communities** are clusters found by community detection (~2,843 of them; cohesion is deliberately
loose, ~0.01–0.02). Each is *named after its most central member*, and that naming reveals the
repo's real seams:

- **Code communities** carry a class/file name — `ResolvedActor`, `ProductFamily`,
  `SupplierOffering`, `AuditedMixin`, `BatArtefact`, `schemas.ts`, `index.vue`, `offerings.py`.
- **Docs communities** carry a doc name — `ADR-0024-authn-provider.md`, `SPEC-0010-mvp-customer-ux.md`,
  `SPEC-0016-cart-checkout.md`, and the two index hubs `index.md` / `completed.md` that most ADRs,
  SPECs and reference docs cluster under.

That an ADR gets its *own* named community (e.g. `ADR-0024`) means the decision and everything
citing it form a recognisable neighbourhood — you can walk a decision's whole blast radius from its
title. The `community=` field on every `NODE` row is your "you are here" marker.

```mermaid
flowchart TB
    subgraph CODE["Code island — seed on a symbol"]
        RA["ResolvedActor<br/>~597 edges (god node)"]
        GCA["get_current_actor()"]
        RS["require_staff()"]
        PF["ProductFamily"]
        SO["SupplierOffering"]
        AM["AuditedMixin"]
        RA --- GCA
        RA --- RS
        RA --- PF
        PF --- SO
        SO --- AM
    end
    subgraph DOCS["Docs island — seed on an ADR/SPEC title"]
        A24["ADR-0024<br/>authn-provider"]
        A21["ADR-0021<br/>audit posture"]
        A25["ADR-0025<br/>aws provisioning"]
        S16["SPEC-0016<br/>cart-checkout"]
        PR["propagation-registry.md"]
        A24 --- A21
        A24 --- A25
        A21 --- PR
        A25 --- S16
    end
    CODE -. "path A→B: No path found<br/>(disjoint components)" .-> DOCS
```

The **docs governance cluster** below is drawn from real `references` edges observed in the
`ADR-0024` / `ADR-0025` query neighbourhoods — the ADR/SPEC backbone the other channels lean on:

```mermaid
flowchart LR
    A18["ADR-0018<br/>refactor-safety"] --> PR["propagation-registry.md"]
    A21["ADR-0021<br/>audit + soft-delete"] --> A24["ADR-0024<br/>authn provider"]
    A24 --> A25["ADR-0025<br/>aws provisioning"]
    A24 --> S12["SPEC-0012<br/>admin-catalog"]
    A25 --> S16["SPEC-0016<br/>cart-checkout"]
    S09["SPEC-0009<br/>BAT workflow"] --> A24
    S10["SPEC-0010<br/>customer UX"] --> S16
    PR --> CSC["coding-standards-claude.md"]
    A18 --> CSC
```

---

## 4 · Keeping it fresh — the three mechanisms

The graph is only useful if it tracks `main`. Three mechanisms keep it current, at three different
cadences. **`graphify-out/` is gitignored** — a fresh worktree has *no* graph until you hydrate it.

| Mechanism | When | What it does |
|---|---|---|
| local `graphify update .` / post-commit AST refresh | after code changes | re-extracts changed files only, keyed on `manifest.json` (~3,930 per-file `{mtime, ast_hash, semantic_hash}` records) — **incremental & partial**, no LLM, no API cost |
| `graph-publish.yml` | schedule, every 2 hours (plus manual dispatch; no longer per merge) | rebuilds the **full** graph (`graphify update . --force`, AST), then runs the **enrich step** — the grep-verified scripts, adding the doc↔doc, code→doc **and** plan→doc `references` edges — and clobbers the `graph-latest` GitHub **Release** asset. The canonical published graph now carries all three citation layers by construction on every scheduled build |
| **`/graphify-sync`** | first thing in a fresh worktree | downloads the full published graph (~2.3 MB) from the `graph-latest` Release; keyed on `built_at_commit`, so it's a **no-op when already fresh** |
| **`/graphify-docs`** | on demand, between merges | runs those same grep-verified scripts (`extract_doc_crossrefs.py` doc↔doc + `extract_code_crossrefs.py` code→doc, plus a third `extract_code_crossrefs.py --code-dir docs/plans` for plan→doc; no LLM) and republishes — for an immediate refresh after a new ADR/SPEC lands, without waiting for the next scheduled `graph-publish.yml` run (up to 2 hours) |

> **The fresh-worktree trap.** The post-commit hook only ever builds a *partial* incremental graph,
> and a brand-new worktree has none at all. So `/graphify-sync` **first** — otherwise
> `graphify query` answers from a stale or empty graph and quietly misleads you. The
> `built_at_commit` guard means running it when you're already current costs nothing.

`manifest.json` is the hash ledger that makes incremental rebuilds cheap: `update` compares each
file's current `ast_hash` to the recorded one and re-extracts only what changed. That is why
`graphify update .` after a code change is fast and free — and why you should run it, so the local
graph doesn't drift out from under your next query.

---

## 5 · graphify vs grep — when to use which

- **graphify** — structure, relationships, blast radius, "where does X live and what touches it",
  ADR/SPEC text and the decision that governs a module. Anything relational or "why".
- **grep** — only when you already know the literal token and want raw hits (a string, a specific
  error message, every call of a known name). No relationships, no drift-proofing.

The mandate is graphify *first*: orient on the graph, then grep inside the neighbourhood it pointed
you to. Continue the tour → [03 · Testing strategy](03-testing-strategy.md), or step back to
[02 · The context layer](02-context-layer.md).
