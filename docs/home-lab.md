# Home lab · Self-hosted CI

Rainbow's home lab is used to develop self-hosted GitHub Actions capacity. The accepted runner design in ADR-0051 uses dedicated Linux machines, including a 32 GB Intel mini PC and a 32 GB GMKtec EVO-X1. Each machine runs a single-node k3s cluster. Actions Runner Controller (ARC) manages GitHub Actions runner scale sets, and Sysbox provides the runtime for job pods.

| Decision | Operational reason |
| --- | --- |
| Ephemeral runner per job | Give each job a fresh environment and avoid depending on a previous job's state. |
| Standard and large runner classes | Account for different test and build workloads when allocating CPU and memory. |
| GitHub-hosted fallback | Keep CI available during home-lab maintenance or outages. |
| Resource-aware scheduling | Reserve system capacity and size job concurrency to fit each machine. |

Kubernetes is used here for CI runner orchestration. The application's cloud deployment architecture uses AWS ECS Fargate and RDS.

[CI and enforcement](onboarding/06-ci-and-enforcement.md)
