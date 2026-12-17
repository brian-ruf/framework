# OWASP Secure Pipeline Verification Standard (SPVS) 2.0

Framework package for **OWASP Secure Pipeline Verification Standard (SPVS) 2.0** in the ZeroBias catalog. The OWASP Secure Pipeline Verification Standard (SPVS) 2.0 defines security requirements for software delivery pipelines, including those that use AI agents. Each phase holds sub-categories, and each sub-category holds requirements.

## What it covers
| Part | What it is |
|---|---|
| V1 Plan | Risk assessment, training, identity and access, source code management, AI governance (74 elements) |
| V2 Develop | Code review, security checks, credential hygiene, library audit, AI-assisted development (47 elements) |
| V3 Integrate | Pipeline environment, network and dependency control, agent isolation and identity, artifact integrity (115 elements) |
| V4 Release | Final assessments, adversarial testing, secure deployment, model supply chain (53 elements) |
| V5 Operate | Access audit, maintenance, monitoring, incident response, agent observability (55 elements) |
| Foundational baseline | `baselines/l1.yml` (85 elements) |
| Standard baseline | `baselines/l2.yml`: includes level 1 (231 elements) |
| Advanced baseline | `baselines/l3.yml`: includes levels 1 and 2 (291 elements) |

## Official resources
| Resource | Link |
|---|---|
| Framework | https://owasp.org/www-project-spvs/ |
| Publisher | https://owasp.org/ |

## Package
| | |
|---|---|
| npm | `@zerobias-org/framework-owasp-spvs-v2_0` |
| Package code | `owasp.spvs.v2_0.framework` |
| Files | `index.yml` (framework metadata), `elements/` (344 `.yml` files, 291 with a `-background.md`), `baselines/` (3 files) |
