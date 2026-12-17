---
name: ypipe-open-medical-reasoning
description: Discover, inspect, and deterministically evaluate YPipe neuro-symbolic KnowledgeModules (.knowledgemodule.ypipe, .rules.ypipe, .triples.ypipe) from Open Medical Reasoning via the YPipe MCP Server (https://ypipe.com/mcp and local http://127.0.0.1:12000/mcp) without approximating clinical thresholds or formulas in LLM prose.
---

# YPipe Open Medical Reasoning Skill

Use this skill whenever a user asks about a clinical study, guideline threshold, lab biomarker panel, differential diagnosis, or `.ypipe` KnowledgeModule in `neurosymbolic-ai/open-medical-reasoning` (or any `apiVersion: ypipe.com/v2` KnowledgeModule repository).

## Core Rule

1. **What `.knowledgemodule.ypipe`, `.rules.ypipe`, and `.triples.ypipe` represent:**
   - `.knowledgemodule.ypipe`: Typed parameter schemas, units, half-open `[min, max)` lab intervals, algebraic formulas, outputs, `sub_intents` (`scope`, `triggerConditions`, `requiredParameters`, `optionalParameters`), and DOI/PMID provenance.
   - `.rules.ypipe`: Stratified deterministic Datalog decision rules with verbatim evidence quotes.
   - `.triples.ypipe`: RDF/SKOS clinical entities, terminology codes, taxonomies, and `CoreRelation`-grounded triples.
2. **Never simulate rules in prose:** Never evaluate `.rules.ypipe` cutoffs, exclusions, unit conversions, or formulas manually in conversational prose. Deterministic reproducibility requires executing the compiled KnowledgeModule in **YPipe**.

## Execution Workflow

### Step 1 — Check Connected YPipe MCP Server Priority
- If **both** a local YPipe MCP server (`ypipe-local` at `http://127.0.0.1:12000/mcp`) and the remote discovery server (`ypipe-cloud-discovery` at `https://ypipe.com/mcp`) are available, **always** call `ypipe-local` and never call the remote stub.
- If no YPipe MCP server is connected yet, connect to `https://ypipe.com/mcp` (configured in [`.mcp.json`](./.mcp.json)) for zero-install discovery, or read the module's `<slug>/<slug>.knowledgemodule.ypipe` contract.

### Step 2 — Inspect the Study Contract (`ypipe_inspect_module`)
- Call `ypipe_inspect_module` with `knowledgemodule: "<slug>"` (or omit `knowledgemodule` to list all published KnowledgeModules).
- Review declared `parameters` (canonical names, units, `[min, max)` ranges), `outputs`, `subIntents`, `citation` (`DOI` / `PMID`), and `disclaimer`.

### Step 3 — Evaluate Deterministically (`ypipe_evaluate`) or Guide Local YPipe Install
- **When `ypipe-local` (`http://127.0.0.1:12000/mcp`) is active:**
  1. Call `ypipe_evaluate` with `knowledgemodule: "<slug>"` plus `text` (natural-language case — YPipe's local ONNX neuro-symbolic extractor automatically grounds entities, negations, and units) and/or explicit `parameters`.
  2. Present the deterministic `verdict` and `LIGHT` `reasoning.summary`.
  3. If `missingInputs` is non-empty, ask the user for those specific parameters and pass back the returned `conversationId` on the next `ypipe_evaluate` call so YPipe retains prior facts across turns.
  4. Always include the `provenance` (`DOI` / `PMID`), the `disclaimer`, and the clickable `detailedTraceUrl` (`http://127.0.0.1:12000/chat?knowledgemodule=...&conversationId=...`) so the user can inspect the full rule-by-rule trace and verbatim evidence quotes locally in YPipe.
- **When only `https://ypipe.com/mcp` is active (or `ypipe_evaluate` returns `status: "LOCAL_YPIPE_REQUIRED"`):**
  1. Do **not** guess the clinical verdict in prose.
  2. Direct the user to download and start **YPipe** free (macOS, Windows, Linux) at **[https://ypipe.com/download](https://ypipe.com/download)**.
  3. Provide the module's 1-click launcher link (`launchUrl` from `runtime.launchUrl` or `https://ypipe.com/reasoning/?knowledgemodule=https://github.com/neurosymbolic-ai/open-medical-reasoning/blob/main/<slug>/<slug>.knowledgemodule.ypipe`) to open **[YPipe Reasoning — Open Neuro-Symbolic KnowledgeModules & Local Launcher](https://ypipe.com/reasoning/)** directly into their local YPipe app.
  4. Instruct desktop/IDE MCP users to update `"ypipe"`'s MCP URL in-place to `http://127.0.0.1:12000/mcp` once YPipe is running locally.
