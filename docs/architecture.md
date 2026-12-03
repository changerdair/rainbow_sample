# Engineering workflow

Rainbow uses feature specifications to capture expected behavior and acceptance criteria. Architecture decision records (ADRs) record why cross-cutting constraints exist and which trade-offs the architect accepted. The agent uses both while implementing changes and collecting evidence for review.

## From decision to review

1. **Define the change.** The architect settles behavior and constraints in the spec or ADR. The agent uses those decisions to plan the change.
2. **Load context where it matters.** A short session guide carries rules that apply before any edit. Path-scoped guidance supplies details for the area being changed. A versioned memory snapshot carries handoff context across sessions.
3. **Implement and verify.** The agent works in an isolated worktree. Checks run locally and in CI. Depending on the change, review evidence can include integration tests, property-based tests for invariants, or mutation testing to challenge the assertions.
4. **Review and reconcile.** The architect reviews the change and the evidence. A graph of explicit references between code and documents supports advisory checks for missing implementation evidence.

| Mechanism | Responsibility |
| --- | --- |
| [Session and path-scoped guidance](adrs/ADR-0028.md) | Give the agent the relevant constraints before or during a change. |
| [Mechanical checks](adrs/ADR-0016.md) | Reject changes that violate rules the project can reliably evaluate. |
| [Drift reports](adrs/ADR-0037.md) | Surface discrepancies that need investigation. |

The [worked example](worked-example.md) follows one failure through diagnosis and the resulting design changes.
