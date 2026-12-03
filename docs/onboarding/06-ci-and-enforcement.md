# CI and enforcement

Rainbow puts checks at several points in the workflow. Edit-time guidance helps the author. Pre-commit checks provide local feedback. GitHub Actions repeats checks on PRs and runs suites that need more time or infrastructure.

The stack includes Ruff and mypy for Python, TypeScript checks and linting for the frontend, Semgrep for source patterns, and Conftest with Rego for policy over infrastructure plans. See [ADR-0016](../adrs/ADR-0016.md) for the staging decision and the [home-lab CI design](../home-lab.md) for runner placement.

[Onboarding index](00-start-here.md)
