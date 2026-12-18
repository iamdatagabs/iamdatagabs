# Research focus: computational biomedicine, bioinformatics and rare diseases

## Current direction

The research direction under development is the use of computational and bioinformatics methods to investigate rare diseases, with emphasis on integrating molecular, genomic, transcriptomic, imaging, clinical and phenotypic evidence.

This document describes a research interest and a methodological roadmap. It does **not** claim that the repositories listed below already contain completed rare-disease studies, validated biomarkers, or clinical tools. The specific disease, cohort, biological question and experimental partners must be defined with the prospective supervisor and research group.

## Potential research questions

1. How can heterogeneous molecular and clinical evidence be integrated to prioritize candidate genes, pathways and disease mechanisms in a rare condition?
2. Which genomic or transcriptomic signatures are reproducible across independent datasets, and which are likely to reflect cohort, platform or batch effects?
3. Can phenotype-aware computational workflows improve the interpretation and prioritization of variants while preserving uncertainty and evidence provenance?
4. How can interpretable statistical and machine-learning methods support hypothesis generation when cohorts are small and class distributions are highly imbalanced?

These are candidate questions, not a finalized doctoral or master's project.

## Methodological toolkit

- **Data acquisition and provenance:** versioned access to public resources such as NCBI, GEO, ClinVar, gnomAD and disease/phenotype ontologies, subject to each resource's terms and release versions.
- **Bioinformatics:** variant annotation and prioritization, gene- and pathway-level analysis, transcriptomic quality control, enrichment analysis and reproducible workflows.
- **Biomedical data science:** careful cohort construction, missing-data analysis, confounder assessment, robust statistics, uncertainty quantification and interpretable models.
- **Small-cohort validation:** patient-level separation, nested validation where feasible, resampling with explicit limitations, sensitivity analysis, external validation and avoidance of data leakage.
- **Research software engineering:** tested pipelines, machine-readable manifests, environment pinning, data dictionaries, audit trails and transparent reports.

## Existing repositories: what they demonstrate

| Repository | Existing evidence | Relevance to the proposed direction | Boundary |
|---|---|---|---|
| [AKStats](https://github.com/iamdatagabs/akstats) | Reproducible variant/pathway summaries and an NCBI GEO retrieval and transcriptomics audit workflow. | Closest current foundation for bioinformatics, molecular data provenance and cohort-aware analysis. | Current case study is actinic keratosis/cutaneous squamous cell carcinoma, not a rare-disease cohort. |
| [NeuralRepo](https://github.com/iamdatagabs/neuralrepo) | Experimental deep-learning workflows for heterogeneous medical images, generalization and efficient models. | Methods for biomedical image analysis and robust modeling that could be adapted to suitable rare-disease data. | Existing datasets do not establish performance in rare diseases. |
| [CarbonApp](https://github.com/iamdatagabs/carbonapp) | NIR spectroscopy, grouped validation, spectral stability, uncertainty and model interpretability. | Transferable methodological experience in high-dimensional signal/spectral analysis. | Environmental soil spectroscopy; not biomedical data. |
| [PerfusionLab](https://github.com/iamdatagabs/perfusion_lab) | Computational physiology, time-series signals, numerical simulation and sensitivity analysis. | Complementary mechanistic modeling and software engineering. | Cardiovascular physiology prototype; not bioinformatics or a rare-disease study. |
| [SPLEEN](https://github.com/iamdatagabs/spleen) | Reduced-order physiological simulation, uncertainty and sensitivity workflows. | Complementary experience in mechanistic modeling and computational experimentation. | Splanchnic perfusion prototype; not a rare-disease study. |

## Research safeguards

- Public datasets must be cited and versioned; their licenses and access conditions must be checked.
- Human genomic and phenotypic data can be identifying even after direct identifiers are removed. No sensitive or controlled patient data should be committed to a public repository.
- Clinical or molecular labels must not be inferred from filenames, sample order or incomplete metadata.
- Small sample size does not justify treating technical replicates or repeated measurements as independent participants.
- A model's discrimination, calibration or feature importance does not establish causality, clinical utility or a validated biomarker.
- Any clinical translation requires appropriate ethics review, lawful data access, analytical validation and independent evaluation.

## Next research decisions

1. Select a rare-disease area and a clinically meaningful knowledge gap with the supervisor.
2. Determine whether the project is primarily genomic, transcriptomic, phenotype-driven, imaging-based, or integrative.
3. Confirm accessible datasets, sample sizes, metadata quality, consent/ethics conditions and validation opportunities.
4. Define a prespecified analysis plan and baseline methods before model development.
5. Build a disease-specific repository only after the scientific question and data governance are established.

## Positioning

The intended contribution is computational and methodological: connecting biomedical questions to reproducible bioinformatics, statistical analysis, interpretable machine learning and research software. Biological interpretation and clinical relevance must remain collaborative with domain researchers.
