# 📊 Customer Churn Analysis (Exploratory Data Analysis)

## 📌 Project Overview

Customer churn occurs when customers stop doing business with a company.
Understanding the reasons behind churn helps companies improve **customer retention** and reduce **revenue loss**.

This project performs **Exploratory Data Analysis (EDA)** on a telecom customer dataset to uncover patterns and factors that influence customer churn.

The analysis focuses on identifying key drivers of churn and generating insights that could help businesses improve retention strategies.

---

## 📂 Dataset

The dataset contains telecom customer information including:

* Customer demographics
* Services subscribed
* Account information
* Billing details
* Churn status

Dataset size:

* **7043 rows**
* **20 features**

---

## 🛠 Tools & Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## 🧹 Data Cleaning

Before performing analysis, the following preprocessing steps were applied:

* Converted **TotalCharges** from object type to numeric
* Handled missing values in `TotalCharges`
* Removed `customerID` as it is not useful for analysis
* Verified dataset for duplicates and inconsistencies

---

## 📈 Exploratory Data Analysis

The following analyses were performed:

* Churn distribution
* Demographic analysis
* Service subscription analysis
* Contract type analysis
* Tenure analysis
* Monthly charges analysis
* Correlation analysis

---

# 📊 Key Visualizations

## Churn Distribution

![Churn Distribution](images/churn_distribution.png)

This visualization shows the distribution of customers who stayed versus those who churned.

---

## Churn by Contract Type

![Contract vs Churn](images/contract_churn.png)

Customers with **month-to-month contracts show significantly higher churn rates** compared to customers with long-term contracts.

---

## Tenure vs Churn

![Tenure vs Churn](images/tenure_churn.png)

Customers who churn tend to have **significantly lower tenure**, suggesting that churn often occurs during the **early stages of the customer lifecycle**.

---

## Monthly Charges vs Churn

![Monthly Charges vs Churn](images/monthly_charges.png)

Customers who churn tend to have **higher monthly charges**, indicating that pricing or perceived value may influence churn.

---

# 🔍 Key Insights

* Customers with **month-to-month contracts have the highest churn rate**
* Customers with **shorter tenure are more likely to churn**
* **Higher monthly charges correlate with increased churn**
* Customers using **fiber optic internet services show relatively higher churn**
* **Long-term contracts significantly improve customer retention**

---

# 💡 Business Recommendations

Based on the analysis:

* Encourage customers to adopt **long-term contracts**
* Implement **early retention programs** for new customers
* Offer **bundled service packages or loyalty programs**
* Improve service quality for **fiber optic customers**

These strategies could help telecom companies **reduce churn and improve customer retention**.

---

# 📁 Project Structure

```
customer-churn-eda
│
├── customer_churn_eda.ipynb
├── Customer Churn.csv
├── README.md
└── images
    ├── churn_distribution.png
    ├── contract_churn.png
    ├── tenure_churn.png
    └── monthly_charges.png
```

---

# ▶️ How to Run the Project

1. Clone the repository

```
git clone <repository-url>
```

2. Install required libraries

```
pip install pandas numpy matplotlib seaborn
```

3. Open Jupyter Notebook

```
jupyter notebook
```

4. Run the notebook cells sequentially.

---
