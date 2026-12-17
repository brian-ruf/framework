# NIST IR 8397

Framework package for **NIST IR 8397** in the ZeroBias catalog. NIST IR 8397, "Guidelines on Minimum Standards for Developer Verification of Software" (October 2021), recommends techniques that software developers should use at a minimum to test their code.

## Catalog notes
- The description in index.yml is wrong: it calls the report a framework for federal information system controls.
- Section 2.6 of the report has no element.

## What it covers
| Part | What it is |
|---|---|
| Design and automation | 2.1 threat modeling, 2.2 automated testing (2 elements) |
| Static analysis | 2.3 code-based analysis, 2.4 review for hardcoded secrets (2 elements) |
| Built-in protection | 2.5 language-provided checks and protection (1 element) |
| Dynamic analysis | 2.7 code-based and 2.8 historical test cases, 2.9 fuzzing, 2.10 web application scanning (4 elements) |
| Included components | 2.11 checking third-party software components (1 element) |

## Official resources
| Resource | Link |
|---|---|
| Framework | https://csrc.nist.gov/pubs/ir/8397/final |
| Publisher | https://csrc.nist.gov/ |

## Package
| | |
|---|---|
| npm | `@zerobias-org/framework-nist-ir8397-v1` |
| Package code | `nist.ir8397.v1.framework` |
| Files | `index.yml` (framework metadata), `elements/` (10 `.yml` files, each with a `-background.md`) |
