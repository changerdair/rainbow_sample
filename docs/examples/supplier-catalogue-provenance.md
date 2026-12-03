# From supplier dimensions to catalogue data

This walkthrough uses an anonymized supplier case recorded in [ADR-0054](../adrs-full/ADR-0054-medallion-storage-vendor-ingestion.md). The source lists two different dimensions for the same position, depending on how the artwork is applied.

| Stage | Evidence carried forward |
| --- | --- |
| Bronze | Store the fetched source bytes by content hash, with a fetch event and run manifest. |
| Silver | Preserve the published position, technique, and dimension strings. Normalize the dimensions with shared unit rules. |
| Gold | Promote two technique-specific marking zones. Keep a provenance row for each contributing source. |

| Published position | Technique | Published dimensions | Normalized dimensions |
| --- | --- | --- | --- |
| AU CENTRE | Pad printing | 3,5 × 6 cm | 35 × 60 mm |
| AU CENTRE | Screen printing | 10 × 8 cm | 100 × 80 mm |

The technique is part of the decision. Collapsing both rows into a single zone by position would lose the smaller limit and could make the catalogue offer an artwork size the chosen technique cannot support. The ADR uses this case as an acceptance example for promotion.
