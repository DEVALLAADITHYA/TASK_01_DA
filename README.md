# TASK_01_DA
# Mall Customer Segmentation Data – Cleaning & Preprocessing

## 📌 Objective

The goal of this task was to clean and preprocess the **Mall Customer Segmentation Data** by handling missing values, duplicates, inconsistent formats, and incorrect data types to prepare it for further analysis or modeling.

---

## 🛠️ Tools Used

* **Python (Pandas, NumPy)**
* Google Colab*

---

## 🔹 Dataset Description

Original dataset columns:

* `CustomerID` → Unique ID of the customer
* `Genre` → Gender of the customer (Male/Female)
* `Age` → Age of the customer (numeric)
* `Annual Income (k$)` → Annual income of customer in thousands
* `Spending Score (1-100)` → Score assigned by the mall based on spending behavior

---

## 🔹 Data Cleaning Steps

1. **Loaded dataset** using Pandas.
2. **Handled missing values** → checked with `.isnull().sum()` and dropped rows with nulls.
3. **Removed duplicate records** using `.drop_duplicates()`.
4. **Standardized categorical text values**:

   * Converted `Genre` column to lowercase (`male`, `female`).
5. **Renamed columns** to be uniform:

   * From → `CustomerID, Genre, Age, Annual Income (k$), Spending Score (1-100)`
   * To → `customerid, genre, age, annual_income_(k$), spending_score_(1-100)`
6. **Fixed data types**:

   * Converted `customerid, age, annual_income_(k$), spending_score_(1-100)` → integer type.
7. **Exported cleaned dataset** as `cleaned_mall_customers.csv`.

---

## 🔹 Deliverables

* **Cleaned Dataset File** → `cleaned_mall_customers.csv`
* **Summary of Changes**

  * Missing values removed
  * Duplicates removed
  * Gender column standardized
  * Column names normalized
  * Data types corrected

---

## 📊 Before vs After Cleaning

| Step          | Before Example                  | After Example            |
| ------------- | ------------------------------- | ------------------------ |
| Gender values | `Male , male , FEMALE`          | `male`, `female`         |
| Column names  | `Annual Income (k$)`            | `annual_income_(k$)`     |
| Data types    | `Age` as float/string mix       | `Age` as integer         |
| Duplicates    | Multiple repeated `CustomerID`s | All unique `CustomerID`s |

---



