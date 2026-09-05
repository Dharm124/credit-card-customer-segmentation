# 💳 Credit Card Customer Segmentation Using DWDM

A Data Warehousing and Data Mining (DWDM) project that analyzes credit card customer behavior and identifies meaningful customer segments using ETL, OLAP, and K-Means clustering.

## 🎯 Objective

The dataset contains customer credit card usage information without a target variable. The goal is to:

* Clean and transform customer data
* Build a simple Data Warehouse structure
* Perform OLAP analysis
* Discover customer segments using clustering
* Generate business insights

## 📊 Dataset

**Credit Card Dataset for Clustering (Kaggle)**

* 8,950 customer records
* 17 behavioral features
* Includes balance, purchases, cash advances, payments, credit limits, transactions, and tenure

Dataset: https://www.kaggle.com/datasets/arjunbhasin2013/ccdata

## 🔄 ETL Process

### Extract

Loaded raw customer data into Pandas.

### Transform

* Handled missing values using median imputation
* Removed duplicates
* Performed exploratory analysis
* Created behavioral features:

  * Purchase-to-Balance Ratio
  * Cash Advance Ratio
  * Payment-to-Balance Ratio
  * Purchase Activity
  * Cash Advance Activity

### Load

Organized processed data into Fact and Dimension tables.

## 🏢 Data Warehouse

### Dimension Table

**Dim_Customer**

* Customer ID
* Tenure
* Balance
* Credit Limit

### Fact Table

**Fact_Customer_Behaviour**

* Customer ID
* Purchases
* Cash Advance
* Payments
* Transactions
* Credit Limit
* Full Payment Percentage
* Tenure

## 📈 OLAP Operations

The project demonstrates:

* Roll-Up
* Drill-Down
* Slice
* Dice
* Pivot

## 🤖 Customer Segmentation

### Methodology

1. Feature selection
2. Standardization using `StandardScaler`
3. Evaluation of K = 2–7
4. Elbow Method and Silhouette Score
5. K-Means clustering with K = 3

### Best Result

* Optimal Clusters: **3**
* Silhouette Score: **0.268**

## 🧩 Customer Segments

| Segment                  | Customers | Description                                 |
| ------------------------ | --------: | ------------------------------------------- |
| High Value Customers     |     1,126 | High purchases, payments, and credit limits |
| Cash Advance Heavy Users |     1,463 | High balances and cash-advance usage        |
| Regular Customers        |     6,361 | Moderate spending and transaction activity  |

### Business Recommendations

* **High Value Customers:** Loyalty and premium rewards programs
* **Cash Advance Users:** Risk monitoring and financial guidance
* **Regular Customers:** Promotional offers and engagement campaigns

## 📉 PCA Visualization

PCA was used to visualize clusters in two dimensions.

* PC1: 24.6%
* PC2: 18.8%
* Total Variance Explained: **43.4%**

## 💡 Key Insights

The segmentation helps businesses:

* Identify valuable customers
* Understand spending behavior
* Detect high cash-advance dependency
* Improve marketing and retention strategies
* Support data-driven decisions

## 🛠️ Technologies

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* Jupyter Notebook

## ▶️ Run the Project

```bash
pip install -r requirements.txt
jupyter notebook credit-card-customer-segmentation.ipynb
```

## 📁 Structure

```text
credit-card-customer-segmentation/
├── credit-card-customer-segmentation.ipynb
├── CC GENERAL.csv
├── requirements.txt
└── README.md
```

## 🏁 Conclusion

Using ETL, OLAP, and K-Means clustering, this project identifies three distinct customer segments and provides actionable insights for customer management, marketing, and business decision-making.
