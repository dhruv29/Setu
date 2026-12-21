# Setu

**AI risk crosswalk.** Setu (सेतु) is Sanskrit for "bridge".


An interactive crosswalk of the [MIT AI Risk Repository](https://airisk.mit.edu/) to the frameworks that govern AI: the EU AI Act, NIST AI RMF, NIST AI 600-1, ISO/IEC 42001, the OWASP LLM (2026), Agentic and ML Top 10s, OWASP AI Exchange, MITRE ATLAS and the CSA MAESTRO agentic threat-modelling layers.

**Live site:** https://dhruv29.github.io/Setu/

## What's in it

| View | What it does |
|---|---|
| **Explore** | A flow diagram from 24 risk areas through 13 control families to ten frameworks. Select any node to light up its path and read a plain-language summary |
| **Matrix** | A coverage heatmap of risk areas against frameworks or control families. Select a cell to see the exact clauses or controls behind it |
| **Crosswalk** | Pick a clause in one framework and see its counterparts in the others, linked through the controls that answer both |
| **Gaps** | Clauses resting on a single control, and risk areas with few published mitigations for deployers |
| **Risk summaries** | One printable page per risk area: definition, causal profile, governance response, clauses, controls and mitigations |
| **Controls and mitigations** | 93 controls with their framework references, and 2,206 MIT mitigations to search and filter |

## In numbers

- 1,511 coded risks in MIT's AI Risk Database V4 (3 December 2025), across 7 domains and 24 subdomains
- 2,206 MIT mitigations, 723 of them for organisations deploying AI
- 93 technical controls, 10 frameworks

## Read it with care

- The risk-to-control mappings, control text and framework references come from [airiskrepo.com](https://airiskrepo.com/), which generated them with an AI model. They are a starting point: verify against the official standards.
- The AI governance layer (risk statements, controls, gates, owner roles, EU AI Act and ISO pointers) is an editorial mapping written for use in an AI governance platform such as ServiceNow AI Control Tower. It is not legal advice.
- MIT updates its repository; counts move with it.

## Sources

Every number and link comes from a published source. Nothing is estimated.

| Source | Version used | What it provides | Produced by |
|---|---|---|---|
| [MIT AI Risk Repository](https://airisk.mit.edu/risks) | Domain taxonomy v3; AI Risk Database V4 (3 December 2025) | 7 domains, 24 subdomains and their definitions; 1,511 coded risks; causal patterns (entity, intent, timing) | MIT FutureTech ([Slattery et al., arXiv:2408.12622](https://arxiv.org/abs/2408.12622)) |
| [MIT AI Risk Mitigation Repository](https://airisk.mit.edu/ai-risk-mitigations) | 2026 release: 2,206 mitigations from 47 documents | Mitigations per subdomain, implementing actor, lifecycle stage, NIST AI RMF function, source document | MIT FutureTech; each row coded by human reviewers or an AI pipeline, as MIT records |
| [airiskrepo.com](https://airiskrepo.com/) ([source](https://github.com/Frohrer/ai-risk-repo)) | Controls catalog 14 December 2026; risk mappings 1 December 2026 | 93 technical controls in 13 families, which controls address each MIT risk, control references to the frameworks below, open-source tools | Independent open-source project; mappings and control text generated with an AI model |
| Official framework texts | EU AI Act (Regulation (EU) 2024/1689), NIST AI RMF 1.0, NIST AI 600-1, ISO/IEC 42001:2023 Annex A, OWASP LLM Top 10 (2026 edition), OWASP Agentic Top 10 (2026), OWASP ML Top 10 (2023), OWASP AI Exchange, MITRE ATLAS, CSA MAESTRO | Item names, linked to the official text | EU, NIST, ISO, OWASP Foundation, MITRE, Cloud Security Alliance |
| Editorial AI governance layer | 19 December 2026 | Per subdomain: risk statement, control, NIST trustworthiness characteristic, EU AI Act and ISO/IEC 42001 pointers, lifecycle gate, owner role, notes | Written for this site by a practitioner; not legal advice |

## How the views are derived

- **Risk counts and causal patterns:** MIT V4 risk categories and subcategories coded to each subdomain; additional-evidence rows and the 236 entries MIT excluded are not counted. The causal pattern is the most common entity, intent and timing, leaving out entries MIT did not code.
- **Framework links for a risk:** the controls that account for at least 5% of that subdomain's control mappings, and every framework item those controls reference. Filled chips on a risk page are from the editorial layer; outlined chips come through the controls.
- **Mitigation counts:** MIT's own subdomain and actor coding, unchanged.

## Repository layout

```
index.html         the site: one page, no build step, no dependencies
data.json          subdomains, controls and frameworks the site loads
mitigations.json   MIT mitigations the site loads
```

## Credits and licences

- MIT AI Risk Repository and AI Risk Mitigation Repository, MIT FutureTech: CC BY 4.0
- airiskrepo.com controls and mappings (github.com/Frohrer/ai-risk-repo): CC BY 4.0
- MITRE ATLAS names: Apache 2.0

Code: MIT License (`LICENSE`). Data: CC BY 4.0 with the attributions in [`LICENSE-DATA.md`](LICENSE-DATA.md).

A personal project by Dhruv Gupta, not affiliated with MIT, airiskrepo.com, ServiceNow or any employer. Corrections are welcome as issues: point to the source and the item.
