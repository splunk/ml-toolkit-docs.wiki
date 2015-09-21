# Detect Categorical Outliers

The Categorical Outlier Detection showcase, like Numeric Outlier Detection, finds data that are indicative of interesting, unusual, and possibly dangerous events. This showcase differs from Numerical Outlier Detection in that Categorical Outlier Detection allows non-numeric (such as string identifiers and IP addresses) and multi-dimensional data. 

###Algorithm
* Probabilistic measures

###Showcase examples

####Detect Outliers in Mortgage Contract Data

This example contains loan interest-rate data for New York State between 1978 and 2012, analyzing all the data to find anomalies. The algorithm flags two loans that have especially high effective and contract interest rates compared to the others in the set.

**Mortgage loans for New York dataset**

    | inputlookup mortgage_loan_ny.csv

* Select all fields.

####Detect Outliers in Congressional Voting Records

This data set includes votes for each of the U.S. House of Representatives Congressmen on the 16 key votes identified by the CQA. The CQA lists nine different types of votes: voted for, paired for, and announced for (these three simplified to yea), voted against, paired against, and announced against (these three simplified to nay), voted present, voted present to avoid conflict of interest, and did not vote or otherwise make a position known (these three simplified to an unknown disposition).

The "?" in this database does not mean that the value of the attribute is unknown, rather it means that the value is not "yea" or "nay". The algorithm flags one congressman with "unknown disposition" for all the 16 key votes.

**Congressional voting records dataset**

    | inputlookup vote.csv

* Select all fields.

####Detect Outliers in Diabetes Patient Records

This example contains data for diabetes patients, including number of procedures (in lab or otherwise), number of medications, and number of doctor visits (inpatient, outpatient, and emergency). The algorithm flags patients who have an unusually high number of procedures and doctor visits, indicating that they may have especially acute cases of diabetes.

**Diabetes dataset**

    | inputlookup diabetic_showcase.csv | fields num_lab_procedures num_medications num_procedures number_diagnoses number_inpatient number_outpatient number_emergency

* Select all fields.

###Panels
* **Outliers Events Count**: Shows the number of events flagged as outliers.
* **All Events Count**: Shows the total number of events considered. 
* **Outliers**: Shows a list of the events that are marked outliers, stating the reason that the event is marked as an outlier.
* **Raw Data and Outlier status**: Shows a list of all the events, with outliers marked in a darker color. 
* **Raw Search Query**: Shows the query used to make this computation.