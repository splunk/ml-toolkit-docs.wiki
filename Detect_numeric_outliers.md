# Detect Numeric Outliers

[[/images/showcase_outlier_detection.png|width=200px]] 

The Detect Numeric Outliers showcase determines values that appear to be extraordinarily higher or lower than the rest of the data. Identified outliers are indicative of interesting, unusual, and possibly dangerous events. In this showcase, we are restricted to one numeric data field.

###Algorithm
* Distribution statistics (standard deviation, median absolute deviation, interquartile range)

###Showcase examples

####Detect Outliers in Server Response Time
**Server response time dataset**

This example uses the maximum response time for saving to disk over 10-minute increments. We find a few points well outside the normal pattern, indicating points in time where the saving to disk was especially difficult.

####Detect Outliers in House Value (vs. Predicted Value)
**Housing dataset**

This example takes the results of Linear Regression to model home value and run Outlier Detection on the difference between the actual house value and the predicted house value. The neighborhood where housing prices were higher than predicted was located away from the Charles River (where prices are typically higher) and had mediocre numbers in status and pupil-teacher ratio, and yet had a high property value. A neighborhood that under-performed the prediction was on the Charles, but because our model weighs the Charles property highly, the neighborhood had lower than expected property values.

####Detect Outliers in Crime Rates
**Housing dataset**

This example determines crime values for particular neighborhoods in Boston in 1993 that are significantly above or below average. In one neighborhood, we find the crime rate at greater than 14 times the standard deviation.

####Detect Outliers in Predicted Runs Scored
**Baseball statistics dataset**

This example runs Outlier Detection on the difference between the predicted number of runs and the actual number of runs, to identify teams that over or under performed their run prediction. The team that overperformed the prediction was the 2013 Cardinals (coincidentally, or not, the National League champions) and the 2005 Arizona Diamondbacks. The difference could be due to superior managing, clutch hitting, or pure luck.

###Panels
* **Outliers**: Displays a graph with each point denoted by a dot (including the outliers). Hovering over any dot reveals the value of the outlier. Clicking the dot drills down to show the base data of the point.  When the point is an outlier, you can learn more about the nature of the outlier point.
* **Dataset Preview**: Displays the raw data.
* **Raw Search Query**: Shows the query that is used to make this computation.