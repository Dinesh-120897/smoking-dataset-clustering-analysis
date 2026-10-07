# Smoking Dataset Clustering Analysis

> Comparative clustering study: k-Means vs AGNES (Hierarchical) to segment smoking behaviour patterns

## Overview

This project applies and compares two unsupervised clustering algorithms — **k-Means** and **AGNES (Agglomerative Nesting)** — to segment smoking behaviour data and extract actionable lifestyle insights. The analysis was conducted in both R and Python.

## Objectives

- Identify natural groupings in smoking behaviour data
- Compare partition-based (k-Means) vs hierarchical (AGNES) clustering approaches
- Extract meaningful lifestyle segments and interpret cluster profiles

## Methodology

1. **Exploratory Data Analysis** — Distribution analysis, correlation heatmaps
2. **Data Preprocessing** — Scaling, handling missing values
3. **k-Means Clustering** — Elbow method for optimal k selection
4. **AGNES Hierarchical Clustering** — Dendrogram analysis
5. **Cluster Evaluation** — Silhouette score, within-cluster sum of squares
6. **Interpretation** — Lifestyle profiling of each cluster

## Key Findings

- Identified distinct smoking behaviour segments within the dataset
- Compared cluster stability and interpretability between both approaches
- Extracted actionable insights on lifestyle patterns associated with smoking behaviour

## Tech Stack

- R (tidyverse, ggplot2, cluster, factoextra)
- Python (Scikit-learn, Pandas, Matplotlib, Seaborn)

## Repository Structure

```
├── notebooks/
│   ├── 01_eda.ipynb
│   ├── 02_kmeans_clustering.ipynb
│   └── 03_agnes_clustering.ipynb
├── r_scripts/
│   ├── clustering_analysis.R
│   └── visualisations.R
├── results/
│   └── figures/
├── requirements.txt
└── README.md
```
