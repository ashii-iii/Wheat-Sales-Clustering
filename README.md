# Wheat Sales Clustering

For this project, I wanted to see whether countries could be grouped based on their historical wheat sales. I used unsupervised machine learning because the dataset doesn't have predefined country groups.

## Dataset

The original dataset had 207 country-level rows and annual wheat sales values covering 1990–2007. That gave me 18 numerical features. I used the country names only as identifiers, not as inputs to the clustering model.

## Approach

### 1. Data cleaning and scaling

Some of the values were stored as strings with comma separators, so I cleaned them and converted the annual sales columns to numeric values. I used StandardScaler so that the yearly features were on a comparable scale.

### 2. Principal Component Analysis (PCA)

Working with 18 dimensions made it difficult to visualize the countries. I used PCA to reduce the data to two principal components and checked how much variance they retained.

| Principal component | Variance explained |
| --- | ---: |
| PC1 | 92.04% |
| PC2 | 5.70% |
| Total | 97.74% |

By keeping only two components, the data retained almost 98% of its original variance.

![PCA projection of countries](figures/pca-projection.png)

### 3. K-Means clustering

I tried different values of K from 1 to 10 and plotted their inertia to choose a reasonable number of groups.

![Elbow method](figures/elbow-method.png)

Based on the elbow plot, I used three clusters. I then applied K-Means to the two principal components.

![K-Means clustering of countries](figures/kmeans-clusters.png)

### 4. Hierarchical clustering

I also used Ward linkage for hierarchical clustering. The dendrogram helped me explore how the countries were grouped at different levels rather than relying only on K-Means.

![Hierarchical clustering dendrogram](figures/dendrogram.png)

## Results

| Cluster ID in original run | Number of countries |
| --- | ---: |
| 0 | 141 |
| 1 | 50 |
| 2 | 16 |

The results show that the original dataset can be divided into groups of different sizes. Cluster IDs are arbitrary, so I would compare average sales across all years before interpreting them as low, medium or high sales groups.

I also inspected the PCA loadings to understand how the annual features contributed to the two components. PC1 had similar positive loadings across years, while PC2 had positive loadings for earlier years and negative loadings for later years, suggesting that it captures differences in patterns over time.

The figures and results above are from the original notebook. The cluster profile calculation now uses all 18 converted numeric columns and needs to be rerun.

## What I learned

This project helped me understand when dimensionality reduction is useful, how to interpret an elbow plot, and why clustering isn't just about choosing an algorithm. The preprocessing and the interpretation of the groups matter just as much.

## How to run

Install the libraries:

```bash
pip install -r requirements.txt
```

Place an authorized copy of `Project_Data_2.csv` alongside [wheat_sales_clustering.ipynb](wheat_sales_clustering.ipynb). The first column should be named `Sales of Wheat in tons`, followed by the annual columns from 1990 to 2007.

Open the notebook in Jupyter or Google Colab and run the cells in order. The CSV isn't bundled because its source and redistribution permissions haven't been independently verified.

**Libraries:** Pandas, NumPy, Scikit-learn, SciPy and Matplotlib.
