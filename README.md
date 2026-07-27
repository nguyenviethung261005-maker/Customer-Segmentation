# Wholesale Customer Segmentation using Hierarchical Clustering

## Overview

This project applies unsupervised machine learning techniques to segment wholesale customers based on their annual spending behavior across different product categories. The objective is to identify customer groups with similar purchasing patterns, enabling businesses to develop targeted marketing strategies and improve customer relationship management.

---

## Dataset

The project uses the **Wholesale Customers Dataset** from the UCI Machine Learning Repository.

### Features

| Feature | Description |
|---------|-------------|
| Fresh | Annual spending on fresh products |
| Milk | Annual spending on milk products |
| Grocery | Annual spending on grocery products |
| Frozen | Annual spending on frozen products |
| Detergents_Paper | Annual spending on detergents and paper products |
| Delicassen | Annual spending on delicatessen products |

**Excluded variables**

- Channel
- Region

These variables were excluded during clustering because they represent categorical information rather than customer purchasing behavior.

---

## Project Workflow

### 1. Data Exploration

- Examined dataset structure
- Checked missing values
- Detected duplicate observations
- Generated descriptive statistics
- Visualized feature distributions

---

### 2. Outlier Detection

Outliers were identified using boxplots.

Since the objective is customer segmentation, outliers were retained because they may represent valuable customer groups instead of data errors.

---

### 3. Data Transformation

The original variables were highly right-skewed.

A **Box-Cox Transformation** was applied to reduce skewness and approximate normality before clustering.

---

### 4. Data Standardization

After transformation, all variables were standardized using **StandardScaler** to ensure equal contribution during distance calculations.

---

### 5. Cluster Tendency Assessment

Before applying clustering algorithms, the dataset was evaluated for cluster tendency using the **Hopkins Statistic**.

The result indicated that the data possess meaningful cluster structure suitable for clustering analysis.

---

### 6. Hierarchical Clustering

Agglomerative Hierarchical Clustering was applied.

Several linkage methods and numbers of clusters were evaluated using internal validation metrics.

Evaluation metrics included:

- Silhouette Score
- Davies-Bouldin Index (DBI)
- Calinski-Harabasz Index (CHI)

After comparing multiple configurations, **2 clusters** were selected as the optimal solution.

---

### 7. Cluster Visualization

Principal Component Analysis (PCA) was used to project the high-dimensional data into two dimensions for visualization.

The resulting plot showed:

- Clearly separated clusters
- Minimal overlap
- Good cluster compactness

---

### 8. Cluster Profiling

Customer segments were interpreted by comparing average expenditures.

#### Cluster 0

Characteristics:

- High spending on:
  - Milk
  - Grocery
  - Detergents & Paper
- Moderate spending on:
  - Fresh
  - Frozen
  - Delicatessen

This cluster likely represents customers purchasing large quantities of packaged goods, grocery items, and household products.

---

#### Cluster 1

Characteristics:

- High spending on:
  - Fresh
  - Frozen
- Lower spending on:
  - Milk
  - Grocery
  - Detergents & Paper

This segment appears to consist of customers whose purchasing behavior focuses on fresh food products.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- SciPy

---

## Machine Learning Techniques

- Box-Cox Transformation
- StandardScaler
- Hopkins Statistic
- Agglomerative Hierarchical Clustering
- PCA
- Cluster Validation Metrics

---

## Results

The final model produced **2 well-separated customer segments** with distinct purchasing behaviors.

The clustering structure demonstrates that wholesale customers can be effectively segmented based on spending patterns, providing useful insights for marketing strategies and customer management.

---

## Repository Structure

```
├── Wholesale_customer.ipynb
├── README.md
└── figures/
    ├── distributions.png
    ├── boxplots.png
    ├── pca_clusters.png
    └── cluster_profile.png
```

---

## Future Improvements

- Compare with K-Means, DBSCAN, and Gaussian Mixture Models.
- Explore dimensionality reduction using Kernel PCA or UMAP.
- Incorporate customer demographic information if available.
- Evaluate business impact of customer segmentation.

---

## Author

Hung Nguyen

Economic Statistics | Data Science | Machine Learning
