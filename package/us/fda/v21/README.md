# Food & Drug Administration (FDA)

Framework package for **Food & Drug Administration (FDA)** in the ZeroBias catalog. The regulation behind this package is 21 CFR Part 11, the US Food and Drug Administration (FDA) rule on electronic records and electronic signatures.

## Catalog notes
- 91 of the 138 elements are not FDA requirements. They are subcategories of the NIST AI Risk Management Framework (Govern, Map, Measure, Manage).
- The 47 Part 11 elements carry only a section number and no text.
- The URL in index.yml opens the 2012 edition of the Code of Federal Regulations. The current text is on the eCFR.

## What it covers
| Part | What it is |
|---|---|
| Part 11: general provisions | 11.2 implementation and 11.3 definitions (numbers only; 5 elements) |
| Part 11: electronic records | 11.10 to 11.70: closed and open systems, signature manifestations, signature and record linking (numbers only; 22 elements) |
| Part 11: electronic signatures | 11.100 to 11.300: general requirements, components and controls, identification codes and passwords (numbers only; 20 elements) |
| NIST AI RMF: Govern | Subcategories of the Govern function (25 elements) |
| NIST AI RMF: Map | Subcategories of the Map function (23 elements) |
| NIST AI RMF: Measure | Subcategories of the Measure function (26 elements) |
| NIST AI RMF: Manage | Subcategories of the Manage function (17 elements) |

## Official resources
| Resource | Link |
|---|---|
| Framework | https://www.gpo.gov/fdsys/pkg/CFR-2012-title21-vol1/pdf/CFR-2012-title21-vol1-part11.pdf |
| 21 CFR Part 11 (eCFR) | https://www.ecfr.gov/current/title-21/chapter-I/subchapter-A/part-11 |
| Publisher | https://www.fda.gov/ |

## Package
| | |
|---|---|
| npm | `@zerobias-org/framework-us-fda-v21` |
| Package code | `us.fda.v21.framework` |
| Files | `index.yml` (framework metadata), `elements/` (138 `.yml` files, 22 with a `-background.md`) |
