# 💳 Credit Card Customer Segmentation (K-Means Clustering)

A clustering project where I grouped credit card customers based on their spending behavior using K-Means.

## 🎯 Problem
The dataset has no target column — just raw customer spending data. The goal was to find natural groups in this data so customers could be segmented for marketing purposes.

## 📚 What I Learned
- K-Means is unsupervised — there's no "correct answer" to check against, unlike classification/regression
- Feature scaling matters a lot here since K-Means is distance-based
- How to pick the number of clusters (K) using the Elbow Method and Silhouette Score together, instead of guessing
- PCA to compress many features into 2D so clusters can actually be visualized
- Cluster labels alone mean nothing until you look at each cluster's average values and figure out what they represent

## 📊 Dataset
[Credit Card Dataset for Clustering — Kaggle](https://www.kaggle.com/datasets/arjunbhasin2013/ccdata)
8,950 rows, 17 features (balance, purchases, cash advance, credit limit, payments, etc.)

## 🔍 What I Did
1. Cleaned missing values (median fill), dropped customer ID
2. EDA — correlation heatmap, boxplots
3. Scaled features with StandardScaler
4. Tested K = 2 to 7, picked K = 3 using Elbow + Silhouette Score
5. Trained K-Means
6. Looked at average feature values per cluster to understand what each group represents
7. Used PCA to plot the clusters in 2D

## 🧩 Result — 3 Segments

| Cluster | Size | What stands out |
|---|---|---|
| 0 — Regular Customers | 6,119 | Moderate balance, mixed usage |
| 1 — High Spenders | 1,235 | Highest purchases, pays in full often |
| 2 — Cash Advance Users | 1,596 | Highest balance, relies on cash advances, rarely pays in full |

Silhouette Score for K=3: 0.251

## 🛠️ Tools
Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn

## ▶️ How to Run
```bash
pip install -r requirements.txt
jupyter notebook notebook/credit-card-customer-segmentation.ipynb
```

## 📁 Project Structure
```
credit-card-customer-segmentation/
├── credit-card-customer-segmentation.ipynb
├── CC GENERAL.csv
├── requirements.txt
└── README.md
```