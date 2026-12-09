# Agento: Bidirectional Knowledge Graph Construction and Executable Code Generation for Agentic AI Systems

[![Paper 1 (iiWAS 2026 Ch. 16)](https://img.shields.io/badge/iiWAS%202026%20Ch.%2016-Script--to--KG-red.svg)](https://doi.org/10.1007/978-3-032-45766-0_16)
[![Paper 2 (iiWAS 2026 Ch. 17)](https://img.shields.io/badge/iiWAS%202026%20Ch.%2017-KG--to--Script-red.svg)](https://doi.org/10.1007/978-3-032-45766-0_17)
[![Base Paper (ESWC 2025)](https://img.shields.io/badge/ESWC%202025-AgentO%20Ontology-orange.svg)](https://doi.org/10.5281/zenodo.18342624)
[![Ontology](https://img.shields.io/badge/Ontology-w3id.org%2Fagentic--ai%2Fonto-blue.svg)](https://w3id.org/agentic-ai/onto)
[![SPARQL](https://img.shields.io/badge/SPARQL-Endpoint-informational.svg)](https://w3id.org/agentic-ai/sparql)
[![Release](https://img.shields.io/badge/Release-v1.0--iiwas2026-brightgreen.svg)](https://github.com/raviearjun/agentic-generator-paper/releases/tag/v1.0-iiwas2026)
[![License](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.10--3.13-green.svg)](https://www.python.org/)

Official source code, Knowledge Graph corpus, SHACL shapes, generated multi-agent projects, and evaluation artifacts accompanying **two companion peer-reviewed papers** published in *Proceedings of the 28th International Conference on Information Integration and Web Intelligence (iiWAS 2026)*, Springer LNCS Vol. 17298, building on the **AgentO** ontology (ESWC 2025).

---

## Associated Publications & Artifact Navigation

Use the table below to jump directly to the pipeline, artifacts, and reproduction instructions corresponding to each publication:

| Publication | Direction / Role | Directory | Primary Artifacts & Results |
|---|---|---|---|
| **Paper 1 — iiWAS 2026 (Ch. 16)**<br>[*Constructing Knowledge Graphs from Agentic AI Frameworks*](https://doi.org/10.1007/978-3-032-45766-0_16)<br>Kinanti, Nadhief, Kurniawan, Herwanto, Kiesling, Ekelhart (LNCS 17298, pp. 192–206, 2026) | **Source Code → AgentO KG**<br>LLM-guided ontology population, prompt ablation (`P0`–`P5`), model comparison, & SHACL conformance | [`script_to_kg/`](script_to_kg/) | [`prompts/`](script_to_kg/prompts/), [`generated_kgs/`](script_to_kg/generated_kgs/), [`evaluation_summary.xlsx`](script_to_kg/evaluation/evaluation_summary.xlsx), [`core.shapes.ttl`](script_to_kg/evaluation/shacl/core.shapes.ttl), [`shacl_evaluation_summary.xlsx`](script_to_kg/evaluation/shacl/shacl_evaluation_summary.xlsx) |
| **Paper 2 — iiWAS 2026 (Ch. 17)**<br>[*Generating Executable Agentic AI Systems from Knowledge Graph Specifications*](https://doi.org/10.1007/978-3-032-45766-0_17)<br>Nadhief, Kinanti, Athanaya, Hutagalung, Ramadhaniska, Amrizal, Kurniawan, Ekelhart (LNCS 17298, pp. 207–221, 2026) | **AgentO KG → Executable Code**<br>Deterministic SPARQL-to-IR compilation across 4 frameworks (same-framework & 4×4 cross-framework) | [`kg_to_script/`](kg_to_script/) | [`generated_projects/`](kg_to_script/generated_projects/), [`oec_wgi_results.json`](kg_to_script/evaluation_reports/oec_wgi_results.json), [`interop_results.json`](kg_to_script/evaluation_reports/interop_results.json) |
| **Base Paper — ESWC 2025**<br>[*AgentO: An Ontology for Modeling Agentic AI Systems*](https://doi.org/10.5281/zenodo.18342624)<br>Ekelhart, Kurniawan, Ekaputra, Kiesling (ESWC 2025) | **Shared Semantic Schema**<br>OWL/RDF vocabulary for agentic AI systems | [`agentO.ttl`](agentO.ttl) | [Ontology Specification](https://w3id.org/agentic-ai/onto), [SPARQL Endpoint](https://w3id.org/agentic-ai/sparql) |

---

## Overview & Bidirectional Architecture

Modern agentic AI frameworks—such as **AutoGen**, **CrewAI**, **LangGraph**, and **Mastra AI**—encode agent roles, tasks, goals, tools, and orchestration logic directly in framework-specific code, making multi-agent systems difficult to inspect, compare, audit, or port across frameworks.

This repository operationalizes the **Agentic AI Ontology (AgentO)** as a framework-agnostic, RDF/OWL intermediate representation (IR) through **two decoupled, independently installable pipelines** communicating strictly through AgentO Turtle (`.ttl`) graphs on disk:

```
┌────────────────────────────────────────────────────────────────────────────┐
│                Ground-Truth Reference Workflows (50 Patterns)              │
│       AutoGen (6)  ·  CrewAI (16)  ·  LangGraph (8)  ·  Mastra AI (20)     │
└────────────────────────────────────┬───────────────────────────────────────┘
                                     │
         [Paper 1: script_to_kg/]    │  Ontology-grounded LLM extraction
         (Ch. 16, pp. 192–206)       │  (P0–P5 prompts · GPT-5-mini / Claude / Gemini)
                                     ▼
┌────────────────────────────────────────────────────────────────────────────┐
│                   AgentO Knowledge Graph Corpus (.ttl)                     │
│        RDF/OWL instances conforming to agentO.ttl (50 Turtle graphs)       │
│  Evaluated via: rdflib Syntax · Macro-F1 Completeness · pySHACL (49 rules) │
└────────────────────────────────────┬───────────────────────────────────────┘
                                     │
         [Paper 2: kg_to_script/]    │  Deterministic compilation
         (Ch. 17, pp. 207–221)       │  (7-step Normalizer → SPARQL → Canonical IR → Adapters)
                                     ▼
┌────────────────────────────────────────────────────────────────────────────┐
│             Generated Executable Multi-Agent Projects (200 Runs)           │
│           50 Same-Framework + 4×4 Cross-Framework (Python & TypeScript)    │
│    Evaluated via: SCR · ER · CCR · WGI · CFCS · Behavioural Case Studies   │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## Benchmark Corpus & AgentO Ontology

### Benchmark Corpus (50 Workflows)

Both papers evaluate on the same curated corpus of **50 agentic AI workflow patterns** collected from the official public example repositories of four structurally distinct frameworks:

| Framework | Language | Workflows | Execution Paradigm | Ground-Truth Source | Generated AgentO KGs |
|---|---|---:|---|---|---|
| **AutoGen** | Python | 6 | Conversational / GroupChat | [`ground_truth_scripts/AutoGen/`](script_to_kg/ground_truth_scripts/AutoGen/) | [`generated_kgs/AutoGen/`](script_to_kg/generated_kgs/AutoGen/) |
| **CrewAI** | Python | 16 | Role- & Task-based Crew | [`ground_truth_scripts/CrewAI/`](script_to_kg/ground_truth_scripts/CrewAI/) | [`generated_kgs/CrewAI/`](script_to_kg/generated_kgs/CrewAI/) |
| **LangGraph** | TypeScript | 8 | Explicit State Graph | [`ground_truth_scripts/LangGraph/`](script_to_kg/ground_truth_scripts/LangGraph/) | [`generated_kgs/LangGraph/`](script_to_kg/generated_kgs/LangGraph/) |
| **Mastra AI** | TypeScript | 20 | Typed Agent / Step Workflows | [`ground_truth_scripts/Mastra AI/`](script_to_kg/ground_truth_scripts/Mastra%20AI/) | [`generated_kgs/Mastra AI/`](script_to_kg/generated_kgs/Mastra%20AI/) |
| **Total** | | **50** | | | **50 Turtle files** |

### AgentO Core Classes (`agentO.ttl`)

[`agentO.ttl`](agentO.ttl) reuses `PROV-O` (`prov:Agent`), `P-Plan` (`pplan:Plan`, `pplan:Step`), and `BEAM` (`beam:Resource`, `beam:System`, `beam:Context`) to define a closed vocabulary for agentic systems:

| Core Class | Role in AgentO |
|---|---|
| `:Team` | Coordinated group of agents pursuing a shared objective/goal |
| `:LLMAgent` / `:HumanAgent` | Autonomous LLM-backed agent or human participant |
| `:Task` | Discrete activity performed by an agent |
| `:WorkflowPattern` / `:WorkflowStep` | Reusable orchestration topology (sequential, parallel, nested) and ordered steps |
| `:Tool` / `beam:Resource` | External instrument invoked by an agent or artifact consumed/produced by a task |
| `:Goal` / `:Objective` | Individual agent target or collective team objective |
| `:Prompt` / `:Config` | Structured instructions and execution/configuration parameters |
| `:LanguageModel` / `:Memory` / `:KnowledgeBase` | Underlying LLM, persistent state, and external knowledge store |

Full ontology specification: [https://w3id.org/agentic-ai/onto](https://w3id.org/agentic-ai/onto) · SPARQL endpoint: [https://w3id.org/agentic-ai/sparql](https://w3id.org/agentic-ai/sparql)

---

## Key Results & Paper-to-Artifact Summary

### Track 1 — Knowledge Graph Construction (`script_to_kg/`, Paper 1 — Ch. 16)

Evaluated across **265 generated Turtle files** spanning 6 prompt variants (`P0`–`P5`), 3 LLM backends, and 4 frameworks:

- **Syntax Validity (EQ1):** **254 / 265 (95.8%)** parse cleanly via `rdflib` (Claude Opus 4.8: **100%**, Gemini 2.5 Flash: **100%**, GPT-5-mini: **94.8%**). Schema anchoring yields **zero property hallucinations** across all 265 files.
- **Prompt Ablation (EQ2 — GPT-5-mini):**
  - *Stage 1 (controlled, 5 examples/framework = 20 total):* `P4` (self-validation checklist) leads at **0.959** Macro-F1, followed by `P2` (**0.957**), `P5` (**0.951**), `P3` (**0.940**), `P0` (**0.929**), and `P1` (**0.901**).
  - *Stage 2 (full corpus, 6–20 examples/framework):* **`P5` (framework-specific guidance)** leads overall at **0.954 Macro-F1** (vs. `P4` **0.935**, `P2` **0.881**).
- **Model Comparison (EQ3 — CrewAI, `P5`, 16 examples each):**

| Model | Class F1 | Object-Prop F1 | Data-Prop F1 | Macro-F1 | Avg. Time (s/file) |
|---|---:|---:|---:|---:|---:|
| **GPT-5-mini** | **0.994** | **0.967** | **1.000** | **0.987** | 54.0 |
| **Claude Opus 4.8** | 0.990 | 0.950 | **1.000** | 0.980 | 35.1 |
| **Gemini 2.5 Flash** | 0.984 | 0.950 | 0.990 | 0.974 | **26.3** |

- **SHACL Semantic Conformance (49 rules in [`core.shapes.ttl`](script_to_kg/evaluation/shacl/core.shapes.ttl)):** **30 / 41 (73.2%)** evaluable `P5`/GPT-5-mini graphs are fully conformant (44 files after excluding 6 non-agentic SDK/UI examples; 3 parse errors). By framework: **LangGraph 5/5 (100%)**, **CrewAI 12/15 (80.0%)**, **Mastra AI 10/15 (66.7%)**, **AutoGen 3/6 (50.0%)**. Residual violations concentrate narrowly in `:requiresResource`/`:producedResource` referencing `:Tool` instead of `beam:Resource` (71.9% of all violations).
- **Artifacts:** [`script_to_kg/evaluation/evaluation_summary.xlsx`](script_to_kg/evaluation/evaluation_summary.xlsx), [`evaluation_summary.csv`](script_to_kg/evaluation/evaluation_summary.csv), [`evaluation_full.json`](script_to_kg/evaluation/evaluation_full.json), and [`script_to_kg/evaluation/shacl/shacl_evaluation_summary.xlsx`](script_to_kg/evaluation/shacl/shacl_evaluation_summary.xlsx).

### Track 2 — Executable Code Generation (`kg_to_script/`, Paper 2 — Ch. 17)

Evaluated on all **50 workflows** under **same-framework** and **4×4 cross-framework** conditions (**200 generation runs**):

| Metric | Definition | Same-Framework | Cross-Framework (12 pairs) |
|---|---|---:|---:|
| **SCR** (Syntactic Correctness Rate) | Compiles/parses cleanly (`ast.parse` / `tsc --noEmit`) | **100.0%** | **100.0%** |
| **ER** (Executability Rate) | Dry-run initializes cleanly with dummy credentials | **100.0%** | **92.0%** |
| **CCR** (Concept Coverage Rate) | Core AgentO elements materialized in generated code | **95.6%** | **92.8%** |
| **WGI** (Workflow Graph Isomorphism) | Structural alignment between KG and code topologies | **94.4%** | **95.4%** |
| **CFCS** (`0.2·SCR + 0.2·ER + 0.3·CCR + 0.3·WGI`) | Composite Cross-Framework Compatibility Score | **97.0%** | **94.9%** *(95.4% overall 4×4)* |

- **Directional Portability:** AutoGen and Mastra AI targets absorb every source framework at **100.0% ER**, while stricter targets (LangGraph **90.3%**, CrewAI **85.9%**) reject constructs outside their execution model (e.g., agentless steps or disconnected subgraphs). By source framework, average 4×4 CFCS is **AutoGen 97.4%**, **CrewAI 96.3%**, **LangGraph 95.0%**, **Mastra AI 92.8%**.
- **Behavioural Case Studies (Real API Execution):** The sequential `job-posting` workflow preserves task interpretation, state propagation, and output consistency across all four targets; the hierarchical `L6-Planning_and_Stock_Report_Generation` workflow flattens dynamic manager–worker speaker selection into a sequential chain because AgentO currently encodes runtime speaker-selection policies only as `:Config` strings.
- **Artifacts:** [`kg_to_script/generated_projects/`](kg_to_script/generated_projects/), [`kg_to_script/evaluation_reports/oec_wgi_results.json`](kg_to_script/evaluation_reports/oec_wgi_results.json), and [`kg_to_script/evaluation_reports/interop_results.json`](kg_to_script/evaluation_reports/interop_results.json).

---

## Repository Layout

```text
.
├── agentO.ttl                                # AgentO OWL/RDF ontology definition
├── CITATION.cff                              # Machine-readable citation metadata (both iiWAS 2026 chapters)
├── LICENSE                                   # Creative Commons Attribution 4.0 (CC BY 4.0)
├── README.md                                 # This file
│
├── script_to_kg/                             # Pipeline 1 — Paper 1 (iiWAS 2026 Ch. 16)
│   ├── pyproject.toml                        # Independently installable package metadata
│   ├── src/
│   │   ├── run_experiment.py                 # Multi-prompt (P0–P5), multi-model KG extraction runner
│   │   └── run_all_experiments.sh            # Full ablation matrix batch script
│   ├── prompts/                              # Complete prompt templates (P0–P5)
│   │   ├── baseline.md                       # P0: Baseline (schema + core objective)
│   │   ├── minimal.md                        # P1: Minimal instructions
│   │   ├── structured.md                     # P2: Explicit ontology formatting rules
│   │   ├── reasoning.md                      # P3: Two-phase analyze-then-generate reasoning
│   │   ├── validation.md                     # P4: Self-validation checklist
│   │   └── framework_specific.md             # P5: Framework-specific mapping guidance (best Stage 2)
│   ├── ground_truth_scripts/                 # 50 read-only reference workflows (AutoGen, CrewAI, LangGraph, Mastra AI)
│   ├── generated_kgs/                        # 50 curated AgentO Turtle KGs (<Framework>/*_instances.ttl)
│   └── evaluation/
│       ├── evaluate_kgs.py                   # Syntax validity & Macro-F1 completeness evaluation
│       ├── evaluation_summary.xlsx           # Per-file & aggregate extraction scores
│       ├── evaluation_summary.csv            # Machine-readable CSV summary
│       ├── evaluation_full.json              # Full per-file evaluation records
│       └── shacl/
│           ├── README.md                     # SHACL validation methodology & exclusion notes
│           ├── core.shapes.ttl               # 49 ontology-derived SHACL Core constraints
│           ├── generate_shapes.py            # Auto-generates core.shapes.ttl from agentO.ttl
│           ├── generate_xlsx.py              # Runs pySHACL across the corpus and exports Excel summary
│           └── shacl_evaluation_summary.xlsx # SHACL conformance breakdown (Paper 1, Table 5)
│
└── kg_to_script/                             # Pipeline 2 — Paper 2 (iiWAS 2026 Ch. 17)
    ├── pyproject.toml                        # Independently installable package metadata (Python 3.10–3.13)
    ├── src/
    │   ├── core/
    │   │   ├── normalizer.py                 # 7-step pre-parsing Turtle normalizer
    │   │   ├── extractor.py                  # rdflib loader & SPARQL query engine
    │   │   ├── queries.py                    # AgentO SPARQL extraction queries
    │   │   ├── models.py                     # Framework-agnostic Pydantic canonical IR
    │   │   └── helpers.py                    # Shared naming & sanitization utilities
    │   └── frameworks/
    │       ├── autogen/                      # AutoGen adapter, Jinja2 templates, & run.py
    │       ├── crewai/                       # CrewAI adapter, Jinja2 templates, & run.py
    │       ├── langgraph/                    # LangGraph (TS) adapter, templates, & run.py
    │       └── mastra/                       # Mastra AI (TS) adapter, templates, & run.py
    ├── evaluation/
    │   ├── README.md                         # OEC/WGI evaluator documentation
    │   ├── run.py                            # Same-framework evaluation (SCR, ER, CCR, WGI)
    │   ├── interop_run.py                    # 4×4 cross-framework evaluation (+ CFCS matrix)
    │   ├── extractors/                       # KG & generated-code extractors
    │   ├── metrics/                          # compilation, dry_run, node_runtime, oec, wgi, ast_similarity
    │   └── reports/                          # JSON & Markdown report renderers
    ├── evaluation_reports/                   # Precomputed JSON reports (per-framework & 4×4 interop)
    ├── generated_projects/                   # Generated executables (output_<fw>/ & output_interop/)
    └── tests/                                # Unit tests for extractors and framework adapters
```

---

## Reproducibility Guide

> **Reproducibility Snapshot:** The camera-ready release corresponding to both published iiWAS 2026 papers is tagged as [`v1.0-iiwas2026`](https://github.com/raviearjun/agentic-generator-paper/releases/tag/v1.0-iiwas2026). All evaluation artifacts and generated files are precomputed and tracked in the repository so results can be inspected or re-evaluated **without incurring LLM API costs**.

### Prerequisites

- **Python 3.10–3.13** (`kg_to_script` requires `>=3.10,<3.14`)
- **Node.js 20+ & npm** (required only for TypeScript compilation/dry-run validation of LangGraph & Mastra AI targets in Pipeline 2)
- **`pyshacl`** (`pip install pyshacl`, required only for re-running SHACL validation in Pipeline 1)
- **LLM API credentials** (`OPENAI_API_KEY`, `GEMINI_API_KEY`, or `ANTHROPIC_API_KEY`) — required **only** if re-running LLM-based KG extraction in Pipeline 1. All evaluations and Pipeline 2 run completely offline.

```bash
git clone https://github.com/raviearjun/agentic-generator-paper.git
cd agentic-generator-paper
```

---

### Track 1 — Reproducing Paper 1 (`script_to_kg/`, Ch. 16)

#### 1. Environment Setup
```bash
cd script_to_kg
python3 -m venv .venv && source .venv/bin/activate
pip install -e .
pip install rdflib pyshacl
```

#### 2. Preview or Run LLM-Guided KG Extraction
```bash
# Dry-run preview (no API calls)
python src/run_experiment.py --framework CrewAI --prompt P5 --model chatgpt --dry-run

# Single framework × prompt × model run (requires corresponding API key)
export OPENAI_API_KEY="sk-..."
python src/run_experiment.py --framework CrewAI --prompt P5 --model chatgpt
```

#### 3. Run Completeness Evaluation & SHACL Conformance Validation
```bash
# Quantitative syntax & Macro-F1 evaluation (writes evaluation_summary.{csv,xlsx} & evaluation_full.json)
python evaluation/evaluate_kgs.py

# Validate a single KG against the 49 ontology-derived SHACL Core rules
pyshacl -s evaluation/shacl/core.shapes.ttl \
  "generated_kgs/CrewAI/job-posting_instances.ttl"

# Re-run SHACL evaluation across the corpus and regenerate shacl_evaluation_summary.xlsx
cd evaluation/shacl
python generate_xlsx.py
```

---

### Track 2 — Reproducing Paper 2 (`kg_to_script/`, Ch. 17)

#### 1. Environment Setup
```bash
cd kg_to_script
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
```

#### 2. Compile AgentO KGs into Native Framework Projects
```bash
python -m src.frameworks.crewai.run
python -m src.frameworks.autogen.run
python -m src.frameworks.langgraph.run
python -m src.frameworks.mastra.run
```
Generated projects are written to `kg_to_script/generated_projects/output_<framework>/`.

#### 3. Run Same-Framework & 4×4 Cross-Framework Evaluation
```bash
# Same-framework evaluation (SCR, ER, CCR, WGI)
python -m evaluation.run --framework all

# 4×4 cross-framework interoperability evaluation (200 runs + CFCS matrix)
python -m evaluation.interop_run

# Run unit tests for extractors and framework adapters
pytest
```
Evaluation reports are written to `kg_to_script/evaluation_reports/` (`oec_wgi_results.json`, per-framework `oec_wgi_results.json`, and `interop_results.json`).

---

## Citation

If you use this repository, dataset, SHACL shapes, or generated workflows in your research, please cite the corresponding **iiWAS 2026** paper(s) (and the foundational **ESWC 2025** ontology paper if using AgentO). You can also use GitHub's *"Cite this repository"* button powered by [`CITATION.cff`](CITATION.cff).

### Paper 1 — Script-to-KG (`script_to_kg/`)
```bibtex
@inproceedings{kinanti2026constructing,
  title     = {Constructing Knowledge Graphs from Agentic {AI} Frameworks},
  author    = {Kinanti, Naura Ranantya and Nadhief, Ravie Arjun and Kurniawan, Kabul and Herwanto, Guntur Budi and Kiesling, Elmar and Ekelhart, Andreas},
  booktitle = {Information Integration and Web Intelligence (iiWAS 2026)},
  editor    = {Ma, Qiang and Miyazaki, Jun and Kotsis, Gabriele and Khalil, Ismail},
  series    = {Lecture Notes in Computer Science},
  volume    = {17298},
  pages     = {192--206},
  year      = {2026},
  publisher = {Springer Nature Switzerland},
  doi       = {10.1007/978-3-032-45766-0_16}
}
```

### Paper 2 — KG-to-Script (`kg_to_script/`)
```bibtex
@inproceedings{nadhief2026generating,
  title     = {Generating Executable Agentic {AI} Systems from Knowledge Graph Specifications},
  author    = {Nadhief, Ravie Arjun and Kinanti, Naura Ranantya and Athanaya, Jihan Dwi and Hutagalung, Geraldine Angelie Tari Damauly and Ramadhaniska, Jocelin Marella and Amrizal, Muhammad Alfian and Kurniawan, Kabul and Ekelhart, Andreas},
  booktitle = {Information Integration and Web Intelligence (iiWAS 2026)},
  editor    = {Ma, Qiang and Miyazaki, Jun and Kotsis, Gabriele and Khalil, Ismail},
  series    = {Lecture Notes in Computer Science},
  volume    = {17298},
  pages     = {207--221},
  year      = {2026},
  publisher = {Springer Nature Switzerland},
  doi       = {10.1007/978-3-032-45766-0_17}
}
```

### Base Ontology Paper (AgentO, ESWC 2025)
```bibtex
@inproceedings{ekelhart2025agento,
  title     = {{AgentO}: An Ontology for Modeling Agentic {AI} Systems},
  author    = {Ekelhart, Andreas and Kurniawan, Kabul and Ekaputra, Fajar J. and Kiesling, Elmar},
  booktitle = {Proceedings of the Extended Semantic Web Conference (ESWC)},
  year      = {2025},
  doi       = {10.5281/zenodo.18342624},
  url       = {https://w3id.org/agentic-ai/onto}
}
```

---

## Acknowledgments

This work was supported by the **Department of Computer Science and Electronics, Universitas Gadjah Mada** (Publication Funding Year 2026) and funded in part by the **Austrian Science Fund (FWF)** [`10.55776/COE12`](https://doi.org/10.55776/COE12) as part of the FWF Cluster of Excellence *Bilateral Artificial Intelligence (BILAI)*.

## License

This repository and its artifacts are released under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license. See [`LICENSE`](LICENSE) for details.
