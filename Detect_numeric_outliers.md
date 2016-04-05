# Detect Numeric Outliers assistant

[[/images/showcase_outlier_detection.png|width=200px]]

The Detect Numeric Outliers assistant determines values that appear to be extraordinarily higher or lower than the rest of the data. Identified outliers are indicative of interesting, unusual, and possibly dangerous events. This assistant is restricted to one numeric data field.

### Algorithm
* Distribution statistics (standard deviation, median absolute deviation, interquartile range)

### Workflow
To detect a numerical outlier, you input data and select the parameters to look for. When expectations are violated, the result is an outlier. The basic steps are as follows:

1. Enter a search to retrieve your data, then click the search button to run it.
1. Select the field you want to analyze. This list of fields is populated by the search you just ran.
1. Select a value for threshold method. Select a method based on the distribution of the data and the impact you'd like outliers to have. Select **Standard Deviation** if your data is normally distributed and you don't mind outliers having a big impact on the outlier threshold. Otherwise, if you want more robustness to outliers, try the other methods.
1. Specify a value for threshold multiplier. The larger the number, the larger the outlier envelope (and therefore, the fewer the outliers).
1. Select sliding window and specify the number of values to use to compute each slice of the outlier envelope. Otherwise, if you don't specify a sliding window, the envelope is computed using the entire dataset at once, therefore creating an outlier envelope with a uniform size.
1. Click **Detect Outliers**.

### Interpret and validate
After you fit the model, review the Validate Model section to see how many outliers are identified. The expectation is to have a few outliers.

* **Outliers**: Shows the number of events flagged as outliers.

* **Total Events**: Shows the total number of events that were evaluated.

* **Outliers chart**: Displays a graph of values, where values that fall outside of the blue envelope are denoted by a yellow dot (the outliers). Hover over a dot to display the value and quantity of the outlier. Click the dot to drill down and display a search query that shows the base data of the point. When the point is an outlier, you can learn more about the nature of the outlier point.

* **Data and Outliers**: Displays a table of the outliers and their values.

### Deploy outlier detection
Once you have detected outliers, review the options in the Deploy Model section:
* Clicking any title takes you to a new Search tab, filled out with a search query to replicate the outlier detection calculations.
* Using a search query, you can set up an alert to detect when the number of outliers exceeds a certain value.