# US Centers for Medicare & Medicaid Services MARS-E Document Suite, Version 2.0

Framework package for **US Centers for Medicare & Medicaid Services MARS-E Document Suite, Version 2.0** in the ZeroBias catalog. MARS-E (Minimum Acceptable Risk Standards for Exchanges) is the Centers for Medicare & Medicaid Services (CMS) set of security and privacy controls for Affordable Care Act exchanges and the entities that administer them. This package follows version 2.0, from November 2015.

## Catalog notes
- CMS has replaced MARS-E. Its successor, ARC-AMPE (2025), states that it "supersedes and replaces MARS-E".
- The 352 MARS-E elements carry only a control number and no text.
- 18 elements are not MARS-E controls. They are CMMC Level 1 practices and the basic safeguarding clause for federal contractors.

## What it covers
| Part | What it is |
|---|---|
| Security controls | AC, AT, AU, CA, CM, CP, IA, IR, MA, MP, PE, PL, PS, RA, SA, SC and SI families (numbers only; 300 elements) |
| Program management controls | PM family (numbers only; 16 elements) |
| Privacy controls | AP, AR, DI, DM, IP, SE, TR and UL families (numbers only; 36 elements) |
| CMMC Level 1 entries | Basic safeguarding practices such as AC.L1-3.1.1, with text (18 elements) |

## Official resources
| Resource | Link |
|---|---|
| Framework | https://www.cms.gov/CCIIO/Resources/Regulations-and-Guidance/Downloads/3-MARS-E-v2-0-Catalog-of-Security-and-Privacy-Controls-11102015.pdf |
| ARC-AMPE Volume I | https://www.cms.gov/files/document/arc-ampe-vol-1-v102-508-5cr-04112025.pdf |
| Publisher | https://www.cms.gov/ |

## Package
| | |
|---|---|
| npm | `@zerobias-org/framework-us-mars_e-v2` |
| Package code | `us.mars_e.v2.framework` |
| Files | `index.yml` (framework metadata), `elements/` (370 `.yml` files, 2 with a `-background.md`) |
