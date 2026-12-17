# OWASP Top 10 for LLM Applications

Framework package for **OWASP Top 10 for LLM Applications** in the ZeroBias catalog. The OWASP Top 10 for LLM Applications lists the most critical security risks in applications built on large language models (LLMs).

## Catalog notes
- The package is labelled 2025, but its ten entries are not the 2025 list. They are an earlier list, with entries such as Insecure Plugin Design, Overreliance and Model Theft.
- The 2025 list has different entries and numbering, for example LLM02 Sensitive Information Disclosure, LLM07 System Prompt Leakage and LLM10 Unbounded Consumption.

## What it covers
| Part | What it is |
|---|---|
| LLM01 to LLM05 | Prompt injection, insecure output handling, training data poisoning, model denial of service, supply chain vulnerabilities (5 elements) |
| LLM06 to LLM10 | Sensitive information disclosure, insecure plugin design, excessive agency, overreliance, model theft (5 elements) |

## Official resources
| Resource | Link |
|---|---|
| Framework | https://owasp.org/www-project-top-10-for-large-language-model-applications/ |
| 2025 list | https://genai.owasp.org/llm-top-10/ |
| Publisher | https://owasp.org/ |

## Package
| | |
|---|---|
| npm | `@zerobias-org/framework-owasp-llmtop10-v2025` |
| Package code | `owasp.llmtop10.v2025.framework` |
| Files | `index.yml` (framework metadata), `elements/` (10 `.yml` files, each with a `-background.md`) |
