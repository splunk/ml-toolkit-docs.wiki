# Forecast Time Series

The Forecast Time Series showcase  is specifically for timeseries data to predict the next value of a quasi-regular sequence of data. The result is both a predicted value and a measure of the uncertainty of that prediction.

###Algorithm
* State-space method using Kalman filter

###Showcase examples
####Forecast Cow Milk Production

This example contains milk production statistics between 1970 and 1983. We also see a yearly cycle, with more milk produced in the spring and falling off rapidly into the winter, with an increase in year-to-year production. The showcase demonstrates the predicted milk production in that same period.

**Cow Milk Production dataset**

    | inputlookup milk.csv | timechart span=1mon values(milk_production) as milk_production 

* Fields to predict: milk_production
* Forecasting algorithm: LLP5
* Withhold latest k values= 24
* Forecast next k values = 24

####Forecast Chocolate Production
This example contains quarterly data for chocolate production starting from 1971. This data appears to follow a regular yearly pattern, with production increasing from year to year. The showcase demonstrates the predicted production against the actual production over that period.

**Chocolate Production dataset**

    | inputlookup chocolate_showcase.csv | timechart span=1d values(chocolate_production) as chocolate_production | predict chocolate_production as prediction algorithm=LLP5 future_timespan=0 holdback=0

* Fields to predict: chocolate_production
* Forecasting algorithm: LLP5
* Withhold latest k values= 12
* Forecast next k values = 0

####Forecast Iron Production

This example contains monthly basic iron production in Australia starting from 1970. Although the data doesn't have a clear seasonal pattern, the short-term prediction at the end is not bad. The showcase demonstrates how the algorithm works under no clear seasonal patterns in the data.

**Iron production dataset**

    | inputlookup iron.csv | eval _time=strptime(month, "%Y-%m-%d") | timechart span=1mon values(iron_production) as iron_production

* Fields to predict: iron_production
bin size is 1 mon
* Forecasting algorithm: LLT
* Withhold latest k values= 0
* Forecast next k values = 0

###Panels
* **Prediction**: Shows a graph with the actual value, the predicted value, and the uncertainty of the prediction over time.
* **Dataset Preview**: Displays the raw data.
* **Raw Search Query**: Shows the query used to make this computation.