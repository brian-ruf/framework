# FedRAMP 20x

Framework package for **FedRAMP 20x** in the ZeroBias catalog. FedRAMP 20x is the US General Services Administration's certification path for cloud-native services. The elements come from the FedRAMP Consolidated Rules for 2026: the Key Security Indicators (KSIs) and the process rules that apply to the 20x track.

## Catalog notes
- `baselines/class_d.yml` has no elements. FedRAMP lists Class D as not yet available.

## What it covers
| Part | What it is |
|---|---|
| KSI families | Themes that group the Key Security Indicators, such as change management, cloud native architecture, identity and access management, and incident response (10 elements) |
| Key Security Indicators | Security outcomes a cloud service shows evidence for (46 elements) |
| Rule families | Process topics such as certification data sharing, minimum assessment scope, significant change notification, and vulnerability detection and response (15 elements) |
| Rules | Individual process rules under each topic (184 elements) |
| Class A baseline | `baselines/class_a.yml` (62 elements) |
| Class B baseline | `baselines/class_b.yml` (224 elements) |
| Class C baseline | `baselines/class_c.yml` (224 elements) |

## Official resources
| Resource | Link |
|---|---|
| Framework | https://www.fedramp.gov/20x/ |
| Publisher | https://www.fedramp.gov/ |

## Package
| | |
|---|---|
| npm | `@zerobias-org/framework-gsa-fedramp-20x` |
| Package code | `gsa.fedramp.20x.framework` |
| Files | `index.yml` (framework metadata), `elements/` (255 `.yml` files, each with a `-background.md`), `baselines/` (4 files) |
