# Predict numeric fields

Predict the value of a numeric field using a weighted combination of the values of other fields in that event. A common use of these predictions is to identify anomalies: predictions that differ significantly from the actual value may be considered anomalous. IT admins could predict the values of sensors that were malfunctioning; security analysts could predict how much data a user is likely to transfer and flag unusually high prediction errors; and business analysts could predict the likely spending habits of customers.

**Algorithm**: Linear Regression

**Examples**
* Predict Median House Value (showcase_linear_regression?ml_toolkit_dataset=Housing) 
* Predict Baseball Runs (showcase_linear_regression?ml_toolkit_dataset=Runs Scored) 
* Predict App Usage from Other Apps (showcase_linear_regression?ml_toolkit_dataset=App Usage), (showcase_classification)

Description

**Algorithms**
 *

**Input requirements**

    The fields, formats, number of events, etc. for those providing data via their own search.

**Showcase examples**

    Describe what the examples show

**Parameters**

    Describe what the parameters mean and what valid values are

**Panels**

    Describe what the resulting panels show and how to interpret them (e.g., coefficients in linear regression are the learned model, itself)

**Use cases**

    Describe the use cases that each panel could be used for (e.g., coefficients in lin reg give a sense of the relative importance of the fields in making predictions)

**Exit points**

    Describe the exit points of the showcase (e.g., Train Model in Search) and what they do

**Data sets**

    Link

<!--How showcase activities might be pipelined together to create complex analytics-->