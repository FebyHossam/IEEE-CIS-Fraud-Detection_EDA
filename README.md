# IEEE-CIS Fraud Detection — EDA Project

## 📌 Project Overview

This is a real-world data analysis project that simulates the role of a Data Analyst in a banking or fintech environment.

The objective is to understand fraudulent transactions by analyzing over **590,000 real transactions** and providing actionable insights and business recommendations.

---

## 🎯 Business Problem

Financial institutions lose millions of dollars due to fraudulent transactions.

**Goal:**
Analyze the data to understand **when, where, and how fraud occurs**, and support decision-making with data-driven insights.

---

## ❓ Business Questions

* What is the percentage of fraudulent transactions?
* What is the average transaction amount for fraud?
* When does fraud occur most frequently?
* Which payment methods are the most risky?
* Which products are most targeted?

---

## 📂 Dataset

* **Source:** IEEE-CIS Fraud Detection — Kaggle
* **Link:**[ https://www.kaggle.com/c/ieee-fraud-detection](https://www.kaggle.com/competitions/ieee-fraud-detection)
* **Size:** ~1GB

| Feature      | Value   |
| ------------ | ------- |
| Transactions | 590,540 |
| Columns      | 394     |

### Files:

```
ieee-fraud-detection/
├── train_transaction.csv   # Main transaction data
├── train_identity.csv      # Identity data
├── test_transaction.csv
├── test_identity.csv
└── sample_submission.csv
```

---

## 🛠️ Tech Stack

| Tool              | Purpose                 |
| ----------------- | ----------------------- |
| Python 3.10       | Core language           |
| Pandas            | Data analysis           |
| NumPy             | Numerical operations    |
| Matplotlib        | Visualization           |
| Seaborn           | Advanced visualization  |
| VS Code + Jupyter | Development environment |

---

## 📊 Project Roadmap

* Phase 1: EDA (Exploratory Data Analysis) ✅ Completed
* Phase 2: Data Cleaning 🔄 In Progress
* Phase 3: Data Analysis & KPIs ⬜ Upcoming
* Phase 4: Power BI Dashboard ⬜ Upcoming
* Phase 5: Business Report & Insights ⬜ Upcoming

---

## ✅ Phase 1: EDA — Completed

### 1️⃣ Business Understanding

Defined the business problem and key questions before analyzing the data.

---

### 2️⃣ Data Understanding

```python
train_trans = pd.read_csv('train_transaction.csv')
train_id    = pd.read_csv('train_identity.csv')

print("Transaction Shape:", train_trans.shape)
print("Identity Shape:", train_id.shape)
```

### Results:

* Transaction Data: **590,540 rows × 394 columns**
* Identity Data: **144,233 rows × 41 columns**
* Fraud Rate: **3.5% → Highly Imbalanced Dataset**

---

### Missing Values Summary:

| Category       | Columns |
| -------------- | ------- |
| >80% missing   | 55      |
| 30–80% missing | 137     |
| <30% missing   | 150     |
| No missing     | 52      |

---

### 3️⃣ Univariate Analysis

Analyzed individual features to understand distributions.

**Key Findings:**

* Most transactions have **low amounts (right-skewed distribution)**
* **Visa** is the most commonly used card type
* **Debit cards** are more common than credit cards
* **Product W** has the highest transaction volume

---

### 4️⃣ Bivariate Analysis

Analyzed relationships between features and fraud.

| Feature       | Highest Risk | Fraud Rate |
| ------------- | ------------ | ---------- |
| Product Type  | C            | 11.69%     |
| Card Type     | Discover     | 7.73%      |
| Card Category | Credit       | 6.68%      |

💡 **Insight:**
Transactions involving **Product C + Discover + Credit cards** show higher fraud risk.

---

### 5️⃣ Outliers Detection (IQR Method)

| Metric         | Normal   | Fraud   |
| -------------- | -------- | ------- |
| Outliers Count | 64,043   | 1,984   |
| Max Amount     | ~$30,000 | ~$5,000 |

💡 **Insight:**
Fraudsters tend to avoid very high transaction amounts (above ~$5,000) to reduce suspicion.

---

### 6️⃣ Correlation Analysis

**Key Findings:**

* `card3` shows the highest correlation with fraud (**+0.15**) → still weak
* `C1, C2, C6, C11` are highly correlated (**0.97–1.00**) → redundant features

💡 **Insight:**
No single feature strongly explains fraud → behavior is complex and multi-factorial.

---

### 7️⃣ Business Questions Summary

* Fraud Rate = **3.50%**
* Average Normal Amount = **$134.51**
* Average Fraud Amount = **$149.24** (+11%)
* Highest Risk Product = **C (11.69%)**
* Highest Risk Card Type = **Discover (7.73%)**
* Highest Risk Category = **Credit (6.68%)**
* Total Fraud Loss = **$3,083,844.86**

---

## 🔄 Phase 2: Data Cleaning — Upcoming

* Drop columns with >80% missing values
* Handle 30–80% missing values
* Fix data types
* Remove duplicates

---

## 📈 Phase 3: KPIs & Analysis — Upcoming

* Fraud Rate by Time
* Fraud Rate by Amount Range
* High-Risk Segments
* Monthly/Weekly Trends

---

## 📊 Phase 4: Power BI Dashboard — Upcoming

* Overview Page
* Fraud Analysis Page
* Risk Segments Page
* Recommendations Page

---

## 📝 Phase 5: Business Report — Upcoming

* Executive Summary
* Key Findings
* Recommendations
* Action Plan

---

## 🚀 How to Run

```bash
# Clone the repository
git clone https://github.com/FebyHossam/IEEE-CIS-Fraud-Detection_EDA
# Install requirements
pip install pandas numpy matplotlib seaborn jupyter

# Download dataset
kaggle competitions download -c ieee-fraud-detection

# Run the notebook
jupyter notebook EDA.ipynb
```
