# NIST SP 800-53 Rev. 5 - Security and Privacy Controls for Information Systems and Organizations

Framework package for **NIST SP 800-53 Rev. 5 - Security and Privacy Controls for Information Systems and Organizations** in the ZeroBias catalog. NIST SP 800-53 Revision 5 is a catalog of security and privacy controls for information systems and organizations. This package follows patch release 5.1.1 and includes the baselines from SP 800-53B.

## Catalog notes
- NIST issued Release 5.2.0 on 2025-08-27. It adds SA-15(13), SA-24 and SI-2(7) and revises other controls. Those changes are not in this package.
- PM-30 (Supply Chain Risk Management Strategy) has no description.

## What it covers
| Part | What it is |
|---|---|
| Control families | 20 families, from AC Access Control to SR Supply Chain Risk Management (20 elements) |
| Controls | Individual controls, such as AC-1 (298 elements) |
| Control enhancements | Additions that strengthen a control, such as AC-11(1). One, CP-10(3), is a deprecated entry (710 elements) |
| Low baseline | `baselines/low.yml`: low-impact systems (149 elements) |
| Moderate baseline | `baselines/moderate.yml`: moderate-impact systems (287 elements) |
| High baseline | `baselines/high.yml`: high-impact systems (370 elements) |
| Privacy baseline | `baselines/privacy.yml`: controls for managing privacy risk (96 elements) |

## Official resources
| Resource | Link |
|---|---|
| Framework | https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final |
| SP 800-53B, control baselines | https://csrc.nist.gov/pubs/sp/800/53/b/upd1/final |
| Publisher | https://csrc.nist.gov/ |

## Package
| | |
|---|---|
| npm | `@zerobias-org/framework-nist-80053-rev5` |
| Package code | `nist.80053.rev5.framework` |
| Files | `index.yml` (framework metadata), `elements/` (1028 `.yml` files, 427 with a `-background.md`, 1007 with a `-guidance.md`, 1 marked deprecated), `baselines/` (4 files) |
