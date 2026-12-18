# EU Cyber Resilience Act

Framework package for **EU Cyber Resilience Act** in the ZeroBias catalog. The Cyber Resilience Act sets cybersecurity requirements for hardware and software products with digital elements sold in the European Union. This package holds selected articles; the annexes are in `eu.cra_annex.v1.framework`.

## Catalog notes
- index.yml points to the Commission's 2022 proposal, COM(2022) 454, and the elements use the proposal's article numbers. The adopted law is Regulation (EU) 2024/2847, in force since 2024-12-10, and it is numbered differently: manufacturers' obligations are Article 10 here and Article 13 in the adopted text.
- The number-only entries (5.1, 5.2, …) are retired duplicates of the "Article n" elements.

## What it covers
| Part | What it is |
|---|---|
| Definitions | Article 3, a pointer to the regulation (1 element) |
| Product requirements | Conditions for making a product available on the market (Article 5; 3 elements) |
| Manufacturers | Obligations and reporting duties (Articles 10 and 11; 17 elements) |
| Authorised representatives, importers, distributors | Duties along the supply chain (Articles 12 to 14; 23 elements) |
| Documentation and conformity | Technical documentation and conformity assessment (Articles 23 and 24; 8 elements) |
| Number-only entries | Deprecated duplicates, each superseded by the Article entry with the same number (52 elements) |

## Official resources
| Resource | Link |
|---|---|
| Framework | https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=celex:52022PC0454 |
| Adopted regulation (EU) 2024/2847 | https://eur-lex.europa.eu/eli/reg/2024/2847/oj |
| Publisher | https://eur-lex.europa.eu/ |

## Package
| | |
|---|---|
| npm | `@zerobias-org/framework-eu-cra-v1` |
| Package code | `eu.cra.v1.framework` |
| Files | `index.yml` (framework metadata), `elements/` (104 `.yml` files, 52 marked deprecated, 35 with a `-background.md`) |
