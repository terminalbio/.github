<div align="center">

<h1>terminalbio</h1>

<p>Computational modeling, transcript-resolved genomics, and reproducible bioinformatics workflows.</p>

<p>
  <a href="https://terminalbio.com/">Website</a> ·
  <a href="https://terminalbio.com/biocompute/">Biocompute</a> ·
  <a href="https://terminalbio.com/applications/">Applications</a> ·
  <a href="https://terminalbio.com/xira40/">XIRA 2040</a> ·
  <a href="https://terminalbio.com/xira3/">XIRA3</a> ·
  <a href="https://terminalbio.com/kuiperhealth/">Kuiper Health</a> ·
  <a href="https://terminalbio.com/blog/">Blog</a> ·
  <a href="https://terminalbio.com/about/">About</a> ·
  <a href="mailto:support@terminalbio.com">support@terminalbio.com</a>
</p>

</div>

---

## Overview

terminalbio develops computational models and reproducible analysis pipelines for molecular biology. Work focuses on linking sequence, structure, and assay context directly to candidate design and experimental evaluation within traceable workflows.

```mermaid
flowchart LR
    A[Context<br/>Sequence · Structure · Assay] --> B[Model Layer<br/>BindFM · XUZU · RNX]
    B --> C[Evaluation<br/>Rank · Compare · Select]
    C --> D[Experiment<br/>Assay · Readout · Metadata]
    D -->|Feedback| A
```

---

## Systems & Prototypes

