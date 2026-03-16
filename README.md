# Identification of Transcriptomic Biomarkers for Dementia Detection using Machine Learning

## Overview
Alzheimer’s Disease (AD) and related dementias are progressive neurodegenerative disorders typically diagnosed after significant cognitive decline. There is a critical need for objective transcriptomic biomarkers to signal disease presence early. This project leverages high-throughput RNA-seq data to determine if specific gene expression profiles can accurately distinguish dementia patients from healthy controls.

## Methods
- **Data Source**: Aging, Dementia and TBI Study dataset from the Allen Institute, featuring normalized FPKM gene expression values for 50,281 genes across 377 brain tissue samples.
- **Data Preprocessing**:
  - Aligned clinical metadata with RNA-seq profiles (donor IDs).
  - Handled missing values; log-transformed (log1p) gene expression counts to stabilize variance.
  - Standardized data using Z-score normalization (StandardScaler).
- **Machine Learning Pipeline**:
  - **Dimensionality Reduction**: Principal Component Analysis (PCA) applied to visualize global structure of transcriptomic data in 2D space.
  - **Classification**: Random Forest Classifier (100 estimators) trained on 80% of data to predict diagnosis (Dementia vs. No Dementia).
  - **Validation**: Evaluated on 20% test set using Accuracy, Precision, and Recall.

## Results
- **PCA Visualization**: Distinct clustering tendencies between Dementia and No Dementia groups indicate a biological signal driving separation.
- **Model Performance**: The Random Forest model achieved a **67.11% accuracy** on unseen test data, significantly outperforming random choice. It demonstrated high sensitivity (Recall: 0.89) for identifying healthy controls, revealing a robust "healthy" transcriptomic signature.
- **Top Biomarkers**: Feature importance analysis isolated the top 10 genes driving predictions, serving as candidate biomarkers for further biological validation.

## Discussion & Conclusion
- **Molecular Signatures**: Bulk gene expression data contains sufficient info to reasonably predict dementia.
- **Biomarker Discovery**: The Random Forest algorithm effectively isolated key predictive genes from over 50,000 candidates. These genes warrant further investigation as potential therapeutic targets.
- **Future Work**: Application of this machine learning pipeline to single-cell transcriptomics for pinpointing exact cellular origins.

## References
- Allen Institute for Brain Science. Aging, Dementia and TBI Study. aging.brain-map.org.
