# Machine Learning Toolkit and Showcase Documentation

The Machine Learning Toolkit and Showcase App (_Preview_) delivers showcases and examples to explore a variety of machine learning concepts. Each showcase includes end-to-end examples with datasets we have provided, with the ability to apply the showcases to your own data. You can inspect the showcase panels and other code to see how each one works and then create custom dashboards to suit your needs. The source code is available for you to re-use and adapt in your own custom dashboards. 

###Requirements

The Machine Learning Toolkit and Showcase App requires the following: 

* Splunk Enterprise 6.3 ([download](http://www.splunk.com/en_us/products/splunk-enterprise.html)).

* The Python for Scientific Computing Add-on. Download the appropriate version for your Splunk deployment here:

   * [Mac](https://splunkbase.splunk.com/app/2881/)
   * [Linux 64-bit](https://splunkbase.splunk.com/app/2882/)
   * [Linux 32-bit](https://splunkbase.splunk.com/app/2884/)
   * [Windows 64-bit](https://splunkbase.splunk.com/app/2883/)
* The [Microsoft Visual C++ 2008 Runtime](https://www.microsoft.com/en-us/download/details.aspx?id=15336) (Windows only)

###Installation

After you install the Python for Scientific Computing Add-on, download and install the Machine Learning Toolkit and Showcase App from [Splunkbase](https://splunkbase.splunk.com/app/2890/).

###Preview Release

- This release of the Machine Learning Toolkit and Showcase App is a Preview/Beta release. The app is not yet ready for production workloads and SLAs.
- You are limited to training on 50,000 events, but can apply your models to unlimited events.
- The app is currently designed to only run on a single search head (i.e. no search head clustering support) and doesn't distribute the workload to indexers.
- Future releases of the app might address some of the limitations above, based on feedback we receive from our partners and customers.
- Partners and customers can expect to see more analytics in future releases of the app, and some of analytic capabilities to get rolled into Splunk Enterprise. 

###Support

The Machine Learning Toolkit and Showcase App is being released as a Preview currently with [Community Support](http://answers.splunk.com/answers/ask.html?appid=2890).
