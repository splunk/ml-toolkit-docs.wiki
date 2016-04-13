# Release notes

## Version 1.0.0
#### What's new
* First GA release of the Machine Learning Toolkit and Showcase app.
* You are no longer limited to training on 50,000 events.
* The app now supports search head clustering.

#### Known issues
* When you upgrade the Machine Learning Toolkit and Showcase app, Splunk Enterprise might cache some JavaScript assets. If the app malfunctions after upgrading it, open *http://\<your_search_head\>/en-US/_bump*  in your browser and click **Bump version** to reload the assets.


#### Fixed issues
* The Machine Learning Toolkit and Showcase app generates large knowledge bundles, which can use a lot of disk space and might cause replication issues.
* All showcase dashboards using the fit command have a limit of 50,000 input events.

## Version 0.9.2
#### What's new
* Classification statistics are now computed in the Splunk Search Processing Language (SPL) with a macro. Drilldown links from the **Predict Categorical Fields** showcase go to searches that use this macro.
* The internal `_*` fields have been removed from dropdown lists, except the `_time` field.

#### Known issues
* When you upgrade the Machine Learning Toolkit and Showcase app, Splunk Enterprise might cache some JavaScript assets. If the app malfunctions after upgrading it, open *http://\<your_search_head\>/en-US/_bump*  in your browser and click **Bump version** to reload the assets.

* The Machine Learning Toolkit and Showcase app generates large knowledge bundles, which can use a lot of disk space and might cause replication issues. To work around this issue:

  1. In a text editor, open **$SPLUNK_HOME/etc/apps/Splunk_SA_Scientific_Python_linux_x86_64/default/distsearch.conf**.
  2. Find this line:

        ```noanaconda = apps[/\\]Splunk_SA_Scientific_Python.*[/\\]...```

     Change it to:

        ```noanaconda = apps[/\\]Splunk_SA_Scientific_Python*[/\\]...```
  3. Save the file.
  4. Restart Splunk Enterprise.

  Alternatively, if you don’t have access to the **distsearch.conf** file or don’t want to restart Splunk Enterprise, disable the Python for Scientific Computing app:

  1. On the Splunk Enterprise home page, click the Manage Apps (gears) icon next to **Apps**.
  2. In the apps list, find **Python for Scientific Computing**. On that line, click **Disable** in the **Status** column.

#### Fixed issues
* Styling of print view has been improved for all dashboards.
* Styling of the **Classification Results** table in the **Predict Categorical Fields** showcase has been improved.
* Redundant x-axis labels have been removed.

## Version 0.9.1
#### What's new
* Bug fixes. For details, see **Fixed issues** below.
* The Chocolate production dataset was removed from the **Forecast Time Series** showcase.

#### Known issues
* On Windows, Python for scientific computing requires the [Microsoft Visual C++ 2008 Runtime](https://www.microsoft.com/en-us/download/details.aspx?id=15336). Without it, you will see an error that the Python for Scientific Computing Add-on has not been installed.  
* In certain rare cases, the dropdown lists in showcase dashboards do not work correctly. If this issue occurs, try reloading the page. 
* All showcase dashboards using the `fit` command have a limit of 50,000 input events.
* In the **Predict Categorical Fields** showcase, the drilldown does not work correctly for **Precision**, **Recall**, or **Accuracy**. 
* Training and testing is inconsistent between the **Predict Numeric Fields** and **Predict Categorical Fields** showcases.

#### Fixed issues
* When opening a showcase example with a sample dataset, selecting options before the example has finished loading causes unexpected results and an inconsistent data state. 
* In the **Predict Numeric Fields** showcase, the drilldowns in the **Actual vs Predicted Overlay** panel do not work correctly for some datasets because Splunk is rounding values, and these rounded values will not match exactly with input data. 
* In the **Predict Numeric Fields** showcase, an error is not flagged on large datasets.
* In the **Forecast Time Series** showcase, the Forecast Cow Milk Production example does not work when the system time zone is set to UTC. 
* Opening multiple tabs from the **Overview** page simultaneously results in inconsistent behavior because most dashboards use the same default model name.
* The **Outliers** panel of the **Detect Numeric Outliers** showcase is blank for categorical fields.
* The **Forecast Time Series** showcase now displays a loading animation on large datasets. 


## Version 0.9.0

#### What's new
* First release of the Machine Learning Toolkit and Showcase app. 

#### Known issues
* In Splunk Web, the left app nav bar shows an "Update" prompt on the ML Toolkit and Showcase app, even though you have the latest version (only one version has been released at this time). Ignore this prompt.
* When you open a showcase example with a sample dataset, wait for all of the searches to complete before selecting different options. Otherwise, unexpected results and an inconsistent data state might occur. 
* All showcase dashboards using the `fit` command have a limit of 50,000 input events.
* `Nan` and `null` values do not behave as expected in some dashboards. We recommend that you avoid using such values in your own datasets. 
* In certain showcases such as **Detect Numeric Outliers**, when uploading a custom CSV, your data might appear cluttered. This issue occurs when your dataset has no `_time` field, because certain showcase charts use `_time` for the x-axis.
* In the **Predict Numeric Fields** showcase, the drilldowns in the **Actual vs Predicted Overlay** panel do not work correctly for some datasets because Splunk is rounding values, and these rounded values will not match exactly with input data. 
* In certain rare cases, the dropdown lists in showcase dashboards do not work correctly. If this issue occurs, you can work around this issue by reloading the page. 
* Opening multiple tabs from the **Overview** page simultaneously results in inconsistent behavior because most dashboards use the same default model name.
* All charts are truncated to 1,000 records.
* The **Forecast Time Series** showcase has known performance issues for large datasets. 
* On the **Forecast Time Series** showcase, the dashboard displays non-intuitive messages for invalid options. For better explanations of these search command errors, see [[Predict | http://docs.splunk.com/Documentation/Splunk/latest/SearchReference/Predict]] in the _Search Reference_.