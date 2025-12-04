# PredictHealthMetrics Dashboard

This project analyzes health metrics to perform two predictive tasks:

1. Predicting blood pressure using regression models
2. Predicting diabetes outcome using classification models

The workflow includes data cleaning, visualization, feature analysis, and model training using linear and logistic models.

## Dataset

The dataset includes the following features:

- `Pregnancies` — number of pregnancies
- `Glucose` — plasma glucose concentration
- `BloodPressure` — diastolic blood pressure
- `SkinThickness` — triceps skinfold thickness
- `Insulin` — 2-hour serum insulin
- `BMI` — body mass index
- `DiabetesPedigreeFunction` — diabetes pedigree function
- `Age` — age of the patient
- `Outcome` — target variable for diabetes (0 = no, 1 = yes)

## Workflow

1. **Data Cleaning**

   - Handle missing values and zero entries where inappropriate
   - Detect and remove outliers

2. **Visualization**

   - Explore correlations between features
   - Identify patterns and distributions
   - Compare metrics between diabetic and non-diabetic patients

3. **Regression Task (Blood Pressure Prediction)**

   - Split data into training and testing sets
   - Train linear models:
     - Linear Regression
     - Lasso Regression
     - Ridge Regression
     - Elastic Net Regression
   - Evaluate using RMSE, MAE, and R²

4. **Classification Task (Diabetes Prediction)**
   - Split data into training and testing sets
   - Train Logistic Regression
   - Evaluate using accuracy, precision, recall, F1-score, and ROC-AUC

## Insights

- BMI, glucose, and age are significant predictors of blood pressure.
- Glucose levels and BMI strongly influence diabetes outcome.
- Regularization methods improve regression model generalization.
- Logistic regression provides interpretable results for diabetes risk assessment.

## Recommendations

- Use predictive models for early detection and monitoring of diabetes risk.
- Incorporate feature engineering and interaction terms to improve prediction accuracy.
- Extend analysis with additional health metrics for more comprehensive predictions.
