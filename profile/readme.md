<div align="center">

**Open foundation models for computational biology.**  
*Every atom. One language. Always open.*

---

[![Website](https://img.shields.io/badge/Website-terminalbio.io-00f0b4?style=flat-square&logo=googlechrome&logoColor=black)](https://terminalbio.com)
[![License](https://img.shields.io/badge/License-MIT-00f0b4?style=flat-square)](https://opensource.org/licenses/MIT)
[![Python](https://img.shields.io/badge/Python-3.10%2B-00f0b4?style=flat-square&logo=python&logoColor=black)](https://python.org)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0%2B-00f0b4?style=flat-square&logo=pytorch&logoColor=black)](https://pytorch.org)
[![Kaggle](https://img.shields.io/badge/Kaggle-Silver_Medal_%F0%9F%A5%88-00f0b4?style=flat-square&logo=kaggle&logoColor=black)](https://github.com/iamhamzaabdullah/RNX)

</div>

---

## The Problem

Every serious attempt at universal binding prediction hits the same wall: **incompatible representation spaces.**

ESM-C lives in protein sequence space. Small molecule encoders live in SMILES graph space. RNA models live in covariance structure space. When you stack these together and call it "universal," you're not unifying anything — you're building a routing table.

**terminalBio takes the only principled approach:** represent every molecular entity — protein, RNA, DNA, small molecule — as the same thing it actually is: a graph of atoms in 3D space. One encoder. Shared weights. Universal representation.

> *A protein carbon and an RNA carbon pass through identical learned transformations. This is not a design constraint. This is the entire point.*

---

## Models

<table>
<thead>
<tr>
<th width="120">Model</th>
<th>What It Does</th>
<th>Key Architecture</th>
<th>Scale</th>
<th>Status</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="https://github.com/iamhamzaabdullah/BindFM"><strong>BindFM</strong></a></td>
<td>Universal binding prediction across <strong>all 5 molecular modalities</strong> — affinity (Kd), 3D structure, and de novo binder generation from a single shared-weight model</td>
<td>SE(3)-equivariant EGNN encoder → PairFormer trunk (32L) → three co-trained heads (Affinity · Structure · Generative)</td>
<td>~380M params (full) · ~2.1M (small)</td>
<td><img src="https://img.shields.io/badge/v0.1-Released-00f0b4?style=flat-square" alt="Released"/></td>
</tr>
<tr>
<td><a href="https://github.com/iamhamzaabdullah/xuzu"><strong>XUZU</strong></a></td>
<td><em>X-modal Unified Zero-shot Universal</em> aptamer language model — de novo DNA and RNA aptamer design against any protein target, no SELEX data required</td>
<td>FEBI transformer blocks + RJ graph attention → D3PM discrete diffusion decoder → GER self-refinement loop (REINFORCE → lower Kd)</td>
<td>~7.5M params · 14 token types · 100 diffusion steps</td>
<td><img src="https://img.shields.io/badge/v1.0.0-Released-b48fff?style=flat-square" alt="Released"/></td>
</tr>
<tr>
<td><a href="https://github.com/iamhamzaabdullah/RNX"><strong>RNJ / RNX</strong></a></td>
<td>RNA 3D structure prediction — dual-source template search + RNet2 embeddings + Protenix (AlphaFold3) with TM-aware ranking and geometry-aware refinement</td>
<td>Template-based modeling + targeted Protenix inference + Kabsch-blend geometry pipeline</td>
<td>Kaggle-first · Jupyter + Python</td>
<td><img src="https://img.shields.io/badge/%F0%9F%A5%88_Silver_Medal-89th_%2F_1%2C897_teams-ffd166?style=flat-square" alt="Silver Medal"/></td>
</tr>
</tbody>
</table>

---

## Architecture at a Glance

---

## Binding Modalities — BindFM Coverage

| # | Modality | Examples |
|---|----------|----------|
| 1 | **Protein ↔ Small Molecule** | Drug-target, covalent inhibitors, fragments |
| 2 | **Protein ↔ Protein** | PPI inhibitors, antibody-antigen, SKEMPI2 ΔΔG |
| 3 | **Protein ↔ Nucleic Acid** | RNA-binding proteins, CRISPR-Cas9, splicing factors |
| 4 | **Nucleic ↔ Small Molecule** | Aptamer-drug binding, riboswitches, G-quadruplex ligands |
| 5 | **Nucleic ↔ Nucleic** | siRNA-mRNA, aptamer secondary structure, miRNA targeting |

> **Full modified aptamer support** — LNA, 2'F, 2'OMe, phosphorothioate, FANA, morpholino through explicit modification tokens. Not as special cases. Through the universal atom representation.

---

## Landscape

| System | Modalities | Affinity | Structure | Generation | Aptamers | Open |
|--------|-----------|----------|-----------|------------|----------|------|
| **BindFM** | **All 5** | ✅ | ✅ | ✅ | ✅ modified | ✅ |
| AlphaFold3 | Protein+SM+NA | ❌ | ✅ | ❌ | partial | ❌ |
| Boltz-2 | Protein+SM | ✅ | ✅ | ❌ | ❌ | ✅ |
| DiffDock | Protein+SM | ❌ | ✅ | ❌ | ❌ | ✅ |
| AptaBLE | Aptamer+Protein | partial | ❌ | ❌ | ✅ | ✅ |
| RoseTTAFold-AA | Protein+SM+NA | ❌ | ✅ | ❌ | partial | ✅ |

---

## Quick Start

```bash
git clone https://github.com/iamhamzaabdullah/BindFM.git
cd BindFM
pip install torch numpy scipy biopython   # minimal (CPU)
pip install -r requirements.txt           # full (GPU)
python3 quickstart.py --device cpu --size small --skip-training
```

```python
from inference.api import BindFMPredictor
from model.bindfm import BindFMConfig, BindFM

predictor = BindFMPredictor.from_config(BindFMConfig.small())

# Predict binding affinity — any two molecules, any modality
result = predictor.predict_affinity(
    binder="GGTTGGTGTGGTTGG",          # thrombin DNA aptamer
    target="MKTLLLTLVVVTIVCLDLGYT",    # thrombin (fragment)
)
# → Kd: 8.4 nM  |  P(bind): 0.912  |  t½: 18.7 min

# Design aptamers against any target — no SELEX required (XUZU)
candidates = predictor.generate_binders(
    target="KPC-2 beta-lactamase",
    modality="RNA",
    n_candidates=100,
    target_kd_nM=10.0,
)
```

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/iamhamzaabdullah/BindFM/blob/main/notebooks/BindFM_MicroRun.ipynb)  
*~40 min on a free T4 — trains the small model end-to-end through all 4 curriculum stages.*

---

## Design Principles

**No borrowed encoders.**  
Every model is built from scratch. ESM-C, Evo2, RNA-FM — all learned representations shaped by evolutionary signals, not binding physics. Inheriting them means inheriting the wrong inductive biases at every modality boundary crossing.

**One representation space.**  
A protein carbon and an RNA carbon are both carbons. They should live in the same learned embedding space. In BindFM, they do — because they pass through the exact same encoder weights.

**Physics over benchmarks.**  
Molecular biology is a unified physics problem. We build models that reflect that — not models optimized to climb individual leaderboards in isolation.

**Always open.**  
All models released under MIT license. Science only advances by building on prior work. That only works if the work is actually accessible.

---

## Recognition

<div align="center">

🥈 **Kaggle Silver Medal** · Stanford RNA 3D Folding Part 2  
**89th out of 1,897 teams** worldwide · Awarded March 26, 2026  
[View Repository →](https://github.com/iamhamzaabdullah/RNX)

</div>

---

## Citation

```bibtex
@software{bindfm2026,
  author      = {Abdullah, Hamza},
  title       = {{BindFM}: Universal Biomolecular Binding Foundation Model},
  year        = {2026},
  institution = {terminalBio},
  url         = {https://github.com/iamhamzaabdullah/BindFM},
  note        = {SE(3)-equivariant · atom-level · five binding modalities · from scratch}
}
```

---

<div align="center">

**[terminalbio.io](https://terminalbio.io)** · **[BindFM](https://github.com/iamhamzaabdullah/BindFM)** · **[XUZU](https://github.com/iamhamzaabdullah/xuzu)** · **[RNJ / RNX](https://github.com/iamhamzaabdullah/RNX)**

Built by [Hamza Abdullah](https://github.com/iamhamzaabdullah) · MIT License · Independent Research  
*Every atom speaks the same language.*

</div>
