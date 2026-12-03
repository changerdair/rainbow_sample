# Testing agent-written pricing logic

This is an illustrative pricing scenario based on the project's property and mutation testing workflow. The quantities and result are synthetic.

Suppose a discount starts at 100 units. A test at 125 units can pass even if the implementation accidentally uses `quantity > 100`. A mutation that switches the boundary condition exposes whether the test suite checks the exact threshold.

The agent drafts a property that exercises each configured threshold, including the quantity immediately below it. A useful property should fail on the boundary mutant while passing on the intended implementation. The architect reviews whether the property expresses the actual commercial rule before ratifying it.

This loop gives reviewers two concrete pieces of evidence: the defect an assertion can detect, and the requirement that justifies the assertion.

[Testing strategy](../onboarding/03-testing-strategy.md)
