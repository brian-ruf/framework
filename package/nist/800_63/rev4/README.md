# NIST SP 800-63-4 - Digital Identity Guidelines Conformance Criteria

Framework package for **NIST SP 800-63-4 - Digital Identity Guidelines Conformance Criteria** in the ZeroBias catalog. NIST SP 800-63-4 (July 2025) is the US government's Digital Identity Guidelines. This package holds version 0.1 of NIST's conformance criteria for them: each criterion is one "SHALL" requirement with its assessment objective and methods.

## What it covers
| Part | What it is |
|---|---|
| Volumes | The four volumes that group the criteria (4 elements) |
| SP 800-63-4 | Digital identity risk management criteria (92 elements) |
| SP 800-63A-4 | Identity proofing and enrollment criteria (269 elements) |
| SP 800-63B-4 | Authentication and authenticator management criteria (313 elements) |
| SP 800-63C-4 | Federation and assertions criteria (350 elements) |
| IAL1 baseline | `baselines/ial1.yml`: Identity Assurance Level 1 (207 elements) |
| IAL2 baseline | `baselines/ial2.yml`: Identity Assurance Level 2 (213 elements) |
| IAL3 baseline | `baselines/ial3.yml`: Identity Assurance Level 3 (206 elements) |
| AAL1 baseline | `baselines/aal1.yml`: Authentication Assurance Level 1 (196 elements) |
| AAL2 baseline | `baselines/aal2.yml`: Authentication Assurance Level 2 (276 elements) |
| AAL3 baseline | `baselines/aal3.yml`: Authentication Assurance Level 3 (265 elements) |
| FAL1 baseline | `baselines/fal1.yml`: Federation Assurance Level 1 (294 elements) |
| FAL2 baseline | `baselines/fal2.yml`: Federation Assurance Level 2 (302 elements) |
| FAL3 baseline | `baselines/fal3.yml`: Federation Assurance Level 3 (347 elements) |

## Official resources
| Resource | Link |
|---|---|
| Framework | https://pages.nist.gov/800-63-4-Implementation-Resources/conformance/criteria.html |
| SP 800-63-4 publication page | https://csrc.nist.gov/pubs/sp/800/63/4/final |
| Publisher | https://csrc.nist.gov/ |

## Package
| | |
|---|---|
| npm | `@zerobias-org/framework-nist-800_63-rev4` |
| Package code | `nist.800_63.rev4.framework` |
| Files | `index.yml` (framework metadata), `elements/` (1028 `.yml` files, 1024 with a `-background.md`, 1024 with a `-guidance.md`), `baselines/` (9 files) |
