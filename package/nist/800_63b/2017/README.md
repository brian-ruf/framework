# NIST SP 800-63B - Digital Identity Guidelines: Authentication and Lifecycle Management

Framework package for **NIST SP 800-63B - Digital Identity Guidelines: Authentication and Lifecycle Management** in the ZeroBias catalog. NIST SP 800-63B (part of SP 800-63-3) covers authentication and the life cycle of authenticators such as passwords and one-time code devices. This package is a partial mapping: it holds only seven section numbers.

## Catalog notes
- SP 800-63-4 superseded this edition on 2025-08-01 (package `nist.800_63.rev4.framework`).
- None of the 7 elements has text. Each carries only its number.

## What it covers
| Part | What it is |
|---|---|
| Authenticators and verifiers | 5.1.1.1 and 5.1.1.2 memorized secrets, 5.1.3 out-of-band devices (3 elements) |
| General requirements | 5.2.2 rate limiting, 5.2.8 replay resistance (2 elements) |
| Life cycle | 6.1 authenticator binding (1 element) |
| Session management | 7.1.1 browser cookies (1 element) |

## Official resources
| Resource | Link |
|---|---|
| Framework | https://pages.nist.gov/800-63-3/sp800-63b.html |
| SP 800-63B-4 | https://csrc.nist.gov/pubs/sp/800/63/b/4/final |
| Publisher | https://csrc.nist.gov/ |

## Package
| | |
|---|---|
| npm | `@zerobias-org/framework-nist-800_63b-2017` |
| Package code | `nist.800_63b.2017.framework` |
| Files | `index.yml` (framework metadata), `elements/` (7 `.yml` files) |
