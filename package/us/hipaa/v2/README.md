# HIPAA Security Rule (includes mapping to NIST SP 800-66 R2)

Framework package for **HIPAA Security Rule (includes mapping to NIST SP 800-66 R2)** in the ZeroBias catalog. The HIPAA Security Rule (45 CFR Part 164, Subpart C) sets national standards for protecting electronic protected health information held by covered entities and their business associates.

## Catalog notes
- Every provision is listed twice: once with text, and once as a bare section number without text. 87 elements have no text.
- The framework name mentions a mapping to NIST SP 800-66 Revision 2. The package files contain no such mapping.

## What it covers
| Part | What it is |
|---|---|
| General rules | 164.306 (16 elements) |
| Administrative safeguards | 164.308 (31 elements) |
| Physical safeguards | 164.310 (12 elements) |
| Technical safeguards | 164.312 (12 elements) |
| Organizational requirements | 164.314 (10 elements) |
| Policies, procedures and documentation | 164.316 (6 elements) |
| Number-only entries | The same provisions again, as bare section numbers without text (87 elements) |

## Official resources
| Resource | Link |
|---|---|
| Framework | https://www.hhs.gov/hipaa/for-professionals/security/index.html |
| Security Rule text (eCFR) | https://www.ecfr.gov/current/title-45/part-164/subpart-C |
| NIST SP 800-66 Revision 2 | https://csrc.nist.gov/pubs/sp/800/66/r2/final |
| Publisher | https://www.hhs.gov/hipaa/index.html |

## Package
| | |
|---|---|
| npm | `@zerobias-org/framework-us-hipaa-v2` |
| Package code | `us.hipaa.v2.framework` |
| Files | `index.yml` (framework metadata), `elements/` (174 `.yml` files, 29 with a `-background.md`) |
