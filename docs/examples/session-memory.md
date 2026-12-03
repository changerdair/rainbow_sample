# Parallel sessions and shared memory

This case is adapted from the failure and design recorded in ADR-0030.

Parallel sessions wrote updates to the same mutable handoff file. Separate worktrees protected source edits, but the memory snapshots could still conflict when they were reconciled.

Rainbow moved session updates to append-only journals with unique paths. A resumed session reads the canonical summary plus the latest unconsolidated entries. A human-approved consolidation step is the sole writer of the canonical summary. The merge rule can distinguish an additive journal update from a change to shared state.

The operating trade-off is that someone still needs to consolidate journals. In exchange, the usual parallel write path has no shared file to merge, and a canonical update is visible as a deliberate action.

[Context layer](../onboarding/02-context-layer.md)

[Full ADR-0030 · Concurrent session memory](../adrs-full/ADR-0030-concurrency-robust-memory-persistence.md)
