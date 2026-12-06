# Heart Disease Prediction

## Problem Statement
Predicting whether a patient has heart disease based on their information.

## Dataset
- Source: Kaggle (Heart Failure Prediction)
- 918 rows, 12 features
- Target: `HeartDisease` (1 = Patient, 0 = Normal)

## Approach

1. Exploratory Data Analysis (EDA)
2. Data cleaning and text column encoding (`pd.get_dummies`)
3. Train-test split (80/20)
4. Model: Logistic Regression, Random Forest

## Results
![Confusion Matrix](images/confusion_matrix.png)

| Model | Accuracy | False Negative |
|---|---|---|
| Logistic Regression | 88.6% | 7 |
| Random Forest | 88.0% | 11 |
| Logistic Regression (tuned, C=0.1) | 87.0% | 9 |

In healthcare, it is important to keep the negatives low, so logistic regression is considered good.

## Tech Stack
Python, pandas, scikit-learn, matplotlib, seaborn, Jupyter

## How to Run
```bash
git clone https://github.com/emon-p/Heart_Disease_Project.git
cd Heart_Disease_Project
pip install -r requirements.txt
jupyter notebook
````

## Future Improvements
- Hyperparameter tuning (GridSearchCV)
- Aro model try (XGBoost)
- Building a web app with Streamlit

## Author
Emon Prajapati
