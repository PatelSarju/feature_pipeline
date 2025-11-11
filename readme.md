# 🧹 Customer Purchase Propensity - Data Cleaning & Feature Engineering Pipeline

## 📘 Project Overview
As a **Junior Data Analyst** at an e-commerce company, you work with multiple raw data sources (CSV, JSON, SQL, API) to **clean, preprocess, and engineer features** for a future ML model predicting whether a customer will make a purchase.  
🔧 Focus: **Data Preprocessing & Feature Engineering Pipeline (No model training)**

---

## 🎯 Learning Objectives
- 🧠 Understand end-to-end **data preprocessing workflow**
- 🧹 Practice **data cleaning, imputation, encoding, outlier handling, transformation & scaling**
- 📊 Handle different variable types for **ML readiness**

---

## 🧰 Tools Used
- 🐍 **Python**
- 📓 **Jupyter Notebook**
- 📦 **Pandas**, **NumPy**
- 📊 **Matplotlib**, **Seaborn**
- ⚙️ **Scikit-learn**
- 🗃️ **SQLite**, **JSON**, **CSV**
- 🌐 **API Integration (requests)**

---

## 🧩 Project Steps

### 🔹 Step 1: Project Planning
- Define problem & write short notes on **data analysis process** and **ML framing**

### 🔹 Step 2: Data Import & Understanding
- Load data from: `customers.csv`, `transactions.json`, `products.sql`, and API (`https://dummyjson.com/users`)  
- Merge datasets & explore using `.info()`, `.describe()`, `.head()`

### 🔹 Step 3: Exploratory Data Analysis (EDA)
- 📈 **Univariate:** Histograms, skew detection  
- 📊 **Bivariate:** Correlations (e.g., Income vs Purchase)  
- 🔍 **Multivariate:** Heatmaps, pairplots

### 🔹 Step 4: Handling Missing Data
- Techniques: `SimpleImputer`, `Most Frequent`, `KNN`, `MICE`, `Complete Case`

### 🔹 Step 5: Outlier Detection
- Methods: **Z-score**, **IQR**, **Percentile**, + optional **Winsorization**

### 🔹 Step 6: Handling Date & Mixed Variables
- Convert to datetime (`signup_date`, `last_purchase_date`)  
- Derive `days_since_last_purchase`

### 🔹 Step 7: Encoding Categorical Data
- Apply **Label**, **One-Hot**, **Ordinal** encoding  
- Also encode numerical features (e.g., binning income)

### 🔹 Step 8: Feature Scaling
- Use: `StandardScaler`, `MinMaxScaler`, `RobustScaler`, etc.  
- Combine via `ColumnTransformer`

### 🔹 Step 9: Feature Construction & Transformation
- Create new features (e.g., `purchase_per_day`)  
- Use transformations (`FunctionTransformer`, `PowerTransformer`)  
- Apply **binning** and **binarization**

### 🔹 Step 10: Final Output
- Export cleaned dataset → `processed_customer_data.csv`  
- Save pipeline → `feature_pipeline.py` / `.ipynb`

---

## 🧾 Summary
- 🧩 Techniques used: imputation, encoding, scaling, outlier handling, transformations  
- 🐞 Major issues: missing values, mixed data types, outliers  
- 📈 Best results: combination of **KNN Imputer + RobustScaler**
