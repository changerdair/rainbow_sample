# The self-advancing loop

The loop reads a persisted plan and state. When the current step is complete, the stop hook checks whether the next action is eligible to run. The decision depends on explicit arming, completion state, checkpoint status, and a durable iteration budget.

A human checkpoint pauses progression even when iterations remain. The counter persists across session resets. See the [worked walkthrough](../examples/bounded-agent-loop.md).

[Onboarding index](00-start-here.md)
