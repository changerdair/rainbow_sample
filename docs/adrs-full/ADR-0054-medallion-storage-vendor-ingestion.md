---
id: ADR-0054
title: Medallion storage for vendor catalogue ingestion — raw bytes to promoted marking zones
status: accepted    # draft | proposed | accepted | rejected | superseded
date: 2026-10-19
supersedes: []
superseded_by: []
---

# ADR-0054: Medallion storage for vendor catalogue ingestion — raw bytes to promoted marking zones

> Reference copy of the source ADR. Paths and issue numbers in the text refer to the original project. Links to files outside the showcase appear as text.

> **Status: accepted (2026-10-19).** Written from a closed walk (queue row PR-scrape.0b,
> `docs/tasks/queues/scraping-ingestion.md`). Every ruling below is the operator's, taken in
> sequence between 2026-10-12 and 2026-10-19 and relayed by a coordinator. This document
> transcribes them; it decides nothing new. The operator accepted it on 2026-10-19 and
> answered its open questions (§"Acceptance answers (2026-10-19)").
>
> Source of truth: the walk ledger
> `docs/plans/2026-10-12-adr-scrape-0b-walk-ledger.md` (`../plans/2026-10-12-adr-scrape-0b-walk-ledger.md`).
> One decision-log entry per axis:
> (a) (`../decisions/2026-10-13-adr-0054-axis-a-raw-landing-zone.md`) ·
> (b) (`../decisions/2026-10-15-adr-0054-axis-b-bronze-silver-boundary.md`) ·
> (c) (`../decisions/2026-10-16-adr-0054-axis-c-provenance.md`) ·
> (d) (`../decisions/2026-10-19-adr-0054-axis-d-staging-and-promotion.md`).
> Terms (**bronze**, **silver**, **gold**, **fetch event**, **run manifest**, **promotion**,
> **vendor ruling**, **collector port**): see the glossary (`../reference/glossary.md`).
>
> **Amendment 1 (2026-11-28): a zone may carry a photo, and may name the techniques it is
> for.** Operator ruling 2026-11-28 (issue #8392 item P-8). `supplier_offering_marking_zones`
> gains a nullable `image_url` and `image_etag`. A new junction links a zone to
> `supplier_offering_marking_techniques` rows; no rows means the zone applies to every
> technique. This fires the axis (d) technique-mapping trigger and revisits defaults item 7.
> Ruled, not built: the build waits on Yap's answers 3-6. Only the three schema items are
> ruled; the rest is recommended, not ruled. Full text in §Amendment 1.

## TL;DR

Vendor catalogue data moves through three layers.

- **Bronze** is the raw landing zone in S3. Every fetched body is stored verbatim and
  write-once under its sha256, every fetch writes a write-once event record, and every run
  writes a write-once manifest. The bucket is versioned and Object-Locked (GOVERNANCE,
  100 years); nothing expires.
- **Silver** is the staging table. It is derived from bronze by replaying a run manifest.
  Vendor extractors only locate and copy published strings; one shared, vendor-blind
  normalizer derives millimetres, shape and unit status. Per-vendor judgement lives only
  in accepted **vendor rulings** — a decision record plus a row in a committed data file.
- **Gold** is the live `supplier_offering_marking_zones` table. Only two writers touch it:
  an explicit per-vendor **promotion** command and the existing seed (legacy rows only).
  Every gold zone carries at least one provenance row that copies immutable bronze
  identifiers. A legacy zone that a quote, preflight run or order snapshot points at is
  never deleted or edited.

Enforcement lands with the build slices as break-tests, listed as coding rules below. The
walk did not rule on a new erosion class; at acceptance the operator agreed to none for now.
Whether this floor needs its own class is decided at PR-scrape.1e once real code exists
(task #1594). The walk did rule one extension of an existing detector — Class 14's S3-hardening
patterns — as a PR-scrape.1a follow-up.

## Context

### The problem

`supplier_offering_marking_zones` stores the print zones a customer picks on the PDP and a
supplier receives on dispatch. A wave of automated vendor collection (queue
`scraping-ingestion`) is about to write into it. Without a defined path from fetched bytes
to that table, a wrong number is indistinguishable from a right one the moment it lands, and
nothing can be replayed when an extractor improves.

### Premises, as measured during the walk

Re-measured at `3d4c81a96` (ledger §"Premises re-measured"):

- `supplier_offering_marking_zones` has zero source-provenance columns — only
  `AuditedMixin` actor and timestamp columns
  (`backend/app/models/catalog/supplier_offering_marking_zone.py`).
- `zone_label_fr` holds the size string. `mapper.py` `plan_marking_zones` writes
  `"Zone marquage"`; in `produits.jsonl` 181 of 181 non-empty cells carry a dimension and 0
  are position names.

Measured at `ec4fd44e1` for axis (b) (ledger §"Premise corrections"):

- The census's "five incompatible shapes" are container formats (JSON, PDF, on-page HTML,
  JS configurator, none), not data shapes. After extraction the 18 collectors already emit
  a near-identical CSV row. The real incompatibility is field semantics: unit, shape, grain,
  qualifier, labels.
- The handoff's "NOT NULL unit" fails as worded: 134 of 497 rows that carry a dimension have
  no `unit_raw` (SIP 61, TOP 57, BIC 12, COT 4; coordinator re-measured).
- Collector defects: 26 single-dimension rows (TOP 12, GIV 6, RJP 5, INS 3) cannot be told
  apart as circle or one-sided length; INS writes `unit_status=absent` on 223 of 398 rows
  that have no dimensions; 18 separate `ROW_FIELDS` copies exist in 3 variants with no
  shared type.
- Raw bytes for the 18 already-collected vendors are gone — the operator confirmed
  2026-10-12 that no copy survives.

Measured 2026-10-15 for axis (c) (ledger §"Axis (c) premises"):

- One writer: only the seed upsert (`_upsert_marking_zones`,
  `backend/app/seed/catalog/upsert.py`) writes the zone table, stamping
  `created_by=SYSTEM_MIGRATION`; every other module only reads it (coordinator re-verified).
  The seed upserts on (offering, display_order) and overwrites label and mm on every run.
  It runs on staging via `seed-staging.yml`; anywhere else is [unverified].
- At most 180 legacy zones: 181 non-empty `Zone marquage` cells over 180 distinct
  references (the `ENY-CL32` duplicate), one zone per offering.
- Zone identity is load-bearing: `quote_requests.marking_zone_id` and
  `artwork_preflight_runs.marking_zone_id` (`ON DELETE RESTRICT`) point at zones.

Measured 2026-10-16 for axis (d), from the collected CSVs (ledger §"Axis (d) premises"):

- 80 products, 202 positions; 49 products have more than one position.
- 70 of 189 sized positions publish more than one size by technique (INS 44, TOP 11,
  GIV 5, SIP 4, RJP 3, CYB 1, EAS 1, ENY 1); 65 have two sizes, 5 have three.
- SPEC-0011 axis D.1's premise ("no supplier-side technique x zone data exists today") no
  longer holds — silver carries it.
- Preflight's DPI check is quadri-only and uses `width_px ÷ (zone_w_mm ÷ 25.4)`
  (`backend/app/preflight/contextual.py`).

### Settled before this walk

- `2026-10-02-scraping-ingestion-rulings.md` (`../decisions/2026-10-02-scraping-ingestion-rulings.md`):
  buy nothing; PyMuPDF is cleared for internal use (boundary restated below).
- `2026-10-05-pymupdf-adoption.md` (`../decisions/2026-10-05-pymupdf-adoption.md`): PyMuPDF
  is a real dependency, used only by the midocean collector.
- `2026-10-02-ingestion-architecture-study.md` (`../research/scraping/2026-10-02-ingestion-architecture-study.md`)
  §4–§5 are the grounds. The study informs; it does not decide. Its proposed review-state
  column was rejected at axis (c) c2.

### Out of scope here

- Bucket placement and writer identity (axis (a) sub-question 6) → PR-scrape.0a (siting) and
  PR-scrape.0c (repo / IAM seam).
- Provenance for the technique junction and cost rows (axis (c) c5) → deferred.
- Everything in the axis (d) deferred-with-trigger table.

## Decision

### Axis (a) — raw landing zone (bronze)

**Principle, re-confirmed fresh.** Raw bytes land in S3 verbatim before any parsing. This is
a ruling of this walk. It is not cited from
`docs/plans/2026-10-05-vendor-collection-handoff.md` §7, whose "settled" list has no decision
record behind it.

#### (a)1 — The raw record and its key: option B

- Bodies are write-once and content-addressed: `blobs/<SUP>/<sha256>`.
- One write-once **fetch event** per fetch: `fetches/<SUP>/<yyyy>/<mm>/<dd>/<fetch_id>.json`,
  carrying url, method, request-body hash, status, all response headers, `fetched_at`, tier,
  UA, collector name + version, robots decision, body sha.
- The product reference lives inside the event, never in the key — one body can serve many
  products.
- One shared reader in `scripts/scraping/vendor_fetch.py` replaces the 15 per-collector
  `meta.json` readers; the old readers are deleted in the same change.
- *Amended by (a)4 slice 2:* the original "refusals are body-less events" no longer holds.
- Why: `Fetcher._store` rewrites `meta.json` in place, so today's metadata cannot be
  immutable, and it records no `fetched_at`.

#### (a)2 — Immutability mechanism

- Versioning ON + Object Lock GOVERNANCE.
- Conditional create-only writes: `If-None-Match: *` on every PutObject.
- Writer role: PutObject only — no delete, no lock bypass, no lifecycle or lock-config rights.
- `s3:BypassGovernanceRetention` is held only by an operator break-glass role. Every purge is
  recorded in the decision log.
- The writer must not run on the apt botocore 1.34.46 lane: its S3 model has no
  `IfNoneMatch` (measured; the CLI 2.36.13 bundled model and backend-venv botocore 1.40.61
  have it).

#### (a)3 — Retention and storage class: option 1

- Bucket default retention GOVERNANCE, 100 years. No renewal job.
- Everything stays in S3 Standard. No storage-class transition on day one.
- No lifecycle Expiration of any kind, current or noncurrent. An expiration rule cannot
  delete a locked version but does place delete markers, which are not WORM-protected and
  make the corpus look deleted (AWS user guide `object-lock-managing.html`, fetched
  2026-10-12).
- The only deletion path is the break-glass bypass, recorded in the decision log.
- The writer stays PutObject-only — no `s3:PutObjectRetention`.
- Encryption stays SSE-S3 AES256, not a customer-managed KMS key: Object Lock does not
  protect against a deleted key.
- **Named trigger:** add a Glacier Instant Retrieval transition for `blobs/` only (never
  `fetches/`) once measured bucket size passes an operator-set threshold. The threshold is
  not yet set.
- **Flip triggers:** (1) variable retention (event hold) lands in both our SDK model and the
  tofu provider — absent today from CLI 2.36.13 and backend-venv botocore 1.40.61
  (measured), provider [unverified]; (2) the operator wants a forced review date instead of
  "forever".

#### (a)4 slice 1 — Header and URL capture: "A + redact" (2026-10-12/13)

- All response headers are stored verbatim, as an ordered list of `(name, value)` pairs, so
  repeated headers survive. Fixes a measured defect: `dict(response.headers)` keeps one
  value per name (two `Set-Cookie` in, one out).
- The secrets we send are stored only as sha256, from a closed list we author:
  `Authorization`, our API-key headers, and OAuth token-request bodies (client secret).
  Everything else we send (`User-Agent`, etc.) is stored verbatim. The list is ours, not a
  heuristic over vendor headers.
- `Fetcher` refuses any URL whose query string carries a credential-shaped parameter, so a
  key never reaches the stored `url` field.
- **Accepted residual (operator, explicit):** vendor `Set-Cookie` / session values are locked
  for 100 years.
- The writer pins `request_checksum_calculation=when_supported`. Measured: backend-venv
  botocore 1.40.61 sends `x-amz-sdk-checksum-algorithm: CRC32` +
  `X-Amz-Trailer: x-amz-checksum-crc32` on PutObject by default.
- Today no collector authenticates (only `User-Agent` is sent; no cookie jar) — measured.
  Credentials arrive with PR-scrape.0d.

#### (a)4 slice 2 — Refusals: option A

- Every HTTP response that arrives is stored, whatever its status: body + all headers.
- Size cap: **1 MiB, applied to non-2xx responses only.** Above the cap the event records the
  body's length and sha256, and no blob is written. 2xx responses are never capped — a cap
  there would drop legitimate artifacts (the boissier catalogue PDF is 58.7 MB
  [unverified]). 1 MiB is about 180x the largest measured refusal page.
- Whether the circuit breaker opened is a field on the event, not a storage rule.
- A connection failure (refused, timeout, TLS) is a body-less event carrying the error class
  and message.
- A request never sent — robots disallow, banned or login-gated supplier, already-open
  circuit — is not a fetch event.
- Why: measured refusal pages are 199 B to about 5.8 KB, identical pages de-duplicate to one
  blob, and the anda block-vs-challenge evidence lived in the body. Without the stored page,
  diagnosing a ban means re-probing the vendor, which is what extends bans (PR-scrape.2x).

#### (a)4 slice 3 — Capture defaults and request bodies

- `robots.txt` is stored as its own blob + event with tier `robots`, through the same writer.
  Each page event records the sha of the robots blob it was checked against. (Today
  `robots_for` bypasses `_store` and keeps only status + sha in memory — measured.)
- `collector` = module name; `collector_version` = repo git commit sha + a `dirty` flag. On
  Fargate, the image digest is added, baked in at build time. (No version marker exists in
  `scripts/scraping/` today — measured.)
- Non-secret POST bodies are stored verbatim. Only the closed-list secrets are redacted to
  sha256. bicgraphic's POST body is stored, not just hashed.

#### (a)5 — Replay semantics: option A (run manifest)

- Each collection run ends by writing a write-once **run manifest**
  `runs/<SUP>/<run_id>.json`: the fetch_ids it used, in order, plus collector name + version.
- A replay takes a `run_id` and reads exactly those events.
- An interrupted run is closed by resolving "as of T" once into a manifest. Point-in-time
  pinning survives only as a manifest generator.
- **Citation:** staging rows cite `run_id` + `fetch_id`, never a blob sha.
- **Shared reader contract:** input a `run_id` or manifest. Per event it exposes fetch_id,
  url, method, status, headers as ordered pairs, body (or, over the cap, length + sha), the
  robots blob sha, and collector version. Only 2xx responses go to extraction by default. A
  missing blob or event is a hard error, never a skip.
- **Retirement:** every per-collector `meta.json` reader and `CachedFetcher` class is deleted
  in the same change. Task #1434's drift retires with them. Collector tests move to
  manifest-driven fixtures. `var/vendor-raw` retires with nothing to migrate (its bytes are
  already gone).
- Why: append-only history guarantees several bodies per URL, and today's readers already
  split three ways on that case — stricker and calendrier raise, bicgraphic keeps whichever
  sha sorts last (measured).
- **Flip trigger:** if PR-scrape.0a makes runs continuous rather than batch → option B
  (point in time).
- Dependencies: PR-scrape.3c ("replayable from raw") is briefable only now; PR-scrape.1d
  needs the citation shape above.

#### (a)6 — Bucket placement and writer identity: DEFERRED

To PR-scrape.0a (siting) and PR-scrape.0c (repo / IAM seam). Whichever siting they choose
(account-global or per environment), PR-scrape.1a must extend R-ADR0025-96's bucket-name
allow-list or turn the R-94 / R-98 exact-name matches into a prefix / regex (see §"Follow-ups
ruled for the build slices") [from PR #4185 infra review, 2026-10-20].

### Axis (b) — the bronze/silver boundary and the normalized marking zone

#### (b)1 — Who turns published strings into mm / shape / unit: option 2

- Vendor extractors locate and segment only. They record what was published verbatim: size
  string, unit as written, qualifier, position label, technique code.
- One shared, vendor-blind normalizer derives mm, shape and unit status.
- Each silver row carries both: the raw strings, the derived values, the extractor version
  and the normalizer version.
- Guards: the normalizer's signature takes no supplier code, plus an AST ban on
  supplier-conditional branches; extractor output is a separate type with no mm or shape
  fields; a break-tested check that `size_raw` occurs in the cited fetch body, replayed via
  the run manifest, with an explicit `pdf_vector` exemption that carries the measured numbers
  instead of a string. **Feasibility of the last guard is [unverified]** — prove it before
  relying on it.
- **Flip trigger:** the normalizer needs supplier-specific branches, or the `size_raw` guard
  proves infeasible for most sources → option 1 plus a shared parsing library.
- Rejected: option 1, the collector normalizes (the source of every measured defect);
  option 3, per-vendor native records plus per-vendor normalizers (option 1's drift with an
  extra layer).

#### (b)2 — The grain of a silver row: option C

- One silver row per (product, position as published, technique label + code as published),
  from one fetch. Size, qualifier and unit are attributes of the row.
- Vendor colour-count options stay as a verbatim list attribute — no max taken, no rows
  dropped. Measured: 72 rows in 18 groups (TOP 11, SIP 6, COT 1; 54 rows beyond one per
  group) are one entry per colour count for the same position, technique and size.
- Two documents give two rows (6 SKUs today: 5 BOR + CYB 1815000, read from page and PDF).
  Reconciling them is (b)9 / axis (d).
- Technique-specific sizes are in scope (operator). 70 of 189 sized positions (202 positions
  in all) publish more than one size by technique — e.g. ENY ME32 "AU CENTRE": pad print 3,5 x 6 vs screen print 10 x 8 cm.
- Why: over the 735 collected rows, (vendor, sku, position, technique label, technique code)
  gives 681 keys and none carries more than one size. Both technique fields are needed: GIV
  4058 "Panneau 1" shares one label across three sizes, told apart only by DTR100 / DTR50 /
  DTR300; ENY ME32 shares one code (`GMB-1, GRC-1`) across two sizes, told apart only by the
  label.
- Guards: UNIQUE on (fetch_id, sku, position_raw, technique_label_raw, technique_code_raw),
  break-tested with GIV 4058 minus the code; an empty position or technique is stored as
  `''`, never NULL, because a NULL key column lets duplicates through a plain UNIQUE
  (alternative: `NULLS NOT DISTINCT`; whether our Postgres version supports it is
  [unverified]).
- Rejected: A, per position (forces the extractor to pick a size); B, per published entry (a
  "row" is a colour option at some vendors and a zone at others); D, position parent +
  technique children (needs a position identity that exists only as raw text, and 16 rows
  have no label); E, position x size (groups disagree on `max_colours` across techniques;
  the ledger's 119/334 is [unverified] (did not reproduce); re-counted 172/332 under (vendor,
  sku, position, size) on 2026-10-19 over the 18 collected CSVs. Rejection rationale only).

**Addendum — variant anticipation (2026-10-14).**

- An optional verbatim `variant_raw` joins the extractor output and the silver UNIQUE key.
  Default `''` — every row today.
- Trigger: a UNIQUE violation (two sizes for one key) is the signal to start filling
  `variant_raw`, for that vendor only.
- First concrete use: CAL, from its collector port. Its page labels (`XXL` / `SMALL`) are
  recorded verbatim in `variant_raw`, instead of being consumed to pick a reference.
- Mapping: a filled `variant_raw` maps to a separate offering, never a `product_variant`.
  `product_variant.py` defines variants as choices that do not change BAT artwork, unit cost,
  MOQ or lead time — a different print zone changes the artwork.
- Not now: no variant vocabulary, no variant-to-catalogue matching, no parent/child.
- Why: measured 2026-10-13 — `vendor_sku` is a parent reference at every collected vendor
  except SIP (mixed) and CAL (format variants on one page). CAL is the only measured case of
  print data that differs by variant.
- Watch items, [unverified]: STR's print endpoint takes colour parameters (`cor3` / `cor4`),
  sent empty today; makito's SubProducts.

#### (b)3a — "Was a size found" vs "is its unit known": option B (2026-10-14)

- Two NOT NULL silver columns: `size_kind` (rect / circle / area / other / none /
  not_extracted) and `unit_status` (explicit / inferred / absent / not_applicable).
- One CHECK ties them: the mm columns are non-NULL only when `size_kind` is rect or circle AND
  `unit_status` is explicit or inferred. `not_applicable` only when nothing was sized.
- When the first notation ruling lands (the axis (d) deferral-table trigger), the `size_kind`
  set and this CHECK are extended with `trapezoid` and its mm columns ((b)3b).
- This replaces the handoff's "NOT NULL unit" (rejected, option D): 134 of 497 dimensioned
  rows publish no unit, so a NOT NULL unit forces an invented unit or a dropped row.
- It fixes the INS overload. Today's statuses: explicit 363 / absent 357 / no_dimensions 15.
  The 357 `absent` are 134 rows with dimensions plus 223 INS rows without any; under the
  split, those 223 legacy INS rows can only be `not_extracted`.
- Why it matters downstream: preflight (`freeze_zone_geometry`,
  `backend/app/orders/marking_snapshot.py`) turns a zone with no rect/circle mm into
  "undeterminable → pass". A unit-unknown size must stay visibly different from "no size".
- Guards: a row with `unit_status=absent` and filled mm is refused by the CHECK
  (break-test); the axis (d) projection must count the `other` / `none` rows it projects to
  `freeform` — preflight passes them silently — and never hide them.
- Rejected: A, one combined status column (the mixing that caused the INS overload); C,
  meaning carried by NULLs (cannot tell "no size" from "unit unknown"); D, NOT NULL unit.

#### (b)3b — Edge-case size notations: option B reconciled (2026-10-14)

- `trapezoid` is a real `size_kind` — wide edge, narrow edge, height.
- The vendor-blind normalizer never assigns it. It emits `other` for three-value,
  slash-pair and bare-single-number sizes. Circle only from a diameter marker in `size_raw`:
  `Ø` `⌀` `ø` `diam` `Dia` `diamètre`.
- A per-vendor notation ruling (mechanism in (b)3d) converts that vendor's `other` rows to
  `trapezoid`. Converted rows are marked inferred and cite the ruling id.
- Foamworld-style three-value sizes stay `other` — no ruling covers them.
- No INS or CYB notation ruling before the vendors confirm the meaning (PR-scrape.0d
  follow-up).
- Why: every CYB three-value row and every INS slash row is an umbrella panel. A tapered
  panel fits both notations, but no vendor states it [unverified]. Foamworld uses three
  values for something else (`+/- 430 x 340 x 28 mm` on a glove). So a meaning is vendor
  knowledge, which the normalizer is forbidden to have. Scale: 19 of 239 catalogue products
  are umbrellas; only INS (6) and CYB (4) use these notations.
- Downstream, deferred with trigger (axis (d) table): the catalogue shape enum (rect /
  circle / freeform) gains `trapezoid` — CLAUDE.md §3 item 3 then requires a same-PR
  ban-rule plus exhaustiveness proof; preflight needs trapezoid geometry (simplest bound:
  wide edge x height), which touches SPEC-0011 / preflight.
- Guards: no rule may turn `other` into mm except a recorded ruling; foamworld 4247-2
  (`430 x 340 x 28 mm`) stays `other` (break-test).
- Rejected: A, `other` catch-all with no path to geometry; C, one structural kind per
  notation (sprawls, all end as freeform); D, bounding-box rect (a guess labelled `rect`,
  indistinguishable downstream).

#### (b)3c — Canonical mm defaults: bundle accepted (2026-10-14)

- mm stored as `Numeric(8,2)`, decimal arithmetic, never float. Measured: values carry at
  most 1 decimal place (452 with none, 370 with one); max 450 mm after cm conversion.
- cm → mm is x 10, exact. Measured `unit_raw`: `''` 372, `mm` 342, `cm` 21 rows; no `m`.
- A comma is a decimal point only when it is the single separator followed by 1–2 digits;
  anything else becomes `other`. Measured: every comma today is a decimal (MID 117, ENY 6).
- Area goes in a separate `area_mm2` column (cm² x 100, so `< 10 cm²` → 1000 mm²), filled
  only when `size_kind = area` and the unit is known — this extends the (b)3a CHECK. Area
  projects to `freeform` and is counted.

#### (b)3d slice 1 — Where a per-vendor ruling lives: option B (2026-10-14)

- Two artefacts per **vendor ruling**: a decision record, plus one row in a committed
  rulings data file. Row columns: id, supplier, kind (`unit` | `notation`), applies-to
  selector, value, evidence pointers, decision-record path, status (`active` |
  `superseded_by`).
- A step after the normalizer reads the file and stamps `ruling_id` + `inferred` on every
  silver row it affects. The normalizer itself stays vendor-blind.
- Validator: every ruling's decision record exists, has status accepted, and names the ruling
  id. Break-tested with a nonexistent path and with a `proposed` record.
- Superseding = a new row + a re-run of the step. No vendor requests (silver is derived from
  bronze via the run manifest).
- Why: one ruling moves many rows (SIP = cm flips mm on 61 rows today; TOP covers 57), so it
  must be a citable, gateable artefact. The sipec robots override is the precedent this
  improves on: a code constant (`ROBOTS_OVERRIDE_REASON`) + a prose stamp on each row, with
  no id and no constant-to-record check (measured).
- **Not ruled (proposal only):** migrating the sipec robots override to the same mechanism
  (kind `robots`).
- Flip triggers: to C (database table) if PR-scrape.0c puts collectors beside the models AND
  an admin write path exists; to D for units (no unit rulings, a human look per zone at
  promotion) if the operator wants that for every inferred unit.
- Rejected: A, code constant (a one-line edit adds a ruling with no record); C (no write path
  today; depends on 0c); D (repeats one judgement per row; contradicts (b)3b).

#### (b)3d slice 2 — Who writes a ruling, and on what evidence: B + E2 (2026-10-15)

**Ruling-writing is maintenance mode, not a pipeline step** (operator framing).

- The pipeline only reads accepted rulings. It never blocks on a missing one.
- Without a ruling, rows flow as `unit_status=absent` / `size_kind=other` with mm NULL, and
  the projection counts them. That per-vendor count is the backlog that prompts occasional
  ruling work.
- Rulings are rare — a handful per vendor lifetime — triggered by a PR-scrape.0d answer, a
  new vendor, or a growing absent / other count.

**Who writes (option B).** An agent drafts the decision record and the rulings row as
`proposed`, with evidence meeting the bar and the exact command that re-derives it. The flip
to `accepted` arrives in its own ruling-only PR, with a rows-affected check printed on it.
**The operator's merge is the acceptance.** The stamping step reads only `accepted` rulings
on main.

**Authorship is not mechanically provable — this is discipline at the merge.** Measured: no
`CODEOWNERS` file exists; `policies/github/rulesets/main-protection.json` sets
`required_approving_review_count: 0` and `require_code_owner_review: false`; agents push as
`grosprout`, the operator's account (138 of the last 200 commits). The only mechanical block
on merging is the self-advancing loop's phrase deny-list, which says itself that it cannot be
complete.

**Evidence bar (E2).** One decisive signal suffices: a vendor statement, or a magnitude check
that excludes every unit but one (does the zone fit inside the object's own dimensions in
`produits.jsonl`). The legacy catalogue alone never suffices (20% exact-match). Notation
rulings require a vendor statement. Qualifies today: **TOP → mm** (14 of 14 zones exceed the
object if read as cm) and **BIC → mm** (8 of 8). **SIP and COT stay `absent`** — both units
fit the object (SIP 11 of 11, COT 1 of 1).

- Guards: the rows-affected check refuses a mixed PR (break-test: a ruling plus an unrelated
  file); the validator requires the evidence type to be `vendor` or `magnitude_exclusion`;
  ruling records get a fixed front-matter (status, ruling id) — measured: only 133 of 1,179
  decision records carry any status line, with mixed values.
- Defaults: revocation = a superseding row + a silver re-run. Catalogue rows already promoted
  under the old ruling are found by `ruling_id` — axis (c) carries it.
- **Flip trigger:** to C — a separate agent identity plus `CODEOWNERS` on the rulings file —
  taken as its own repo-wide process decision.
- Rejected: A, operator only (clerical, and a hook is bypassable through shell commands); D,
  agent writes alone (one ruling moves 57–61 rows); E1, any signal (admits the legacy
  catalogue alone); E3, two signals always (blocks TOP and BIC on email); E4, vendor only
  (same).

#### (b)3e — The collected rows with no `size_raw`: option D (2026-10-15)

- No catch-up re-fetch. The 18 collected CSVs never enter silver.
- Each vendor is re-fetched when its collector is ported to the (b)1 contract (a **collector
  port**), as that port's acceptance test. Silver fills one vendor at a time.
- Pacing is unchanged: one vendor per session, 60 s + jitter floor per host, no parallel
  hosts.
- The old CSV is a tripwire, not an oracle. A disagreement between the ported extractor and
  the CSV is reported, never auto-reconciled toward the CSV — the vendor may have changed.
- Why: all 735 CSV rows lack `size_raw` and a `fetch_id`, so the `size_raw` guard cannot run
  without a body. Loading them would need standing exemptions from two ruled invariants, for
  rows already known to be lossy. Re-fetch cost: 84 distinct (supplier, `raw_sha256`) source
  bodies, plus route hops and one `robots.txt` per host — at least ~84–126 minutes of waiting
  at the floor, spread across ports.
- This answers axis (a)'s open item for scraped rows: re-fetch, not a "no raw source" marker.
- Flip triggers: to A (one catch-up re-fetch of all 18) if the operator needs them in silver
  by a date; to C (load one vendor's CSV as a marked legacy class) as a per-vendor operator
  call, if that vendor refuses the re-fetch and its CSV is judged irreplaceable.
- Guards: never lower the floor or parallelise hosts to speed a port (handoff §8); never
  rebuild a `size_raw` from the CSV's dimension fields.
- Rejected: A (a burst of ≥ 84 requests, ban risk); B (load CSVs as a legacy class —
  exemptions plus a permanent dormant second path); C as a standing path (builds the legacy
  path for possibly zero vendors).

#### (b)4–(b)7 — Defaults bundle: accepted in full (2026-10-15)

- **(b)4 Qualifiers.** Silver keeps `qualifier_raw` verbatim. The shared normalizer derives
  `qualifier_kind` — `none` / `ceiling` / `approximate` / `unrecognised` — from one closed
  token list (vendor-blind: "max", "ca." mean the same everywhere). mm is never adjusted for a
  qualifier. Capturing the qualifier is part of each collector port's acceptance test. The
  EAS `< 10 cm²` sits inside the technique label; the extractor splits it out. Measured: 5 of
  735 rows carry a qualifier; 7 of 18 CSVs have no qualifier column; today's collectors use
  at least 3 different token regexes. `unrecognised` exists so a new token surfaces in a
  count, never silently as `none`.
- **(b)5 Position.** Silver keeps the raw label only; `''` when absent. No position
  vocabulary until the SPEC-0030 §R5 named trigger fires. Measured: 90 distinct raw labels
  (85 after case/accent folding).
- **(b)6 Technique.** Silver keeps raw technique label + code only. Mapping to
  `marking_techniques` is a gold / axis (d) pricing decision (deferred, see table). Measured:
  81 distinct (vendor, label, code) triples vs 6 seeded codes; 28 rows carry neither label
  nor code.
- **(b)7 Colours.** Colour text kept verbatim (the (b)2 list attribute). The normalizer
  derives `max_colours` — NULL when unstated, never 0 — and `full_colour` as yes / no /
  unstated. Measured: 33 CSV rows carry `is_full_colour=false` with no colour information at
  all; EAS writes `0` for "unstated".

#### (b)8 — Outcomes with no zones: option B (2026-10-15)

- A separate silver outcome record per (fetch, product): `zones_found` / `not_found` /
  `unparseable`. Zone rows stay pure — no marker rows.
- Why: today a no-zone outcome is recorded nowhere — 9 discovered SKUs produced zero CSV rows,
  visible only by diffing the discovered-URL files. Marker rows would be ambiguous: 8 real
  zones already have an empty position AND empty technique (BOI 2, CAL 4, FOA 2).
- Guards: the extractor returns an outcome type, never a bare list — an empty list is not a
  valid return (closes the "catch the crash, return `[]`" shortcut); break-tests: a zone row
  without a `zones_found` outcome is refused, and a `not_found` outcome with zone rows is
  refused.
- Outcome counts feed the per-vendor maintenance backlog ((b)3d slice 2) alongside the
  `absent` / `other` counts.
- Deferred: "no zones by nature" is a product-class fact we author, not an extraction
  outcome → PR-scrape.4b. It never enters silver.
- Rejected: A, marker rows in the zone table (one missed filter shows a phantom zone that
  projects to `freeform`, which preflight passes); C, record nothing (a crash looks like "no
  zones", and the backlog cannot see these products).

#### (b)9 — Two documents disagree: DEFERRED to axis (d)

Silver already keeps both rows, each with its own `fetch_id`. Measured: 1 of the 6 SKUs
disagrees on size — CYB 1815000, page `max 23 x 41.5 cm` vs PDF 17 x 25 / 16 x 16 by
technique. The 5 BOR SKUs agree on size and differ only by label (`'1'` vs `''`). Axis (c)
carries both `fetch_id`s through to gold.

### Axis (c) — provenance (ruled lean)

#### (c)1 — The shape of gold provenance: option B (2026-10-15)

- A provenance child table on gold zones, one row per contributing source. Each row copies
  immutable identifiers: `source_kind` (`scraped` / `legacy_catalogue` / `admin_edit`),
  `run_id`, `fetch_id`, extractor + normalizer versions, `ruling_id` — or, for legacy, the
  JSONL pointer (`_excel_row` + the file sha at seed time) — plus `promoted_at`. A gold
  zone's `ruling_id`(s) and every contributing `fetch_id` reach gold through these columns.
- Invariant: every zone has at least one provenance row, enforced at commit time. Break-test:
  a raw zone insert lacking one is refused.
- Why: bronze identifiers are write-once, so copying them cannot drift, while silver rows are
  re-derived on every superseding ruling and normalizer version. (b)9 needs more than one
  source per zone — two sources are simply two rows. Revocation by ruling is one
  `WHERE ruling_id = …`.
- Flip triggers: to C (copied identifiers as columns on the zone row) if axis (d) rules one
  source per gold zone; to A (foreign key to silver rows) if silver gets stable versioned ids
  AND PR-scrape.0c keeps silver in the same database.
- Rejected: A (silver row identity is unstable; impossible across a repo/DB seam; legacy and
  admin rows need a second pointer anyway); C (one source per zone breaks (b)9); D (trust
  tier / review state only — says nothing about where a number came from; trust-by-tier
  refuted by the 20% measurement).

#### (c) defaults bundle — trimmed (2026-10-16)

1. The ~180 legacy zones get `source_kind = legacy_catalogue` + the JSONL pointer — never
   `confirmed` / `human_confirmed`. This refutes the handoff §7 proposal: 24 of 120
   comparable zones (20%) match exactly, and 7 vendors mix exact and wrong rows, so a
   per-vendor tier fails too (`docs/research/scraping/2026-10-07-legacy-catalogue-accuracy.md`).
2. Provenance never reaches the public API — `CatalogMarkingZone` is unchanged; provenance is
   admin / internal only.
3. The seed may only overwrite zones whose source is `legacy_catalogue`. Break-test: a
   re-seed over a promoted zone is refused.

Dropped: the audit-sibling item (status quo, nothing to rule); "every gold zone carries
ruling_id(s) + fetch_id(s)" (folded into (c)1).

#### (c)2 — Review state: option A (2026-10-16)

- No review concept. `source_kind` is the only signal. No `human_check` source kind now.
- Trigger: add a "confirmed" notion only when something actually reads it (e.g. a future
  admin zone editor).
- Context measured: 91 of 181 legacy zone cells belong to vendors with a collector (replaced
  at port, (b)3e); 90 belong to vendors with none (CIF 20, MAK 18, SIL 9, GET 9, STA 7, MAC 7,
  AND 6, others 14 — AXP 3, CUP 2, SLO 2, GOY 2, GOL 2, ELA 1, DEL 1, FUL 1) and stay
  `legacy_catalogue`. The ledger's "others 12" does not reproduce; re-measured 14 (2026-10-19).
- Rejected as over-engineering for now: B (review-state column), C (`human_check` provenance
  rows), D (confirmations by PR).

#### (c)3–(c)5 (2026-10-16)

- (c)3: provenance is per row, not per field.
- (c)4: nothing now — revocation behaviour is decided at axis (d), if ever.
- (c)5: provenance for the technique junction and cost rows — DEFERRED.

### Axis (d) — staging and promotion into gold

#### (d)1 — One position, several sizes by technique: option B (2026-10-16)

- One gold zone per distinct (offering, position, size).
- Guard: the projection test asserts one gold zone per (offering, position, size). ENY ME32
  "AU CENTRE" must yield exactly two zones (pad print 3,5 x 6 and screen print 10 x 8 cm).
- Flip trigger: to C (re-walk SPEC-0011 axis D) if R-SPEC0011-09's ≥ 5 clarifications/month
  trigger fires.
- Rejected: A (one zone per position, largest size); C (SPEC re-walk now); D (blank size when
  techniques disagree — 70 of 189 sized positions would lose geometry and pass preflight
  silently).

#### (d) defaults bundle (2026-10-16; items 3 and 7 edited by the operator)

1. Only two gold-zone writers: the **promotion** command, and the seed for legacy rows.
   Silver is the staging table.
2. Promotion is an explicit per-vendor command, run at that vendor's collector port, never
   automatic. It prints counts: freeform (`other` / `none` / `area`), `not_found`,
   unrecognised qualifiers, skipped conflicts.
3. Label: position + the technique label(s) sharing that size + size text, e.g.
   `Au centre (sérigraphie, transfert) 10 x 8 cm`. No position → technique(s) + size.
4. `display_order` from the published order; the first published position is `is_default`.
5. Two-document size conflict: skip and list; no promotion.
6. Scraping finds no zones but a legacy zone exists: keep the legacy zone; list it.
7. SPEC-0011 consequence note: D.1's "no technique x zone data" premise no longer holds, and
   the widened accepted loss is recorded — a zone now names technique(s), but nothing
   enforces that the customer's chosen technique matches, and preflight checks against that
   zone's size. Landed as a note in SPEC-0011 axis D (no re-walk).
   *Revisited by Amendment 1 (2026-11-28): the zone-technique junction records which
   techniques a zone's size is for, so the loss can be closed once the build lands.*

#### (d) deferred with named triggers (2026-10-16)

| Item | Trigger |
|---|---|
| Two-document reconciliation | conflicts exceed a handful per vendor port |
| Technique → `marking_techniques` mapping (legacy technique junction rows stay) | a scraped offering has no technique junction row, or pricing needs it. **Fired 2026-11-28 by Amendment 1** (the zone-technique junction needs it) |
| Preflight treatment of `approximate` zones (2 FOA rows today) | first approximate zone on an offering that gets a quadri order |
| `trapezoid` in the catalogue + preflight | first accepted notation ruling (needs PR-scrape.0d INS / CYB answers) |
| No zones by nature | PR-scrape.4b |
| Filled `variant_raw` → separate offering | CAL collector port |

#### (d)2 — Replacing a legacy zone: option C (2026-10-19)

Per offering, in one transaction:

1. Check references across `quote_requests.marking_zone_id`,
   `artwork_preflight_runs.marking_zone_id` AND the order-line marking JSON `zone_id`s (no
   foreign key).
2. If none: delete the legacy zone, then insert the scraped zones in published order; the
   first published is the default.
3. If referenced: keep the legacy zone unchanged (label + size never edited), move it after
   the scraped zones, drop its `is_default`, and list it in the promotion output.

- The promotion command reports the referenced-legacy count per offering. Chosen over a
  pre-walk DB count: the dev-box role lacks `ecs:*` (coordinator measured AccessDenied on
  `ecs:ListTasks` / `DescribeServices`) and `session-manager-plugin` is absent; a count would
  need `scripts/staging_db_run.sh` from the operator's machine.
- Why: `dispatch/worker.py` `_load_zone_labels` reads `zone_label_fr` live by zone id at send
  time (verified), so editing a zone in place rewrites what suppliers receive for placed
  orders, and deleting one silently drops the label. Quotes (FK, NO ACTION) and preflight
  runs (FK, RESTRICT) block deletion; order snapshots hold the id in JSON with no FK.
- Guards (break-tests): a legacy zone referenced only by an order snapshot is not deleted;
  promotion never UPDATEs the label or size of a `legacy_catalogue` zone; the seed checks
  provenance, not slot number — re-seeding an offering whose slot 1 is scraped is refused.
- Flip trigger: to B (`retired_at` flag) if the first port lists referenced legacy zones the
  operator wants hidden.
- Rejected: A, update in place (rewrites history and supplier dispatch labels); B, retire flag
  (schema change plus a filter every zone reader must remember); D, never touch legacy
  (duplicate, contradictory sizes on every promoted offering).

### PyMuPDF boundary (recorded per queue row PR-scrape.0e)

PyMuPDF is cleared for internal use in the collector (ruling 2 of
`2026-10-02-scraping-ingestion-rulings.md` (`../decisions/2026-10-02-scraping-ingestion-rulings.md`),
exercised by `2026-10-05-pymupdf-adoption.md` (`../decisions/2026-10-05-pymupdf-adoption.md`)).
The reasoning: AGPL-3.0 §13's source-disclosure obligation triggers on users interacting with
the program remotely over a network; a collector running inside our own infrastructure with no
user touching it does not trip it. Not legal advice — a reading.

**Revisit trigger.** If PyMuPDF ever moves out of the collector and into a request path that
processes a customer upload and returns a result, the licence ruling must be revisited before
that ships. Rainbow already has such a path (BAT and preflight handle customer artwork).
Concretely, the trigger fires on any import of `fitz` / `pymupdf` from `backend/app/bat/**`,
`backend/app/api/**`, or any Celery task reachable from a customer-initiated request. This
stays prose, not a ban-rule, as the 2026-10-02 ruling left it; a mechanical ban remains a
named follow-up.

### Internalization and propagation

- A path-scoped rule, `.claude/rules/scraping-medallion.md` (generated from
  `policies/claude-rules-roster.yaml`), loads this ADR's floor when a file under
  `scripts/scraping/**`, the seed catalogue writer, or the gold zone model is read. The
  raw-bucket rules `R-ADR0054-01..04` ride the existing `infra` rule (`infra/**`), since the
  bucket's module path is not sited yet.
- A `docs/reference/propagation-registry.md` row records the trigger (first silver / rulings
  / promotion code) and the action (load the rule; cite `R-ADR0054-*`; land the break-tests
  with the slice that builds the guarded code).
- **Erosion class: none for now.** The walk did not rule on one; the drafter recommended no
  new erosion class, hook or detector, and the operator agreed at acceptance (2026-10-19,
  task #1594). The guards are break-tests that ship with
  their build slices (PR-scrape.1a–1e, 3a–3d), and whether this floor needs its own erosion
  class is decided at PR-scrape.1e ("erosion class guarding whatever the ADRs ratify as the
  floor") once real code exists.
- **Existing detector extended (ruled, PR-scrape.1a follow-up):** Class 14's
  `S3_HARDENING_REMOVAL_LINE_RES` gains lock `days` / `years` shortening and
  `object_lock_enabled = true` removal, each break-tested. The operator accepted this on
  2026-10-12 with axis (a) sub-question 2 ("fold the detector fixes into PR-scrape.1a with
  break-tests"), confirmed by the operator 2026-10-19. See §"Follow-ups ruled for the build
  slices".

## Coding rules introduced

The guards the walk ruled, as rules — one each or grouped by invariant. Infra detector
extensions (Class 14 patterns, the Conftest lifecycle deny, the Rego name sets) are listed
under §"Follow-ups ruled for the build slices", not here. None of these rules has a mechanical
enforcer yet: each names the build slice that lands its break-test, and the review agent that
checks it meanwhile.

`scripts/check_adr_standards_sync.py` compares rule id, severity, stack file and presence
only. Wording parity between each `summary` below and its standards-row text is kept by hand.

```yaml
- id: R-ADR0054-01
  summary: "Raw landing bucket: versioning ON and Object Lock GOVERNANCE enabled at bucket creation, bucket default retention GOVERNANCE 100 years, no renewal job."
  severity: high
  stack: infra
  enforcement:
    agent: infra-specialist
  standards_file: coding-standards-infra.md
- id: R-ADR0054-02
  summary: "Raw landing bucket carries no lifecycle Expiration of any kind: no expiration, noncurrent_version_expiration or expired_object_delete_marker block (abort_incomplete_multipart_upload is not an object expiration and stays allowed); the deny applies to the raw bucket only, since access-logs buckets require expiration (R-ADR0025-106). No storage-class transition on day one; a later Glacier Instant Retrieval transition may cover blobs/ only, never fetches/."
  severity: high
  stack: infra
  enforcement:
    agent: infra-specialist
  standards_file: coding-standards-infra.md
- id: R-ADR0054-03
  summary: "Raw landing writer role is PutObject-only: no delete, no s3:PutObjectRetention, no lock bypass, no lifecycle or lock-config rights; s3:BypassGovernanceRetention is held only by an operator break-glass role and every purge is recorded in the decision log."
  severity: high
  stack: infra
  enforcement:
    agent: infra-specialist
  standards_file: coding-standards-infra.md
- id: R-ADR0054-04
  summary: "Raw landing bucket encryption stays SSE-S3 AES256, never a customer-managed KMS key."
  severity: high
  stack: infra
  enforcement:
    agent: infra-specialist
  standards_file: coding-standards-infra.md
- id: R-ADR0054-05
  summary: "Bronze layout: bodies are write-once and content-addressed at blobs/<SUP>/<sha256>; each fetch writes one write-once event at fetches/<SUP>/<yyyy>/<mm>/<dd>/<fetch_id>.json with the ruled field set; a product reference lives inside the event, never in a key."
  severity: high
  stack: python
  enforcement:
    agent: python-specialist
  standards_file: coding-standards-python.md
- id: R-ADR0054-06
  summary: "The bronze writer sends If-None-Match: * on every PutObject, pins request_checksum_calculation=when_supported, and never runs on the apt botocore 1.34.46 lane."
  severity: high
  stack: python
  enforcement:
    agent: python-specialist
  standards_file: coding-standards-python.md
- id: R-ADR0054-07
  summary: "Fetch events store all response headers verbatim as an ordered list of (name, value) pairs, never dict(response.headers); break-test: two Set-Cookie headers both survive."
  severity: high
  stack: python
  enforcement:
    agent: python-specialist
  standards_file: coding-standards-python.md
- id: R-ADR0054-08
  summary: "Secrets we send are stored only as sha256, from a closed authored list (Authorization, our API-key headers, OAuth token-request bodies); every other request header and non-secret POST body is stored verbatim; break-test: a request with our Authorization header leaves no plaintext in the stored event."
  severity: high
  stack: python
  enforcement:
    agent: security-reviewer
  standards_file: coding-standards-python.md
- id: R-ADR0054-09
  summary: "Fetcher refuses any URL whose query string carries a credential-shaped parameter; break-test: such a URL is refused."
  severity: high
  stack: python
  enforcement:
    agent: security-reviewer
  standards_file: coding-standards-python.md
- id: R-ADR0054-10
  summary: "Every HTTP response that arrives is stored with body and headers whatever its status; non-2xx bodies over 1 MiB are recorded as length plus sha256 with no blob, 2xx bodies are never capped; a connection failure is a body-less event with error class and message; a request never sent is not a fetch event."
  severity: high
  stack: python
  enforcement:
    agent: python-specialist
  standards_file: coding-standards-python.md
- id: R-ADR0054-11
  summary: "robots.txt is stored through the same writer as its own blob and event with tier robots, and every page event records the sha of the robots blob it was checked against."
  severity: medium
  stack: python
  enforcement:
    agent: python-specialist
  standards_file: coding-standards-python.md
- id: R-ADR0054-12
  summary: "Every fetch event and run manifest records collector = module name and collector_version = repo git commit sha plus a dirty flag, plus the image digest baked in at build time on Fargate."
  severity: medium
  stack: python
  enforcement:
    agent: python-specialist
  standards_file: coding-standards-python.md
- id: R-ADR0054-13
  summary: "Each collection run ends by writing a write-once run manifest runs/<SUP>/<run_id>.json (fetch_ids in order, collector name and version); a replay reads exactly the events its manifest names; an interrupted run is closed by resolving as-of-T once into a manifest."
  severity: high
  stack: python
  enforcement:
    agent: python-specialist
  standards_file: coding-standards-python.md
- id: R-ADR0054-14
  summary: "One shared reader in scripts/scraping/vendor_fetch.py takes a run_id or manifest, offers only 2xx responses to extraction by default, surfaces the stored status (never a literal 200), and treats a missing blob or event as a hard error; break-tests: a manifest naming a nonexistent fetch_id fails, replay over a stored 403 yields zero rows and reports 403."
  severity: high
  stack: python
  enforcement:
    agent: python-specialist
  standards_file: coding-standards-python.md
- id: R-ADR0054-15
  summary: "The build slice adds the shared replay reader to scripts/scraping/vendor_fetch.py (which already holds the polite Fetcher) and, in the same change, deletes every per-collector meta.json reader and CachedFetcher class (15 collector files today), moving collector tests to manifest-driven fixtures."
  severity: medium
  stack: python
  enforcement:
    agent: code-reviewer
  standards_file: coding-standards-python.md
- id: R-ADR0054-16
  summary: "Silver rows cite run_id plus fetch_id, never a blob sha."
  severity: high
  stack: python
  enforcement:
    agent: python-specialist
  standards_file: coding-standards-python.md
- id: R-ADR0054-17
  summary: "Vendor extractors locate and segment only: their output is a separate type with no mm or shape fields, carrying the published size string, unit as written, qualifier, position label, technique label and code, and optional variant_raw verbatim."
  severity: high
  stack: python
  enforcement:
    agent: python-specialist
  standards_file: coding-standards-python.md
- id: R-ADR0054-18
  summary: "One shared vendor-blind normalizer derives mm, shape and unit status: its signature takes no supplier code and it has no supplier-conditional branch (AST ban); every silver row carries the raw strings, the derived values, the extractor version and the normalizer version."
  severity: high
  stack: python
  enforcement:
    agent: python-specialist
  standards_file: coding-standards-python.md
- id: R-ADR0054-19
  summary: "A break-tested check asserts each silver size_raw occurs in its cited fetch body, replayed via the run manifest, with an explicit pdf_vector exemption carrying measured numbers; feasibility is unverified and must be proven before the check is relied on."
  severity: high
  stack: python
  enforcement:
    agent: python-specialist
  standards_file: coding-standards-python.md
- id: R-ADR0054-20
  summary: "Silver zone rows are UNIQUE on (fetch_id, sku, position_raw, technique_label_raw, technique_code_raw, variant_raw), key columns store an absent value as the empty string never NULL, variant_raw defaults to the empty string and a UNIQUE violation is the signal to start filling it, for that vendor only (CAL fills it from its port), and colour-count options stay a verbatim list; break-test: GIV 4058 minus its technique code collides."
  severity: high
  stack: python
  enforcement:
    agent: python-specialist
  standards_file: coding-standards-python.md
- id: R-ADR0054-21
  summary: "Silver carries size_kind and unit_status as two NOT NULL columns tied by one CHECK: mm non-NULL only when size_kind is rect or circle and unit_status is explicit or inferred, area_mm2 only when size_kind is area and the unit is known, not_applicable only when nothing was sized; the set and the CHECK gain trapezoid and its mm columns when the first notation ruling lands; break-test: unit_status=absent with filled mm is refused."
  severity: high
  stack: python
  enforcement:
    agent: python-specialist
  standards_file: coding-standards-python.md
- id: R-ADR0054-22
  summary: "The normalizer classifies circle only from a diameter marker in size_raw, emits other for three-value, slash-pair and bare-single-number sizes, never assigns trapezoid, and never turns other into mm except through a recorded vendor ruling; break-test: foamworld 4247-2 (430 x 340 x 28 mm) stays other."
  severity: high
  stack: python
  enforcement:
    agent: python-specialist
  standards_file: coding-standards-python.md
- id: R-ADR0054-23
  summary: "mm values are Numeric(8,2) with decimal arithmetic, never float; cm converts to mm by x10 exactly; a comma is a decimal point only as the single separator followed by 1-2 digits, anything else becomes other."
  severity: high
  stack: python
  enforcement:
    agent: python-specialist
  standards_file: coding-standards-python.md
- id: R-ADR0054-24
  summary: "A vendor ruling is two artefacts, a decision record with fixed front-matter (status, ruling id) and one row in the committed rulings data file; a stamping step after the normalizer reads only accepted rulings on main and stamps ruling_id plus inferred; the pipeline never blocks on a missing ruling; superseding is a new row plus a re-run."
  severity: high
  stack: python
  enforcement:
    agent: python-specialist
  standards_file: coding-standards-python.md
- id: R-ADR0054-25
  summary: "The rulings validator requires each ruling's decision record to exist, have status accepted and name the ruling id, and requires evidence type vendor or magnitude_exclusion (notation rulings: vendor only; the legacy catalogue alone never qualifies); break-tests: a nonexistent record path and a proposed record are refused."
  severity: high
  stack: python
  enforcement:
    agent: python-specialist
  standards_file: coding-standards-python.md
- id: R-ADR0054-26
  summary: "A ruling flips to accepted only in its own ruling-only PR with a rows-affected check printed on it, and the check refuses a mixed PR; break-test: a ruling plus an unrelated file is refused."
  severity: high
  stack: python
  enforcement:
    agent: code-reviewer
  standards_file: coding-standards-python.md
- id: R-ADR0054-27
  summary: "The 18 previously collected CSVs never enter silver: each vendor is re-fetched at its collector port, a disagreement with the old CSV is reported and never auto-reconciled toward it, no size_raw is rebuilt from CSV dimension fields, and no port lowers the 60 s plus jitter per-host floor or parallelises hosts."
  severity: high
  stack: python
  enforcement:
    agent: python-specialist
  standards_file: coding-standards-python.md
- id: R-ADR0054-28
  summary: "Silver keeps qualifier, position and technique strings raw; qualifier_kind comes from one closed vendor-blind token list (none, ceiling, approximate, unrecognised); mm is never adjusted for a qualifier; max_colours is NULL when unstated, never 0; full_colour is yes, no or unstated."
  severity: high
  stack: python
  enforcement:
    agent: python-specialist
  standards_file: coding-standards-python.md
- id: R-ADR0054-29
  summary: "Each (fetch, product) gets one silver outcome record (zones_found, not_found, unparseable) and the extractor returns an outcome type, never a bare list; no marker rows in the zone table; break-tests: a zone row without a zones_found outcome is refused, a not_found outcome with zone rows is refused."
  severity: high
  stack: python
  enforcement:
    agent: python-specialist
  standards_file: coding-standards-python.md
- id: R-ADR0054-30
  summary: "Every gold marking zone has at least one row in a provenance child table, enforced at commit time, each row copying immutable identifiers (source_kind, run_id, fetch_id, extractor and normalizer versions, ruling_id, or the legacy JSONL pointer, plus promoted_at); provenance is per row, not per field; break-test: a zone insert lacking provenance is refused."
  severity: high
  stack: python
  enforcement:
    agent: python-specialist
  standards_file: coding-standards-python.md
- id: R-ADR0054-31
  summary: "Legacy zones carry source_kind legacy_catalogue plus the JSONL pointer, never a confirmed or human_confirmed marker; there is no review-state concept until a consumer reads one (c2 trigger); provenance never reaches the public API (CatalogMarkingZone unchanged)."
  severity: high
  stack: python
  enforcement:
    agent: api-contract
  standards_file: coding-standards-python.md
- id: R-ADR0054-32
  summary: "The catalogue seed may overwrite only zones whose provenance is legacy_catalogue, judged by provenance and never by slot number; break-tests: a re-seed over a promoted zone is refused, and a re-seed of an offering whose slot 1 is scraped is refused."
  severity: high
  stack: python
  enforcement:
    agent: python-specialist
  standards_file: coding-standards-python.md
- id: R-ADR0054-33
  summary: "Gold marking zones have exactly two writers, the explicit per-vendor promotion command run at a collector port (never automatic) and the seed for legacy rows; promotion prints its counts (freeform other/none/area, not_found, unrecognised qualifiers, skipped conflicts, referenced legacy zones per offering) and never hides them."
  severity: high
  stack: python
  enforcement:
    agent: python-specialist
  standards_file: coding-standards-python.md
- id: R-ADR0054-34
  summary: "Promotion projects one gold zone per distinct (offering, position, size) with the ruled label, published display_order and first-published default, skips and lists two-document size conflicts, keeps and lists a legacy zone when scraping finds none, and, from the CAL port, maps a filled variant_raw to a separate offering, never a product_variant; projection test: ENY ME32 AU CENTRE yields exactly two zones."
  severity: high
  stack: python
  enforcement:
    agent: python-specialist
  standards_file: coding-standards-python.md
- id: R-ADR0054-35
  summary: "Promotion replaces a legacy zone per offering in one transaction: it checks quote_requests, artwork_preflight_runs and order-line marking JSON zone_ids; deletes only an unreferenced legacy zone; keeps a referenced one unchanged, after the scraped zones, without is_default, and lists it; never UPDATEs a legacy_catalogue zone's label or size; break-test: a legacy zone referenced only by an order snapshot is not deleted."
  severity: high
  stack: python
  enforcement:
    agent: python-specialist
  standards_file: coding-standards-python.md
- id: R-ADR0054-36
  summary: "Each collector port's acceptance test includes qualifier capture: the ported extractor records the published qualifier verbatim in qualifier_raw, splitting it out of the technique label where the vendor embeds it there (EAS < 10 cm2)."
  severity: medium
  stack: python
  enforcement:
    agent: python-specialist
  standards_file: coding-standards-python.md
```

## Alternatives considered

Each sub-question lists its rejected options in place, one line each. The three with the
widest blast radius:

- **Collectors normalize** ((b)1 option 1) — rejected: it is the source of every measured
  collector defect.
- **A review-state column on gold** ((c)2 option B, the study's §4 proposal) — rejected as
  over-engineering: nothing reads it, and trust-by-tier is refuted by the 20% legacy
  measurement.
- **Edit a legacy zone in place** ((d)2 option A) — rejected: dispatch reads the label live
  by zone id, so it would rewrite what suppliers receive for placed orders.

## Consequences

**Easier.**

- An extractor fix is a replay over stored bytes, at zero vendor traffic.
- A wrong number is traceable to its fetch and revocable by `ruling_id` in one query.
- Placed orders, quotes and preflight runs keep the zone they were made against.

**Harder.**

- Every collector is rewritten to the (b)1 contract, and silver fills one vendor at a time
  at the 60 s floor.
- A raw purge needs the break-glass role plus a decision-log entry; the corpus never
  expires.
- Unit and notation gaps stay visible as counts until a vendor ruling lands; the pipeline
  does not guess.

**Accepted residuals.**

- Vendor `Set-Cookie` / session values are locked for 100 years ((a)4 slice 1).
- Ruling authorship is discipline at the merge, not mechanically provable ((b)3d slice 2).
- A zone names technique(s), but nothing enforces that the customer's chosen technique
  matches; preflight checks against that zone's size (SPEC-0011 consequence note).
- The public wire (`CatalogMarkingZone`) carries no dimensions, only the label. Promoted zones
  change the customer's zone dropdown label from a bare size string to position +
  technique(s) + size ((d) default 3; SPEC-0011 consequence note).

## Follow-ups ruled for the build slices

**PR-scrape.1a / 1b — capture tests.** Covered by `R-ADR0054-07`, `-08`, `-09`, `-14`.

**Each collector port — acceptance tests.** The re-fetch is the port's acceptance test
(`R-ADR0054-27`), and capturing the qualifier is part of it (`R-ADR0054-36`).

**PR-scrape.1a — infra.**

- Class 14 pattern gaps, measured by feeding `_s3_hardening_narrowings` synthetic diffs:
  shortening a lock `days` value and removing `object_lock_enabled = true` do not fire. Extend
  `S3_HARDENING_REMOVAL_LINE_RES` (`scripts/erosion_check_data.py`) and break-test both; the
  lock-shortening fix covers `years` as well as `days`.
- A Conftest deny on any lifecycle `expiration` / `noncurrent_version_expiration` block on the
  raw bucket, break-tested (enforces `R-ADR0054-02`). Today adding such a rule fires nothing.
- Rego name sets: R-ADR0025-94 (versioning) and R-ADR0025-98 (GOVERNANCE lock) in
  `policies/conftest/s3_shape.rego` match by bucket name — customer-artworks / cloudtrail
  only. Add the raw bucket to both, with break-tests.
- Stale comment: `infra/environments/_account/main.tf` says post-creation Object Lock
  enablement is not supported; the CLI-bundled `PutObjectLockConfiguration` doc says it is.
  Whether tofu replaces a bucket when the lock is enabled later is [unverified] — enable the
  lock at creation.
- The PR-scrape.1a row's Class 16 claim is wrong: Class 16 (`scripts/tofu_plan_diff_gate.py`
  check 8) watches only `aws_cloudwatch_log_group.retention_in_days`.
- ADR-0025 axis G scenario 6 is false today: it claims "Object Lock retention shortened" is
  guarded by Class 14, but the detector fires only when the `mode = "GOVERNANCE"` line is
  removed. Fixed by the Class 14 extension above; no ADR-0025 amendment (operator,
  2026-10-19; task #1596).
- Conftest R-98 shape [from PR #4185 infra review, 2026-10-20]: `bucket_has_object_lock_governance` in
  `policies/conftest/s3_shape.rego` requires `dr.days >= 30`, but the raw bucket's 100-year
  lock uses `years`, so adding the raw bucket to the R-98 name set would deny a correct
  bucket. 1a adds a `years` branch and break-tests both units.
- Bucket naming [from PR #4185 infra review, 2026-10-20]: R-ADR0025-96 `bucket_name_compliant` allows only
  `rainbow-<x>-(staging|prod)` or the account-global names (cloudtrail-logs, otel-capture),
  and R-94 / R-98 match exact names. Whatever PR-scrape.0a / 0c decide (account-global or per
  environment), 1a extends the allow-list or turns the name matches into a prefix / regex.
- Create-only is client-enforced [from PR #4185 infra review, 2026-10-20]: with versioning on, a writer that omits
  `If-None-Match` silently adds a second locked version. 1a verifies whether S3 supports a
  bucket-policy Deny on `s3:PutObject` without `s3:if-none-match = "*"` [unverified] and adds
  it if so. The writer treats a 412 PreconditionFailed on a blob as success (duplicate body)
  and retries a 409 ConditionalRequestConflict.
- Lifecycle deny scope [from PR #4185 infra review, 2026-10-20]: the `R-ADR0054-02` Conftest deny covers the raw
  bucket only (R-ADR0025-106 requires expiration on the access-logs buckets), bans exactly
  `expiration`, `noncurrent_version_expiration` and `expired_object_delete_marker`, and leaves
  `abort_incomplete_multipart_upload` allowed. Break-test each banned block and the allowed one.
- `prevent_destroy` [from PR #4185 infra review, 2026-10-20]: 1a decides whether the raw bucket gets
  `lifecycle { prevent_destroy = true }` (outside R-ADR0025-95 today).
- Purge detection [from PR #4185 infra review, 2026-10-20]: a break-glass purge (DeleteObjectVersion with the bypass
  header) is not caught by the `s3-object-lock-modification-p1` filter. 1a either adds a
  CloudTrail data-event selector plus a metric filter, or states that purge detection is manual
  (the decision-log entry only).
- Class 14 pattern shape [from PR #4185 infra review, 2026-10-20]: the extension matches `years` / `days` with any
  numeric value, not a literal, and a break-test proves an unrelated `retention_in_days`
  change does not fire.
- Retention maximum [from PR #4185 infra review, 2026-10-20]: whether S3 accepts a 100-year default retention is
  [unverified]; 1a confirms it at plan / apply.

**PR-scrape.0d — vendor questions.**

- Ask inspirion and cybernecard what their umbrella notations mean (INS `230/170 x 140` mm,
  CYB `13 x 12 x 24 cm`). No INS or CYB notation ruling is written until they answer.
- Ask sipec and cottel which unit their print sizes use. sipec is not on the 0d list today.

## Open questions / follow-ups

- Where silver and the promotion command live (repo, database, module path) is not ruled —
  it rides PR-scrape.0a / 0c. The path-scoped rule covers today's paths only and widens when
  that lands.
- The Glacier Instant Retrieval threshold for `blobs/` is not set.
- The 239 `produits.jsonl` catalogue rows: axis (c) gives them `legacy_catalogue` provenance;
  their raw-source question stays open.
- Not ruled (proposal only): migrate the sipec robots override to the rulings mechanism.
- Customer-visible label change: the zone dropdown shows position + technique(s) + size
  instead of a bare size string, because `CatalogMarkingZone` carries no dimensions. Caused
  by (d) default 3; no UX-layer ruling is recorded. The SPEC-0011 note records it.

## Acceptance answers (2026-10-19)

The operator accepted this ADR on 2026-10-19, relayed by the coordinator, and answered:

1. The Class 14 extension is ruled with axis (a) sub-question 2 (2026-10-12); confirmed.
2. Internalization shape confirmed: the `scraping-medallion` rule, the registry row, and a
   CLAUDE.md §4 row (row 47).
3. Rule paths stay as they are; they widen when PR-scrape.0a / 0c site silver and the
   promotion command.
4. Erosion class: none for now; decided at PR-scrape.1e once real code exists (task #1594).
   The PyMuPDF semgrep ban-rule is task #1595.
5. ADR-0025 axis G scenario 6: a follow-up task only (#1596), no ADR-0025 amendment.

## Amendment 1 — 2026-11-28: zone photos and the zone-technique link

> **Status: ruled 2026-11-28, not built.** Operator ruling on issue #8392 item P-8
> (comment (`issues/8392#issuecomment-7243449064`)),
> relayed by the coordinating session. The model was ratified; it is not re-walked here.
> **What is ruled:** exactly three things. (a) A nullable `image_url` + `image_etag` on
> `supplier_offering_marking_zones`. (b) A zone ↔ `supplier_offering_marking_techniques`
> junction, where no rows means every technique. (c) The pricing bucket derived via the
> technique, not stored. The ruling's rationale also named the rejected FK to
> `supplier_offering_images` and the PDP display-only next to the native select; those are
> kept below as its stated rationale and consequence. **Everything else in this section is
> labelled "recommended, not ruled"** and the build may change it.
> Decision log:
> `2026-11-28-adr-0054-zone-images-and-technique-link.md` (`../decisions/2026-11-28-adr-0054-zone-images-and-technique-link.md`).
> Queue rows: `PR-scrape.zone-images` (this docs amendment), `PR-scrape.zone-images-yap`
> (Yap's answers), `PR-scrape.zone-images-impl` (the build).
> In-place edits: §"(d) defaults bundle" item 7 and the §"(d) deferred with named triggers"
> technique-mapping row each carry a pointer here. This section is the authority.

### Why

A customer picking a marking zone sees only a label. Several vendor recon docs
describe a photo or diagram per zone (see below), and the zone set often depends on the technique. Measured over the collected
inventory (`docs/research/scraping/inventory/collected/*.csv`, discovered-URL files excluded,
re-measured 2026-11-28 at `ec814de81`):

- No collected CSV has an image column.
- 80 SKUs (supplier code + vendor SKU). 43 publish more than one technique.
- On 15 of those 43, the set of positions differs by technique (position set per
  `technique_label_raw`, falling back to `technique_code_raw`).
- On 5 of the 43, it differs between quadri and non-quadri rows (`is_full_colour`).
- Recon docs that state one image per marking zone (`docs/research/scraping/vendors/`): cottel (`cottel.md:110`), easygifts (`easygifts.md:35`), givingeurope (`givingeurope.md:54`), goya (`goya.md:83`), inspirion (`inspirion.md:72`), toppoint (`toppoint.md:41`), stricker (`stricker.md:104-111`), makito (`makito.md:40`).
  The other recon docs were not classified.
- **Correction to the ruling's evidence line.** "None of the scrapers captures zone images"
  is true at the zone grain only. Five scrapers (clipper, cottel, givingeurope, inspirion,
  toppoint) already record zone-diagram URLs per SKU, kind `zone_diagram`, in the
  `*-discovered-urls.csv` files: 310 rows (CLI 34, COT 1, GIV 26, INS 225, TOP 24; measured
  by counting `,zone_diagram` rows in `docs/research/scraping/inventory/collected/*-discovered-urls.csv`
  at `98ada2c6a`; each of the five has a `zone_diagram` kind in
  `scripts/scraping/vendor_scrape_<vendor>.py`). None of them is linked to a position or a
  zone.

### Ruling 1 — the zone photo is a column on the zone

- `supplier_offering_marking_zones` gains `image_url TEXT NULL` and `image_etag TEXT NULL`.
  NULL means no photo. Existing rows stay NULL.
- Shape source, measured: `supplier_offering_images` stores a remote image as
  `image_url TEXT NOT NULL` with **no** etag or version column. The only repo precedent for a
  remote image plus etag is the SPEC-0030 snapshot pair on `quote_requests` and
  `order_lines` (`marking_placement_image_url` / `marking_placement_image_etag`, both
  `Text NULL`, CHECK `..._etag IS NULL OR ..._url IS NOT NULL`).
- *Recommended, not ruled:* the zone columns copy that pair: same types, same CHECK, named
  `image_etag_requires_url`.
- *Recommended, not ruled:* both columns join the model's `__scrub_policy__`
  `neither_columns`; the table stays zero-PII and audited (`AuditedMixin`).
- **Rejected:** a foreign key to `supplier_offering_images`. A zone diagram would then be a
  gallery row: it would show in the PDP gallery and become a hero a customer can place a logo
  on, a SPEC-0030 R12 placement target. A diagram is not a product photo.
- *Recommended, not ruled; follows from the rejected FK:* the zone image is never written to `supplier_offering_images` and
  never accepted as a `marking_placement_image_id` source.
- *Open point, to settle before the build starts:* see §"Open point — image fetch, storage
  and reuse" below.

### Ruling 2 — a zone may name the techniques it is for

- A new junction links a zone to one or more `supplier_offering_marking_techniques` rows (that
  table's key is `(supplier_offering_id, marking_technique_id)`).
- **No rows means the zone applies to every technique of its offering.** Every existing zone,
  legacy or promoted, has no rows, so it keeps working unchanged.
- The pricing bucket is derived through `marking_techniques.pricing_bucket_id`. It is never
  stored on the zone or the junction.
- **Rejected:** a zone ↔ `marking_pricing_buckets` table. It would duplicate what the
  technique already says, and the two could disagree.
- *Application, not ruled (recommended for the build):*
  - Table `supplier_offering_marking_zone_techniques`, columns `marking_zone_id`,
    `supplier_offering_id`, `marking_technique_id`, composite primary key on all three.
  - A composite FK `(supplier_offering_id, marking_technique_id)` →
    `supplier_offering_marking_techniques`, and a composite FK
    `(marking_zone_id, supplier_offering_id)` → the zone's `(id, supplier_offering_id)`
    (needs a UNIQUE on that pair). Together they stop a zone linking a technique of another
    offering.
  - Zone side `ON DELETE CASCADE`. Technique side `ON DELETE RESTRICT`. With CASCADE on the
    technique side, removing an offering's technique could empty a zone's rows and silently
    turn "this technique only" into "every technique". RESTRICT makes that removal fail
    loudly instead.

### Ruling 3 — what this changes in axis (d)

- **Fires the deferred trigger** "Technique → `marking_techniques` mapping … or pricing needs
  it" (§"(d) deferred with named triggers"). The junction needs each scraped technique label
  mapped to a `marking_techniques` row. *Recommended, not ruled:* promotion writes the junction
  rows for the zones it inserts, from the techniques that share each (offering, position, size) under (d)1.
- **Revisits defaults item 7.** Item 7 accepted that a zone names its technique(s) only in its
  label, that nothing checks the customer's technique against it, and that preflight checks
  against the zone's size. With the junction, the techniques a zone's size is for are data,
  not label text.
- **Preflight** (*recommended, not ruled*). A zone's size is technique-specific: under (d)1
  each gold zone holds one size, and the junction names the techniques that size is for.
  Recommend that preflight check the artwork against the size of the zone the customer
  chose, read as today, and use the junction only to tell whether that zone covers the
  chosen technique (a zone covers it when it has no rows or a row for it). What happens when
  it does not cover it (refuse, warn, flag for admin, or look for a sibling zone that does)
  is not ruled.
- (d)2 is unchanged. A referenced legacy zone keeps its label and size; it gets no junction
  rows, so it still applies to every technique. Adding `image_url` to a zone is not a label or
  size edit.

### Ruling 4 — on the PDP, display only

- The PDP shows the selected zone's photo next to the native zone `<select>`
  (R-SPEC0011-16..19). It is display only: no click target, no placement, no gallery entry.
  The selector itself stays a native control.
- *Recommended, not ruled:* the public wire `CatalogMarkingZone` gains the image URL. The
  SPEC-0011 axis D note records this.

### Open point — image fetch, storage and reuse (recommended, not ruled)

The ruling says where the URL lives, not how an image is fetched, stored or shown. Settle
this before `PR-scrape.zone-images-impl` starts. Recommended, not ruled:

- **Re-host, do not hotlink.** Copy each image through the bronze pipeline into a
  Rainbow-owned bucket and store that URL in `image_url`. The public PDP does not load
  supplier URLs directly.
- **If the backend ever fetches an image** (for example to compute `image_etag`): https only;
  a per-vendor host allowlist; no cross-host redirects; no private, loopback or link-local
  IPs; a size cap and a content-type cap; never at request time, only in the ingestion job
  (SSRF, OWASP A10).
- **If hotlinked after all:** a CHECK that `image_url` starts with `https://`, the same
  per-vendor host allowlist, and a named CSP `img-src` change for the public layer.
- **Reuse rights.** `image_url` stays NULL by default. A zone photo is shown publicly only
  after a recorded per-vendor permission to reuse it (Yap's question 6 below).

### Gate — the build waits on Yap

`PR-scrape.zone-images-impl` does not start until Yap answers questions 3-6 of the ruling
comment and the open point above is settled:

3. Where the zone photos come from (the supplier site, one per zone, or elsewhere), and for
   which products first.
4. Whether he accepts adding them by hand in the admin until the import exists.
5. When the zone changes between one colour and quadri: the same spot with another size, or a
   different spot.
6. Whether Rainbow may reuse the suppliers' photos on the site.

What each answer changes:

- **Q4 yes** adds an admin writer of `image_url` / `image_etag`. R-ADR0054-33 names exactly two
  gold-zone writers (promotion and the legacy seed). A third writer, even limited to the two
  image columns, needs an amendment to R-ADR0054-33 before it is built.
- **Q5** decides whether one photo serves two zones at one position (same spot, different
  size: (d)1 already splits them) or each zone has its own.
- **Q6 no** means no supplier URL is stored; only Rainbow-hosted images are.
- **Q3** picks the first vendors, and so whether the scrapers' `zone_diagram` URLs are the
  source.

### What this amendment does NOT change

Axes (a)-(c). The bronze, silver and provenance rules. (d)1, (d)2 and the two-writer rule
R-ADR0054-33 as written. R-SPEC0011-09's selector behaviour: the selector still lists every
zone of the offering until a UX ruling says otherwise.

### Agentic-safety lens

- SPEC-0011 axis D rejected exactly this shape in 2026-06 (D.3) for its trap: a reader treats
  "has a junction row for technique X" as "available for X" and drops the zones with no rows,
  which apply to every technique. The build keeps the trap in one place: one predicate that
  every reader imports (zone applies to technique iff it has no rows or a row for that
  technique), with a break-test that a zone with no rows is returned for every technique.
- The technique-side RESTRICT (recommended, Ruling 2) stops "this technique only" from widening to "every
  technique" without anyone seeing it.
- A fresh session may read `image_url` on two tables as one concept. They are not: the gallery
  is product photos, the zone column is a position diagram, and only the gallery feeds
  placement.

### Rule rows the build touches

No `R-ADR0054-NN` is minted here (ADR-0053 Amendment 21 precedent). The build slice adds the
rule for the one-predicate guard and the zone-image-is-not-a-placement-source guard, each with
its `coding-standards-python.md` row and break-test. It also adds the new junction model's path
to the `scraping-medallion` entry in `policies/claude-rules-roster.yaml` and widens the
propagation-registry row's "new writer" trigger to name the junction.

*(This amendment fires Class 8 `ADR-amended`; the `# ADR-amended:` line is in the commit body.)*

## Links

- Walk ledger: `docs/plans/2026-10-12-adr-scrape-0b-walk-ledger.md` (`../plans/2026-10-12-adr-scrape-0b-walk-ledger.md`)
- Amendment 1 decision log: `2026-11-28-adr-0054-zone-images-and-technique-link.md` (`../decisions/2026-11-28-adr-0054-zone-images-and-technique-link.md`)
- Queue: `docs/tasks/queues/scraping-ingestion.md` (`../tasks/queues/scraping-ingestion.md`)
  (PR-scrape.0b, 0e, 1a–1e, 3a–3d, 4b)
- Prior rulings: `2026-10-02-scraping-ingestion-rulings.md` (`../decisions/2026-10-02-scraping-ingestion-rulings.md`),
  `2026-10-05-pymupdf-adoption.md` (`../decisions/2026-10-05-pymupdf-adoption.md`)
- Grounds: `2026-10-02-ingestion-architecture-study.md` (`../research/scraping/2026-10-02-ingestion-architecture-study.md`),
  `2026-10-07-legacy-catalogue-accuracy.md` (`../research/scraping/2026-10-07-legacy-catalogue-accuracy.md`)
- Related: ADR-0005 (`ADR-0005-phased-baby-steps-delivery.md`) (baby-steps delivery),
  ADR-0025 (`ADR-0025-aws-provisioning-shape.md`) (S3 hardening, axis G),
  ADR-0045 (`ADR-0045-erosion-floor-instrument-selection.md`) (instrument selection),
  SPEC-0011 (`../specs/SPEC-0011-pdp-configurator.md`) axis D (consequence note)
