# Machine Learning Toolkit and Showcase Documentation

The Machine Learning Toolkit and Showcase App (_preview_) delivers showcases and examples to explore a variety of machine learning concepts. Each showcase includes end-to-end examples with datasets we have provided, with the ability to apply the showcases to your own data. You can inspect the showcase panels and other code to see how each one works and then create custom dashboards to suit your needs. The source code is available for you to re-use and adapt in your own custom dashboards. 

###Requirements

The Machine Learning Toolkit and Showcase App requires the following: 

* Splunk Enterprise 6.3 - [Download](http://www.splunk.com/en_us/products/splunk-enterprise.html) 

* The Python for Scientific Computing Add-on. Download the appropriate version for your Splunk deployment here:

   * [Mac](https://splunkbase.splunk.com/app/2881/)
   * [Linux 64-bit](https://splunkbase.splunk.com/app/2882/)
   * [Linux 32-bit](https://splunkbase.splunk.com/app/2884/)
   * [Windows 64-bit](https://splunkbase.splunk.com/app/2883/)

###Installation

After you install the Python for Scientific Computing Add-on, download and install the Machine Learning Toolkit and Showcase App from [Splunkbase](https://splunkbase.splunk.com/app/2890/).

###Preview Release

- This is a preview/beta release i.e. the app is not ready for Production workloads and SLA's just yet.
- You are limited to training on 50,000 events but can apply your models to unlimited events.
- The app is currently designed to only run on a single search head (i.e. no Search Head Clustering support) and doesn't distribute the workload to indexers.
- The future releases of the app may address some of the limitations above based on feedback we get from our partners & customers.
- Partners & Customers can expect to see more analytics in the future releases of the app, and some of analytic capabilities to get rolled over to the Core Enterprise Product. 

###Support

The ML Toolkit and Showcase App is being released as a Preview currently with [Community Support](http://answers.splunk.com/answers/ask.html?appid=2890).
