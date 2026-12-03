# Project Rainbow

Project Rainbow is my personal engineering project for building an e-commerce platform with an AI coding agent as the primary implementer. The product handles supplier catalog ingestion, quantity-based pricing, custom artwork, quotes, and customer approval of production proofs.

I'm Christophe Cazarré, the project's architect and reviewer. I define the requirements and architecture, decide which rules need automated checks, and review the implementation and evidence. This showcase documents the workflow and the decisions behind it. The application source is private.

## Agent activity

Up to around **20 agents** can work concurrently, day or night. Many pick up queued tasks, implement changes, run checks, and merge eligible PRs. Architecture decisions and designated approval points stay with the human reviewer.

**434 pull requests opened and 418 merged** in the application repository from **26 November to 2 December 2026**, according to GitHub Repository Insights. This is a one-week throughput snapshot. It counts pull requests of all types and sizes.

<details>
<summary>GitHub Insights snapshots</summary>

![GitHub Insights showing 434 pull requests opened and 418 merged between 26 November and 2 December 2026](docs/assets/github-insights-pull-requests.png)

![GitHub Insights showing weekly commit activity over the preceding year](docs/assets/github-insights-commits.png)

</details>

## Explore the engineering

| Start with | What it shows |
| --- | --- |
| [Onboarding digest](docs/onboarding/00-start-here.md) | Eight short chapters covering the harness, context, testing, skills, bounded execution, CI, and the knowledge graph. |
| [Full onboarding documentation](docs/onboarding-full/00-start-here.md) | The original chapters in full, including the knowledge graph diagrams. |
| [Engineering workflow](docs/architecture.md) | How requirements, architecture decisions, implementation, and review fit together. |
| [Home lab and CI](docs/home-lab.md) | Dedicated Linux machines, k3s, ephemeral GitHub Actions runners, and hosted fallback. |

## Worked examples

| Example | Engineering decision |
| --- | --- |
| [An agent-led change from plan to merge](docs/examples/agent-led-recorder.md) | Follow a real test recorder PR through planning, independent review, operator decisions, and verification. |
| [Selecting tests from observed dependencies](docs/examples/test-impact-selection.md) | Narrow test runs when the evidence supports it and fall back to the full suite when it does not. |
| [From supplier dimensions to catalogue data](docs/examples/supplier-catalogue-provenance.md) | Normalize two technique-specific marking zones while preserving their source evidence. |
| [A rule that silently stopped loading](docs/worked-example.md) | Detect stale path matchers and deliver guidance through independent channels. |
| [Parallel sessions and shared memory](docs/examples/session-memory.md) | Give each session an append-only journal and consolidate shared state through a single writer. |
| [A loop that pauses at human decisions](docs/examples/bounded-agent-loop.md) | Bound continuation across fresh sessions and pause at explicit approval points. |
| [Testing agent-written pricing logic](docs/examples/testing-agent-written-code.md) | Use a surviving mutant to test whether a proposed property can detect a boundary defect. |

The agent-loop and pricing-test walkthroughs use illustrative scenarios. The other examples draw on project records, including merged PRs and an anonymized supplier acceptance case.

## Technology stack

| Area | Technologies |
| --- | --- |
| Application | Python, FastAPI, SQLAlchemy, PostgreSQL, Nuxt, Vue, TypeScript |
| Cloud deployment | AWS ECS Fargate, Amazon RDS and S3, Docker, OpenTofu |
| Agent workflow | Claude Code, Git worktrees, Graphify, versioned specs and architecture decisions |
| Verification | GitHub Actions, pytest, Hypothesis, Vitest, Semgrep, Conftest/Rego |
| Home-lab CI | Linux mini PCs, k3s, Actions Runner Controller, Sysbox |

## Selected architecture decisions

[Full ADR reference](docs/adrs-full/README.md) includes five records on concurrent memory, bounded execution, review, test selection, and catalogue ingestion.

- [ADR-0016 · Enforcing architecture decisions](docs/adrs/ADR-0016.md)
- [ADR-0028 · Keeping agent guidance available](docs/adrs/ADR-0028.md)
- [ADR-0037 · Detecting drift between docs and code](docs/adrs/ADR-0037.md)
