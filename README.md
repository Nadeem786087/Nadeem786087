<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
    <img alt="Muhammad Nadeem: computational oncology, cancer genomics and survival modelling" src="assets/header-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="#selected-research-projects">Projects</a> &nbsp;·&nbsp;
  <a href="#methods-and-tools">Methods</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/mnadeembioinfo/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:muhmmad.nadeem.bioinfo@gmail.com">Email</a>
</p>

## Does a molecular signal still mean something outside the cohort that produced it?

Prognostic models in cancer often look convincing where they were built, then weaken on another platform, in another hospital or in another population. Many also add little to variables clinicians already record. I am a recent bioinformatics graduate learning to test this carefully: building survival and classification models from somatic mutations, copy number and expression, comparing them with plain clinical baselines, evaluating them on independent cohorts, and reporting the result as it comes out, including when the gain is small.

My practical work so far is in cancer genomics and computational oncology: public-cohort survival modelling, and a first end-to-end sequencing analysis from raw reads to candidate variants. Next I want to go deeper into multi-omics integration, variant interpretation and, later, computational pathology, which I have not yet worked on in practice. Large public cancer genomic resources contain comparatively few South Asian patients, so it is rarely clear how well molecular models built from them transfer; I would like to understand that question properly.

<table>
  <tr><td><b>Background</b></td><td>BSc Bioinformatics, Government College University Faisalabad, Pakistan (2022–2026)</td></tr>
  <tr><td><b>Interests</b></td><td>Prognostic biomarkers · somatic variation · multi-omics survival modelling · external validation · interpretable machine learning</td></tr>
  <tr><td><b>Experience</b></td><td>Cancer Genomics Intern, GENOMAC Institute (remote), Feb–Apr 2026 · Machine Learning Intern, K2X Tech, Jul–Sep 2025</td></tr>
</table>

---

## Selected research projects

### 1 · Does baseline plasma ctDNA add prognostic information in advanced NSCLC?

<table>
  <tr><td width="150"><b>Repository</b></td><td><a href="https://github.com/Nadeem786087/ctdna-nsclc-survival"><code>ctdna-nsclc-survival</code></a></td></tr>
  <tr><td><b>Question</b></td><td>Does a baseline plasma ctDNA profile improve overall-survival prediction beyond routine clinical variables?</td></tr>
  <tr><td><b>Dataset</b></td><td>Public cBioPortal cohort <code>nsclc_ctdx_msk_2022</code>: 1,102 patients with a QC-passed baseline sample (977 MSK, 125 Sydney) and 606 deaths. Clonal-haematopoiesis genes were removed before building mutation features.</td></tr>
  <tr><td><b>Methods</b></td><td>Ridge-penalised Cox models on clinical, ctDNA-only and combined feature sets; preprocessing fitted inside each cross-validation fold; repeated cross-validation, bootstrap intervals, time-dependent AUC, Brier scores, calibration, decision-curve analysis and a train-on-MSK, test-on-Sydney hold-out.</td></tr>
  <tr><td><b>Main result</b></td><td>Cross-validated C-index rose from 0.652 (clinical) to 0.703 (clinical + ctDNA); the bootstrap gain was +0.051 (95% CI +0.032 to +0.071). On the 125-patient hold-out the point estimate was +0.025 (0.658 to 0.683), but the model-wise intervals overlap heavily, so I treat the external evidence as inconclusive.</td></tr>
  <tr><td><b>Limitations</b></td><td>Survival is measured from diagnosis without left truncation, so survivor effects remain (previously treated patients appear to live longer). Age is current age, with about a third missing and imputed. Research use only; no clinical claim.</td></tr>
  <tr><td><b>My contribution</b></td><td>Study design, implementation and analysis in a single-author repository. Running the canonical script regenerates the reported tables.</td></tr>
</table>

### 2 · Do copy-number, mutation and pathway features improve breast cancer survival prediction? *(draft manuscript, not peer-reviewed)*

<table>
  <tr><td width="150"><b>Repository</b></td><td><a href="https://github.com/Nadeem786087/BRCA-MultiOmics-Prognosis"><code>BRCA-MultiOmics-Prognosis</code></a></td></tr>
  <tr><td><b>Question</b></td><td>Does a molecular signature developed on TCGA-BRCA add to clinical covariates when applied unchanged to independent cohorts and platforms?</td></tr>
  <tr><td><b>Dataset</b></td><td>Public TCGA-BRCA (n = 994; 795 discovery, 199 hold-out), METABRIC (n = 1,865) and GEO GSE20685 (n = 327).</td></tr>
  <tr><td><b>Methods</b></td><td>Univariate screening and elastic-net Cox modelling on the TCGA discovery set; late fusion with age and stage; comparison with clinical-only models and re-trained 15-gene and PAM50-style panels; paired bootstrap tests, calibration, decision-curve analysis and missing-modality tests.</td></tr>
  <tr><td><b>Main result</b></td><td>The integrated model improved breast-cancer-specific survival discrimination in METABRIC (ΔC-index about +0.04, bootstrap interval excluding zero). It did not improve overall survival there, and it underperformed the clinical baseline in the 199-patient TCGA hold-out. This is a modest, endpoint-dependent result.</td></tr>
  <tr><td><b>Limitations</b></td><td>The all-TCGA cross-validated estimate is optimistic because gene screening used the discovery patients, so the hold-out and external cohorts are the informative comparisons. Overall and disease-specific survival are different endpoints, and the hold-out is small.</td></tr>
  <tr><td><b>My contribution</b></td><td>Cohort harmonisation, modelling pipeline, benchmarking and figures; manuscript in preparation.</td></tr>
