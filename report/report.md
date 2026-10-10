# ARI 510 — Lab 2: Unsupervised Learning and Feature Reduction

**Course:** ARI 510 · Fall 2026  
**Student:** Chaima Zaghouani  
**Institution:** University of Michigan–Flint  
**Dataset:** [UCI Human Activity Recognition Using Smartphones](https://archive.ics.uci.edu/dataset/240/human+activity+recognition+using+smartphones)

## 1. Objective and experimental setup

This lab investigates the structure of high-dimensional smartphone activity data using exploratory analysis, K-Means and DBSCAN clustering, and two feature-reduction methods: principal component analysis (PCA) and Random Forest feature selection. Logistic Regression is used to compare predictive performance. As required for ARI 510, I also measure classifier efficiency.

The dataset contains **561 features** and six activity labels: WALKING, WALKING_UPSTAIRS, WALKING_DOWNSTAIRS, SITTING, STANDING, and LAYING. The original training set was divided into **5,881 training** and **1,471 development** examples using a stratified 80/20 split. The provided **2,947-example test set** was reserved for final evaluation. Standardization was fitted on the training split only and then applied to the development and test sets.

## 2. Exploratory data analysis

### 2.1 Activity distribution

The training set contains LAYING (1,125), STANDING (1,099), SITTING (1,029), WALKING (981), WALKING_UPSTAIRS (858), and WALKING_DOWNSTAIRS (789). The categories are reasonably balanced, although their counts are not identical.

![Training activity distribution](../results/figures/01_activity_distribution.png)

### 2.2 PCA explained variance and elbow

PCA reveals that many of the original features are correlated. **26 components** retain approximately **80%** of variance, **63** retain **90%**, **101** retain **95%**, and **178** retain **99%**. A visually chosen elbow at approximately **20 components** retains **77.36%** of variance, reducing dimensionality by **96.43%**. This elbow is an exploratory choice, not necessarily the optimal number for classification.

![Cumulative explained variance](../results/figures/02_pca_cumulative_variance.png)

![PCA elbow](../results/figures/03_pca_elbow.png)

### 2.3 Two-dimensional PCA visualization

The first two principal components explain approximately **57.29%** of the total variance (50.7% and 6.6%, respectively). Static activities tend to occupy a different region from walking activities, but individual activity classes overlap, so two components do not completely distinguish the six classes.

![Human activities projected onto two principal components](../results/figures/04_pca_2d_activities.png)

## 3. Unsupervised clustering

### 3.1 K-Means

K-Means was evaluated for **k = 2–10** using silhouette scores on a 2,000-sample subset. The highest silhouette score was **0.3933 at k = 2**. The two-cluster solution was then fitted on the training set. Its clusters correspond closely to **static** (LAYING, SITTING, STANDING) and **dynamic** (walking) activities. This is a descriptive comparison against known labels, not a six-class classification accuracy.

![K-Means silhouette analysis](../results/figures/05_kmeans_silhouette.png)

![K-Means clusters visualized with PCA](../results/figures/06_kmeans_clusters.png)

### 3.2 DBSCAN

DBSCAN was evaluated with **min_samples = 10** and several values of `eps`. Small `eps` values labeled nearly all samples as noise. At **eps = 20**, DBSCAN identified **two clusters** and labeled **6.65%** of sampled points as noise. However, one cluster contained most samples, while the other was very small. DBSCAN therefore did not recover the static/dynamic structure as clearly as K-Means. Silhouette scores computed after excluding noise are not directly equivalent to scores on all K-Means samples.

![DBSCAN sensitivity to eps](../results/figures/07_dbscan_parameter_analysis.png)

![DBSCAN clusters and noise in PCA coordinates](../results/figures/08_dbscan_clusters.png)

## 4. Feature reduction

### 4.1 PCA transformation

PCA replaces the original correlated measurements with orthogonal components. An initial **20-component** representation retained **77.36%** of variance. Additional experiments considered 5, 10, 20, 30, 50, 100, 150, and 200 components to determine how much information was needed for classification.

### 4.2 Random Forest feature selection

A Random Forest fitted to the training data ranked the original features by importance. The highest-ranked features included **Feature_41, Feature_53, and Feature_57**. Unlike PCA, this method retains original feature columns rather than constructing new components. Feature labels in the figure are numerical placeholders, not interpreted sensor signal names.

![Top 20 Random Forest feature importances](../results/figures/09_rf_feature_importance.png)

## 5. Supervised classification

### 5.1 Classifier and development-set comparison

Logistic Regression was trained using the full 561-feature representation and progressively larger PCA and Random Forest-selected representations. The full model achieved **98.57% development accuracy**. With 20 dimensions, PCA achieved **91.57%** and Random Forest selection achieved **89.94%**. Performance improved as more dimensions were retained.

![Development accuracy versus number of features](../results/figures/10_classification_accuracy.png)

![Development macro F1 versus number of features](../results/figures/11_classification_f1.png)

The reduced configurations selected using the development set were **PCA with 100 components** (97.48% development accuracy; **82.17%** fewer dimensions) and **Random Forest selection with 200 features** (98.30% development accuracy; **64.35%** fewer features). These choices balance accuracy and representation size.

### 5.2 ARI 510 additional requirement: computational efficiency

Training and prediction times were averaged over five runs. The measured memory refers to the **training feature matrix**, not total process memory. These timings exclude the cost of fitting and applying the feature-reduction methods and therefore measure **classifier-only efficiency**, not full pipeline runtime.

| Representation | Average training time (s) | Prediction time (ms) | Training matrix memory (MB) |
|---|---:|---:|---:|
| Full (561 features) | 6.3058 | 4.5805 | 25.1712 |
| PCA (100 components) | 3.2080 | 2.4137 | 4.4868 |
| RF selection (200 features) | 2.4046 | 3.0737 | 8.9737 |

On these measurements, PCA reduced classifier training time by about **49%** and feature-matrix memory by **82%**; Random Forest selection reduced classifier training time by about **62%** and memory by **64%**. PCA had the shortest prediction time, whereas Random Forest selection had the shortest classifier training time. End-to-end costs, model storage, inference preprocessing, and performance variability would also matter in deployment.

**Consistency check before submission:** The subsequently shared training-time figure appears to show different timings from the table above. The figure and `efficiency_results.csv` must be checked against the same final run before publishing. Do not present mismatched runs as one measurement.

![Logistic Regression training time comparison](../results/figures/12_training_time.png)

![Training feature-matrix memory comparison](../results/figures/13_memory_comparison.png)

### 5.3 Final held-out test evaluation

The held-out test set was evaluated after selecting the feature counts using the development set.

| Representation | Accuracy | Macro precision | Macro recall | Macro F1 |
|---|---:|---:|---:|---:|
| Full (561 features) | 95.52% | 95.75% | 95.41% | 95.51% |
| PCA (100 components) | 93.08% | 93.03% | 92.86% | 92.91% |
| RF selection (200 features) | **95.62%** | **95.85%** | **95.56%** | **95.64%** |

Random Forest feature selection produced a test accuracy **0.10 percentage points** above the full-feature model while using **64.35% fewer features**. This very small difference should not be interpreted as proof of superior generalization. PCA reduced the representation more aggressively, with a **2.44 percentage-point** accuracy reduction relative to the full model. Both methods demonstrated useful trade-offs between compactness and predictive performance.

The numerical outputs are also available in [`results/tables/`](../results/tables/).

## 6. Reflection

This lab showed me how unsupervised learning and feature reduction can reveal patterns in high-dimensional data. One interesting observation was that K-Means separated static and dynamic activities clearly without using activity labels during clustering. DBSCAN was more challenging because the results changed substantially with `eps`.

I also observed that reducing the number of features did not always cause a large decrease in classification accuracy. Using only 20 features reduced performance, but retaining more features allowed PCA and Random Forest selection to approach the full model. The final Random Forest-selected model even obtained a slightly higher test accuracy, although the difference was small. I learned that feature count should be chosen by considering predictive performance, interpretability, memory, and computational cost together.

## 7. Generative AI use statement

| Phase | Used AI? | How (mode and requests) | How I checked or corrected it |
|---|---|---|---|
| Planning and understanding | Yes | Information: Used ChatGPT to clarify requirements and organize experimental steps. | Compared the workflow with the assignment instructions. |
| Coding and debugging | Yes | Creation and advice/feedback: Used ChatGPT to help generate code and correct errors. | Executed code in Colab and checked dimensions, figures, and outputs. |
| Analysis and interpretation | Yes | Information and advice/feedback: Used ChatGPT to help interpret clustering, classification, and efficiency results. | Compared explanations against observed plots and numerical results. |
| Report writing and editing | Yes | Creation and advice/feedback: Used ChatGPT to draft and revise explanations and correct grammar. | Reviewed statements against experimental outputs and assignment requirements. |

*Review this statement and ensure it accurately reflects your personal use and verification before submission.*

## 8. Reproducibility and project files

- **Notebook:** [`code/Lab2_Chaima_Zaghouani.ipynb`](../code/Lab2_Chaima_Zaghouani.ipynb)
- **Dataset information:** [`dataset/README.md`](../dataset/README.md)
- **Figures:** [`results/figures/`](../results/figures/)
- **Result tables:** [`results/tables/`](../results/tables/)

The notebook downloads the dataset from UCI. Run the notebook cells sequentially in Google Colab to reproduce the experiments. Timing results may vary with hardware and runtime load.
