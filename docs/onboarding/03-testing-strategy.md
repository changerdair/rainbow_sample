# Testing strategy

Use focused unit tests for logic, real PostgreSQL integration tests for persistence behavior, and end-to-end checks for important user flows. Snapshots can make output changes easy to review. Line coverage shows which code ran. Mutation testing checks whether assertions detect meaningful changes in behavior.

An agent can propose properties, but a drafted property needs evidence before it becomes an accepted invariant. The documented workflow asks the property to kill an otherwise surviving mutant and puts ratification with the architect. See the [pricing example](../examples/testing-agent-written-code.md).

[Onboarding index](00-start-here.md)