| System | Scope | Function | Status |
| :--- | :--- | :--- | :--- |
| [**Biocompute**](https://terminalbio.com/biocompute/) | Runtime & Model Operations | Connects biological inputs, specialist models, reproducible evaluation, and experimental readouts along a traceable path | In development (early stage) |
| **BindFM** | Molecular Interactions | Interaction-aware modeling across protein, nucleic acid, and small-molecule interfaces to prioritize candidate binders | Prototype |
| **XUZU** | Generative Design | Generative aptamer sequence design conditioned on target context and molecular diversity | Prototype (GitHub) |
| **RNX** | RNA Structure & Function | Links RNA sequence, secondary structure, and functional context to stability, activity, and measured response | Prototype |

---

## Active Research

### `nm-frameshift-project`

**Status:** Active · **Lead:** Hamza Abdullah (`terminalbio`)

A nine-phase computational pipeline (`phase1_gene_inventory.py` through `phase9_stats.py`) for **transcript-resolved frameshift annotation and splice-rescue benchmarking** in neuromuscular disease genes. The workflow evaluates pathogenic variants in isoform, tissue-expression, and protein-domain context to distinguish nonsense-mediated decay (NMD) trajectories from candidate rescue transcripts.

| Component | Implementation & Data |
| :--- | :--- |
| **Gene & Transcript Inventory** | Neuromuscular disease gene inventory mapped to `MANE` and `GENCODE` transcripts |
| **Variant Registry & Mapping** | Harmonized `ClinVar` and `gnomAD` variants with exon-class consequence mapping |
| **NMD & Domain Analysis** | Isoform-level NMD discordance checks and Stage 7 protein-domain impact evaluation |
| **Splice-Rescue Scoring** | Phase 8 `SpliceAI` scoring across candidate VCF variants (`35 / 38` scored; `3` unscored `SPEG` variants; `14` hits at `Δ score ≥ 0.2`) |
| **Tissue Splicing Validation** | `GTEx v11` skeletal muscle splicing and splice-junction validation |
| **Synthesis & Audit** | Unified synthesis (`synthesize_pipeline.py`) and independent verification (`mfs_cmh_audit.py`) reconciling MANE-Select frameshift (MFS) counts, NMD discordance, and bootstrap audits |

**Current Audited Notes**
- Observed isoform-level discordance of **41.2%** across analyzed contexts; restricted CDS-level mitigation is rare.
- **13** high-confidence Level 3 (`L3`) candidate rescue transcripts identified across genes including `ADAR`, `PPFIBP1`, `SPEG`, `INPP4A`, and `OTOF`.
- Ongoing curation for `SELENON`, `ORAI1`, and `VMA21`, which are excluded from selected MFS analyses.

---

## Application Tracks

From [terminalbio.com/applications](https://terminalbio.com/applications/):

| Track | Scope |
| :--- | :--- |
| **Binder & Aptamer Discovery** | Pair `BindFM` and `XUZU` to generate and prioritize focused, diverse candidate libraries for binding assays. |
| **Resistance Prediction** | Evaluate pathogen and therapeutic escape trajectories using sequence variation, clonal context, and fitness trade-offs. |
| **RNA Therapeutics** | Use `RNX` to link sequence motifs, splice context, and RNA structure to folding, stability, and functional readouts. |
| **Programmable Biology** | Connect genetic and molecular design iterations to experimental validation and pathway context. |

---

## Healthcare Infrastructure

### [Kuiper Health](https://terminalbio.com/kuiperhealth/)

**Status:** Early concept

A proposed architecture for portable health records, permissioned audit trails, and patient-directed record exchange:

1. **Patient:** Initiates a record request with an NFC Health Card or a QR code from the Patient App.
2. **Kuiper:** Verifies credentials and access permissions, retrieves the encrypted **FHIR** record, and logs the event on **Kuiper Chain**.
3. **Care Team:** Views the permitted summary and records the encounter.

- **Regional design studies:**
  - **Malaysia:** `MySejahtera`-compatible referral workflow across public, private, and virtual care.
  - **Indonesia:** `SATUSEHAT` exchange evaluation, offline-capable clinic access, and potential `BPJS` claims review workflow.
- **Planned roadmap:** `01. Foundation` (synthetic FHIR + ledger validation, *planned*) → `02. Product` (identity, QR/NFC prototype, *planned*) → `03. Pilot` (single-clinic handoff evaluation, *subject to approval*) → `04. Longer Term` (interoperability, offline access, telehealth, and consent-governed research).

---

## Research Programs

### [XIRA 2040](https://terminalbio.com/xira40/) *(2026–2040)*

Long-horizon research arc across molecular, cellular, tissue, and patient scales:

`Observe` → `Predict` → `Establish causality` → `Perturb` → `Program` → `Engineer resilience`

Optogenetics is treated as one enabling perturbation method for causal testing rather than the sole focus of the program or a near-term therapeutic claim.

| Window | Phase | Focus |
| :--- | :--- | :--- |
| **2026–2029** | Foundation | Model systems, baseline datasets, perturbation protocols, and reproducible pipelines |
| **2029–2032** | Integration | Optical perturbation paired with multiomic, electrophysiological, and spatial readouts |
| **2032–2036** | Experimental Control | Closed-loop and multiplexed control where specificity, measurement quality, and stability support it |
| **2036–2038** | Programmable Biology | Coordinated interventions aimed at defined cellular or tissue states |
| **2038–2040** | Frontier Biology | Evaluating engineered control and resilience in complex biological contexts |

### [XIRA3](https://terminalbio.com/xira3/) *(2026–2029)*

Three-year execution portfolio comprising **26 planned outputs** across four evidence tracks:

- **6 Systematic Reviews:** Senolytic biomarkers in experimental senescence; patient-derived organoids for monogenic disease mechanism validation; clonal and phenotypic heterogeneity in acquired solid-tumor resistance; spatial endpoints linking glial microenvironment to synaptic pathology; tissue and cell-type matching for RNA functional testing; optogenetic perturbation with single-cell and spatial profiling.
- **6 Scoping Reviews:** Including experimental ground truth for cell-state transition predictions and functional criteria for organoid maturation.
- **4 Systematic Reviews + Meta-Analyses:** Optogenetic stimulation and recording in human iPSC neural models; senolytic effects across experimental models; patient-derived organoid drug response versus matched clinical outcomes; electrophysiological and contractile maturation in cardiac organoids.
- **10 Original Research Studies:** Including allele-specific transcript abundance and rare heterozygous variants; molecular-dynamics features for missense variants in disordered regions; longitudinal single-cell multiomics of stress recovery in fibroblasts; perturbation mapping of senolytic sensitivity; lineage-resolved `EGFR` resistance adaptation; microbiome–metabolome relationships and inflammaging; and matrix stiffness/`YAP`/`TAZ` signaling during intestinal organoid repair.

---

## Notes & Writing

Published on [terminalbio.com/blog](https://terminalbio.com/blog/):

- [**Reading the Knee with AI**](https://terminalbio.com/blog/reading-the-knee-with-ai/) *(23 October 2026)* — Structured assessment across multi-sequence knee MRI planes while preserving distinctions among co-occurring findings.
- **Genetic counselling** *(19 October 2026, Hamza Abdullah)* — Overview of genetic counseling in interpreting inherited cancer risk, blood disorders, rare diseases, and pediatric genetic conditions.

---

## Maintainer

**Hamza Abdullah** — Founder, terminalbio  
Working across computational biology, clinical genomics, and transcript-resolved RNA therapeutics. Kaggle Silver Medalist — 89th of 1,867 teams, *Stanford RNA 3D Structure* competition (March 2026).

---

## Contact

- **Website:** [terminalbio.com](https://terminalbio.com/)
- **General & Support:** [support@terminalbio.com](mailto:support@terminalbio.com)
- **Collaboration & Inquiries:** [terminalbio.com/contact](https://terminalbio.com/contact/)

---

<div align="center">
  <sub>© 2026 terminalbio</sub>
</div>
