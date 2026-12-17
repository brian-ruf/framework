# ENISA NIS2 v1

Framework package for **ENISA NIS2 v1** in the ZeroBias catalog. Cybersecurity risk-management and reporting requirements under the NIS2 Directive, (EU) 2022/2555: the annex of the Commission regulation that details the measures for digital infrastructure and service providers, plus Articles 21 and 23 of the directive itself.

## Catalog notes
- The name says ENISA, but the source is a European Commission act: document C(2024) 7151, published as Implementing Regulation (EU) 2024/2690 of 17 October 2024.
- The URL in index.yml covers only the annex. The Article 21 and 23 elements come from Directive (EU) 2022/2555, and each also appears a second time by number only, with no text.

## What it covers
| Part | What it is |
|---|---|
| Security policy | Policy on the security of network and information systems, roles and responsibilities (Annex point 1; 18 elements) |
| Risk management | Risk framework, compliance monitoring, independent review (Annex point 2; 21 elements) |
| Incident handling | Monitoring, event reporting, classification, response and post-incident reviews (Annex point 3; 45 elements) |
| Business continuity and crisis management | Continuity and recovery plans, backups, crisis management (Annex point 4; 34 elements) |
| Supply chain security | Supplier policy and directory (Annex point 5; 25 elements) |
| Acquisition, development and maintenance | Secure acquisition and development, configuration, change, testing, patching, network security, vulnerabilities (Annex point 6; 73 elements) |
| Effectiveness assessment | Checking that the risk-management measures work (Annex point 7; 9 elements) |
| Cyber hygiene and training | Awareness raising and security training (Annex point 8; 14 elements) |
| Cryptography | Policy and procedures for cryptography (Annex point 9; 16 elements) |
| Human resources security | Responsibilities, background checks, joiners and leavers, disciplinary process (Annex point 10; 14 elements) |
| Access control | Access policy, rights, privileged accounts, identification and authentication (Annex point 11; 41 elements) |
| Asset management | Classification, handling, removable media, inventory, return of assets (Annex point 12; 22 elements) |
| Environmental and physical security | Supporting utilities, physical threats, perimeter and access (Annex point 13; 19 elements) |
| Directive Article 21 | Cybersecurity risk-management measures (15 elements) |
| Directive Article 23 | Reporting obligations (15 elements) |
| Number-only entries | The Article 21 and 23 provisions listed again by number, without text (30 elements) |

## Official resources
| Resource | Link |
|---|---|
| Framework | https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=intcom:C%282024%297151 |
| Published regulation (EU) 2024/2690 | https://eur-lex.europa.eu/eli/reg_impl/2024/2690/oj |
| NIS2 Directive (EU) 2022/2555 | https://eur-lex.europa.eu/eli/dir/2022/2555/oj |
| Publisher | https://eur-lex.europa.eu/ |

## Package
| | |
|---|---|
| npm | `@zerobias-org/framework-eu-enisa-v1` |
| Package code | `eu.enisa.v1.framework` |
| Files | `index.yml` (framework metadata), `elements/` (411 `.yml` files, 112 with a `-background.md`) |
