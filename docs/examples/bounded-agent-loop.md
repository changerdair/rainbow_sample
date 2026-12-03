# A loop that pauses at human decisions

This walkthrough uses an illustrative catalog task to explain the loop described in ADR-0034.

| Planned step | Loop behavior |
| --- | --- |
| Implement the approved normalization rule in a worktree. | Proceed while the loop is armed and the iteration budget allows it. |
| Run the checks and review the evidence. | Record the result in durable state so a fresh session can recover progress. |
| Decide whether an ambiguous supplier value should become a new supported case. | Pause for the architect because the step is a human checkpoint. |

The stop hook evaluates the next planned action. The scope comes from the approved plan, and a persisted iteration counter bounds repeated continuation across context resets. A new session can recover state without gaining authority to pass the checkpoint.

[Agentic loop](../onboarding/05-the-agentic-loop.md)

[Full ADR-0034 · Self-advancing agent loop](../adrs-full/ADR-0034-self-advancing-agentic-loop.md) · [Full ADR-0041 · Continuous quality pipeline](../adrs-full/ADR-0041-continuous-quality-pipeline.md)
