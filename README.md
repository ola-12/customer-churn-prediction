# Customer Churn Prediction with Machine Learning

## 1. Project Overview

Customer churn is a significant business challenge, particularly for subscription-based businesses. Understanding why customers discontinue their services can help organisations develop more effective customer retention strategies.

This project uses the IBM Telco Customer Churn dataset to explore customer behaviour, identify factors associated with churn, and develop machine learning models to predict customers who may discontinue their services.

The analysis combines exploratory data analysis, statistical interpretation, data preprocessing, classification modelling, and model evaluation.

## 2. Business Problem

Telecommunications companies need to identify customers who are more likely to leave their services so that appropriate retention strategies can be considered.

The key questions addressed in this project are:

- What customer characteristics and service arrangements are associated with churn?
- How do contract types and payment methods relate to customer retention?
- Can machine learning models identify customers with a higher likelihood of churning?
- How does adjusting the classification threshold affect model performance?
- What business recommendations can be derived from the findings?

## 3. Project Objectives

- Perform data cleaning and exploratory data analysis.
- Investigate relationships between customer characteristics and churn.
- Prepare numerical and categorical variables for machine learning.
- Develop and compare Logistic Regression and Random Forest classifiers.
- Evaluate model performance using appropriate classification metrics.
- Optimise the classification threshold using validation data.
- Interpret model coefficients and identify relevant churn indicators.
- Develop evidence-based business recommendations.

## 4. Dataset Description

**Dataset:** IBM Telco Customer Churn

**Source:** IBM Telco Customer Churn dataset.

The dataset contains 7,043 customer records and 21 columns, covering:

- Customer demographics.
- Account information.
- Subscription and contract details.
- Internet and telephone services.
- Payment methods and billing information.
- Customer tenure and charges.
- Churn status.

The target variable is `Churn`, which indicates whether a customer discontinued the service.

### Data Cleaning

The following preparation steps were performed:

- Converted `TotalCharges` from object to numeric format.
- Identified 11 missing values in `TotalCharges`.
- Confirmed that all 11 records had zero tenure and were classified as non-churners.
- Replaced these missing charge values with zero.
- Verified that no missing values remained.
- Excluded `customerID` from the model predictors.

The cleaned dataset retained all 7,043 observations.

## 5. Exploratory Data Analysis

Exploratory analysis was conducted to understand the distribution of churn and examine its relationship with customer characteristics.

### Key Findings

**Overall churn distribution**

- Non-churners: 5,174 (73.46%).
- Churners: 1,869 (26.54%).

**Churn by contract type**

| Contract Type | Churn Rate |
|---|---:|
| Month-to-month | 42.71% |
| One year | 11.27% |
| Two year | 2.83% |

Customers on month-to-month contracts had substantially higher churn rates than customers on longer-term contracts.

**Churn by payment method**

| Payment Method | Churn Rate |
|---|---:|
| Bank transfer (automatic) | 16.71% |
| Credit card (automatic) | 15.24% |
| Electronic check | 45.29% |
| Mailed check | 19.11% |

Electronic check users recorded the highest churn rate among the payment categories examined.

**Numerical characteristics**

| Customer Group | Average Tenure | Average Monthly Charges |
|---|---:|---:|
| Non-churners | 37.57 months | 61.27 |
| Churners | 17.98 months | 74.44 |

Churners had shorter average tenure and higher average monthly charges.

These findings describe associations in the dataset and do not establish causation.

## 6. Data Preprocessing and Model Development

The dataset was divided into training and testing sets using an 80:20 stratified split.

- Training set: 5,634 records.
- Testing set: 1,409 records.

A preprocessing pipeline was implemented using:

- **StandardScaler:** Standardisation of numerical variables.
- **OneHotEncoder:** Encoding of categorical variables.
- **ColumnTransformer:** Application of appropriate transformations to different feature groups.
- **Scikit-learn Pipeline:** Integration of preprocessing and model training to help prevent data leakage.

Two classification algorithms were developed:

### Logistic Regression

Used as an interpretable baseline classification model.

### Random Forest

Used as a tree-based ensemble model to capture potentially more complex relationships between customer characteristics and churn.

