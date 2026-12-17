# Molecular evidence, predictive reliability, and cancer genomics

*Early-career bioinformatics researcher developing towards computational oncology.*

Cancer models are useful only when their signals survive more than one test: comparison with established clinical information, evaluation beyond the cohort in which they were developed, and scrutiny of what the underlying molecular measurements can actually support.

My current work centres on public cancer-cohort analysis, survival modelling and cancer genomics. I am particularly interested in evaluating the incremental prognostic contribution of molecular features, understanding where performance changes across cohorts, and communicating uncertainty rather than treating a promising result as established evidence.

## Selected research

### 01 — Baseline plasma ctDNA and survival in advanced NSCLC

**Does baseline plasma ctDNA add prognostic information beyond routine clinical variables?**

A retrospective analysis of a public cBioPortal cohort comparing clinical-only, ctDNA-only and combined Cox models. The project includes repeated cross-validation, patient-level bootstrap comparisons, time-dependent discrimination, calibration, decision-curve analysis and a geographic MSK-to-Sydney hold-out.

**Reported result:** the combined model improved cross-validated C-index over the clinical baseline (0.652 to 0.703; paired bootstrap gain +0.051, 95% CI +0.032 to +0.071). The geographic hold-out gain was smaller (+0.025; 95% CI −0.024 to +0.074), so external evidence remains inconclusive.

[Repository and methods](https://github.com/Nadeem786087/ctdna-nsclc-survival)

### 02 — Multi-omics features and breast cancer prognosis

**Do molecular features add prognostic information beyond clinical covariates, and does that contribution transfer across cohorts?**

An exploratory project integrating molecular and clinical information across TCGA-BRCA, METABRIC and GEO GSE20685. The current project summary reports endpoint-dependent results: a modest improvement for breast-cancer-specific survival in METABRIC, no improvement for overall survival there, and underperformance against the clinical baseline in the TCGA hold-out.

This is an exploratory computational project—not a publication, preprint, established biomarker or uniformly successful external validation.

[Repository and analysis](https://github.com/Nadeem786087/BRCA-MultiOmics-Prognosis)

### 03 — QuantaLeaf: quantum-classical learning for potato leaf disease

An undergraduate project exploring ResNet50 feature extraction, PCA and simulated Qiskit quantum kernels for plant-leaf image classification. It provides evidence of experience with feature engineering, matched model comparisons and interpretability methods; it is not cancer research.

The reported quantum-kernel results are simulation-based, and no quantum advantage is claimed.

[Repository and project documentation](https://github.com/Nadeem786087/QuantaLeaf)

## Research interests

**Primary:** computational oncology · cancer genomics · molecular biomarkers · prognostic modelling · survival analysis · external validation · statistical learning.

**Developing:** multi-omics integration · somatic variant interpretation · cancer transcriptomics · explainable machine learning · computational pathology.

## Computational approach

Python · R (developing) · survival modelling · Cox regression · scikit-learn · TensorFlow/Keras · PyTorch · cBioPortal · TCGA/GDC · METABRIC · GEO · NCBI SRA · Galaxy · Geneious · ANNOVAR · Ensembl VEP · SHAP · Grad-CAM · Git/GitHub.

Tools listed here reflect a mixture of project use and developing experience; they should not be read as equal levels of proficiency.

## Research motivation

My long-term goal is to develop advanced research expertise and contribute to stronger cancer research and specialised oncology capacity serving Koh-e-Suleman, Taunsa and the wider Dera Ghazi Khan region of South Punjab, Pakistan. I see rigorous, transferable cancer research as one part of a broader effort to improve access to specialised diagnosis, treatment and research infrastructure.

---

*This portfolio documents early-career project work and developing research interests. It does not represent clinical validation, clinical deployment or peer-reviewed publication unless explicitly stated.*
