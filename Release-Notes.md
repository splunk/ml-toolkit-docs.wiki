# Release notes

## Version 1.0.0

### What's new
* First release of the Machine Learning Toolkit and Showcase app. 

### Known issues
* When you open a showcase example with a sample dataset, wait for all of the searches to complete before selecting different options. Otherwise, unexpected results and an inconsistent data state might occur. 
* All showcase dashboards using the `fit` command have a limit of 50,000 input events.
* `Nan` and `null` values do not behave as expected in some dashboards. We recommend that you avoid using such values in your own datasets. 
* When using custom datasets in certain showcases such as **Detect Numeric Outliers**, for example if you upload your own CSV, your data might appear cluttered. This issue occurs when your dataset has either the same `_time` field as the showcase or no `_time` field at all, because certain showcase charts use `_time` for the x-axis.
* In the **Predict Numeric Fields** showcase, the **Actual vs Predicted Overlay** panel does not work correctly because Splunk is rounding values, and these rounded values will not match exactly with input data. 
* In certain rare cases, the dropdown lists in showcase dashboards do not work correctly. You can work around this issue by reloading the page if this problem occurs. 
* Opening multiple tabs from the **Overview** page simultaneously results in inconsistent behavior because most dashboards use the same default model name.
* All charts are truncated to 1,000 records.
* The **Forecast Time Series** showcase has known performance issues for large datasets. 
* On the **Forecast Time Series** showcase, the dashboard displays non-intuitive messages for invalid options. For better explanations of these search command errors, see [[Predict | http://docs.splunk.com/Documentation/Splunk/latest/SearchReference/Predict]] in the _Search Reference_.