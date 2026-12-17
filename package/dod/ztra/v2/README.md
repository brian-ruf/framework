# DOD Zero Trust Reference Architecture (ZTRA)

Framework package for **DOD Zero Trust Reference Architecture (ZTRA)** in the ZeroBias catalog. The Zero Trust Reference Architecture describes the capabilities the US Department of Defense uses to move from perimeter-based security to zero trust. Version 2.0, dated July 2022. The elements are the capabilities it defines.

## What it covers
| Part | What it is |
|---|---|
| Authentication | Continuous and multifactor authentication, behavioral biometrics (3 elements) |
| Authorization, devices and privileged access | Conditional and just-in-time authorization, device hygiene and inventory, privileged access management (7 elements) |
| Infrastructure and segmentation | Zero trust enabling infrastructure, macro- and micro-segmentation, workload definition (4 elements) |
| Software supply chain | Securing the software supply chain (1 element) |
| Data | Encryption, data rights management, loss prevention, discovery, classification and tagging (8 elements) |
| Visibility and analytics | SIEM, continuous monitoring, entity and activity auditing (3 elements) |
| Governance | Data governance and the Risk Management Framework (2 elements) |

## Official resources
| Resource | Link |
|---|---|
| Framework | https://dodcio.defense.gov/Portals/0/Documents/Library/(U)ZT_RA_v2.0(U)_Sep22.pdf |
| Publisher | https://dodcio.defense.gov/ |

## Package
| | |
|---|---|
| npm | `@zerobias-org/framework-dod-ztra-v2` |
| Package code | `dod.ztra.v2.framework` |
| Files | `index.yml` (framework metadata), `elements/` (28 `.yml` files, 13 with a `-background.md`) |
