# Detect Categorical Outliers

The Categorical Outlier Detection showcase, like Numeric Outlier Detection, finds data that are indicative of interesting, unusual, and possibly dangerous events. This showcase differs from Numerical Outlier Detection in that Categorical Outlier Detection allows non-numeric (such as string identifiers and IP addresses) and multi-dimensional data. 

###Algorithm
* Probabilistic measures

###Showcase examples
* Detect Outliers in Mortgage Contract Data
* Detect Outliers in Congressional Voting Records
* Detect Outliers in Diabetes Patient Records

###Panels
* **Outliers Events Count**: Shows the number of events flagged as outliers.
* **All Events Count**: Shows the total number of events considered. 
* **Outliers**: Shows a list of the events that are marked outliers, stating the reason that the event is marked as an outlier.
* **Raw Data and Outlier status**: Shows a list of all the events, with outliers marked in a darker color. 
* **Raw Search Query**: Shows the query used to make this computation.

### Datasets

**Mortgage Loans Data - New York**

    | inputlookup mortgage_loan_ny.csv

* Select all fields.

**Congressional Voting Records**

    | inputlookup vote.csv

* Select all fields.

**Diabetes**

    | inputlookup diabetic_showcase.csv | fields num_lab_procedures num_medications num_procedures number_diagnoses number_inpatient number_outpatient number_emergency

* Select all fields.
