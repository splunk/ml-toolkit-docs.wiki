# Release notes

## Version 1.0.0

### What's new
* First release of the Machine Learning Toolkit and Showcase app. 

### Known issues
* When you select a showcase example or sample dataset, wait for all of the searches to complete before selecting different options. Otherwise, unexpected results and an inconsistent data state might occur. 
* On the Forecast Time Series showcase, the dashboard displays non-intuitive messages for invalid options. For better explanations, see [[Custom search commands]].
* The Forecast Time Series showcase has known performance issues when the number of events in input data exceeds a few thousand. **The recommended limit is?** 
* All showcase dashboards using the `fit` command have a limit of 50000 input events.
* `Nan` and `null` values do not behave as expected in some dashboards. We recommend that you avoid using such values in your own datasets. 
* In the Predict Numeric Fields showcase, the Actual vs Predicted Overlay panel does not work correctly because Splunk is rounding values, which will not match exactly with input data. 
* In certain rare cases, the dropdown lists in showcase dashboards does not work correctly. If this happens, you can work around this issue by reloading the page. 
* If you upload your own .CSV dataset, or if your own dataset has the same `_time` field, plots in showcases such as Detect Numeric Outliers might look cluttered because for some charts, the x-axis uses `_time`.
* Opening multiple tabs from the **Overview** page simultaneously results in inconsistent behavior because most dashboards use the same default model name.
* All charts are truncated to 1000 records.