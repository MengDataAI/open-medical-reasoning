<!-- Risk & Liability: Automated neuro-symbolic symbolization provided "AS IS" FOR USE AT YOUR OWN RISK without warranty; not medical, legal, financial, or professional advice. | KnowledgeModuleID: 3f2a1d84-7c4e-4b9a-8e52-91c3a6d4b201 | SPDX-License-Identifier: CC-BY-4.0 -->

# Structured Details — WHO ATC Clinical Drug-Drug Interaction Safety Engine

## Module Identifiers & Provenance

| Field | Value |
| :--- | :--- |
| **Slug** | `who-atc-clinical-drug-interaction-safety` |
| **KnowledgeModuleID** | `3f2a1d84-7c4e-4b9a-8e52-91c3a6d4b201` |
| **Domain** | `clinical_pharmacology` |
| **Areas** | `pharmacology/drug-interactions` |
| **Document Type** | `reference_dataset` |
| **License** | `CC-BY-4.0` |
| **Primary Sources** | WHO ATC/DDD Index (`https://www.whocc.no/atc_ddd_index/`), ONC/NLM High-Priority PDDI, EPha Level 1 (Risk X & D), French ANSM CI/AD |
| **Manifest** | [`./who-atc-clinical-drug-interaction-safety.knowledgemodule.ypipe`](./who-atc-clinical-drug-interaction-safety.knowledgemodule.ypipe) |
| **Rules** | [`./who-atc-clinical-drug-interaction-safety.rules.ypipe`](./who-atc-clinical-drug-interaction-safety.rules.ypipe) |
| **Provenance** | [`./who-atc-clinical-drug-interaction-safety.provenance.ypipe`](./who-atc-clinical-drug-interaction-safety.provenance.ypipe) |

## Quantitative Ontology & Symbolic Rule Summary

| Artifact | Measured Count | Scope |
| :--- | :---: | :--- |
| `who-atc-clinical-drug-interaction-safety.triples.ypipe` | `34,658` RDF triples (`13,605` subjects) | All `7,536` WHO ATC codes (`6,996` canonical nodes across Levels 1–5), `12,234` undirected severe Level-5 drug pairs, `3,517` undirected severe Level-4 class pairs, `1,607` reified pathology pairs |
| `who-atc-clinical-drug-interaction-safety.canonicalmappings.ypipe` | `6,999` canonical entries | Multilingual (EN/DE) brand, generic, and ATC code normalization (`Thomapyrin Classic` and `Thomapyrin INTENSIV` disambiguated) |
| `who-atc-clinical-drug-interaction-safety.decompositions.ypipe` | `6` decompositions | `Thomapyrin Classic` (`250/200/50 mg`), `Thomapyrin Intensiv` (`250/250/50 mg`), `Wick MediNait` (`600 mg` Paracetamol + DXM + Doxylamine + `8 mg` Ephedrine), and beta-lactam R1 moieties (`Amoxicillin`, `Cefalexin`, `Cefepime`) |
| `who-atc-clinical-drug-interaction-safety.extraction.ypipe` | `6` entity roles, `9` relations, `5` sub-intents | Model-agnostic `KnowledgeModuleExtraction` perception facet (zero hardcoded runtime `modelRef`) |
| `who-atc-clinical-drug-interaction-safety.rules.ypipe` | `51` rules | Role normalization, transitive ATC closure, multi-source DDI alerts, duplicate therapy, cumulative Paracetamol hepatotoxicity, R1 cross-allergy, renal `eGFR` DOAC–macrolide kinetics, safe alternatives |

## Half-Open Parameter Thresholds

| Parameter | Unit | Declared Half-Open Ranges (`[min, max)`) |
| :--- | :--- | :--- |
| `age` | `years` | `pediatric: [0, 18)` · `adult: [18, 65)` · `geriatric_over_75: [75, 150)` |
| `egfr` | `ml/min` | `under_15: [0, 15)` · `under_30: [0, 30)` · `under_50: [0, 50)` · `under_60: [0, 60)` |
| `cumulative_daily_dose_mg_paracetamol` | `mg` | `normal: [0, 3000)` · `exceeds_threshold: [3000, 4000)` · `toxic_overdose: [4000, 100000)` |
