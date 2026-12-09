# Agento

[![iiWAS 2026 Ch. 16](https://img.shields.io/badge/Paper%201-iiWAS%202026%20Ch.%2016-red.svg)](https://doi.org/10.1007/978-3-032-45766-0_16)
[![iiWAS 2026 Ch. 17](https://img.shields.io/badge/Paper%202-iiWAS%202026%20Ch.%2017-red.svg)](https://doi.org/10.1007/978-3-032-45766-0_17)
[![AgentO Ontology](https://img.shields.io/badge/Ontology-AgentO%20(ESWC%202025)-blue.svg)](https://w3id.org/agentic-ai/onto)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)

Official code, Knowledge Graph corpus (50 workflows across **AutoGen**, **CrewAI**, **LangGraph**, and **Mastra AI**), SHACL shapes, and evaluation artifacts for two companion papers in *iiWAS 2026* (Springer LNCS 17298), built on the [AgentO](https://w3id.org/agentic-ai/onto) ontology ([SPARQL endpoint](https://w3id.org/agentic-ai/sparql)).

<table>
  <tr>
    <td align="center" width="50%">
      <a href="script_to_kg/README.md"><img src="docs/assets/script_to_kg_architecture.png" alt="Script-to-KG Pipeline (iiWAS 2026 Ch. 16)" /></a><br />
      <b>Paper 1 (<a href="script_to_kg/README.md"><code>script_to_kg/</code></a>)</b>: Source Code &rarr; AgentO KG
    </td>
    <td align="center" width="50%">
      <a href="kg_to_script/README.md"><img src="docs/assets/kg_to_script_architecture.png" alt="KG-to-Script Pipeline (iiWAS 2026 Ch. 17)" /></a><br />
      <b>Paper 2 (<a href="kg_to_script/README.md"><code>kg_to_script/</code></a>)</b>: AgentO KG &rarr; Executable Code
    </td>
  </tr>
</table>

---

## Papers & Modules

| Module | Companion Paper | What's Inside |
|---|---|---|
| **[`script_to_kg/`](script_to_kg/README.md)** | [**Constructing Knowledge Graphs from Agentic AI Frameworks**](https://doi.org/10.1007/978-3-032-45766-0_16)<br>Kinanti et al., *iiWAS 2026*, LNCS 17298, pp. 192–206 | 50 ground-truth workflows, `P0`–`P5` prompts, 50 curated AgentO Turtle KGs, Macro-F1 & 49-rule SHACL evaluation ([results](script_to_kg/evaluation/evaluation_summary.xlsx), [SHACL](script_to_kg/evaluation/shacl/shacl_evaluation_summary.xlsx)). |
| **[`kg_to_script/`](kg_to_script/README.md)** | [**Generating Executable Agentic AI Systems from Knowledge Graph Specifications**](https://doi.org/10.1007/978-3-032-45766-0_17)<br>Nadhief et al., *iiWAS 2026*, LNCS 17298, pp. 207–221 | Deterministic SPARQL-to-IR compiler for 4 frameworks, 200 generated same- & 4×4 cross-framework projects, and SCR/ER/CCR/WGI/CFCS reports ([same-fw](kg_to_script/evaluation_reports/oec_wgi_results.json), [interop](kg_to_script/evaluation_reports/interop_results.json)). |
| **[`agentO.ttl`](agentO.ttl)** | [**AgentO: An Ontology for Modeling Agentic AI Systems**](https://doi.org/10.5281/zenodo.18342624)<br>Ekelhart et al., *ESWC 2025* | Shared OWL/RDF schema mediating both pipelines. |

---

## Quick Start

Both pipelines are independently installable (Python `3.10–3.13`; Node.js `20+` only for TypeScript targets). Precomputed KGs, generated projects, and evaluation reports are included—no LLM API keys are needed unless re-running LLM extraction.

```bash
git clone https://github.com/raviearjun/agentic-generator-paper.git
cd agentic-generator-paper
```

**Paper 1 — Script-to-KG** (see [`script_to_kg/README.md`](script_to_kg/README.md) for full reproduction & SHACL):
```bash
cd script_to_kg && python3 -m venv .venv && source .venv/bin/activate
pip install -e . && pip install rdflib pyshacl
python src/run_experiment.py --framework CrewAI --prompt P5 --model chatgpt --dry-run
python evaluation/evaluate_kgs.py
```

**Paper 2 — KG-to-Script** (see [`kg_to_script/README.md`](kg_to_script/README.md) for full reproduction & 4×4 interop):
```bash
cd kg_to_script && python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
python -m src.frameworks.crewai.run
python -m evaluation.run --framework all
```

The camera-ready artifact snapshot is tagged as [`v1.0-iiwas2026`](https://github.com/raviearjun/agentic-generator-paper/releases/tag/v1.0-iiwas2026).

---

## Citation

If you use this repository or its artifacts, please cite the relevant paper(s) (also available via [`CITATION.cff`](CITATION.cff)):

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

@inproceedings{ekelhart2025agento,
  title     = {{AgentO}: An Ontology for Modeling Agentic {AI} Systems},
  author    = {Ekelhart, Andreas and Kurniawan, Kabul and Ekaputra, Fajar J. and Kiesling, Elmar},
  booktitle = {Proceedings of the Extended Semantic Web Conference (ESWC)},
  year      = {2025},
  doi       = {10.5281/zenodo.18342624},
  url       = {https://w3id.org/agentic-ai/onto}
}
```

## Acknowledgments & License

Supported by the Department of Computer Science and Electronics, Universitas Gadjah Mada (Publication Funding Year 2026) and the Austrian Science Fund (FWF) [`10.55776/COE12`](https://doi.org/10.55776/COE12) (*Bilateral Artificial Intelligence — BILAI*). Released under [CC BY 4.0](LICENSE).
