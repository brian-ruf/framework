# NIST SP 800-53 Rev. 4

Framework package for **NIST SP 800-53 Rev. 4** in the ZeroBias catalog. NIST SP 800-53 Revision 4 is a catalog of security and privacy controls for US federal information systems and organizations.

## Catalog notes
- NIST withdrew Revision 4 on 2021-09-23. It is superseded by Revision 5 (package `nist.80053.rev5.framework`).

## What it covers
| Part | What it is |
|---|---|
| Control families | 18 security families (such as AC Access Control and SI System and Information Integrity) and 8 privacy families (AP, AR, DI, DM, IP, SE, TR, UL; 26 elements) |
| Controls | Individual controls, such as AC-1 (268 elements) |
| Enhancements | Additions that strengthen a control, such as AC-11(1) for AC-11 (606 elements) |
| Low baseline | `baselines/low.yml`: low-impact systems (115 elements) |
| Moderate baseline | `baselines/moderate.yml`: moderate-impact systems (159 elements) |
| High baseline | `baselines/high.yml`: high-impact systems (170 elements) |

## Official resources
| Resource | Link |
|---|---|
| Framework | https://csrc.nist.gov/pubs/sp/800/53/r4/upd3/final |
| SP 800-53 Revision 5 | https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final |
| Publisher | https://csrc.nist.gov/ |

## Package
| | |
|---|---|
| npm | `@zerobias-org/framework-nist-80053-rev4` |
| Package code | `nist.80053.rev4.framework` |
| Files | `index.yml` (framework metadata), `elements/` (900 `.yml` files, 427 with a `-background.md`, 725 with a `-guidance.md`), `baselines/` (3 files) |
