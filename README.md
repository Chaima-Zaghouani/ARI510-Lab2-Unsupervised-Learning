# ARI 510 – Lab 2: Unsupervised Learning and Feature Reduction

**University of Michigan–Flint**  
**Course:** ARI 510  
**Student:** Chaima Zaghouani  
**Dataset:** UCI Human Activity Recognition Using Smartphones (HAR)

## 1. Project Overview

This project investigates unsupervised learning, dimensionality reduction, feature selection, and supervised classification using the UCI Human Activity Recognition dataset.

The dataset contains 561 sensor-based features representing six human activities:

- Walking
- Walking Upstairs
- Walking Downstairs
- Sitting
- Standing
- Laying

The main objective is to understand the structure of high-dimensional activity data and evaluate how feature reduction affects classification performance and computational efficiency.

## 2. Methods

The following techniques were implemented:

- **Exploratory Data Analysis (EDA):** Activity distribution and feature-space exploration.
- **Principal Component Analysis (PCA):** Dimensionality reduction, explained variance analysis, and two-dimensional visualization.
- **K-Means Clustering:** Cluster discovery and silhouette score evaluation.
- **DBSCAN:** Density-based clustering and noise detection.
- **Random Forest Feature Selection:** Ranking and selecting important features.
- **Logistic Regression:** Classification using full, PCA-reduced, and RF-selected features.
- **Computational Efficiency:** Comparison of training time, prediction time, and training feature-matrix memory.

## 3. Dataset

**Source:** [UCI Machine Learning Repository – Human Activity Recognition Using Smartphones](https://archive.ics.uci.edu/dataset/240/human+activity+recognition+using+smartphones)

The dataset was divided into training, development, and test sets. Standardization was fitted using training data.

The notebook automatically downloads and prepares the dataset.

## 4. Experimental Results

### 4.1 Dimensionality Reduction

PCA demonstrated that the original 561-dimensional feature space could be substantially reduced while preserving much of its variance.

- 26 principal components preserve approximately 80% of the variance.
- 63 components preserve approximately 90%.
- 101 components preserve approximately 95%.

### 4.2 Clustering

K-Means achieved its highest silhouette score at **k = 2**, approximately **0.3933**, indicating a broad separation between static and dynamic activities.

DBSCAN produced two clusters and approximately 6.65% noise under the selected configuration, although most observations belonged to one large cluster.

### 4.3 Classification Performance

| Method | Features | Test Accuracy | Test Macro F1 |
|---|---:|---:|---:|
| Full Features | 561 | 95.52% | 95.51% |
| PCA | 100 | 93.08% | 92.91% |
| Random Forest Selection | 200 | 95.62% | 95.64% |

Random Forest feature selection achieved the highest test accuracy, although the improvement over the full-feature baseline was small.

### 4.4 Computational Efficiency (ARI 510)

| Method | Training Time (s) | Prediction Time (ms) | Training Matrix Memory (MB) |
|---|---:|---:|---:|
| Full (561) | 5.8073 | 5.1301 | 25.1712 |
| PCA (100) | 3.2209 | 3.1964 | 4.4868 |
| RF Selection (200) | 2.6725 | 2.5654 | 8.9737 |

These measurements were averaged over five runs. Training and prediction timings exclude PCA and Random Forest feature-selection computation.

## 5. Visualizations

### PCA Activity Visualization

![PCA Activity Visualization](results/figures/04_pca_2d_activities.png)

### K-Means Clustering

![K-Means Clustering](results/figures/06_kmeans_clusters.png)

### Classification Accuracy Comparison

![Classification Accuracy](results/figures/10_classification_accuracy.png)

### Computational Efficiency

![Training Time](results/figures/12_training_time.png)

![Memory Comparison](results/figures/13_memory_comparison.png)

Additional visualizations are available in the [figures directory](results/figures/).

## 6. Repository Structure

```text
ARI510-Lab2-Unsupervised-Learning/
├── README.md
├── dataset/
│   └── README.md
├── code/
│   └── Lab2_Chaima_Zaghouani.ipynb
├── report/
│   ├── report.md
│   └── ARI510_Lab2_Report_Chaima_Zaghouani.docx.pdf
└── results/
    ├── figures/
    │   └── 13 PNG visualizations
    └── tables/
        ├── feature_comparison.csv
        ├── final_test_results.csv
        └── efficiency_results.csv
```

## 7. How to Run

1. Download or clone this repository.
2. Open the notebook in `code/` using Google Colab.
3. Run the notebook cells in order.
4. The dataset will be downloaded and prepared automatically.
5. Review the generated figures, evaluation metrics, and efficiency measurements.

**Note:** Runtime measurements may vary depending on the execution environment.

## 8. Report and Results

- [Full Lab 2 Report](report/report.md)
- [Download PDF Report](report/ARI510_Lab2_Report_Chaima_Zaghouani.docx.pdf)
- [Google Colab Notebook](code/Lab2_Chaima_Zaghouani.ipynb)
- [Figures](results/figures/)
- [Results Tables](results/tables/)

## 9. Conclusion

This lab demonstrates how clustering and dimensionality reduction can help reveal the structure of high-dimensional sensor data. K-Means identified a broad static-versus-dynamic activity separation, while PCA showed that substantial dimensionality reduction is possible.

Random Forest feature selection preserved classification performance while reducing the number of features. The efficiency experiments also demonstrated reductions in classifier training time and training matrix memory.

Overall, the results highlight the trade-offs between feature dimensionality, classification accuracy, and computational efficiency.
