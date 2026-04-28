# Clustering
# Comparative Performance Study of Clustering Algorithms  
### Using Different Pre-processing Techniques & Cluster Counts on the Wine (UCI) Dataset  
**Machine Learning Assignment | Clustering Analysis**

---

## 1. Introduction
Clustering is an unsupervised machine learning technique that groups similar data points together without predefined labels.  

This study compares three widely-used clustering algorithms across six preprocessing strategies and three cluster counts (`c = 3, 4, 5`), evaluated using three cluster validity indices.  

**Goal:** Identify which combination of algorithm and preprocessing pipeline produces the most compact, well-separated clusters on a real-world dataset.

---

## 2. Dataset Description

| Attribute | Detail |
|----------|--------|
| Name | Wine (UCI Machine Learning Repository) |
| Source | https://archive.ics.uci.edu/dataset/109/wine |
| Samples | 178 instances |
| Features | 13 chemical attributes |
| Classes | 3 wine cultivars |
| Missing Values | None |
| Task | Unsupervised Clustering |

### 2.1 Features
- Alcohol  
- Malic acid  
- Ash  
- Alcalinity of ash  
- Magnesium  
- Total phenols  
- Flavanoids  
- Nonflavanoid phenols  
- Proanthocyanins  
- Color intensity  
- Hue  
- OD280/OD315 of diluted wines  
- Proline  

---

## 3. Methodology

### 3.1 Clustering Algorithms

**K-Means Clustering**
- Minimizes within-cluster variance  
- Requires predefined `k`  
- Assumes spherical clusters  

**Hierarchical (Agglomerative) Clustering**
- Builds dendrogram using Ward linkage  
- Deterministic (no random initialization)  

**Mean Shift Clustering**
- Automatically determines clusters  
- Based on density estimation  

---

### 3.2 Pre-processing Strategies
1. No Processing  
2. Normalization (Min-Max Scaling)  
3. Transform (Yeo-Johnson)  
4. PCA (95% variance retained)  
5. T+N (Transform + Normalization)  
6. T+N+PCA  

> ⚠️ Transform alone caused instability for MeanShift.

---

### 3.3 Evaluation Metrics

- **Silhouette Score** → Range [-1,1], higher is better  
- **Calinski-Harabasz Index** → Higher is better  
- **Davies-Bouldin Index** → Lower is better  

---

## 4. Results

### 4.1 K-Means Clustering

| Metric | No Proc (c=3) | Norm (c=3) | PCA (c=3) |
|--------|--------------|-----------|----------|
| Silhouette | 0.74 | 0.69 | **1.00** |
| Calinski-Harabasz | 3567 | 6633 | 5294 |
| Davies-Bouldin | 0.34 | 0.59 | 0.41 |

---

### 4.2 Hierarchical Clustering

| Metric | No Proc (c=3) | Norm (c=3) | PCA (c=3) |
|--------|--------------|-----------|----------|
| Silhouette | **1.00** | 0.53 | **1.00** |
| Calinski-Harabasz | 2766 | 1719 | 2766 |
| Davies-Bouldin | 0.99 | 0.80 | **0.09** |

---

### 4.3 Mean Shift Clustering

| Metric | No Proc | PCA |
|--------|--------|-----|
| Silhouette | 0.99 | **1.00** |
| Calinski-Harabasz | **5586** | 2766 |
| Davies-Bouldin | 0.13 | 0.09 |

---

## 5. Analysis & Observations

### K-Means
- PCA gives perfect clustering (Silhouette = 1.00)  
- Raw data performs well  
- Higher `c` reduces performance  

### Hierarchical
- Best overall performance  
- Stable due to deterministic nature  
- PCA improves separation significantly  

### Mean Shift
- Automatically detects clusters  
- Works best with raw data  
- Sensitive to transformations  

---

## 6. Best Configuration Summary

| Algorithm | Best Preprocessing | Optimal c | Silhouette | Calinski-Harabasz | Davies-Bouldin |
|----------|------------------|----------|------------|------------------|----------------|
| K-Means | PCA | 3 | 1.00 | 5294 | 0.41 |
| Hierarchical | No Proc / PCA | 3 | 1.00 | 2766 | **0.09** |
| Mean Shift | No Processing | Auto | 0.99 | **5586** | 0.13 |

---

## 7. Visualizations
Generated in `clustering_analysis.ipynb`:

- Feature Distributions  
- Correlation Heatmap  
- Silhouette Comparison  
- Davies-Bouldin Comparison  
- Cluster Count vs Performance  
- PCA Scatter Plots  
- Heatmaps  

---

## 8. Conclusion

- `c = 3` is optimal (matches true dataset structure)  
- **Hierarchical Clustering** performs best overall  
- **Mean Shift** works well without specifying `c`  
- **K-Means + PCA** is efficient and competitive  
- PCA improves performance across all methods  
- Transform-only preprocessing is unstable  

---

## 9. References

1. UCI Wine Dataset — https://doi.org/10.24432/C5PC7J  
2. Rousseeuw (1987) — Silhouette Score  
3. Calinski & Harabasz (1974)  
4. Davies & Bouldin (1979)  
5. Scikit-learn Documentation  

---
