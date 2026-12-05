# Online Retail Customer Segmentation

An unsupervised data-mining project that segments e-commerce customers according to their purchasing behavior. The project was completed for the Data Mining course in the second year of the Master's program at ISITCom (academic year 2026-2027).

## Project objective

The goal is to turn transaction records into customer-level behavioral profiles, identify customer segments with clustering, compare the resulting partitions, and suggest ways to act on the segments.

The work follows the project brief's main stages:

1. Explore and assess the quality of the transaction data.
2. Clean invalid, incomplete, duplicate, and anomalous records.
3. Build customer-level purchasing indicators.
4. Transform and scale the indicators for distance-based clustering.
5. Apply and compare Agglomerative Hierarchical Clustering (CAH), K-Means, and Fuzzy C-Means (FCM).
6. Interpret the segments and outline possible marketing actions.

## Dataset

The notebook uses the **Online Retail** dataset from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/352/online+retail). It contains UK-based online retail transactions from December 2010 to December 2011. Each row represents an item on an invoice, rather than a complete customer record.

Download the Excel file and place it here:

```text
data/Online Retail.xlsx
```

The `data/` directory and PDF files are excluded by `.gitignore`, so the dataset and project documents are not included when pushing this repository. Download the dataset separately before running the notebook.

## Notebook workflow

All analysis is in [`projet.ipynb`](./projet.ipynb).

- **Exploration and cleaning:** examines missing customer IDs, duplicate rows, cancellations, invalid prices, non-product invoice entries, and extreme values. Valid high-volume purchases are retained rather than automatically removed as outliers.
- **Customer features:** computes Recency, Frequency, Monetary value, Average Order Value, Total Quantity, Unique Products, Active Months, and Average Basket Size.
- **Preprocessing:** retains five clustering features - Recency, Frequency, Monetary, Unique Products, and Average Basket Size - applies `log(1 + x)`, then standardizes them. A two-dimensional PCA projection is used for visualization, not for clustering.
- **Clustering:** compares hierarchical clustering linkages, tests K-Means cluster counts, and evaluates Fuzzy C-Means membership degrees and ambiguous assignments.
- **Evaluation:** uses silhouette, Davies-Bouldin, and Calinski-Harabasz scores, cluster-size balance, and Adjusted Rand Index (ARI) to compare methods.

## Main findings

After cleaning, the analysis retains **388,332 transaction rows** and **4,324 customers**. The final customer feature matrix has five standardized features.

The final comparison uses four clusters for each method:

- **K-Means** gives the most useful operational segmentation in this analysis: its clusters are reasonably balanced, and it has the strongest silhouette and Calinski-Harabasz scores among the compared four-cluster results.
- **Fuzzy C-Means** gives a similar partition to K-Means (ARI = 0.73) and adds membership strengths. About **40.5%** of customers meet the notebook's ambiguity criteria, indicating that many lie between neighboring segments.
- **Hierarchical clustering with complete linkage** identifies a very high-spending group, but its cluster sizes are less balanced. Single and average linkage produce highly imbalanced results.

The notebook labels the K-Means segments as:

| Segment | Customers | Share of customers | Share of revenue | Median profile |
|---|---:|---:|---:|---|
| Occasional, inactive | 958 | 22% | 2.5% | One small order; last purchase about five months ago |
| Dormant one-time buyers | 1,360 | 31% | 10% | One larger order; no repeat purchase for about 3.5 months |
| Promising regulars | 1,431 | 33% | 25% | Four orders; last purchase about 25 days ago |
| Champions | 575 | 13% | 62% | Eleven orders; last purchase about eight days ago |

These are descriptive segments from this dataset and period, not ground-truth customer categories. The notebook recommends using K-Means for the primary segment assignment and FCM membership degrees to identify customers in transition.

## Run the notebook

Use Python 3 and install the notebook dependencies:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install pandas numpy matplotlib seaborn scikit-learn scipy openpyxl jupyter
jupyter notebook projet.ipynb
```

Before running, make sure the downloaded Excel dataset is at `data/Online Retail.xlsx`. The notebook also contains a `%pip install` cell for its analysis libraries.

## Limitations

- The data covers roughly one year, and December 2011 is incomplete.
- About 25% of transaction rows lack a customer identifier and cannot be used for customer-level segmentation.
- The customer base is concentrated in the United Kingdom and includes many wholesale-style purchases.
- Clustering scores are moderate, and the FCM ambiguity results suggest that customer behavior is a continuum rather than a set of sharply separated groups.
