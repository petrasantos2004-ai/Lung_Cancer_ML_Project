# Lung Cancer Subtype Classification (LUAD vs LUSC)

This repository contains a machine learning workflow for classifying two lung cancer subtypes — LUAD (Adenocarcinoma) and LUSC (Squamous Cell Carcinoma) — using RNA-Seq gene expression data from The Cancer Genome Atlas (TCGA).  
The project evaluates multiple machine learning models, performs feature selection, dimensionality reduction, and identifies potential biomarker genes relevant to subtype classification.

---

## Overview

The workflow includes:

- Gene alignment and preprocessing
- Variance filtering (bottom 10% removed)
- Feature selection using ANOVA F-tests (k=500)
- PCA exploratory analysis
- Stratified 70/15/15 dataset split (train/validation/test)
- Hyperparameter tuning using grid search with 5-fold cross-validation
- Evaluation using accuracy, ROC-AUC, and confusion matrices
- SHAP-based interpretability and biomarker scoring

---

## Model Performance Summary

| Model | Test Accuracy | Test ROC-AUC |
|-------|---------------|--------------|
| Elastic-Net Logistic Regression | ~0.95 | ~0.986 |
| Linear SVM (Calibrated) | ~0.95 | ~0.989 |
| Random Forest | ~0.95 | ~0.986 |
| XGBoost | ~0.96 | 0.991 |

Compact models using only 10–50 top-ranked biomarker genes produced comparable performance, demonstrating strong subtype-specific genomic signatures.

---

## Repository Structure
.
.
├── README.md
├── notebook.ipynb
├── requirements.txt
├── environment.yml
├── .gitignore
│
├── results/
│   ├── compact_model_performance.tsv
│   ├── consensus_gene_importance.tsv
│   ├── top_gene_stats_fdr.tsv
│
├── plots/
│   ├── expression_values_plot.png
│   ├── pca_plot.png
│   ├── shap_summary_plot.png
│
└── data/  (not included in repository)
    ├── TCGA.LUAD.sampleMap_HiSeqV2.gz   (user must download)
    ├── TCGA.LUSC.sampleMap_HiSeqV2.gz   (user must download)

## Installation

### Option 1: Conda Environment (Recommended)

conda env create -f environment.yml
conda activate lung-cancer-classifier

### Option 2: pip Installation

pip install -r requirements.txt


---

## Dependencies

The project uses the following Python packages:

- pandas
- numpy
- matplotlib
- scikit-learn
- xgboost
- shap
- statsmodels
- jupyter

---

## Data Access

The dataset used in this project is not included in this repository due to TCGA usage and redistribution policies.

The data can be downloaded from UCSC Xena at:

https://xenabrowser.net/datapages/

Required files:

TCGA.LUAD.sampleMap_HiSeqV2.gz
TCGA.LUSC.sampleMap_HiSeqV2.gz


Place these files in the project directory before running the notebook.

---

## Running the Notebook

After installing dependencies, launch:

jupyter notebook

Then open the file:
notebook.ipynb


---

## Interpretability and Biomarker Analysis

The project includes:

- Feature importance extraction from multiple models
- Consensus gene ranking
- SHAP value analysis for the XGBoost classifier
- Statistical significance testing using ANOVA and FDR correction

Several genes identified align with known LUAD and LUSC biology.


