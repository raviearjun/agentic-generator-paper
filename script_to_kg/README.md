# `script_to_kg` — Constructing Knowledge Graphs from Agentic AI Frameworks

Pipeline, prompts, curated AgentO Knowledge Graphs, and evaluation suite for **Paper 1**:

> **Constructing Knowledge Graphs from Agentic AI Frameworks**
> Naura Ranantya Kinanti, Ravie Arjun Nadhief, Kabul Kurniawan, Guntur Budi Herwanto, Elmar Kiesling, Andreas Ekelhart
> *iiWAS 2026*, Springer LNCS 17298, pp. 192–206, 2026 · DOI: [10.1007/978-3-032-45766-0_16](https://doi.org/10.1007/978-3-032-45766-0_16)

<p align="center">
  <img src="../docs/assets/script_to_kg_architecture.png" alt="LLM-guided Knowledge Graph Construction Pipeline" width="85%" />
</p>

---

## Corpus & Directory Structure

- **`ground_truth_scripts/`** — 50 reference workflows: **AutoGen (6)**, **CrewAI (16)**, **LangGraph (8)**, **Mastra AI (20)** (read-only).
- **`prompts/`** — Six ontology-grounded prompt variants evaluated in the two-stage ablation:
  - `P0` [`baseline.md`](prompts/baseline.md) · `P1` [`minimal.md`](prompts/minimal.md) · `P2` [`structured.md`](prompts/structured.md) · `P3` [`reasoning.md`](prompts/reasoning.md) · `P4` [`validation.md`](prompts/validation.md) · `P5` [`framework_specific.md`](prompts/framework_specific.md)
- **`generated_kgs/`** — 50 curated AgentO Turtle graphs (`<Framework>/*_instances.ttl`).
- **`src/`** — [`run_experiment.py`](src/run_experiment.py) (multi-prompt, multi-model runner) and [`run_all_experiments.sh`](src/run_all_experiments.sh).
- **`evaluation/`** — [`evaluate_kgs.py`](evaluation/evaluate_kgs.py) (syntax & Macro-F1 scoring), [`evaluation_summary.xlsx`](evaluation/evaluation_summary.xlsx), and **`shacl/`** ([`core.shapes.ttl`](evaluation/shacl/core.shapes.ttl), [`generate_shapes.py`](evaluation/shacl/generate_shapes.py), [`generate_xlsx.py`](evaluation/shacl/generate_xlsx.py), [`shacl_evaluation_summary.xlsx`](evaluation/shacl/shacl_evaluation_summary.xlsx)).

---

## Setup & Usage

```bash
cd script_to_kg
python3 -m venv .venv && source .venv/bin/activate
pip install -e .
pip install rdflib pyshacl
```

### 1. Run KG Extraction (Optional — requires LLM API key)
```bash
# Dry-run preview (no API calls)
python src/run_experiment.py --framework CrewAI --prompt P5 --model chatgpt --dry-run

# Run with OpenAI / Google / Anthropic (sets OPENAI_API_KEY, GEMINI_API_KEY, or ANTHROPIC_API_KEY)
export OPENAI_API_KEY="sk-..."
python src/run_experiment.py --framework CrewAI --prompt P5 --model chatgpt
```

### 2. Run Completeness Evaluation & SHACL Validation (Offline)
```bash
# Syntax validity & Class/Object/Data Property Precision-Recall-F1
python evaluation/evaluate_kgs.py

# Validate a single KG against the 49 SHACL Core rules
pyshacl -s evaluation/shacl/core.shapes.ttl "generated_kgs/CrewAI/job-posting_instances.ttl"

# Regenerate SHACL conformance report across the corpus (see evaluation/shacl/README.md)
cd evaluation/shacl && python generate_xlsx.py
```

---

## Key Results Summary (Paper 1, Tables 2–5)

- **Syntax Validity (EQ1):** **254 / 265 (95.8%)** valid across all experiments (Claude Opus 4.8: 100%, Gemini 2.5 Flash: 100%, GPT-5-mini: 94.8%; **zero property hallucinations** across all 265 files).
- **Prompt Ablation (EQ2, GPT-5-mini):** `P4` leads Stage 1 controlled (**0.959** Macro-F1); **`P5`** leads Stage 2 full corpus (**0.954** Macro-F1 vs. `P4` 0.935, `P2` 0.881).
- **Model Comparison (EQ3, CrewAI + `P5`, 16 examples each):**

| Model | Class F1 | Obj-Prop F1 | Data-Prop F1 | Macro-F1 | Avg. Time (s/file) |
|---|---:|---:|---:|---:|---:|
| **GPT-5-mini** | **0.994** | **0.967** | **1.000** | **0.987** | 54.0 |
| **Claude Opus 4.8** | 0.990 | 0.950 | **1.000** | 0.980 | 35.1 |
| **Gemini 2.5 Flash** | 0.984 | 0.950 | 0.990 | 0.974 | **26.3** |

- **SHACL Conformance (49 rules):** **30 / 41 (73.2%)** evaluable `P5`/GPT-5-mini files fully conformant (LangGraph 5/5, CrewAI 12/15, Mastra AI 10/15, AutoGen 3/6; 6 non-agentic examples excluded for SHACL only, 3 parse errors; see [`evaluation/shacl/README.md`](evaluation/shacl/README.md)).
