# Predict Numeric Fields

The Predict Numeric Fields showcase performs a prediction on numeric values, using an algorithm commonly called Linear Regression, which fits a line to the data. Such models are useful for determining to what extent certain peripheral factors contribute to a particular metric result. Once the regression model is computed, you can use these peripheral values to make a prediction on the metric result.

**Algorithm**

* Linear Regression

**Showcase examples**

* Predict Median House Value (using the Housing dataset)
* Predict Baseball Runs (using the Runs Scored dataset)
* Predict App Usage from Other Apps (using the App Usage dataset)

**Panels** 
* **Dataset Prevew**: Displays the raw data.
* **Actual vs. Predicted Scatter Plot**: Shows the predicted values against the raw actual values for the field chosen to predict, as well as the line showing the "perfect" result, which generally isn't attainable.
* **Residuals Histogram**: A histogram of the difference between the actual values and the predicted values. In a perfect world all the residuals would be zero. In reality, the residuals probably end on a bell curve that is ideally tight around zero.
* **R2 Statistic**: Explains how well the model explains the variability of the result. 100% means the model fits perfectly.
* **Root Mean Squared Error**: Explains the variability of the result, which is essentially the standard deviation of the residual.
* **Fit Model Parameter Summary**: The coefficients associated with each variable in the regression model. A relatively high coefficient value shows a high association of that variable with the result. A negative value shows a negative correlation.
* **Actual vs Predicted Overlay**: Shows the actual values against the predicted values, in sequence.
* **Residuals**: Shows the residual values, in sequence.

**Data sets**

Housing

    | inputlookup housing.csv

* Observable: "MEDV"
* Prediction features: LSTAT, RM, PTRATIO, CHAS, CRIM

Runs Scored

    | inputlookup Batting.csv | where yearID >= 2000 | stats sum(R) as R, sum(AB) as AB, sum(H) as H, sum(2B) as doubles, sum(3B) as triples, sum(HR) as HR, sum(SB) as SB, sum(CS) as CS, sum(BB) as BB, sum(IBB) as IBB, sum(HBP) as HBP, sum(GIDP) as GIDP, sum(SH) as SH, sum(SF) as SF by teamID, yearID, lgID | eval singles=H-doubles - triples - HR, outs=AB-H

* Observable: R
* Prediction features: singles, doubles, triples, HR, SB, CS, BB, IBB, HBP, GIDP, SH, SF and outs

Cars

* Observable: acceleration
* Prediction features: mpg, cylinders, displacement, horsepower, and weight

Apps

    | inputlookup Apps.csv

* Observable: RemoteAccess
* Prediction features: CRM, HR1(View Only), Webmail, CloudDrive

Use this dataset to find correlations and outliers in app usage. For example, analyze RemoteAccess as a function of all other apps (regularity), or RecruitingApp (find outlier).

<!--
**Input requirements**

    [The fields, formats, number of events, etc. for those providing data via their own search.]

**Parameters**

    Describe what the parameters mean and what valid values are

**Use cases**

    Describe the use cases that each panel could be used for (e.g., coefficients in lin reg give a sense of the relative importance of the fields in making predictions)

**Exit points**

    Describe the exit points of the showcase (e.g., Train Model in Search) and what they do

**Complex analysis**

How showcase activities might be pipelined together to create complex analytics
-->