## 7. Model Evaluation

Both models were initially evaluated using the default classification threshold of 0.50.

### Initial Model Comparison

| Evaluation Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 80.55% | 78.28% |
| Precision | 65.72% | 61.89% |
| Recall | 55.88% | 47.33% |
| F1-score | 60.40% | 53.64% |
| ROC-AUC | 84.21% | 82.32% |

Logistic Regression performed better than Random Forest across all five reported evaluation metrics.

It was therefore selected for further threshold analysis.

## 8. Classification Threshold Optimisation

Because identifying potential churners is important in customer retention, the classification threshold was examined to understand its effect on precision and recall.

A separate validation subset was used to compare thresholds of 0.30, 0.40, and 0.50.

### Validation Results

| Threshold | Precision | Recall | F1-score |
|---|---:|---:|---:|
| 0.30 | 54.46% | 75.59% | 63.31% |
| 0.40 | 61.73% | 66.89% | 64.21% |
| 0.50 | 69.36% | 54.52% | 61.05% |

Among the three thresholds examined, 0.40 achieved the highest validation F1-score.

The final Logistic Regression model was subsequently refitted using the full training set and evaluated on the held-out test set at the selected threshold of 0.40.

### Final Test Results

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 77.71% |
| Precision | 56.82% |
| Recall | 66.84% |
| F1-score | 61.43% |
| ROC-AUC | 84.21% |

### Confusion Matrix

| | Predicted: No Churn | Predicted: Churn |
|---|---:|---:|
| Actual: No Churn | 845 | 190 |
| Actual: Churn | 124 | 250 |

The model correctly identified 250 of the 374 actual churners in the test set.

Compared with the default threshold of 0.50, the 0.40 threshold improved churn recall from 55.88% to 66.84%, while reducing precision.

This demonstrates the trade-off between identifying more potential churners and generating additional false-positive predictions.

The ROC-AUC remained unchanged because adjusting the classification threshold does not change the underlying probability ranking.

## 9. Feature Interpretation

The Logistic Regression coefficients were examined to understand how individual features were associated with predicted churn odds, conditional on the other model variables.

Notable findings included:

- **Tenure:** A strong negative coefficient, indicating lower churn odds with increasing tenure.
- **Two-year contracts:** Associated with lower predicted churn odds.
- **Month-to-month contracts:** Associated with higher predicted churn odds.
- **Fiber optic internet service:** Had a positive coefficient.
- **DSL internet service:** Had a negative coefficient.

These coefficients represent model associations, not causal effects.

Numerical variables were standardised, while categorical variables were one-hot encoded. Coefficient magnitudes should therefore be interpreted with appropriate consideration of their different encodings.

## 10. Business Recommendations

Based on the exploratory findings and model interpretation, the following recommendations are proposed:

1. **Strengthen month-to-month customer retention:** Consider targeted retention initiatives for customers on month-to-month contracts.
2. **Encourage longer-term subscriptions:** Evaluate incentives that may encourage customers to adopt one-year or two-year contracts.
3. **Review electronic check payments:** Investigate whether payment experience, customer preferences, or other factors contribute to the higher churn rate among electronic check users.
4. **Improve early customer engagement:** Develop onboarding and engagement initiatives for customers with shorter tenure.
5. **Review pricing and service experience:** Investigate the relationship between monthly charges, service combinations, and customer retention.
6. **Use predictive analytics responsibly:** Consider incorporating churn probabilities into customer retention workflows, subject to further validation and business cost assessment.

These recommendations are based on observed associations and should be tested through appropriate business experiments before implementation.

## 11. Project Limitations

- The dataset contains a moderate class imbalance.
- The analysis uses historical data and may not represent current customer behaviour.
- Only Logistic Regression and Random Forest were compared.
- Threshold optimisation examined three candidate thresholds rather than an exhaustive search.
- Model coefficients indicate associations rather than causal relationships.
- Business recommendations have not been validated through live operational experiments.
- Further validation is needed before deploying the model in a production environment.

## 12. Conclusion

This project demonstrates an end-to-end customer churn analysis and
