All scripts required to reproduce the analyses in this study are provided in this repository.

This repository contains the scripts used to reproduce the single-cell RNA sequencing (scRNA-seq) analysis described in the manuscript.

Analysis workflow

The analysis was performed using the Seurat R package and includes the following steps:

Data loading
Raw count matrices from three samples were imported using Read10X() and converted into Seurat objects.

Quality filtering and normalization
Cells with fewer than 850 detected genes were filtered out. Each dataset was normalized using NormalizeData() and highly variable genes were identified using FindVariableFeatures().

Data integration
The three datasets were integrated using Seurat’s anchor-based integration method with FindIntegrationAnchors() and IntegrateData().

Dimensionality reduction and clustering
The integrated dataset was scaled and principal component analysis (PCA) was performed. Cell clustering was conducted using the first 30 principal components with a clustering resolution of 0.2.
UMAP and t-SNE were used for visualization.

Marker gene identification
Cluster-specific marker genes were identified using FindAllMarkers() with the following parameters:

only.pos = TRUE，min.pct = 0.25，logfc.threshold = 0.25

Visualization
Marker gene expression was visualized using DotPlot and FeaturePlot (UMAP).

Cluster composition analysis
The number and proportion of cells in each cluster for each sample were calculated and visualized using stacked bar plots.

Required R packages

The analysis was conducted in R using the following packages:
Seurat
dplyr
ggplot2
