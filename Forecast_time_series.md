# Forecast Time Series

The Forecast Time Series showcase  is specifically for timeseries data to predict the next value of a quasi-regular sequence of data. The result is both a predicted value and a measure of the uncertainty of that prediction.

###Algorithm
* State-space method using Kalman filter

###Showcase examples
* Forecast Cow Milk Production
* Forecast Chocolate Production
* Forecast Iron Production

###Panels
* **Prediction**: Shows a graph with the actual value, the predicted value, and the uncertainty of the prediction over time.
* **Dataset Preview**: Displays the raw data.
* **Raw Search Query**: Shows the query used to make this computation.

### Datasets

**Cow Milk Production**

    | inputlookup milk.csv | timechart span=1mon values(milk_production) as milk_production 

* Fields to predict: milk_production
* Forecasting algorithm: LLP5
* Withhold latest k values= 24
* Forecast next k values = 24

**Chocolate Production Data**

    | inputlookup chocolate_showcase.csv | timechart span=1d values(chocolate_production) as chocolate_production | predict chocolate_production as prediction algorithm=LLP5 future_timespan=0 holdback=0

* Fields to predict: chocolate_production
* Forecasting algorithm: LLP5
* Withhold latest k values= 12
* Forecast next k values = 0

**Iron Production**

    | inputlookup iron.csv | eval _time=strptime(month, "%Y-%m-%d") | timechart span=1mon values(iron_production) as iron_production

* Fields to predict: iron_production
bin size is 1 mon
* Forecasting algorithm: LLT
* Withhold latest k values= 0
* Forecast next k values = 0



