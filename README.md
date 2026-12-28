# Wheat Sales Clustering

For this project, I wanted to see if countries could be grouped based on how their wheat sales changed over the years. The dataset I worked with contained 207 countries and annual sales data from 1990 to 2007.

Since there were 18 features, I used PCA to reduce them to two dimensions before applying clustering.

## Approach

1. Cleaned the data and scaled the yearly values using StandardScaler.
2. Applied PCA and checked how much variance each component explained.
3. Used the elbow method to choose three clusters for K-Means.
4. Plotted the clusters and also tried hierarchical clustering using Ward linkage.

## Results

- PC1 explained 92.04% of the variance.
- The first two components together explained 97.74%.
- K-Means with three clusters produced groups of 141, 50 and 16 countries in my original run.

I found it interesting that the data could be reduced from 18 features to two while still retaining almost all its variance. The cluster numbers don't inherently mean low, medium or high sales; the average sales of each group need to be checked to interpret them.

The above results are from my original notebook. The cluster profile calculation has been updated to include all 18 numeric years, so that cell needs to be rerun.

## Running the notebook

Install the required libraries:

```bash
pip install -r requirements.txt
```

Place an authorized copy of `Project_Data_2.csv` next to [wheat_sales_clustering.ipynb](wheat_sales_clustering.ipynb) and run it in Jupyter or Google Colab. The first column should be `Sales of Wheat in tons`, followed by the years 1990–2007.

The CSV isn't included because its original source and permission for redistribution haven't been verified.

**Libraries:** Pandas, NumPy, Scikit-learn, SciPy and Matplotlib.
