<!-- Risk & Liability: Automated neuro-symbolic symbolization provided "AS IS" FOR USE AT YOUR OWN RISK without warranty; not medical, legal, financial, or professional advice. | KnowledgeModuleID: 3f2a1d84-7c4e-4b9a-8e52-91c3a6d4b201 | SPDX-FileCopyrightText: WHO Collaborating Centre for Drug Statistics Methodology / ONC / EPha / ANSM & YPipe KnowledgeModules Contributors | SPDX-License-Identifier: CC-BY-4.0 | License Details: ./LICENSE, ./NOTICE -->

# WHO ATC Clinical Drug-Drug Interaction Safety Engine — Neuro-Symbolic AI KnowledgeModule for YPipe

[![Run WHO ATC Clinical DDI Safety locally in YPipe](https://img.shields.io/badge/Run_Locally_in_YPipe-Launch_KnowledgeModule-0F62FE?style=for-the-badge&logo=rocket&logoColor=white)](https://ypipe.com/reasoning/?knowledgemodule=https://github.com/neurosymbolic-ai/open-medical-reasoning/blob/main/who-atc-clinical-drug-interaction-safety/who-atc-clinical-drug-interaction-safety.knowledgemodule.ypipe) [![Explore Open Medical Reasoning on ypipe.com](https://img.shields.io/badge/YPipe_Reasoning_Hub-Browse_Studies-1F2937?style=for-the-badge&logo=bookstack&logoColor=white)](https://ypipe.com/reasoning/)

This directory contains the standalone, machine-verifiable **deterministic neuro-symbolic AI** pharmacology KnowledgeModule (`who-atc-clinical-drug-interaction-safety.knowledgemodule.ypipe`) covering all **7,536 WHO Anatomical Therapeutic Chemical (ATC) codes (Levels 1–5)** alongside multi-source contraindication matrices (**ONC/NLM High-Priority PDDI**, **EPha Level 1**, and **French ANSM CI/AD**), packaged for offline execution in **[YPipe](https://ypipe.com)** — **The Sovereign Local-First AI Platform**.

> [!CAUTION]
> **USE AT YOUR OWN RISK — AUTOMATED NEURO-SYMBOLIC SYMBOLIZATION & NO MEDICAL, LEGAL, FINANCIAL, OR PROFESSIONAL ADVICE**
>
> This KnowledgeModule is an automated and/or editor-assisted neuro-symbolic symbolization of published pharmacological classifications and interaction registries provided **"AS IS" AND "AS AVAILABLE" WITHOUT WARRANTY OF ANY KIND**, express or implied. Never rely on these files for patient care or clinical prescribing decisions without independent verification against authoritative clinical sources and a licensed pharmacist or physician.

> [!NOTE]
> **AI-Generated Content Notice:** The symbolic rules, ontology mappings, decompositions, summaries, and documentation in this directory were created with AI-assisted symbolization of published pharmacological registries. Always verify outputs against the authoritative primary sources.

**KnowledgeModuleID:** `3f2a1d84-7c4e-4b9a-8e52-91c3a6d4b201` · **Slug:** `who-atc-clinical-drug-interaction-safety` · **Domain:** `clinical_pharmacology` · **Document Type:** `reference_dataset` · **Source:** [WHO ATC/DDD Index](https://www.whocc.no/atc_ddd_index/) · **License:** `CC-BY-4.0` · **Status:** `active`

## What Is Included (Pure Declarative KnowledgeModule)

| File | Description |
| :--- | :--- |
| [`who-atc-clinical-drug-interaction-safety.knowledgemodule.ypipe`](./who-atc-clinical-drug-interaction-safety.knowledgemodule.ypipe) | Primary KnowledgeModule manifest (`parameters`, half-open `egfr` and `cumulative_daily_dose_mg_paracetamol` intervals, `outputs`, `sub_intents`, `suggestions`, `governance`, `citation`). |
| [`who-atc-clinical-drug-interaction-safety.rules.ypipe`](./who-atc-clinical-drug-interaction-safety.rules.ypipe) | **51 deterministic symbolic rules** for cross-class contraindications, duplicate NSAID/class therapy, renal `eGFR` CYP3A4 kinetics, beta-lactam R1 side-chain cross-allergies, and cumulative OTC paracetamol posology limits. |
| [`who-atc-clinical-drug-interaction-safety.provenance.ypipe`](./who-atc-clinical-drug-interaction-safety.provenance.ypipe) | Machine-readable citation, REUSE 3.x licensing (`CC-BY-4.0`), and risk provenance. |
| [`who-atc-clinical-drug-interaction-safety.triples.ypipe`](./who-atc-clinical-drug-interaction-safety.triples.ypipe) | **`34,658` RDF triples** (`13,605` subjects, `12,234` undirected severe Level-5 drug pairs, `3,517` undirected severe Level-4 class pairs) encoding the 5-level WHO ATC hierarchy and cross-class interaction links in v2 `.ypipe` format. |
| [`who-atc-clinical-drug-interaction-safety.canonicalmappings.ypipe`](./who-atc-clinical-drug-interaction-safety.canonicalmappings.ypipe) | `6,999` brand-name, generic-name, and multilingual (EN/DE) synonym mappings to canonical WHO ATC codes (`Thomapyrin Classic` and `Thomapyrin INTENSIV` explicitly separated). |
| [`who-atc-clinical-drug-interaction-safety.decompositions.ypipe`](./who-atc-clinical-drug-interaction-safety.decompositions.ypipe) | Quantitative multi-ingredient OTC decompositions (`Thomapyrin Classic` `250/200/50 mg`, `Thomapyrin Intensiv` `250/250/50 mg`, `Wick MediNait` `600 mg` Paracetamol + DXM + Doxylamine + `8 mg` Ephedrine) and beta-lactam R1 chemical side-chain moieties (`Amoxicillin`, `Cefalexin`, `Cefepime`). |
| [`who-atc-clinical-drug-interaction-safety.extraction.ypipe`](./who-atc-clinical-drug-interaction-safety.extraction.ypipe) | Model-agnostic clinical perception extraction facet (`KnowledgeModuleExtraction`, `apiVersion: ypipe.com/v2`). |

## Clinical Safety Checks Covered

1. **Lethal Cross-Class Contraindications:** Multi-hop WHO ATC class resolution (e.g., PDE-5 inhibitors such as Sildenafil combined with organic nitrates such as Nitroglycerin → `blocked_unsafe` / `severe_hypotension_shock`).
2. **Duplicate Therapy Screening:** Detects overlapping therapeutic classes (e.g., Ibuprofen + Naproxen or Diclofenac → `duplicate_nsaid_ulceration_risk`).
3. **Renal Function (`eGFR`) & CYP3A4 Kinetics:** Half-open `[0, 15)`, `[0, 30)`, `[0, 50)`, and `[0, 60)` `mL/min` gates for renal-sensitive medications.
4. **Beta-Lactam R1 Side-Chain Cross-Allergy Screening:** Evaluates reported drug allergies (e.g., Penicillin / Amoxicillin) at the chemical R1 side-chain level — blocking cross-reactive `Cefalexin` while permitting non-cross-reactive `Cefepime` to reduce clinical alert fatigue.
5. **Cumulative OTC Posology Toxicity:** Aggregates Paracetamol (`ATC N02BE01`) intake across single and multi-ingredient combination products against `[3000, 4000)` mg and `[4000, 100000)` mg daily toxicity thresholds.

## Run Locally in YPipe

1. Install **[YPipe](https://ypipe.com)** locally (macOS, Windows, or Linux).
2. Click **[Run Locally in YPipe](https://ypipe.com/reasoning/?knowledgemodule=https://github.com/neurosymbolic-ai/open-medical-reasoning/blob/main/who-atc-clinical-drug-interaction-safety/who-atc-clinical-drug-interaction-safety.knowledgemodule.ypipe)** to load the KnowledgeModule 100% offline with zero cloud patient-data egress.
