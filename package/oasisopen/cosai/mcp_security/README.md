# CoSAI MCP Security

Framework package for **CoSAI MCP Security** in the ZeroBias catalog. This framework comes from a white paper by the Coalition for Secure AI (CoSAI), an OASIS Open project. It describes security threats to systems that use the Model Context Protocol (MCP) and the controls that reduce them.

## Catalog notes
- The URL in index.yml returns 404. The paper moved to the `whitepapers/` folder of the same repository.
- CoSAI updated the paper to version 2.0 on 2026-08-12. It now has a twelfth control section, 3.2.12 (MCP Protocol Version Transition), and security assurance profiles. This package has 11 controls and no profiles.

## What it covers
| Part | What it is |
|---|---|
| Threat groups | Threats that are specific to MCP, threats that MCP changes, and conventional threats (3 elements) |
| Threats | MCP-T1 to MCP-T12, such as improper authentication, missing access control and supply chain failures (12 elements) |
| Controls | Sections 3.2.1 to 3.2.11, such as agent identity, sandboxing and isolation, human-in-the-loop and logging (11 elements) |

## Official resources
| Resource | Link |
|---|---|
| Framework | https://github.com/cosai-oasis/ws4-secure-design-agentic-systems/blob/main/model-context-protocol-security.md |
| Current paper | https://github.com/cosai-oasis/ws4-secure-design-agentic-systems/blob/main/whitepapers/model-context-protocol-security.md |
| Publisher | https://www.coalitionforsecureai.org/ |

## Package
| | |
|---|---|
| npm | `@zerobias-org/framework-oasisopen-cosai-mcp_security` |
| Package code | `oasisopen.cosai.mcp_security.framework` |
| Files | `index.yml` (framework metadata), `elements/` (26 `.yml` files, 24 with a `-background.md`) |
