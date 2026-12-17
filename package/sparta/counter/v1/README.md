# Space Attack Research & Tactic Analysis (SPARTA) Countermeasures

Framework package for **Space Attack Research & Tactic Analysis (SPARTA) Countermeasures** in the ZeroBias catalog. SPARTA (Space Attack Research & Tactic Analysis) is The Aerospace Corporation's catalog of tactics and techniques used against spacecraft. This package holds its countermeasures, not the tactics or techniques.

## Catalog notes
- SPARTA now lists 90 countermeasures. This package has 54 of them plus `CM001`, an identifier that is not on the SPARTA site.
- `CM001` and `CM0076` have no name or text.

## What it covers
| Part | What it is |
|---|---|
| Countermeasure | One protection for a space system, named by its SPARTA ID (CM0001 to CM0090), such as COMSEC, secure boot, on-board intrusion detection or segmentation (55 elements) |

## Official resources
| Resource | Link |
|---|---|
| Framework | https://sparta.aerospace.org/countermeasures/SPARTA |
| Publisher | https://sparta.aerospace.org/ |

## Package
| | |
|---|---|
| npm | `@zerobias-org/framework-sparta-counter-v1` |
| Package code | `sparta.counter.v1.framework` |
| Files | `index.yml` (framework metadata), `elements/` (55 `.yml` files, 37 with a `-background.md`) |
