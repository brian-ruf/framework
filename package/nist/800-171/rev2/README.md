# SP 800-171 - Protecting CUI in Nonfederal Systems and Organizations

Framework package for **SP 800-171 - Protecting CUI in Nonfederal Systems and Organizations** in the ZeroBias catalog. NIST SP 800-171 Revision 2 sets security requirements for protecting Controlled Unclassified Information (CUI) in nonfederal systems and organizations, such as those of US federal contractors.

## Catalog notes
- NIST withdrew Revision 2 on 2024-05-14. It is superseded by SP 800-171 Revision 3 (package `nist.800-171.rev3.framework`).
- PL-8 is listed twice among the active NFO controls (`nfo_-_pl-8` and `nfo_pl-8`).

## What it covers
| Part | What it is |
|---|---|
| Access control | Family 3.1, with its requirements (23 elements) |
| Awareness and training | Family 3.2, with its requirements (4 elements) |
| Audit and accountability | Family 3.3, with its requirements (10 elements) |
| Configuration management | Family 3.4, with its requirements (10 elements) |
| Identification and authentication | Family 3.5, with its requirements (12 elements) |
| Incident response | Family 3.6, with its requirements (4 elements) |
| Maintenance | Family 3.7, with its requirements (7 elements) |
| Media protection | Family 3.8, with its requirements (10 elements) |
| Personnel security | Family 3.9, with its requirements (3 elements) |
| Physical protection | Family 3.10, with its requirements (7 elements) |
| Risk assessment | Family 3.11, with its requirements (4 elements) |
| Security assessment | Family 3.12, with its requirements (5 elements) |
| System and communications protection | Family 3.13, with its requirements (17 elements) |
| System and information integrity | Family 3.14, with its requirements (8 elements) |
| NFO controls | Controls that Appendix E expects nonfederal organizations to satisfy routinely (62 elements) |
| Deprecated NFO duplicates | Older copies kept only so the catalog removes them (61 elements) |

## Official resources
| Resource | Link |
|---|---|
| Framework | https://csrc.nist.gov/publications/detail/sp/800-171/rev-2/final |
| SP 800-171 Revision 3 | https://csrc.nist.gov/pubs/sp/800/171/r3/final |
| Publisher | https://csrc.nist.gov/ |

## Package
| | |
|---|---|
| npm | `@zerobias-org/framework-nist-800-171-rev2` |
| Package code | `nist.800-171.rev2.framework` |
| Files | `index.yml` (framework metadata), `elements/` (247 `.yml` files, 53 with a `-background.md`, 61 marked deprecated) |
