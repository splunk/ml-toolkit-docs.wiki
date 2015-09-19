# Predict Numeric Fields

The Predict Numeric Fields showcase performs a prediction on numeric values, using an algorithm commonly called Linear Regression, which fits a line to the data. Such models are useful for determining to what extent certain peripheral factors contribute to a particular metric result. Once the regression model is computed, you can use these peripheral values to make a prediction on the metric result.

###Algorithm
* Linear Regression

###Showcase examples
**Predict Median House Value**

In this example, given 1993 Boston housing data, we model the value of a house in relation to factors such as crime rate, neighborhood zoning, pollution, age of the housing unit, number of rooms, tax rate, and school situation. 

The abrevations in the data set are:
* CRIM: The per capita crime rate by town.
* ZN: The proportion of residential land zoned for lots over 25,000 square feet. 
* INDUS: The proportion of non-retail business acres per town.
* CHAS: Charles River dummy variable (= 1 if tract bounds river; 0 otherwise).
* NOX: The nitric oxides concentration (parts per 10 million).
* RM: The average number of rooms per dwelling.
* AGE: The proportion of owner-occupied units built prior to 1940.
* DIS: The weighted distances to five Boston employment centers.
* RAD: The index of accessibility to radial highways.
* TAX: The full-value property-tax rate per $10,000.
* PTRATIO: The pupil-teacher ratio by town.
* LSTAT: The percentage of lower status of the population.
* MEDV: Median value of owner-occupied homes in $1000's.

The Fit Model Parameter Summary pane shows the correlation between certain factors and the median home value in a neighborhood. Some positive affects are the location (whether near the Charles River), the number of rooms in the house, and the pupil to teacher ratio. Housing prices decline with the status of the population.

**Predict Baseball Runs**

This example contains hitting statistics for each player per season over roughly 150 years of professional baseball, though the showcase uses only data since 2000. These baseball statistics are commonly known: runs, hits, doubles, triples, home runs, steals, caught stealing, grounded into double plays, sacrifice hits (a.k.a. bunts), sacrifice flies, and other outs.

The data is first summed to compile these statistics for each team in a given year. We then determine how much second order statistics (like singles, doubles, triples, home runs (HR), outs, double plays (GIDP), bunts (SH), sacrifice flies (SF)) factor into creating the primary statistic (runs scored (R)). The result is a formula that says to what extent individual statistics tend to contribute to runs scored, and can be used to estimate a player's individual offensive contribution in runs.

Looking at the Fit Model Parameter Summary, where the regression coefficients are located, we see some interesting results, such as:
* Bunting (denoted as SH) is on average has a negative impact on runs scored.
* The stolen base and caught stealing coefficients imply that one needs to steal bases at a 68% rate to break even in runs scored.

**Predict App Usage from Other Apps**

This example contains a dataset of app usage for a particular company. Remote logins would seem to affected by the use of these apps, so we run a linear regression of RemoteAccess against all other app usage. The results show that the Webmail and CRM apps coincide with remote logins, while the HR App has a negative affect on logins.

###Panels
* **Dataset Prevew**: Displays the raw data.
* **Actual vs. Predicted Scatter Plot**: Shows the predicted values against the raw actual values for the field chosen to predict, as well as the line showing the "perfect" result, which generally isn't attainable.
* **Residuals Histogram**: A histogram of the difference between the actual values and the predicted values. In a perfect world all the residuals would be zero. In reality, the residuals probably end on a bell curve that is ideally tight around zero.
* **R2 Statistic**: Explains how well the model explains the variability of the result. 100% means the model fits perfectly.
* **Root Mean Squared Error**: Explains the variability of the result, which is essentially the standard deviation of the residual.
* **Fit Model Parameter Summary**: The coefficients associated with each variable in the regression model. A relatively high coefficient value shows a high association of that variable with the result. A negative value shows a negative correlation.
* **Actual vs Predicted Overlay**: Shows the actual values against the predicted values, in sequence.
* **Residuals**: Shows the residual values, in sequence.

##Datasets

**Housing**

    | inputlookup housing.csv

* Observable: "MEDV"
* Prediction features: LSTAT, RM, PTRATIO, CHAS, CRIM

**Runs Scored**

    | inputlookup Batting.csv | where yearID >= 2000 | stats sum(R) as R, sum(AB) as AB, sum(H) as H, sum(2B) as doubles, sum(3B) as triples, sum(HR) as HR, sum(SB) as SB, sum(CS) as CS, sum(BB) as BB, sum(IBB) as IBB, sum(HBP) as HBP, sum(GIDP) as GIDP, sum(SH) as SH, sum(SF) as SF by teamID, yearID, lgID | eval singles=H-doubles - triples - HR, outs=AB-H

* Observable: R
* Prediction features: singles, doubles, triples, HR, SB, CS, BB, IBB, HBP, GIDP, SH, SF and outs

**Cars**

* Observable: acceleration
* Prediction features: mpg, cylinders, displacement, horsepower, and weight

**Apps**

Find correlations and outliers in app usage. For example, analyze RemoteAccess as a function of all other apps (regularity), or RecruitingApp (find outlier).

    | inputlookup Apps.csv

* Observable: RemoteAccess
* Prediction features: CRM, HR1(View Only), Webmail, CloudDrive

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