# Autonomous Action Runtime Management (AARM) v1.0

Framework package for **Autonomous Action Runtime Management (AARM) v1.0** in the ZeroBias catalog. AARM is a Cloud Security Alliance technical working group specification for securing AI systems while they carry out actions. It defines a control plane that intercepts, evaluates, decides on and records each agent-initiated action before it runs. Version 1.0, published February 2026.

## What it covers
| Part | What it is |
|---|---|
| Requirement | R1 to R9: interception, context, policy evaluation, authorization decisions, receipts, identity binding, semantic distance, telemetry, least privilege (9 elements) |
| AARM Core baseline | The six MUST requirements, R1 to R6 (6 elements) |
| AARM Extended baseline | All nine requirements, adding the SHOULD requirements R7 to R9 (9 elements) |

## Official resources
| Resource | Link |
|---|---|
| Framework | https://aarm.dev/spec |
| Publisher | https://cloudsecurityalliance.org/ |

## Package
| | |
|---|---|
| npm | `@zerobias-org/framework-csa-aarm-v1` |
| Package code | `csa.aarm.v1.framework` |
| Files | `index.yml` (framework metadata), `elements/` (9 `.yml` files, each with a `-background.md`), `baselines/` (2 files) |
