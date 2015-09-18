# Predict categorical fields

Predict the value of a categorical field using the values of other fields in that event. A common use of these predictions is to identify anomalies: high-confidence predictions that turn out to be incorrect may be considered anomalous. IT admins could predict the correct values of missing configuration variables; security analysts could predict what actions a user is likely to perform and raise an alert when the user behaves unexpectedly; and business analysts could predict customer churn based on other factors.

**Algorithm**: Logistic Regression

**Examples**
* Predict Telecom Customer Churn (showcase_classification?ml_toolkit_dataset=Churn) 
* Predict Species of Iris from Physical Measurements (showcase_classification? ml_toolkit_dataset=Iris)
* Predict Incidence of Diabetes from Health Metrics (showcase_classification? ml_toolkit_dataset=Diabetes)
(showcase_outlier_detection)
