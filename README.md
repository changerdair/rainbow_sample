# Project Rainbow

Project Rainbow is a personal engineering project that uses an AI coding agent as the primary implementer of an e-commerce platform. The product handles supplier catalog ingestion, quantity-based pricing, custom artwork, quotes, and customer approval of production proofs. Those workflows give the engineering approach real data and business constraints to work against.

I'm Christophe Cazarré, the project's architect and reviewer. I define requirements and architecture, decide which rules belong in automated checks, and review the agent's implementation and evidence. This repository contains selected documentation from that work. The application source is private.

## Start here

| Read | What it covers |
| --- | --- |
| [Worked example · A rule that silently stopped loading](docs/worked-example.md) | How a stale path made an agent miss guidance during a real edit, and how the failure changed the design. |
| [Engineering workflow](docs/architecture.md) | How specs, session context, tests, and CI fit together. |
| [ADR-0016 · Enforcing architecture decisions](docs/adrs/ADR-0016.md) | Choosing which rules can be checked mechanically and where to run the checks. |
| [ADR-0028 · Keeping agent guidance available](docs/adrs/ADR-0028.md) | Dividing guidance between session instructions, path-scoped rules, and hooks. |
| [ADR-0037 · Detecting drift between docs and code](docs/adrs/ADR-0037.md) | Using a graph of explicit references to surface discrepancies for review. |
