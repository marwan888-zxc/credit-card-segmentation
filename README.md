# Credit-Card Customer Segmentation with K-Means

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-KMeans-F7931E?logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-data%20cleaning-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-notebook-F37626?logo=jupyter&logoColor=white)

This notebook groups **8,950 credit-card holders** into 4 behavioural segments. Each segment gets a concrete business
action (rewards, risk monitoring, instalment offers, re-activation).

![Clusters in PCA space](figures/05_pca_clusters.png)

## The segments
| Segment | Share | Behaviour | Business action |
|---|---|---|---|
| **Active Big Spenders** | ~26% | largest one-off and instalment purchases, highest credit limit and payments | premium / rewards cards, limit increases |
| **Cash-Advance Users** | ~37% | almost no purchases, largest cash advances, highest balance, rarely pay in full | **risk monitoring**, loan / balance-transfer offers |
| **Installment Shoppers** | ~23% | frequent small instalment purchases, highest full-repayment rate | 0% instalment plans, gradual limit increases |
| **Inactive / Low-Use** | ~15% | balance rarely updated, few purchases | re-activation campaigns (cashback, reminders) |

## Method
1. **Cleaning:** imputed 313 missing `MINIMUM_PAYMENTS` and 1 missing `CREDIT_LIMIT`, and dropped the ID column.
2. **Feature reduction:** removed redundant, highly correlated columns (for example `PURCHASES` is the sum of one-off and instalment purchases), going from 18 to 13 features.
3. **Transform:** log-transformed the heavily skewed money columns, then standardised all features.
4. **Choosing K:** compared the elbow (inertia), silhouette and Davies-Bouldin scores for K = 2…10, which pointed to **K = 4**.
5. **Validation:** PCA projection, per-cluster silhouette plot and a centroid heatmap.

| Choosing K | Centroid profile |
|---|---|
| ![Choose K](figures/04_choose_k.png) | ![Centroid heatmap](figures/07_centroid_heatmap.png) |

## Honest quality check
The overall silhouette score is **≈ 0.24**: the clusters are real but they overlap, which is expected for continuous
spending behaviour. Cash-Advance Users separate best (≈ 0.34), and Big Spenders and Inactive users overlap most (≈ 0.14).

## Run it
1. Download `CC GENERAL.csv` from Kaggle ([Credit Card Dataset for Clustering](https://www.kaggle.com/datasets/arjunbhasin2013/ccdata)) into this folder.
2. Install the libraries: `pip install pandas numpy scikit-learn matplotlib seaborn jupyter`
3. Open `KMeans_Credit_Card_Clustering.ipynb` and run all cells.

## Author
**Marwan Walid Ghanem**, Communications & Computer Engineering (Data Mining course project, 2026).
