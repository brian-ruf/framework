# OWASP Application Security Verification Standard

Framework package for **OWASP Application Security Verification Standard** in the ZeroBias catalog. The OWASP Application Security Verification Standard (ASVS) is a list of security requirements for designing, building and testing web applications. This package follows version 4.0.3. Each chapter holds sections, and each section holds requirements.

## Catalog notes
- This is not the current version. OWASP published ASVS 5.0.0 on 2025-05-30, and the URL in index.yml now opens the page for 5.0.0.

## What it covers
| Part | What it is |
|---|---|
| V1 | Architecture, design and threat modeling (52 elements) |
| V2 | Authentication (68 elements) |
| V3 | Session management (28 elements) |
| V4 | Access control (13 elements) |
| V5 | Validation, sanitization and encoding (36 elements) |
| V6 | Stored cryptography (21 elements) |
| V7 | Error handling and logging (17 elements) |
| V8 | Data protection (21 elements) |
| V9 | Communication (11 elements) |
| V10 | Malicious code (14 elements) |
| V11 | Business logic (10 elements) |
| V12 | Files and resources (22 elements) |
| V13 | API and web service (18 elements) |
| V14 | Configuration (30 elements) |
| Level 1 baseline | `baselines/l1.yml` (128 elements) |
| Level 2 baseline | `baselines/l2.yml` (259 elements) |
| Level 3 baseline | `baselines/l3.yml` (278 elements) |

## Official resources
| Resource | Link |
|---|---|
| Framework | https://owasp.org/www-project-application-security-verification-standard/ |
| Publisher | https://owasp.org/ |

## Package
| | |
|---|---|
| npm | `@zerobias-org/framework-owasp-asvs-v4.0.3` |
| Package code | `owasp.asvs.v4_0_3.framework` |
| Files | `index.yml` (framework metadata), `elements/` (361 `.yml` files, 133 with a `-background.md`), `baselines/` (3 files) |
