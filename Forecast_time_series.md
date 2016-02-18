# Forecast Time Series

[[/images/showcase_forecast.png|width=200px]] 

The Forecast Time Series showcase  is specifically for timeseries data to predict the next value of a quasi-regular sequence of data. The result is both a predicted value and a measure of the uncertainty of that prediction.

###Algorithm
* State-space method using Kalman filter

###Showcase examples
####Forecast Cow Milk Production
**Milk production dataset**

This example contains milk production statistics between 1970 and 1983. We see a yearly cycle, with more milk produced in the spring and falling off rapidly into the winter, with an increase in year-to-year production. The showcase demonstrates the predicted milk production in that same period.

####Forecast Chocolate Production
**Chocolate production dataset**

This example contains quarterly data for chocolate production starting from 1971. This data appears to follow a regular yearly pattern, with production increasing from year to year. The showcase demonstrates the predicted production against the actual production over that period.

####Forecast Iron Production
**Iron production dataset**

This example contains monthly basic iron production in Australia starting from 1970. Although the data doesn't have a clear seasonal pattern, the short-term prediction at the end is not bad. The showcase demonstrates how the algorithm works under no clear seasonal patterns in the data.

###Panels
* **Prediction**: Shows a graph with the actual value, the predicted value, and the uncertainty of the prediction over time.
* **Dataset Preview**: Displays the raw data.
* **Raw Search Query**: Shows the query used to make this computation.