# Machine Learning and Gene Expression Analysis in R

[![R Version](https://img.shields.io/badge/R-%3E%3D4.0-blue)](https://www.r-project.org/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

## 📊 Project Overview

This project combines **clinical machine learning** with **population genomics** to demonstrate a complete bioinformatics workflow. It addresses two complementary problems:

1. **Breast Cancer Classification** — Using morphological features to predict malignancy with logistic regression, including residual diagnostics and clinical performance evaluation.
2. **Population Structure from Gene Expression** — Applying PCA and hierarchical clustering to RNA-seq data (GEUVADIS) to reveal population-level differentiation patterns.
3. **Interactive Correlation Analysis** — A Shiny application for exploring gene co-expression networks.

The project showcases proficiency in: statistical modeling, dimensionality reduction, clustering, interactive dashboard development, and interpretation of biologically meaningful patterns.

---

## 🎯 Key Objectives

| Domain | Objectives |
|--------|------------|
| **Cancer Diagnostics** | Build interpretable logistic regression models; evaluate clinical utility (sensitivity vs specificity trade-offs); perform residual diagnostics and outlier detection |
| **Population Genomics** | Reduce dimensionality of high-throughput gene expression data; visualize population structure; assess clustering performance against known ancestry labels |
| **Tool Development** | Create reproducible analysis pipelines; build interactive tools for non-technical users |

---

## 🛠️ Technologies & Skills Demonstrated

### Languages & Environment
- **R 4.x** — Core analysis language
- **RMarkdown** — Reproducible reporting with GitHub/HTML output
- **Shiny** — Interactive web application development

### Key Libraries
| Category | Packages |
|----------|----------|
| **Data wrangling** | `dplyr`, `tidyverse`, `readr` |
| **Visualization** | `ggplot2`, `gplots`, `dendextend` |
| **Statistical modeling** | `car` (regression diagnostics), `mlbench` (datasets) |
| **Machine learning** | `glm` (logistic regression), `prcomp` (PCA) |
| **Clustering** | `hclust`, `dist` (hierarchical clustering) |

---

## 📁 Dataset Descriptions

### 1. Wisconsin Breast Cancer Dataset
- **Source:** `mlbench::BreastCancer`
- **Size:** 699 samples × 11 variables
- **Features:** Cell size uniformity, cell shape uniformity, clump thickness, bare nuclei, etc.
- **Outcome:** Benign vs Malignant (binary classification)

### 2. GEUVADIS RNA-seq Dataset
- **Source:** [EBI ArrayExpress E-GEUV-1](https://www.ebi.ac.uk/gxa/experiments/E-GEUV-1)
- **Size:** 48,973 genes × 462 samples
- **Populations:** CEU (Utah), FIN (Finland), GBR (British), TSI (Tuscan), YRI (Yoruba) — 93 samples each
- **Data type:** FPKM expression values

---

## 🔬 Analysis Workflow

### Section 1 — Breast Cancer Classification
