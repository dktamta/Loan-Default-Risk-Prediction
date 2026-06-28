# 💰 Loan Default Risk Prediction using Decision Trees & Random Forest

> Predicting whether a borrower will fully repay a loan using Machine Learning — and comparing a single Decision Tree against a Random Forest classifier to understand the impact of ensemble learning.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge)

---

# 📖 Overview

Lending institutions face a critical question before approving any loan:

> 💭 *"Will this borrower repay the loan in full?"*

Accurately identifying risky borrowers helps reduce financial losses while ensuring responsible lending decisions.

In this project, we use the **LendingClub Loan Dataset** to build machine learning models that predict whether a borrower will **fail to fully repay a loan** (`not.fully.paid = 1`).

Two popular classification algorithms are compared:

- 🌳 Decision Tree Classifier
- 🌲 Random Forest Classifier

The project demonstrates how ensemble learning affects prediction performance and highlights why evaluation metrics are often more important than accuracy alone.

---

# 📁 Project Structure

```text
📦 Loan-Default-Risk-Prediction
 ┣ 📓 Loan-Default-Risk-Prediction.ipynb    # Complete notebook
 ┣ 📄 loan_data.csv                         # LendingClub dataset
 ┣ 🖼️ images/                              # Visualizations used in README
 ┗ 📘 README.md                            # Project documentation
```

---

# 🎯 Objective

| Goal | Description |
|------|-------------|
| 📊 Explore | Understand borrower characteristics through EDA |
| 🧹 Prepare | Convert categorical variables into machine-readable features |
| 🌳 Build | Train a Decision Tree classifier |
| 🌲 Improve | Train a Random Forest classifier |
| 📈 Evaluate | Compare both models using classification metrics |
| 💼 Interpret | Understand which model is more useful for credit risk prediction |

---

# 🗂️ Dataset

The dataset contains historical LendingClub loan records.

| Feature | Description |
|----------|-------------|
| `credit.policy` | Whether the borrower met LendingClub credit policy |
| `purpose` | Purpose of the loan |
| `int.rate` | Interest rate |
| `installment` | Monthly installment amount |
| `log.annual.inc` | Log of annual income |
| `dti` | Debt-to-income ratio |
| `fico` | FICO credit score |
| `days.with.cr.line` | Credit history length |
| `revol.bal` | Revolving balance |
| `revol.util` | Revolving utilization (%) |
| `inq.last.6mths` | Credit inquiries in last 6 months |
| `delinq.2yrs` | Delinquencies in last 2 years |
| `pub.rec` | Public derogatory records |
| 🎯 `not.fully.paid` | Target Variable (1 = Loan Default) |

---

# 🧠 Skills Used

- 🐍 Python
- 🐼 Pandas & NumPy
- 📊 Matplotlib & Seaborn
- 🌳 Decision Tree Classification
- 🌲 Random Forest Classification
- 🔄 One-Hot Encoding
- ✂️ Train/Test Split
- 📈 Exploratory Data Analysis (EDA)
- 📉 Classification Report
- 📊 Confusion Matrix
- 📓 Jupyter Notebook

---

# 🚀 Project Workflow

```text
📥 Load Data
      ↓
🔍 Exploratory Data Analysis
      ↓
🧹 Feature Engineering
      ↓
🔄 One-Hot Encoding
      ↓
✂️ Train/Test Split
      ↓
🌳 Decision Tree
      ↓
📊 Evaluation
      ↓
🌲 Random Forest
      ↓
📈 Model Comparison
```

---

# 🔎 Exploratory Data Analysis

The project begins with visual exploration of borrower characteristics.

Key questions explored include:

- 📈 Do borrowers with lower FICO scores default more?
- 💰 Are higher interest rates associated with higher risk?
- 🏦 Which loan purposes have the highest default rates?
- 📉 How does LendingClub's credit policy relate to repayment?

Example visualizations include:

![fico](images/fico.png)
![fico notfully](images/fico_notfullypaid.png)
![loan purpose](images/loan_purpose.png)
![jointplot](images/jointplot.png)
![credit policy](images/fico_interest_rate_creditpolicy.png)

---

# 🧹 Data Preprocessing

Before training the models:

- Converted categorical variable (`purpose`) into dummy variables using One-Hot Encoding.
- Split the dataset into **70% Training** and **30% Testing** data.
- Prepared the data for supervised classification.

---

# 🌳 Decision Tree Model

A Decision Tree classifier is used as the baseline model.

## Performance

| Metric | Class 0 | Class 1 |
|--------|:-------:|:-------:|
| Precision | 0.85 | 0.18 |
| Recall | 0.82 | 0.22 |
| F1-score | 0.84 | 0.20 |

### Overall Accuracy

**73%**

*(Insert Decision Tree Confusion Matrix image here.)*

---

# 🌲 Random Forest Model

A Random Forest classifier containing **600 decision trees** is trained to reduce overfitting and improve generalization.

## Performance

| Metric | Class 0 | Class 1 |
|--------|:-------:|:-------:|
| Precision | 0.85 | 0.50 |
| Recall | 1.00 | 0.02 |
| F1-score | 0.92 | 0.03 |

### Overall Accuracy

**85%**

*(Insert Random Forest Confusion Matrix image here.)*

---

# 📊 Model Comparison

| Metric | Decision Tree | Random Forest |
|---------|--------------|---------------|
| Accuracy | **73%** | **85%** |
| Simplicity | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| Interpretability | Excellent | Moderate |
| Overfitting Risk | Higher | Lower |
| Generalization | Moderate | Better |

---

# 💡 Key Insights

✅ Random Forest significantly improves overall accuracy.

✅ Decision Trees are easier to interpret but more prone to overfitting.

✅ Due to class imbalance, accuracy alone is not sufficient.

✅ Precision, Recall, F1-score, and the Confusion Matrix provide a much clearer picture of model performance.

✅ Ensemble methods often improve stability, but the best model depends on the business objective.

---

# 📦 How to Run This Project

```bash
# Clone Repository
git clone https://github.com/dktamta/Loan-Default-Risk-Prediction.git

# Move into project folder
cd Loan-Default-Risk-Prediction

# Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn jupyter

# Launch notebook
jupyter notebook Loan-Default-Risk-Prediction.ipynb
```

---

# 🌟 What I Learned

- Performing Exploratory Data Analysis for financial datasets
- Preparing categorical variables using One-Hot Encoding
- Building Decision Tree classifiers
- Understanding ensemble learning with Random Forest
- Evaluating classification models beyond simple accuracy
- Comparing machine learning models using multiple performance metrics

---

# 🙌 Acknowledgements

This project uses the publicly available **LendingClub Loan Dataset**, widely used for learning classification techniques and credit risk modeling.

---

# 👤 Author

**Deepak Kumar Tamta**

🧑‍💻 Data Scientist

🔗 [LinkedIn](https://www.linkedin.com/in/deepak-tamta/)

🐙 [GitHub](https://github.com/dktamta/)

---