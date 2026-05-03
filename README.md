# Breast Cancer Epigenetic Aging, Immune Profiling, and Multi-Omics Classification

> A group data science project that studies whether epigenetic age acceleration, immune deconvolution scores, gene expression, and DNA methylation features can help classify PAM50 breast cancer subtypes.

<p align="left">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.10%2B-3776AB.svg?logo=python&logoColor=white">
  <img alt="R" src="https://img.shields.io/badge/R-4.0%2B-276DC3.svg?logo=r&logoColor=white">
  <img alt="Jupyter" src="https://img.shields.io/badge/Jupyter-Notebooks-F37626.svg?logo=jupyter&logoColor=white">
  <img alt="Project" src="https://img.shields.io/badge/Project-BRCA%20Multi--Omics-7A4EAB.svg">
</p>

## Project Overview

Breast cancer is biologically heterogeneous, and PAM50 subtypes such as Basal, Luminal A, and Luminal B can differ in prognosis, immune activity, and molecular regulation. This project builds an end-to-end analysis pipeline for BRCA samples that combines:

- epigenetic age acceleration derived from DNA methylation clocks
- immune deconvolution features from tumor-immune profiling
- RNA expression and methylation-based multi-omics features
- machine learning models for subtype classification

The central question is whether aging-related methylation signals and immune context add useful predictive information for distinguishing breast cancer subtypes.

## Analysis Workflow

```mermaid
flowchart LR
    A[TCGA BRCA inputs] --> B[Clinical and sample preprocessing]
    A --> C[RNA expression preprocessing]
    A --> D[DNA methylation preprocessing]
    D --> E[Epigenetic age and age acceleration]
    C --> F[Multi-omics feature matrix]
    E --> F
    B --> F
    F --> G[Immune score integration]
    G --> H[Subtype classification]
    H --> I[Model evaluation and biological interpretation]
```

## What This Repository Contains

This repository is organized as a reproducible analysis project. The notebooks walk through preprocessing, feature creation, statistical analysis, immune scoring, classification, and annotation. The R scripts provide supporting utilities for TCGA download, sample matching, subtype labeling, and epigenetic age processing.

| Area | Purpose |
|---|---|
| `notebooks/` | Main analysis notebooks and final reports |
| `scripts/` | R helper scripts for TCGA data preparation and subtype processing |
| `requirements.txt` | Python dependencies for the notebook workflow |
| `README.md` | Project overview, setup notes, and repository guide |

## Repository Structure

```text
.
|-- notebooks/
|   |-- 01a_data_preprocessing.ipynb
|   |-- 01b_rna_preprocessing.ipynb
|   |-- 01c_methylation_preprocessing.ipynb
|   |-- 02a_delta_age_calculation.ipynb
|   |-- 02b_epigenetic_age_statistical_analysis.rmd
|   |-- 03_immune_score.ipynb
|   |-- 05_multiclass_classification.ipynb
|   |-- 06_annotation.Rmd
|   |-- 06(b)_Annotation.pdf
|   `-- EpigeneticAge_statistical_Analysis.pdf
|-- scripts/
|   |-- 01_download_tcga.R
|   |-- 02_merge_matched_data.R
|   |-- 03_tcga_subtype.R
|   `-- 04_epigenetic_age.R
|-- requirements.txt
`-- README.md
```

## Notebook Guide

| Notebook | Role in the analysis |
|---|---|
| `01a_data_preprocessing.ipynb` | Cleans clinical and sample metadata, harmonizes IDs, and prepares matched BRCA samples. |
| `01b_rna_preprocessing.ipynb` | Processes RNA expression data and prepares gene-level features. |
| `01c_methylation_preprocessing.ipynb` | Cleans methylation data, handles missing values, and prepares CpG-level features. |
| `02a_delta_age_calculation.ipynb` | Computes DNA methylation age estimates and derives epigenetic age acceleration features. |
| `02b_epigenetic_age_statistical_analysis.rmd` | Tests and visualizes relationships between subtype labels and age acceleration metrics. |
| `03_immune_score.ipynb` | Integrates immune deconvolution outputs and prepares immune feature sets. |
| `05_multiclass_classification.ipynb` | Trains and evaluates multiclass models for Basal, Luminal A, and Luminal B subtype classification. |
| `06_annotation.Rmd` | Adds biological interpretation, annotation, and report-ready outputs. |

## Quick Start

Clone the repository and create a Python environment:

```bash
git clone https://github.com/a-nadeem9/brca-epigenetic-age-acceleration-immune-multiomics-classifier.git
cd brca-epigenetic-age-acceleration-immune-multiomics-classifier

conda create -n brca-aging-omics python=3.10 -y
conda activate brca-aging-omics
pip install -r requirements.txt
```

Launch the notebooks:

```bash
jupyter lab
```

The R scripts and R Markdown reports require R 4.0 or newer. Install any missing R packages before running the `.R` or `.Rmd` files.

## Project Team

This was completed as a group project. Git history and repository contribution metadata include:

- Adina Nadeem (`a-nadeem9`)
- Prithvi Rajan R (`prithvirajanR`)
- `kompal123`

## References

1. Karim et al. Epigenetic Ageing and Breast Cancer Risk: A Systematic Review. *Cancer Medicine* (2024).
2. Horvath S. DNA methylation age of human tissues and cell types. *Genome Biology* (2013).
3. Levine ME et al. An epigenetic biomarker of aging for lifespan and healthspan. *Aging* (2018).
4. Lu AT et al. DNA methylation GrimAge strongly predicts lifespan and healthspan. *Aging* (2019).
5. Starnawska A et al. Evaluation of epigenetic age acceleration scores and their associations with phenotypes. *Genes* (2023).
6. Snell LM et al. Evidence of accelerated epigenetic aging of breast tissues in breast cancer. *Breast Cancer Research* (2022).
