# Customer Segmentation using K-Means Clustering & PCA

Customer segmentation helps businesses understand their audience based
on behaviors, spending patterns, and demographics.\
This project applies **K-Means Clustering**, **PCA**, and **EDA** to
group customers into meaningful segments for targeted marketing.

------------------------------------------------------------------------

## 🚀 Project Overview

This project includes:

-   Data Import & Cleaning\
-   Exploratory Data Analysis (EDA)\
-   Feature Engineering\
-   Standardization\
-   Principal Component Analysis (PCA)\
-   K-Means Clustering\
-   Cluster Visualization\
-   Insights & Business Interpretation

------------------------------------------------------------------------

## 📁 Dataset

The project uses **customer_segmentation.csv**, containing:

-   Customer demographics\
-   Purchase behavior\
-   Spending score\
-   Income level\
-   Engagement history

------------------------------------------------------------------------

## 🛠️ Tech Stack

-   Python 3\
-   Pandas\
-   NumPy\
-   Matplotlib & Seaborn\
-   Scikit-learn

------------------------------------------------------------------------

## 📌 Key Steps

### 1️⃣ Load the Data

``` python
df = pd.read_csv('/kaggle/input/customer-segmentation-clustering/customer_segmentation.csv')
```

### 2️⃣ Data Cleaning

Handling missing values, renaming columns, removing irrelevant fields.

### 3️⃣ EDA

Checking distributions, correlations, outliers.

### 4️⃣ Feature Scaling

``` python
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler()
scaled_data = scaler.fit_transform(df_numeric)
```

### 5️⃣ PCA

Reduced dimensionality for visualization & clustering.

### 6️⃣ K-Means Clustering

Used Elbow Method & Silhouette Score to determine optimal *k*.

### 7️⃣ Visualization

Clusters plotted using PCA components.

------------------------------------------------------------------------

## 🎯 Results & Insights

-   Customers were grouped into meaningful behavioral clusters.\
-   PCA helped reduce complexity while retaining variance.\
-   Clusters highlighted profiles such as:
    -   High spenders\
    -   Budget-conscious customers\
    -   Loyal customers

These insights help businesses with targeted marketing & retention.

------------------------------------------------------------------------

## 📚 Folder Structure

    Customer-Segmentation/
    ├── customer-segmentation-clustering-pca.ipynb
    ├── customer_segmentation.csv
    └── README.md

------------------------------------------------------------------------

## 📝 Future Enhancements

-   Add DBSCAN / Hierarchical Clustering\
-   Hyperparameter tuning\
-   Build a customer profiling dashboard\
-   Deploy using Streamlit

------------------------------------------------------------------------

## 💡 Author

**Vandana Jain**\
MSc Data Science \| ML & Analytics Enthusiast\
Feel free to connect or contribute!
