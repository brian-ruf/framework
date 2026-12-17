# Protection Profile for Application Software Version 2.0

Framework package for **Protection Profile for Application Software Version 2.0** in the ZeroBias catalog. This Protection Profile from the National Information Assurance Partnership (NIAP) defines Common Criteria security requirements for application software. Version 2.0 is dated 2025-06-16 and moves the profile to CC:2022.

## What it covers
| Part | What it is |
|---|---|
| Requirement classes | Common Criteria classes that group the components, such as FCS for cryptographic support and FPT for protection of the product's own security functions (11 elements) |
| Security functional requirements | What the application must do (37 elements) |
| Security assurance requirements | What the evaluator checks (11 elements) |
| Mandatory baseline | `baselines/mandatory.yml` (23 elements) |
| Selection-based baseline | `baselines/selection_based.yml`: applies when a related option is selected (20 elements) |
| Optional baseline | `baselines/optional.yml` (3 elements) |
| Objective baseline | `baselines/objective.yml` (2 elements) |

## Official resources
| Resource | Link |
|---|---|
| Framework | https://www.niap-ccevs.org/protectionprofiles/516 |
| Profile text, version 2.0 | https://commoncriteria.github.io/application/release-2.0/application-release.html |
| Publisher | https://www.niap-ccevs.org/ |

## Package
| | |
|---|---|
| npm | `@zerobias-org/framework-niap-pp_app-v2_0` |
| Package code | `niap.pp_app.v2_0.framework` |
| Files | `index.yml` (framework metadata), `elements/` (59 `.yml` files, 48 with a `-background.md`, 48 with a `-guidance.md`), `baselines/` (4 files) |
