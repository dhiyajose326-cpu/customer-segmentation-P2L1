# 📊 Customer Segmentation Analysis — iFood Marketing Dataset

## 📌 Project Overview

This project performs **customer segmentation** for an online retail company using the **iFood marketing dataset**. The goal is to identify distinct customer groups based on their purchasing behavior, demographics, and engagement with marketing campaigns.

By understanding these segments, businesses can:

* Improve personalized marketing strategies
* Increase customer retention
* Boost sales through targeted offers
* Identify high-value customers

---

## 🧠 Key Objectives

✔ Clean, transform, and explore customer data
✔ Perform descriptive statistics & visualize trends
✔ Apply **K-Means clustering** for customer segmentation
✔ Reduce dimensionality using **PCA** for visualization
✔ Interpret clusters and derive business insights

---

## 📂 Dataset Description

The dataset used is **ifood_df.csv**, containing the following feature groups:

### **Demographics**

* `Income`, `Age`, `Kidhome`, `Teenhome`, `Customer_Days`

### **Recency**

* `Recency` (days since last purchase)

### **Purchases (Monetary Value)**

* `MntWines`, `MntFruits`, `MntMeatProducts`,
  `MntFishProducts`, `MntSweetProducts`, `MntGoldProds`
* `MntTotal` (engineered feature)

### **Purchasing Channels**

* `NumDealsPurchases`, `NumWebPurchases`,
  `NumCatalogPurchases`, `NumStorePurchases`,
  `NumWebVisitsMonth`

### **Marketing Campaign Responses**

* `AcceptedCmp1` to `AcceptedCmp5`, `Response`,
* `AcceptedCmpOverall`, `TotalAcceptedCmp` (engineered feature)

### **Categorical Encoded Columns**

* Marital status dummies
* Education level dummies

---

## 🧹 Data Preprocessing

Steps performed:

1. Handling missing values
2. Removing duplicates
3. Feature engineering

   * `MntTotal` (total revenue per customer)
   * `TotalAcceptedCmp` (count of all accepted campaigns)
4. Scaling numeric features with **StandardScaler**
5. Selecting features relevant for clustering

---

## 🤖 Clustering Approach

### **1. Optimal Number of Clusters**

Used:

* **Elbow Method (Inertia)**
* **Silhouette Score**

### **2. K-Means Clustering**

Using the optimal `k` (e.g., 4), customers are grouped based on:

* Spending behavior
* Income
* Family structure
* Online/offline purchase activity
* Recency
* Campaign acceptance behavior

### **3. PCA Visualization**

Converted multi-dimensional data into **2D PCA components** to visualize clusters.

---

## 📈 Visualizations Included

* Correlation heatmap
* Elbow curve
* Silhouette score plot
* PCA scatter plot of customer clusters
* Cluster summary tables

---

## 📊 Insights Summary

Example insights:

### **Cluster 0 – High-Value Loyal Customers**

* High income
* High total spending
* Responds to campaigns
* Low recency

### **Cluster 1 – At-Risk Customers**

* Low purchases
* High recency
* Low engagement

### **Cluster 2 – Family-Centric Moderate Spenders**

* Higher number of kids/teens
* Moderate spending
* Prefer store purchases

### **Cluster 3 – Online Shopaholics**

* High web purchases
* More website visits
* Higher acceptance of promotions

---

## 🛠 Technologies Used

* Python
* Pandas & NumPy
* Scikit-learn
* Matplotlib & Seaborn
* PCA (Sklearn)
* Jupyter Notebook

---

## 📁 Project Structure

```
📦 Customer-Segmentation-iFood  
│
├── ifood_df.csv  
├── customer_segmentation.ipynb  
├── customer_segments.csv  
├── README.md  
└── images/
    ├── elbow_plot.png
    ├── silhouette_plot.png
    └── pca_clusters.png
```

---

## 🚀 How to Run

1. Clone the repository

   ```
   git clone https://github.com/yourusername/yourrepo.git
   ```
2. Install dependencies

   ```
   pip install -r requirements.txt
   ```
3. Run the Jupyter notebook

   ```
   jupyter notebook
   ```
4. Execute all cells to reproduce analysis & visualizations.
