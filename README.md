# Dimensionality Reduction: PCA & UMAP

Exploration and comparison of linear and nonlinear dimensionality reduction techniques using PCA and UMAP on two datasets in Python.

This project was developed as part of the university course **"Technologies for Data Structure Discovery"** (Laboratory Work №3 — Dimensionality Reduction).

## Overview

The goal of this project is to explore dimensionality reduction techniques and investigate how well they preserve the structure of high-dimensional data when projected into a two-dimensional space.

Two datasets were analyzed:
- **Patient dataset:** 29 patients with 5 measurements representing changes in a physiological indicator at different body temperature levels.
- **Wine dataset:** 178 samples, 13 numerical features, and 3 wine classes from `sklearn.datasets`.

Two dimensionality reduction methods were applied:
- **PCA (Principal Component Analysis)** — a linear dimensionality reduction technique.
- **UMAP (Uniform Manifold Approximation and Projection)** — a nonlinear dimensionality reduction technique.

## Technologies

- Python
- NumPy — numerical computations and custom PCA implementation.
- Pandas — data loading and preprocessing.
- Matplotlib — data visualization.
- Scikit-learn — PCA validation, datasets, and trustworthiness evaluation.
- UMAP — nonlinear dimensionality reduction.

## Features

- Loading and preprocessing two different datasets.
- Exploratory data analysis and feature variance inspection.
- Data centering and standardization.
- Custom PCA implementation using covariance matrices and eigenvalue decomposition.
- Validation of custom PCA results against `sklearn.decomposition.PCA`.
- Calculation of explained variance ratios and cumulative explained variance.
- Determining the number of principal components required to preserve at least 90% of the variance.
- Analysis of correlations between principal components and original features.
- Two-dimensional PCA visualization.
- UMAP visualization with different `n_neighbors` and `min_dist` parameters.
- Evaluation of neighborhood preservation using the Trustworthiness metric.
- Comparison of PCA and UMAP results across both datasets.

## Datasets

### 1. Patient Dataset

- 29 observations.
- 5 numerical features.
- Measurements at body temperature levels: 36°C, 35°C, 34°C, 33°C, and 32°C.

The features represent measurements of the same indicator in identical units, so the data were centered without additional standardization.

### 2. Wine Dataset

The Wine dataset from `sklearn.datasets.load_wine()` was used.

- 178 observations.
- 13 numerical features.
- 3 target classes.

Standardization was applied because the features have significantly different scales.

## Methods

### 1. Principal Component Analysis (PCA)

PCA was implemented manually using NumPy.

The implementation includes:
1. Calculation of the covariance matrix.
2. Eigenvalue and eigenvector decomposition.
3. Sorting principal components by descending eigenvalues.
4. Projection of the original data into a lower-dimensional space.

The custom implementation was compared with the built-in PCA implementation from Scikit-learn to verify the correctness of the calculations.

Additional analysis included:
- Explained variance ratio.
- Cumulative explained variance.
- Number of components required to preserve at least 90% of the variance.
- Correlations between principal components and original features.

### 2. UMAP

UMAP was applied to both datasets to explore nonlinear dimensionality reduction.

The experiments investigated the influence of two hyperparameters:

- `n_neighbors` — controls the balance between local and broader data structure.
- `min_dist` — controls how tightly points can be packed together in the low-dimensional representation.

Different parameter combinations were tested to observe their influence on the resulting projections.

### 3. Trustworthiness Evaluation

The Trustworthiness metric was used to evaluate how well local neighborhood relationships are preserved during dimensionality reduction.

A value closer to 1 indicates better preservation of local neighborhoods.

The metric was calculated with `n_neighbors=5` for both PCA and UMAP projections.

## Results and Observations

### PCA Results

| Dataset | Variance explained by first 2 components | Components needed for 90% variance |
|---|---:|---:|
| Patient dataset | 71.2% | 4 |
| Wine dataset | 55.4% | 8 |

Observations:
- The patient dataset does not show clearly separated groups in the PCA projection.
- The Wine dataset shows three distinguishable groups, although some overlap remains between classes.
- The first two principal components preserve more information in the patient dataset than in the Wine dataset.

### UMAP Results

The experiments demonstrated that UMAP parameters influence the resulting projections differently depending on the dataset.

- For the patient dataset, increasing `n_neighbors` improved Trustworthiness, while a larger `min_dist` produced the highest observed value.
- For the Wine dataset, moderate `n_neighbors` values provided good results, while increasing `min_dist` reduced Trustworthiness.
- The default parameter combination (`n_neighbors=15`, `min_dist=0.1`) provided a reasonable balance for both datasets.

### PCA vs UMAP: Trustworthiness

| Dataset | PCA | UMAP |
|---|---:|---:|
| Patient dataset | 0.910 | 0.875 |
| Wine dataset | 0.871 | 0.955 |

The results indicate that neither method performs better on every dataset.

- **Patient dataset:** PCA achieved higher Trustworthiness and preserved isolated observations more clearly.
- **Wine dataset:** UMAP achieved higher Trustworthiness and produced more compact, visually separated groups.

## Final Conclusions

The experiments demonstrated that the effectiveness of dimensionality reduction depends on the structure of the original dataset.

PCA performed better on the patient dataset, where the observations did not form clearly separated groups. Its linear projection preserved local neighborhood relationships more effectively than UMAP.

For the Wine dataset, UMAP provided a more informative two-dimensional visualization, with better separation between the three classes and higher Trustworthiness.

The comparison also showed that UMAP is sensitive to its hyperparameters, and their influence varies across datasets.

Overall, PCA and UMAP provide complementary approaches to dimensionality reduction, and the choice between them should depend on the data structure and the purpose of the analysis.

## Running the Project

### 1. Clone the repository

```bash
git clone https://github.com/ttsnnn/dimensionality-reduction-pca-umap.git
cd dimensionality-reduction-pca-umap
```

### 2. Install dependencies

```bash
pip install numpy pandas matplotlib scikit-learn umap-learn openpyxl
```

### 3. Open the Jupyter Notebook

```bash
jupyter notebook
```

Open the project notebook and execute the cells sequentially.

Make sure the patient dataset Excel file is available in the expected directory. The Wine dataset is loaded directly from Scikit-learn.

## Academic Context

**Course:** Technologies for Data Structure Discovery  
**Laboratory Work:** №3 — Dimensionality Reduction  
**Author:** Tetiana Matviichuk
