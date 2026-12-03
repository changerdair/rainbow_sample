# The context layer

The always-loaded session guide carries rules that apply before the first action. Path-scoped rules carry implementation detail. ADRs record architecture decisions, specs define expected behavior, and session notes preserve recent work across context resets.

Parallel sessions used to edit the same handoff file. Rainbow moved session updates to separate append-only journals, with a single human-approved consolidation step for the canonical summary. See the [worked example](../examples/session-memory.md) and [ADR-0028](../adrs/ADR-0028.md).

[Onboarding index](00-start-here.md)