</table>

### 3 · Candidate variants on chromosome 17 in public breast cancer sequencing runs

<table>
  <tr><td width="150"><b>Context</b></td><td>GENOMAC Institute remote internship, February–April 2026 (report available on request)</td></tr>
  <tr><td><b>Question</b></td><td>What sequence variation is visible on chromosome 17, including <i>BRCA1</i> and <i>TP53</i>, in public breast cancer sequencing runs?</td></tr>
  <tr><td><b>Dataset</b></td><td>NCBI SRA runs ERR2819991, ERR2819990 and ERR2819980. An initial pancreatic cfDNA run (SRR35758662) was abandoned because the assembly was poor.</td></tr>
  <tr><td><b>Methods</b></td><td>Quality control, trimming and SPAdes assembly in Galaxy; alignment to a chromosome 17 reference, variant calling, ORF identification and annotation in Geneious; variant-type summaries in Tableau and ClustVis.</td></tr>
  <tr><td><b>Main result</b></td><td>A catalogue of candidate SNPs, indels and tandem repeats, summarised by variant type. My first complete pass from raw reads to variant tables.</td></tr>
  <tr><td><b>Limitations</b></td><td>I treat every call as a candidate variant: without matched normal samples, somatic and germline variants cannot be separated, and variant counts are not functional or clinical evidence.</td></tr>
  <tr><td><b>My contribution</b></td><td>I carried out the workflow end to end as an intern.</td></tr>
</table>

### 4 · QuantaLeaf: a fair test of quantum kernels, with interpretability *(plant pathology, not cancer research)*

<table>
  <tr><td width="150"><b>Repository</b></td><td><a href="https://github.com/Nadeem786087/QuantaLeaf"><code>QuantaLeaf</code></a> · BSc final-year project, supervised by Dr. Muhammad Shahid</td></tr>
  <tr><td><b>Question</b></td><td>With identical input features, does a quantum-kernel SVM behave differently from classical classifiers, and can kernel–target alignment anticipate which feature map will work?</td></tr>
  <tr><td><b>Dataset</b></td><td>2,152 potato leaf images in three classes.</td></tr>
  <tr><td><b>Methods</b></td><td>ResNet50 features reduced by PCA to nine components to match a nine-qubit statevector simulation in Qiskit; Z, ZZ and PauliX feature maps against SVM, random forest and k-NN baselines; Grad-CAM on ResNet50 and SHAP on a random-forest surrogate; Streamlit app.</td></tr>
  <tr><td><b>Main result</b></td><td>Fine-tuned ResNet50 reached 99.30% on its validation split (428/431). On an identical 150-train / 60-test subset the PauliX QSVM scored 90.0%, the same as a classical RBF SVM; the ZZ map scored 53.3%. Kernel–target alignment tracked QSVM accuracy across the three kernels (r = 0.996, n = 3, exploratory).</td></tr>
  <tr><td><b>Limitations</b></td><td>Quantum results are simulated, from one 60-sample test subset; no quantum advantage is claimed.</td></tr>
  <tr><td><b>My contribution</b></td><td>Design, implementation, evaluation and thesis. Relevant to my development here for the evaluation discipline: matched baselines, confidence intervals and honest comparison.</td></tr>
</table>

---

## Methods and tools

<table>
  <tr><th align="left" width="210">Purpose</th><th align="left">Used in completed projects</th></tr>
  <tr><td>Survival modelling</td><td><code>lifelines</code>, <code>scikit-survival</code>: Cox and elastic-net Cox models, C-index, time-dependent AUC, integrated Brier score, Kaplan–Meier, bootstrap tests, decision-curve analysis</td></tr>
  <tr><td>Genomic data and workflows</td><td>NCBI SRA, Galaxy, SPAdes, Geneious; cBioPortal, TCGA, METABRIC, GEO</td></tr>
  <tr><td>Machine learning</td><td>Python, <code>scikit-learn</code>, PyTorch, TensorFlow/Keras, Qiskit (simulation)</td></tr>
  <tr><td>Interpretability</td><td>SHAP, Grad-CAM, permutation importance</td></tr>
  <tr><td>Reproducibility</td><td>Git/GitHub, pinned requirements, Streamlit, TRIPOD+AI reporting checklist</td></tr>
</table>

**Currently learning:** R and Bioconductor, Bash and Linux workflows, workflow managers (Nextflow/nf-core), and variant interpretation in cancer genomics.

---

## Contact

I am glad to discuss methods, limitations or collaboration.

<p>
  <a href="https://www.linkedin.com/in/mnadeembioinfo/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:muhmmad.nadeem.bioinfo@gmail.com">muhmmad.nadeem.bioinfo@gmail.com</a> &nbsp;·&nbsp;
  <a href="https://github.com/Nadeem786087">GitHub</a>
</p>
