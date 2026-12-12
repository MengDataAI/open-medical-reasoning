<!-- Risk & Liability: Automated neuro-symbolic symbolization provided "AS IS" FOR USE AT YOUR OWN RISK without warranty; may contain symbolization errors or omissions. Not medical, legal, financial, or professional advice — verify against the authoritative primary source with a qualified professional. | SPDX-FileCopyrightText: YPipe KnowledgeModules Contributors and Attributed Source Authors | SPDX-License-Identifier: CC-BY-4.0 | License Details: ./LICENSE, ./NOTICE, ./LICENSES/CC-BY-4.0.txt -->

# Open Medical Reasoning — Deterministic Neuro-Symbolic AI KnowledgeModules

[![Download YPipe AI for macOS, Windows, and Linux](https://img.shields.io/badge/Download_YPipe-macOS_%C2%B7_Win_%C2%B7_Linux-0F62FE?style=for-the-badge&logo=rocket&logoColor=white)](https://ypipe.com/download) [![Explore Open Medical Reasoning on ypipe.com](https://img.shields.io/badge/YPipe_Reasoning_Hub-Browse_Studies-1F2937?style=for-the-badge&logo=bookstack&logoColor=white)](https://ypipe.com/reasoning/) [![Connect AI Agents via YPipe MCP Server](https://img.shields.io/badge/MCP_Server-ypipe.com%2Fmcp-0D9488?style=for-the-badge&logo=plug&logoColor=white)](https://ypipe.com/mcp/) [![Read Frey arXiv:2612.11826 Paper](https://img.shields.io/badge/arXiv-2612.11826-B31B1B?style=for-the-badge&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.11826)

Declarative, machine-verifiable **deterministic neuro-symbolic AI** clinical KnowledgeModules (`.knowledgemodule.ypipe`, `.rules.ypipe`, `.triples.ypipe`) pairing local **0.8B–32B** models with deterministic symbolic rules, half-open clinical ranges, exact scoring formulas, and RDF/SKOS ontologies in **[YPipe — The Sovereign AI Platform](https://ypipe.com)**.

> **Research & Educational Use Only:** AI-generated neuro-symbolic symbolizations provided **"AS IS"** without warranty — **not medical advice**. Always verify against the primary publication ([full Risk & Liability Notice](#risk--ai-generated-content-notice)).

![YPipe Local Deterministic Neuro-Symbolic Medical Reasoning Demo](./assets/ypipe-demo.gif)

## Standard Chat LLM vs. Local YPipe Neuro-Symbolic Execution

| Dimension | Standard Chat / Cloud LLM | Local YPipe Neuro-Symbolic Execution |
| --- | --- | --- |
| **Threshold & Formula Accuracy** | Probabilistic token sampling; prone to silent cutoff drift and arithmetic errors | Deterministic symbolic rules, half-open `[min, max)` lab intervals, and exact algebraic formulas (see [Frey, arXiv:2612.11826](https://arxiv.org/abs/2612.11826)) |
| **Evidence Provenance** | Unverifiable prose summaries or paraphrased citations | Prioritized rules with verbatim source quotes linked directly to the primary `PMID` / `DOI` |
| **Patient Data Privacy** | Sensitive clinical text sent to external cloud APIs | **100% local & offline** on CPU/NPU (`0.8B–32B` models) — zero egress for **GDPR** & **EU AI Act** compliance |

## Quickstart: Run a Study Locally in 3 Steps

1. **Install YPipe AI (Free):** Download and install **[YPipe](https://ypipe.com/download)** locally (macOS, Windows, or Linux).
2. **Open any study with 1 click:** Pick a module below and click **Run Locally in YPipe** — the KnowledgeModule pre-loads directly in your local YPipe app.
3. **Run & verify offline:** Execute clinical prompts on local hardware with deterministic rule firing and full verbatim provenance traces.

### Connect Claude, ChatGPT, Cursor & AI Coding Agents via MCP

Stop AI assistants from guessing clinical thresholds in prose — connect them to the **[YPipe Neuro-Symbolic MCP Server](https://ypipe.com/mcp/)** (pre-configured in [`.mcp.json`](./.mcp.json), [`AGENTS.md`](./AGENTS.md), and [`SKILL.md`](./SKILL.md)):

- **Zero-Install Discovery (`https://ypipe.com/mcp`):** List all published studies or inspect exact parameters, units, `[min, max)` ranges, and DOI/PMID citations via `ypipe_inspect_module` (`knowledgemodule: "<slug>"`).
- **100% Local Deterministic Execution (`http://127.0.0.1:12000/mcp`):** Once YPipe is running locally, update your `"ypipe"` MCP server URL in-place to `http://127.0.0.1:12000/mcp` to unlock deterministic `ypipe_evaluate` verdicts with automatic ONNX symbol/unit extraction and zero cloud patient-data egress.

<!-- MODULES-TABLE:START -->
## Modules (3)

| Study | Areas & Keywords | License | Links |
| --- | --- | --- | --- |
| **[Hyperparathyroidism: Diagnosis and Surgical Treatment (Wang & Yu, 2026)](hyperparathyroidism-diagnosis-surgical-treatment-wang-2026-7bac5e07c4/README.md)**<br>[`hyperparathyroidism-diagnosis-surgical-treatment-wang-2026-7bac5e07c4`](hyperparathyroidism-diagnosis-surgical-treatment-wang-2026-7bac5e07c4/) | `endocrinology/hyperparathyroidism`, `surgery/endocrine-surgery`, `nephrology/mineral-metabolism`<details><summary>12 keywords</summary><code>hyperparathyroidism</code>, <code>primary hyperparathyroidism</code>, <code>normocalcemic primary hyperparathyroidism</code>, <code>secondary hyperparathyroidism</code>, <code>tertiary hyperparathyroidism</code>, <code>parathyroidectomy</code>, <code>minimally invasive parathyroidectomy</code>, <code>bilateral neck exploration</code>, <code>intraoperative PTH monitoring</code>, <code>fluorocholine PET/CT</code>, <code>hungry bone syndrome</code>, <code>familial hypocalciuric hypercalcemia</code></details> | `CC-BY-4.0` | **[Run&nbsp;Locally](https://ypipe.com/reasoning/?knowledgemodule=https://github.com/neurosymbolic-ai/open-medical-reasoning/blob/main/hyperparathyroidism-diagnosis-surgical-treatment-wang-2026-7bac5e07c4/hyperparathyroidism-diagnosis-surgical-treatment-wang-2026-7bac5e07c4.knowledgemodule.ypipe)**<br>**[Study&nbsp;Page](https://ypipe.com/reasoning/open-medical-reasoning/hyperparathyroidism-diagnosis-surgical-treatment-wang-2026-7bac5e07c4/)**<br>[Overview](hyperparathyroidism-diagnosis-surgical-treatment-wang-2026-7bac5e07c4/README.md)<br>[Details](hyperparathyroidism-diagnosis-surgical-treatment-wang-2026-7bac5e07c4/structureddetails.md)<br>[NOTICE](hyperparathyroidism-diagnosis-surgical-treatment-wang-2026-7bac5e07c4/NOTICE)<br>[DOI](https://doi.org/10.3389/fendo.2026.1809252)<br>[Source](https://pmc.ncbi.nlm.nih.gov/articles/PMC13350269/) |
| **[Epidemiology, Pathophysiology, and Genetics of Primary Hyperparathyroidism (ASBMR 2022)](primary-hyperparathyroidism-epidemiology-pathophysiology-genetics-d11982f907/README.md)**<br>[`primary-hyperparathyroidism-epidemiology-pathophysiology-genetics-d11982f907`](primary-hyperparathyroidism-epidemiology-pathophysiology-genetics-d11982f907/) | `endocrinology/hyperparathyroidism`, `nephrology/mineral-metabolism`, `genetics/endocrine-neoplasia`, `epidemiology/endocrine-disorders`<details><summary>12 keywords</summary><code>primary hyperparathyroidism</code>, <code>hypercalcemia</code>, <code>parathyroid hormone</code>, <code>calcium-sensing receptor</code>, <code>familial hypocalciuric hypercalcemia</code>, <code>multiple endocrine neoplasia</code>, <code>hyperparathyroidism-jaw tumor syndrome</code>, <code>neonatal severe hyperparathyroidism</code>, <code>familial isolated primary hyperparathyroidism</code>, <code>parathyroidectomy</code>, <code>genetic testing</code>, <code>parathyroid carcinoma</code></details> | `CC-BY-4.0` | **[Run&nbsp;Locally](https://ypipe.com/reasoning/?knowledgemodule=https://github.com/neurosymbolic-ai/open-medical-reasoning/blob/main/primary-hyperparathyroidism-epidemiology-pathophysiology-genetics-d11982f907/primary-hyperparathyroidism-epidemiology-pathophysiology-genetics-d11982f907.knowledgemodule.ypipe)**<br>**[Study&nbsp;Page](https://ypipe.com/reasoning/open-medical-reasoning/primary-hyperparathyroidism-epidemiology-pathophysiology-genetics-d11982f907/)**<br>[Overview](primary-hyperparathyroidism-epidemiology-pathophysiology-genetics-d11982f907/README.md)<br>[Details](primary-hyperparathyroidism-epidemiology-pathophysiology-genetics-d11982f907/structureddetails.md)<br>[NOTICE](primary-hyperparathyroidism-epidemiology-pathophysiology-genetics-d11982f907/NOTICE)<br>[DOI](https://doi.org/10.1002/jbmr.4665)<br>[Source](https://pubmed.ncbi.nlm.nih.gov/36245271/) |
| **[WHO ATC Clinical Drug-Drug Interaction Safety Engine](who-atc-clinical-drug-interaction-safety/README.md)**<br>[`who-atc-clinical-drug-interaction-safety`](who-atc-clinical-drug-interaction-safety/) | `pharmacology/drug-interactions` | `CC-BY-4.0` | **[Run&nbsp;Locally](https://ypipe.com/reasoning/?knowledgemodule=https://github.com/neurosymbolic-ai/open-medical-reasoning/blob/main/who-atc-clinical-drug-interaction-safety/who-atc-clinical-drug-interaction-safety.knowledgemodule.ypipe)**<br>**[Study&nbsp;Page](https://ypipe.com/reasoning/open-medical-reasoning/who-atc-clinical-drug-interaction-safety/)**<br>[Overview](who-atc-clinical-drug-interaction-safety/README.md)<br>[Details](who-atc-clinical-drug-interaction-safety/structureddetails.md)<br>[NOTICE](who-atc-clinical-drug-interaction-safety/NOTICE)<br>[Source](https://www.whocc.no/atc_ddd_index/) |
<!-- MODULES-TABLE:END -->

## Risk & AI-Generated Content Notice

> [!CAUTION]
> **USE AT YOUR OWN RISK — AUTOMATED NEURO-SYMBOLIC SYMBOLIZATION & NO MEDICAL, LEGAL, FINANCIAL, OR PROFESSIONAL ADVICE**
>
> Every KnowledgeModule in this repository is an automated and/or editor-assisted neuro-symbolic symbolization of published guidelines, studies, regulations, policies, or technical specifications and is provided **"AS IS" AND "AS AVAILABLE" WITHOUT WARRANTY OF ANY KIND**, express or implied. Automated extraction, formula translation, ontology mapping, and rule compilation may contain errors, omissions, simplifications, or outdated thresholds.
>
> Nothing in this repository constitutes medical advice, clinical diagnosis, treatment recommendation, legal counsel, financial or tax advice, or certified engineering sign-off. **Never** rely on these modules for patient care, clinical decision-making, regulatory compliance, financial transactions, or safety-critical operations without independent verification against the authoritative primary source and review by a qualified professional. Use is **strictly at your own risk**.

> [!NOTE]
> **AI-Generated Content Notice:** All KnowledgeModules, symbolic rules, formulas, ontology triples, summaries, and documentation in this repository are **AI-generated** via automated symbolization of published medical studies and clinical guidelines. Always verify outputs against the authoritative primary publication.

## Motivation

We believe that publishing structured, machine-verifiable **symbolized medical knowledge** derived from clinical studies and guidelines can meaningfully advance medical research — turning static prose into inspectable rules, formulas, and ontologies that researchers can test, compare, and build upon. We believe **open source** is the right solution here: medical knowledge representations must be transparent, auditable, community-reviewable, and freely reproducible rather than locked inside opaque proprietary black boxes.

## Repository Directory Structure

Each top-level `<slug>/` directory is a **self-contained, independently deployable KnowledgeModule** discovered directly by directory layout:

- `<slug>/<slug>.knowledgemodule.ypipe` — Primary manifest (`areas`, `keywords`, `diagnoses`, `parameters`, `outputs`, `sub_intents`, deterministic `formula` expressions, `applicability`, `governance`, `citation`, and `suggestions`).
- `<slug>/<slug>.rules.ypipe` — Deterministic symbolic decision rules with priority tiers and verbatim source evidence quotes.
- `<slug>/<slug>.triples.ypipe` — Deduplicated RDF/SKOS ontology entities, external terminology codes, domain `taxonomies`, and `CoreRelation`-grounded relational triples.
- `<slug>/<slug>.provenance.ypipe` — Machine-readable citation, licensing, and acquisition source provenance.
- `<slug>/README.md` — Human-readable documentation, 1-click launch links, ready-to-run prompts, parameter/rule tables, and risk disclaimers.
- `<slug>/structureddetails.md` — Structured human-readable index tables covering identifiers (PMID/DOI), classification areas, keywords, target diagnoses/conditions, thresholds, and direct links to `./<slug>.rules.ypipe`.
- `<slug>/LICENSE` & `<slug>/NOTICE` — Full verbatim module license text, copyright notice, attribution, modifications statement, and risk disclaimer.

## REUSE-Compliant Multi-License & Standalone Module Governance

This repository follows a **REUSE 3.x compliant umbrella + standalone per-module SPDX multi-license layout** (see [`LICENSE`](./LICENSE), [`NOTICE`](./NOTICE), and [`LICENSES/`](./LICENSES/)):

- Supported module licenses include `CC-BY-4.0`, `CC-BY-SA-4.0`, `CC0-1.0`, `Apache-2.0`, `MIT`, `BSD-3-Clause`, `OGL-UK-3.0`, `LicenseRef-Public-Domain-Statute`, custom `LicenseRef-*` grants, and any other license declared in `<slug>/LICENSE`.
- Every `<slug>/` folder can be copied, cited, or loaded into **[YPipe](https://ypipe.com)** standalone without external dependencies.
- Full SPDX and `LicenseRef-*` license texts are maintained in [`LICENSES/`](./LICENSES/).
- Original full-text PDFs, figures, personal author contact details, and private verification test suites (`<slug>.tests.ypipe`) are stored strictly in the isolated private sources repository and **never** placed in this public repository.

## Author Corrections & Takedown Requests

If you are an author, society, or rights holder and would like to review, correct, update attribution, attach a custom license grant, or request removal of a KnowledgeModule, please open an issue or contact the repository maintainer.
