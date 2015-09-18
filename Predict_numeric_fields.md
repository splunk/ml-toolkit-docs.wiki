# Predict numeric fields

Predict the value of a numeric field using a weighted combination of the values of other fields in that event. A common use of these predictions is to identify anomalies: predictions that differ significantly from the actual value may be considered anomalous. IT admins could predict the values of sensors that were malfunctioning; security analysts could predict how much data a user is likely to transfer and flag unusually high prediction errors; and business analysts could predict the likely spending habits of customers.

**Algorithm**: Linear Regression

**Examples**
* Predict Median House Value (showcase_linear_regression?ml_toolkit_dataset=Housing) 
* Predict Baseball Runs (showcase_linear_regression?ml_toolkit_dataset=Runs Scored) 
* Predict App Usage from Other Apps (showcase_linear_regression?ml_toolkit_dataset=App Usage), (showcase_classification)
