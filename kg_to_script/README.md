# `kg_to_script` — Generating Executable Agentic AI Systems from Knowledge Graph Specifications

Deterministic AgentO-to-code compiler, generated multi-agent projects, and evaluation suite for **Paper 2**:

> **Generating Executable Agentic AI Systems from Knowledge Graph Specifications**
> Ravie Arjun Nadhief, Naura Ranantya Kinanti, Jihan Dwi Athanaya, Geraldine Angelie Tari Damauly Hutagalung, Jocelin Marella Ramadhaniska, Muhammad Alfian Amrizal, Kabul Kurniawan, Andreas Ekelhart
> *iiWAS 2026*, Springer LNCS 17298, pp. 207–221, 2026 · DOI: [10.1007/978-3-032-45766-0_17](https://doi.org/10.1007/978-3-032-45766-0_17)

<p align="center">
  <img src="../docs/assets/kg_to_script_architecture.png" alt="Four-Stage KG-to-Code Compilation Pipeline" width="80%" />
</p>

---

## Architecture & Directory Structure

- **`src/core/`** — Framework-agnostic Stages 1–2: 7-step Turtle normalizer ([`normalizer.py`](src/core/normalizer.py)), 51-query SPARQL extractor ([`extractor.py`](src/core/extractor.py), [`queries.py`](src/core/queries.py)), and Pydantic canonical IR ([`models.py`](src/core/models.py)).
- **`src/frameworks/`** — Framework-specific Stages 3–4 (adapters, Jinja2 templates, and CLI runners):
  - [`autogen/`](src/frameworks/autogen/) (Python) · [`crewai/`](src/frameworks/crewai/) (Python) · [`langgraph/`](src/frameworks/langgraph/) (TypeScript) · [`mastra/`](src/frameworks/mastra/) (TypeScript)
- **`generated_projects/`** — Precomputed generated projects (`output_<framework>/` and `output_interop/<source>/<target>/`).
- **`evaluation/`** — Same-framework ([`run.py`](evaluation/run.py)) and 4×4 cross-framework ([`interop_run.py`](evaluation/interop_run.py)) evaluators ([details](evaluation/README.md)).
- **`evaluation_reports/`** — Precomputed JSON results ([`oec_wgi_results.json`](evaluation_reports/oec_wgi_results.json), per-framework JSONs, [`interop_results.json`](evaluation_reports/interop_results.json)).
- **`tests/`** — Unit tests for extractors and framework adapters.

---

## Setup & Usage

Requires **Python 3.10–3.13** (`<3.14`), plus **Node.js 20+ & npm** for TypeScript compilation/dry-run validation of LangGraph and Mastra AI targets. Runs completely offline (no LLM API key required).

```bash
cd kg_to_script
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
```

### 1. Compile AgentO KGs to Native Framework Code
```bash
python -m src.frameworks.crewai.run
python -m src.frameworks.autogen.run
python -m src.frameworks.langgraph.run
python -m src.frameworks.mastra.run
```

### 2. Run Evaluation Suite & Unit Tests
```bash
# Same-framework evaluation (SCR, ER, CCR, WGI)
python -m evaluation.run --framework all

# 4×4 cross-framework interoperability evaluation (200 generation runs + CFCS matrix)
python -m evaluation.interop_run

# Unit tests
pytest
```

---

## Key Results Summary (Paper 2, Tables 1–3)

Evaluated across **50 workflows** under same-framework and **4×4 cross-framework** conditions (**200 generation runs**):

| Metric | Same-Framework | Cross-Framework (12 pairs) |
|---|---:|---:|
| **SCR** (Syntactic Correctness Rate) | **100.0%** | **100.0%** |
| **ER** (Executability Rate) | **100.0%** | **92.0%** |
| **CCR** (Concept Coverage Rate) | **95.6%** | **92.8%** |
| **WGI** (Workflow Graph Isomorphism) | **94.4%** | **95.4%** |
| **CFCS** (`0.2·SCR + 0.2·ER + 0.3·CCR + 0.3·WGI`) | **97.0%** | **94.9%** *(95.4% overall 4×4)* |

- **Directional Portability:** AutoGen and Mastra AI targets absorb every source at **100.0% ER**; stricter targets (LangGraph **90.3%**, CrewAI **85.9%**) reject paradigms outside their execution model (e.g., agentless tasks or disjoint step chains). Source-averaged 4×4 CFCS: AutoGen **97.4%**, CrewAI **96.3%**, LangGraph **95.0%**, Mastra AI **92.8%**.
- **Behavioural Case Studies:** Under real API execution, the sequential `job-posting` workflow preserves execution semantics across all 4 targets; the hierarchical `L6-Planning_and_Stock_Report_Generation` workflow flattens dynamic manager–worker speaker selection into a sequential chain.
