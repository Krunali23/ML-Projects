# 🏥 Medical Insurance Cost Prediction

A machine learning project that predicts a person's **yearly medical insurance charges** from health and lifestyle details.

![Python](https://img.shields.io/badge/Python-3.x-blue) ![Scikit-learn](https://img.shields.io/badge/Scikit--learn-orange) ![Type](https://img.shields.io/badge/Type-Regression-green) ![R2](https://img.shields.io/badge/Best%20R%C2%B2-0.953-brightgreen)

## 🔗 Project Files
- 📓 [Jupyter Notebook]([./notebook/Medical_Insurance.ipynb](https://github.com/Krunali23/ML-Projects/blob/main/Regression/Medical-Insurance-cost-prediction/%20notebook/Medical_Insurance.ipynb))
- 📊 [Dataset (CSV)](https://github.com/Krunali23/ML-Projects/blob/main/Regression/Medical-Insurance-cost-prediction/data/medical_insurance_cost_regression%20.csv)

## 🎯 Objective
Predict `insurance_charges` using details such as age, BMI, smoking status, chronic conditions, exercise, alcohol use and region.

## 📂 Dataset
- **Rows:** 8,200
- **Columns:** 11
- **Target:** `insurance_charges`
- **Missing values:** None

## ⚙️ Steps Followed
1. Data cleaning (removed `policy_id`)
2. One-hot encoding of categorical columns
3. Train-test split
4. Feature scaling
5. Trained 8 regression models
6. Hyperparameter tuning with GridSearchCV
7. Compared models and picked the best

## 🏆 Model Results (after tuning)

| Model | R² Score | MAE |
|---|---|---|
| **SVR** | **0.9528** | **1457** |
| XGBoost | 0.9524 | 1465 |
| Gradient Boosting | 0.9517 | 1466 |
| Linear Regression | 0.9443 | 1569 |
| Random Forest | 0.9427 | 1595 |
| AdaBoost | 0.9364 | 1679 |
| Decision Tree | 0.9212 | 1884 |
| KNN | 0.8986 | 2074 |

## ✅ Best Model: SVR
The tuned SVR explains about **95.3%** of the variation in insurance charges, with an average error (MAE) of about **1457**.

## 💡 Key Insights
- **Smokers pay much more**: about 26,600 on average, compared with about 12,400 for non-smokers.
- **Chronic conditions raise the cost**: about 12,200 with 0 conditions and 25,700 with 3 conditions.
- **Age** also has a strong link with higher charges.
- SVR scored very low with default settings (R² 0.009) but reached 0.953 after tuning, so **hyperparameter tuning matters**.
- SVR, XGBoost and Gradient Boosting are almost tied, and even simple Linear Regression performs well (R² 0.944).

## 🛠️ Tools Used
Python, Pandas, NumPy, Scikit-learn, XGBoost, Matplotlib, Seaborn

## ▶️ How to Run
1. Download the notebook and dataset
2. Install libraries: `pip install pandas numpy scikit-learn matplotlib seaborn xgboost`
3. Open the notebook in Jupyter and run all cells
