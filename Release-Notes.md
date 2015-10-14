# Release notes

## Version 0.9

#### What's new
* First release of the Machine Learning Toolkit and Showcase app. 

#### Known issues
* In Splunk Web, the left app nav bar shows an "Update" prompt on the ML Toolkit and Showcase app, even though you have the latest version (only one version has been released at this time). Ignore this prompt.
* When you open a showcase example with a sample dataset, wait for all of the searches to complete before selecting different options. Otherwise, unexpected results and an inconsistent data state might occur. 
* All showcase dashboards using the `fit` command have a limit of 50,000 input events.
* `Nan` and `null` values do not behave as expected in some dashboards. We recommend that you avoid using such values in your own datasets. 
* In certain showcases such as **Detect Numeric Outliers**, when uploading a custom CSV, your data might appear cluttered. This issue occurs when your dataset has no `_time` field, because certain showcase charts use `_time` for the x-axis.
* In the **Predict Numeric Fields** showcase, the **Actual vs Predicted Overlay** panel does not work correctly for some datasets because Splunk is rounding values, and these rounded values will not match exactly with input data. 
* In certain rare cases, the dropdown lists in showcase dashboards do not work correctly. If this issue occurs, you can work around this issue by reloading the page. 
* Opening multiple tabs from the **Overview** page simultaneously results in inconsistent behavior because most dashboards use the same default model name.
* All charts are truncated to 1,000 records.
* The **Forecast Time Series** showcase has known performance issues for large datasets. 
* On the **Forecast Time Series** showcase, the dashboard displays non-intuitive messages for invalid options. For better explanations of these search command errors, see [[Predict | http://docs.splunk.com/Documentation/Splunk/latest/SearchReference/Predict]] in the _Search Reference_.