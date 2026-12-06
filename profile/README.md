<div align="center">

# RingAvity

**Evidence-Grounded AI Platform & Structure-Dynamics Toolkit for Plant Aromatic Enzyme Engineering**

[![Live Platform](https://img.shields.io/badge/Live%20Platform-ringavity.org-0f766e?style=for-the-badge&logo=googlechrome&logoColor=white)](https://ringavity.org)
[![MCP Compatible](https://img.shields.io/badge/Protocol-MCP%20Ready-1d4ed8?style=for-the-badge)](https://ringavity.org)
[![Knowledge Graph](https://img.shields.io/badge/Literature%20KG-59%2C772%20Articles-0369a1?style=for-the-badge)](https://ringavity.org)
[![License](https://img.shields.io/badge/License-MIT-475569?style=for-the-badge)](#license)

*Unifying curated plant benzenoid/phenylpropanoid knowledge graphs, deterministic sequence-indexed mutagenesis guardrails, cofactor-constrained holo-state structure prediction, active-site docking, and catalytic Near-Attack Conformation (NAC) molecular dynamics.*

</div>

---

## Why RingAvity?

Designing high-activity catalytic enzymes for horticultural floral scent and plant aromatic natural products (benzenoids, phenylpropanoids, flavonoids, and monolignols) faces three persistent failure modes when relying on standalone general-purpose LLMs or apo-state structural workflows:

1. **Knowledge cutoff & citation hallucination** on non-model horticultural and long-tail plant enzymes.
2. **Residue-coordinate & cofactor blindness**, where ungrounded mutation proposals drift off real UniProt sequences, violate catalytic cores, or omit mandatory cofactors (SAM, UDP-sugars, NADPH, heme, MIO, CoA).
3. **Static docking false positives**, where cofactor-free docking invades cofactor pockets and static scores fail to reject catalytically non-productive decoys.

**RingAvity** resolves these bottlenecks through a closed-loop, evidence-bound pipeline:

```text
User Query / Enzyme Target (Web UI or MCP Client)
        │
        ▼
┌──────────────────────────────────────────────────────────────┐
│ M1 · Domain Knowledge Graph & Provenance Engine              │
│  • 59,772 curated plant aromatic articles · 889,983 vectors  │
│  • 371,172 structured assertions · 193,675 PMN/Rhea rxns     │
│  • Strict DOI provenance guard (zero fabricated citations)   │
└──────────────────────────────────────────────────────────────┘
        │
        ▼
┌──────────────────────────────────────────────────────────────┐
│ M2 · Deterministic Sequence- & Cofactor-Constrained Design   │
│  • Exact UniProt residue indexing & catalytic-core freezing  │
│  • Mandatory cofactor locking & second-shell hotspot filter  │
└──────────────────────────────────────────────────────────────┘
        │
        ▼
┌──────────────────────────────────────────────────────────────┐
│ M3 · Three-Stage Holo Physics Funnel                         │
│  • Stage 1: Cofactor-bound Holo co-folding (Boltz-2.1)       │
│  • Stage 2: Holo active-site pocket docking (GNINA CNN/Vina) │
│  • Stage 3: Catalytic NAC molecular dynamics (OpenMM 8 CUDA) │
└──────────────────────────────────────────────────────────────┘
```

---

## Repositories

| Repository | Description | Status |
|---|---|---|
| [`RingAvity/RingAvity`](https://github.com/RingAvity/RingAvity) | Core web platform, KG-RAG & M2 mutagenesis engine, MCP server, and cloud GPU compute adapter | Active |
| [`RingAvity/RingAvity-Benchmarks`](https://github.com/RingAvity/RingAvity-Benchmarks) | Reproducible dry-lab benchmark suite, evaluation scripts, Crossref DOI audit, structural datasets, and interactive results viewer | Active |

---

## Core Capabilities & Open Standards

- **Web Workbench**: Interactive exploration of plant aromatic pathways, literature evidence tables, 3D holo-complex viewers, and rational mutant shortlisting at [ringavity.org](https://ringavity.org).
- **Model Context Protocol (MCP)**: Expose RingAvity's verified plant enzymology knowledge graph and structural tools directly to external AI coding and research assistants.
- **Model-Agnostic Transferable Architecture**: Decouples verified KG/reaction grounding and M2 deterministic sequence/cofactor guardrails from the backbone LLM—supporting frontier and cost-efficient open/commercial models alike.
- **Responsible Scope**: Purpose-built and domain-bounded for benign plant secondary metabolism, horticultural aroma/pigment biosynthesis, and sustainable biocatalysis.

---

## Citation & Affiliation

Developed by the **Floral Scent & Ornamental Plant Molecular Biology Team** in collaboration with **College of Life Sciences & Software Engineering, Fujian Normal University (FNU) / Fujian Agriculture and Forestry University (FAFU)**, Fuzhou, China.

If you use RingAvity, its benchmark datasets, or its MCP tools in your research, please cite our accompanying manuscript *(manuscript in preparation; Zenodo archive DOI to be linked upon release)*.

## License

Unless otherwise noted in individual repositories, source code is released under the **MIT License** and curated benchmark datasets under **CC-BY 4.0**.
