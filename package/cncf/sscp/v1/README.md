# CNCF Security Software Supply Chain Best Practices

Framework package for **CNCF Security Software Supply Chain Best Practices** in the ZeroBias catalog. A Cloud Native Computing Foundation (CNCF) TAG Security paper with recommended practices for securing the software supply chain, from source code to deployment. This package follows version 1 of the paper.

## Catalog notes
- CNCF TAG Security has since published version 2 of the paper, described as an update to the original. This package does not cover version 2.

## What it covers
| Part | What it is |
|---|---|
| Section | The five stages of the paper: source code, materials, build pipelines, artefacts, deployments (5 elements) |
| Group | Themes within a stage, such as verification, automation, controlled environments and secure authentication (18 elements) |
| Control | A single recommended practice, such as requiring signed commits (60 elements) |

## Official resources
| Resource | Link |
|---|---|
| Framework | https://tag-security.cncf.io/community/working-groups/supply-chain-security/supply-chain-security-paper/ |
| Version 2 of the paper | https://tag-security.cncf.io/community/working-groups/supply-chain-security/supply-chain-security-paper-v2/ |
| Publisher | https://www.cncf.io/ |

## Package
| | |
|---|---|
| npm | `@zerobias-org/framework-cncf-sscp-v1` |
| Package code | `cncf.sscp.v1.framework` |
| Files | `index.yml` (framework metadata), `elements/` (83 `.yml` files, 24 with a `-background.md`) |
