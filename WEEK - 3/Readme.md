# Week 3: Customer Segmentation Using K-Means Clustering

## Objective
To understand and implement K-Means Clustering in Python by grouping mall customers based on annual income and spending behaviour.

## Dataset
- **Name:** Mall Customer Segmentation Data
- **Source:** [Kaggle](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)
- **File:** `Mall_Customers.csv`
- **Size:** 200 rows, 5 columns
- **Quality:** No missing values or duplicate records

## Implementation
1. Loaded the dataset and displayed the first five records
2. Checked shape, information, missing values, duplicates and descriptive statistics
3. Visualized Annual Income and Spending Score using histograms and box plots
4. Selected both features and scaled them using `StandardScaler`
5. Found the number of clusters (k = 5) using the Elbow Method
6. Trained the K-Means model and assigned each customer to a cluster
7. Visualized the clusters with their centroids
8. Evaluated the model using the Silhouette Score

## Results
**Silhouette Score: 0.5547** (highest among k = 2 to 10)

| Customer Segment | Customers | Avg. Income (k$) | Avg. Spending Score |
|---|---|---|---|
| Average income, average spending | 81 | 55.3 | 49.5 |
| High income, high spending | 39 | 86.5 | 82.1 |
| High income, low spending | 35 | 88.2 | 17.1 |
| Low income, low spending | 23 | 26.3 | 20.9 |
| Low income, high spending | 22 | 25.7 | 79.4 |

## Tools Used
Python, pandas, Matplotlib, Seaborn, scikit-learn, Jupyter Notebook

## How to Run
```bash
pip install pandas matplotlib seaborn scikit-learn notebook
jupyter notebook Week3_Customer_Segmentation.ipynb
```
Keep `Mall_Customers.csv` in the same folder as the notebook.
