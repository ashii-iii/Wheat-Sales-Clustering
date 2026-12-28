# Wheat Sales Trend Clustering

An unsupervised machine learning project exploring historical annual wheat sales measurements across countries. It uses PCA and clustering to identify groups with similar patterns.

## Dataset and approach

- The original notebook analyzed 207 country-level rows from 1990 to 2007 (18 annual features).
- Removed comma separators from numeric strings and standardized the annual values.
- Reduced 18 features to two principal components using PCA.
- Used the elbow method as a heuristic for choosing `k = 3` for K-Means.
- Visualized clusters in two dimensions and examined Ward-linkage hierarchical clustering as a complementary method.
- Explored the two principal components through their year-by-year loadings.

## Findings from the original notebook

| Measure | Result |
| --- | ---: |
| Countries | 207 |
| Years included | 1990–2007 |
| Variance explained by PC1 | 92.04% |
| Cumulative variance explained by PC1 + PC2 | 97.74% |
| Chosen K-Means cluster count | 3 |
| Original cluster sizes | 141, 50, 16 |

The first two components retained nearly 98% of the variance, making the two-dimensional visualization useful. Cluster IDs are arbitrary, so interpretations should be checked against the group profiles rather than presumed from ID alone. These results are retained from the original notebook; they have not been recomputed for this portfolio edition. The cluster profile cell now explicitly uses the converted numeric features for all years and should be rerun.

## Reproduce the project

1. Install the Python dependencies with `pip install -r requirements.txt`.
2. Obtain an authorized copy of `Project_Data_2.csv` and place it beside the notebook. It must have the initial country column named `Sales of Wheat in tons` plus annual columns `1990` through `2007`.
3. Open `wheat_sales_clustering.ipynb` in Jupyter or Google Colab and run the cells from top to bottom.

The original dataset is not bundled, and its source and redistribution terms have not yet been independently verified. No public dataset download is claimed. Scikit-learn versions may affect initialization and cluster assignments.

## Tools

Python, NumPy, Pandas, Scikit-learn, SciPy, Matplotlib, Jupyter/Google Colab.
