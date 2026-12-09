# 🏦 Loan Approval Prediction

A machine learning project that predicts whether a loan application will be **approved or rejected**.

![Python](https://img.shields.io/badge/Python-3.x-blue) ![Scikit-learn](https://img.shields.io/badge/Scikit--learn-orange) ![Type](https://img.shields.io/badge/Type-Classification-green) ![Accuracy](https://img.shields.io/badge/Best%20Accuracy-94.02%25-brightgreen)

## 🔗 Project Files
- 📓 [Jupyter Notebook](notebooks/Loan_approval.ipynb)
- 📊 [Dataset (CSV)](data/loan_approval_classification.csv)

## 🎯 Objective
Predict if a loan will be approved (1) or rejected (0) using the applicant's financial details.

## 📂 Dataset
- **Rows:** 8,200
- **Columns:** 14
- **Target:** `loan_approved`
- **Features:** age, annual income, credit score, loan amount, loan term, employment years, debt-to-income, credit lines, past defaults, home ownership, education, loan purpose

## ⚙️ Steps Followed
1. Data cleaning (removed `customer_id`)
2. One-hot encoding of categorical columns
3. Train-test split (80/20)
4. Feature scaling
5. Trained 9 models
6. Hyperparameter tuning with GridSearchCV
7. Compared models and picked the best

## 🏆 Model Results

| Model | Test Accuracy |
|---|---|
| **SVM** | **94.02%** |
| Logistic Regression | 93.71% |
| AdaBoost | 93.35% |
| Gradient Boosting | 92.26% |
| XGBoost | 92.26% |
| Random Forest | 90.73% |
| Naive Bayes | 87.44% |
| KNN | 86.59% |
| Decision Tree | 86.46% |

## ✅ Best Model: SVM
| Metric | Score |
|---|---|
| Accuracy | 94.02% |
| Precision | 0.93 |
| Recall | 0.96 |
| F1 Score | 0.94 |

## 💡 Key Insights
- Applicants with **lower debt-to-income ratio** and **higher credit score** are approved more often.
- **Past defaults** reduce the chance of approval.
- Simple models (SVM, Logistic Regression) performed better than tree-based models.
- KNN and Decision Tree overfit, with high training accuracy but lower test accuracy.

## 🛠️ Tools Used
Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn

## ▶️ How to Run
1. Download the notebook and dataset
2. Install libraries: `pip install pandas numpy scikit-learn matplotlib seaborn`
3. Open the notebook in Jupyter and run all cells
