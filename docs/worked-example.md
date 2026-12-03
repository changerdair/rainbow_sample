# Worked example · A rule that silently stopped loading

This case comes from the incident recorded in [ADR-0028](adrs/ADR-0028.md). The example paths are generalized.

## What happened

An agent hook was meant to load architecture guidance before edits to an infrastructure module. Its matcher expected the module directly under the infrastructure directory. The module lived one level deeper. During a real edit, the hook never fired and the session received no warning. A separate matcher had the same failure mode.

## What changed

| Finding | Engineering response |
| --- | --- |
| A matcher could resolve to no paths and quietly stop providing guidance. | Add a commit-time check that validates matcher paths against the repository. |
| A valid path still leaves room for a runtime hook failure. | Add independently loaded, path-scoped rules so relevant guidance has a second delivery route. |
| A rule that loads when a path is touched arrives too late for worktree and testing instructions. | Keep those instructions in the short guide the agent loads at the start of every session. |

A small regression scenario follows directly from the incident. Given a module at `infra/modules/example/`, a matcher for `infra/example/**` should fail the path check. Correcting it to `infra/modules/example/**` restores the match. The path check verifies that a matcher reaches a real file. The independent guidance channel addresses runtime failures that a path check cannot observe.
