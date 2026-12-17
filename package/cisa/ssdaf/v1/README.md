# CISA Secure Software Development Attestation Form (SSDAF)

Framework package for **CISA Secure Software Development Attestation Form (SSDAF)** in the ZeroBias catalog. The Secure Software Development Attestation Form is the CISA common form on which software producers serving the US federal government attest that they follow specific secure development practices drawn from the NIST Secure Software Development Framework. CISA released it on 2024-03-11.

## Catalog notes
- CISA now shows the form's page under an "Archived Content" notice.
- OMB memorandum M-26-05 (2026-01-23) rescinded M-22-18 and M-23-16, the memoranda that required the form. Agencies may still choose to use it.

## What it covers
| Part | What it is |
|---|---|
| Secure environments | Software is developed and built in separated, monitored, access-controlled environments (attestation 1, 4e(i)); one element is a deprecated duplicate of 1.b (10 elements) |
| Trusted source code supply chain | Automated tools or comparable processes address the security of internal code and third-party components (attestation 2, 4e(iii); 1 element) |
| Provenance | Provenance is kept for internal code and third-party components (attestation 3, 4e(vi); 1 element) |
| Vulnerability checks and disclosure | Vulnerabilities are checked for before release and on an ongoing basis, addressed, and covered by a disclosure program (attestation 4, 4e(iv); 4 elements) |

## Official resources
| Resource | Link |
|---|---|
| Framework | https://www.cisa.gov/secure-software-attestation-form |
| OMB M-26-05 | https://www.whitehouse.gov/wp-content/uploads/2026/01/M-26-05-Adopting-a-Risk-based-Approach-to-Software-and-Hardware-Security.pdf |
| Publisher | https://www.cisa.gov/ |

## Package
| | |
|---|---|
| npm | `@zerobias-org/framework-cisa-ssdaf-v1` |
| Package code | `cisa.ssdaf.v1.framework` |
| Files | `index.yml` (framework metadata), `elements/` (16 `.yml` files, 3 with a `-background.md`, 1 marked deprecated) |
