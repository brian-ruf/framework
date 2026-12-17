# OWASP SAMM v1.0

Framework package for **OWASP SAMM v1.0** in the ZeroBias catalog. The OWASP Software Assurance Maturity Model (SAMM) helps organizations assess and improve how they build secure software. Each business function holds security practices, each practice has two streams, and each stream has activities at three maturity levels.

## Catalog notes
- The package is labelled version 1.0, but its content has the structure of SAMM 2.0: five business functions and fifteen security practices. Version 1.0 had four functions and twelve practices.

## What it covers
| Part | What it is |
|---|---|
| Governance | Strategy and metrics, policy and compliance, education and guidance (28 elements) |
| Design | Threat assessment, security requirements, secure architecture (28 elements) |
| Implementation | Secure build, secure deployment, defect management (28 elements) |
| Verification | Architecture assessment, requirements-driven testing, security testing (28 elements) |
| Operations | Incident, environment and operational management (28 elements) |
| Maturity level 1 baseline | `baselines/l1.yml` (30 elements) |
| Maturity level 2 baseline | `baselines/l2.yml` (30 elements) |
| Maturity level 3 baseline | `baselines/l3.yml` (30 elements) |

## Official resources
| Resource | Link |
|---|---|
| Framework | https://owaspsamm.org |
| SAMM 2.0 model | https://owaspsamm.org/model/ |
| Publisher | https://owasp.org/ |

## Package
| | |
|---|---|
| npm | `@zerobias-org/framework-owasp-samm-v1.0` |
| Package code | `owasp.samm.v1_0.framework` |
| Files | `index.yml` (framework metadata), `elements/` (140 `.yml` files, 18 with a `-background.md`), `baselines/` (3 files) |
