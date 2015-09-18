# Predict categorical fields

Predict the value of a categorical field using the values of other fields in that event. A common use of these predictions is to identify anomalies: high-confidence predictions that turn out to be incorrect may be considered anomalous. IT admins could predict the correct values of missing configuration variables; security analysts could predict what actions a user is likely to perform and raise an alert when the user behaves unexpectedly; and business analysts could predict customer churn based on other factors.

**Algorithm**: Logistic Regression

**Input requirements**

    The fields, formats, number of events, etc. for those providing data via their own search.

**Showcase examples**

* Predict Telecom Customer Churn

* Predict Species of Iris from Physical Measurements

* Predict Incidence of Diabetes from Health Metrics

**Parameters**

    Describe what the parameters mean and what valid values are

**Panels**

    Describe what the resulting panels show and how to interpret them (e.g., coefficients in linear regression are the learned model, itself)

**Use cases**

    Describe the use cases that each panel could be used for (e.g., coefficients in lin reg give a sense of the relative importance of the fields in making predictions)

**Exit points**

    Describe the exit points of the showcase (e.g., Train Model in Search) and what they do

**Data sets**

*

<!--How showcase activities might be pipelined together to create complex analytics-->