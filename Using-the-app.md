# Using the app

The Machine Learning Toolkit and Showcase app provides a number of showcases for you to explore machine-learning concepts. Each showcase features an algorithm and demonstrates how it can be used to perform different types of analysis. Access each of the showcases in the app from the **Showcases** menu or from the **Overview** page. 

### Using the showcase examples 

Each showcase contains end-to-end examples using sample datasets. To explore the examples:
* From the **Overview** page, click an example.
* From a showcase page, select a sample dataset from the first dropdown list.

The showcase options are then populated with options that correspond to the showcase example. 

For details about the end-to-end examples, see the showcase descriptions: 

* [[Predict Numeric Fields|Predict_numeric_fields]]
* [[Predict Categorical Fields|Predict_categorical_fields]]
* [[Detect Numeric Outliers|Detect_numeric_outliers]]
* [[Detect Categorical Outliers|Detect_categorical_outliers]]
* [[Forecast Time Series|Forecast_time_series]]
* [[Cluster Events|Cluster_events]]

### Using your own data

You can use the Machine Learning Toolkit and Showcase App with your own data. In each showcase, you can perform lookups on your own datasets, then apply the search commands provided by each showcase. Or, go directly to the **Search** page to use the custom search commands included with this app. 

For more about about the custom search commands included with the Machine Learning Toolkit and Showcase App, see [[Custom search commands]]. 

### Viewing source code

You can inspect the showcase panels and other code to see how each one works and then create custom dashboards to suit your needs. In each showcase, click the **Show Source Code** button to display the XML and JavaScript source code that is associated with that particular showcase dashboard. 

To view the source code for the entire app, see **$SPLUNK_HOME/etc/apps/Splunk_ML_Toolkit**:
* **/appserver/static** and **/bin**: Contains the underlying code files (Python, JavaScript, CSS, and images).
* **/default**: Contains configuration and dashboard files. 
* **/lookup**: Contains the sample datasets used in the showcases.
* **/models**: Contains the learned models. 