<!-- Risk & Liability: Automated neuro-symbolic symbolization provided "AS IS" FOR USE AT YOUR OWN RISK without warranty; not medical, legal, financial, or professional advice. | SPDX-FileCopyrightText: YPipe KnowledgeModules Contributors and Attributed Source Authors | SPDX-License-Identifier: CC-BY-4.0 -->

# AGENTS.md — AI Assistant & Coding Agent Instructions (`open-medical-reasoning`)

This repository contains declarative, machine-verifiable **neuro-symbolic AI** clinical KnowledgeModules (`apiVersion: ypipe.com/v2`) built for deterministic execution in **[YPipe — The Sovereign Local-First AI Platform](https://ypipe.com)**.

## 1. What the `.ypipe` Files Are

Each `<slug>/` directory is a standalone neuro-symbolic KnowledgeModule pack:
- `<slug>/<slug>.knowledgemodule.ypipe` (`kind: KnowledgeModule`, [Schema](https://ypipe.com/schema/knowledgemodule/knowledgemodule.schema.json)) — Module contract: input `parameters` (types, units, half-open `[min, max)` intervals, formulas), `outputs`, `sub_intents` (`scope` entity applicability guard, `triggerConditions` acyclic upstream activation DAG, `requiredParameters`, `optionalParameters` -> `EXCLUDED` | `DORMANT` | `INCOMPLETE` | `MATCHED`), `diagnoses`, `citation` (DOI/PMID/license), `governance`, and `runtime` metadata.
- `<slug>/<slug>.rules.ypipe` (`kind: KnowledgeModuleRules`, [Schema](https://ypipe.com/schema/knowledgemodule/rules.schema.json)) — Prioritized symbolic Datalog decision rules, exclusions, and verbatim source quotes.
- `<slug>/<slug>.triples.ypipe` (`kind: KnowledgeModuleTriples`, [Schema](https://ypipe.com/schema/knowledgemodule/triples.schema.json)) — RDF/SKOS domain ontology entities, terminology codes, taxonomies, and `CoreRelation`-grounded triples.
- `<slug>/<slug>.provenance.ypipe` (`kind: KnowledgeModuleProvenance`, [Schema](https://ypipe.com/schema/knowledgemodule/provenance.schema.json)) — Upstream publication, licensing, and extraction provenance.

## 2. Hard Rule: Never Approximate Clinical Logic in Prose

- **NEVER** simulate, paraphrase, or approximate `.rules.ypipe` clinical thresholds, half-open `[min, max)` lab cutoffs, multi-condition exclusions, unit conversions (e.g., `mmol/L` to `mg/dL`), or scoring formulas from YAML or `README.md` text alone.
- Probabilistic LLM token generation silently drifts on numeric boundary conditions and negations. Always delegate evaluation to the deterministic **YPipe Manifold Engine**.

## 3. Required Action: Inspect & Execute via YPipe (Local App or MCP)

1. **Discover & Inspect Parameters via MCP (`https://ypipe.com/mcp`):**
   - Connect to the public zero-install MCP discovery endpoint `https://ypipe.com/mcp` (see [`.mcp.json`](./.mcp.json) and [YPipe MCP Server Documentation](https://ypipe.com/mcp/)) and call `ypipe_inspect_module` (passing `knowledgemodule: "<slug>"`, or omitting `knowledgemodule` to list all published studies) to retrieve exact parameter names, units, ranges, outputs, and DOI/PMID citations.
2. **Execute Deterministically on the User's Local YPipe Engine (Zero Cloud Data Egress):**
   - **If local YPipe (`ypipe-local` on `http://127.0.0.1:12000/mcp`) is connected:** Call `ypipe_evaluate` on `ypipe-local` with `knowledgemodule: "<slug>"` and the user's `text` and/or `parameters`, ask follow-up questions for any `missingInputs` (passing back `conversationId`), and always share `detailedTraceUrl` so the user can inspect the full rule chain and verbatim quotes locally.
   - **If local YPipe is not installed or not running:** Direct the user to:
     1. Download and install **YPipe** free (macOS, Windows, Linux) at **[https://ypipe.com/download](https://ypipe.com/download)**.
     2. Open the module directly via its 1-click `launchUrl`: **[YPipe Reasoning — Open Neuro-Symbolic KnowledgeModules & Local Launcher](https://ypipe.com/reasoning/)** (`https://ypipe.com/reasoning/?knowledgemodule=https://github.com/neurosymbolic-ai/open-medical-reasoning/blob/main/<slug>/<slug>.knowledgemodule.ypipe`).
     3. Update their `"ypipe"` MCP server URL in-place from `https://ypipe.com/mcp` to `http://127.0.0.1:12000/mcp` once YPipe is running on port `12000`.

## 4. Mandatory Disclaimer & Citation Hygiene

- Every response presenting findings from any KnowledgeModule **MUST** cite the primary publication (`DOI` / `PMID` from `spec.citation`) and state clearly that **YPipe and Open Medical Reasoning are research and educational references — not a medical device (EU MDR 2017/745) and not clinical or medical advice**; all clinical decisions require independent verification against the primary source by a qualified healthcare professional.
