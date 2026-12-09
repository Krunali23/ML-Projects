# 🏦 Loan Approval Prediction (Classification)

![Python](https://img.shields.io/badge/Python-3.x-blue) ![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-orange) ![Task](https://img.shields.io/badge/Task-Classification-green) ![Best Accuracy](https://img.shields.io/badge/Best%20Accuracy-94.02%25-brightgreen)

## 📌 Problem Statement
Banks receive thousands of loan applications. Checking each one by hand is slow and inconsistent.
This project builds a machine learning model that predicts whether a loan application will be **Approved (1)** or **Rejected (0)** from the applicant's financial profile.

## 📂 Dataset
| Item | Details |
|---|---|
| File | `data/loan_approval_classification.csv` |
| Size | 8,200 rows × 14 columns |
| Target | `loan_approved` (52% approved, 48% rejected) |
| Missing values | None |
| Duplicates | Checked in the notebook |

**Features:** age, annual_income, credit_score, loan_amount, loan_term_months, employment_years, debt_to_income, num_credit_lines, past_defaults, home_ownership, education, loan_purpose.

## 🔄 Project Workflow
```
Load data → Clean (drop customer_id) → One-hot encode → Train/Test split (80/20, stratified)
→ Scale (StandardScaler) → Train 9 models → Tune with GridSearchCV (5-fold) → Compare → Pick best
```

## 📊 Exploratory Data Analysis

**Target is balanced, so accuracy is a fair metric**

![Class Distribution](outputs/01_class_distribution.png)

**Correlation between features**

![Correlation Heatmap](outputs/02_correlation_heatmap.png)

**Approved applicants have higher credit score and income, and lower debt-to-income**

![Key Features](outputs/03_key_features_vs_approval.png)

| Average value | Rejected | Approved |
|---|---|---|
| Credit score | 653 | 709 |
| Debt-to-income | 0.40 | 0.26 |
| Annual income | 53,896 | 65,396 |
| Past defaults | 0.60 | 0.19 |

## 🤖 Models Trained
Logistic Regression, Decision Tree, Random Forest, Gradient Boosting, AdaBoost, XGBoost, SVM, KNN, Naive Bayes. Each was tuned with GridSearchCV.

## 🏆 Results

| Rank | Model | Test Accuracy |
|---|---|---|
| 1 | **SVM (RBF)** | **94.02%** |
| 2 | Logistic Regression | 93.71% |
| 3 | AdaBoost | 93.35% |
| 4 | Gradient Boosting | 92.26% |
| 4 | XGBoost | 92.26% |
| 6 | Random Forest | 90.73% |
| 7 | Naive Bayes | 87.44% |
| 8 | KNN | 86.59% |
| 9 | Decision Tree | 86.46% |

![Model Comparison](outputs/04_model_comparison.png)

### Best Model: SVM (C=0.1, gamma=0.01, kernel=rbf)
| Metric | Score |
|---|---|
| Accuracy | 0.940 |
| Precision | 0.930 |
| Recall | 0.958 |
| F1 Score | 0.944 |
| ROC-AUC | 0.988 |

| Confusion Matrix | ROC Curve |
|---|---|
| ![Confusion Matrix](outputs/05_confusion_matrix.png) | ![ROC Curve](outputs/06_roc_curve.png) |

### Most Important Features
![Feature Importance](outputs/07_feature_importance.png)

## 💡 Key Insights
1. **Debt-to-income ratio** is the strongest factor, followed by **credit score** and **annual income**.
2. **Past defaults** clearly reduce approval chances (0.19 average for approved vs 0.60 for rejected).
3. Simple models (SVM, Logistic Regression) beat complex tree models, which means the classes are separated by smooth boundaries.
4. **Overfitting check:** KNN reached 100% train accuracy but only 86.6% on test, and Decision Tree and Random Forest also overfit. SVM and Logistic Regression have train and test accuracy close together.
5. Recall of 95.8% means the model rarely misses a good applicant.

## 🚀 Business Use
- Speeds up first-level screening of loan applications
- Gives consistent decisions based on data
- Flags risky applicants (high debt-to-income, past defaults) early

## ⚠️ Limitations and Future Work
- Dataset is clean and balanced, real bank data is usually messier and imbalanced
- Try SHAP for explaining single predictions
- Build a Streamlit app for live predictions
- Test on more recent or external data

## ▶️ How to Run
1. Install libraries: `pip install -r ../../requirements.txt`
2. Open `notebooks/Loan_approval.ipynb` in Jupyter
3. If the CSV is not found, change the path to `../data/loan_approval_classification.csv`
4. Run all cells from top to bottom

## 🛠️ Tech Stack
Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn
