# Detect Numeric Outliers

The Detect Numeric Outliers showcase determines values that appear to be extraordinarily higher or lower than the rest of the data. Identified outliers are indicative of interesting, unusual, and possibly dangerous events. In this showcase, we are restricted to one numeric data field.

###Algorithm
* Distribution statistics

###Showcase examples

**Detect Outliers in Server Response Time**

This example uses the maximum response time for saving to disk over 10-minute increments. We find a few points well outside the normal pattern, indicating points in time where the saving to disk was especially difficult.

**Detect Outliers in House Value (vs. Predicted Value)**

This example takes the results of Linear Regression to model home value and run Outlier Detection on the difference between the actual house value and the predicted house value. The neighborhood where housing prices were higher than predicted was located away from the Charles River (where prices are typically higher) and had mediocre numbers in status and pupil-teacher ratio, and yet had a high property value. The neighborhood that under-performed the prediction was on the Charles, but had low property values.

**Detect Outliers in Crime Rates**

This example determines crime values for particular neighborhoods in Boston in 1993 that are significantly above or below average. In one neighborhood, we find the crime rate at greater than 14 times the standard deviation.

**Detect Outliers in Predicted Runs Scored**

This example runs Outlier Detection on the difference between the predicted number of runs and the actual number of runs, to identify teams that over or under performed their run prediction. The team that overperformed the prediction was the 2013 Cardinals (coincidentally, or not, the National League champions) and the 2005 Arizona Diamondbacks. The difference could be due to superior managing, clutch hitting, or pure luck.

###Panels
* **Outliers**: Shows a graph with the outliers denoted by a dot. Hovering over the dot reveals the value of the outlier. Clicking the dot drills down to show the base data of the outlier.
* **Dataset Preview**: Displays the raw data.
* **Raw Search Query**: Shows the query that is used to make this computation.

### Datasets

**Housing (prediction errors)**

Look for outliers in residuals from LR fit.

    | inputlookup housing.csv | fit LinearRegression MEDV from LSTAT, RM, PTRATIO, B, CHAS, CRIM | eval residual=MEDV-'predicted(MEDV)'

* Variable to analyze: residual
* Analysis function: Standard Deviation
* Multiplier: 4
* Windowed: off

**Housing Crime Outliers**

Look for outliers in variable “B” and "CRIM". 

    | inputlookup housing.csv

* Variable to analyze: CRIM
* Analysis function: Standard Deviation
* Multiplier: 5
* Windowed: off

**Runs Scored**

Outliers on the result of the LR query, which regresses R (runs) against other offensive values. 

    | inputlookup Batting.csv | where yearID >= 2000 | stats sum(R) as R, sum(AB) as AB, sum(H) as H, sum(2B) as doubles, sum(3B) as triples, sum(HR) as HR, sum(SB) as SB, sum(CS) as CS, sum(BB) as BB, sum(IBB) as IBB, sum(HBP) as HBP, sum(GIDP) as GIDP, sum(SH) as SH, sum(SF) as SF by teamID, yearID, lgID | eval singles=H-doubles - triples - HR, outs=AB-H | fit LinearRegression R from HR, singles, doubles, triples, SB, CS, BB, IBB, HBP, SH, SF GIDP, outs into SplunkLR 

* Variable to analyze; residual
* Analysis function: Standard Deviation
* Multiplier: 3
* Windowed: off

**Server Response Time**

    | inputlookup hostperf.csv | eval _time=strptime(_time, "%Y-%m-%dT%H:%M:%S.%3Q%z") | timechart span=10m max(rtmax) as responsetime | head 1000

* Variable to analyze: response time
* Analysis function: Median Absolute Deviation
* Multiplier: 20
* Windowed: 200