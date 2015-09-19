# Predict Categorical Fields

The Predict Categorical Fields showcase displays a type of learning commonly known as _classification_, using the Logistic Regression algorithm. A classification algorithm learns the tendency for a data to belong to one category or the other based on related data. 

###Algorithm
* Logistic Regression

###Showcase examples
* Predict Telecom Customer Churn
* Predict Species of Iris from Physical Measurements
* Predict Incidence of Diabetes from Health Metrics

###Panels
* **Dataset Preview**: Displays the raw data.
* **Precision**: Displays the percentage of the time a predicted class is the correct class.
* **Recall**: Displays the percentage of time that the correct class is predicted.
* **Accuracy**: Displays the overall percentage of correct predictions.
* **F1**: Displays a weighted average of precision and recall, where 1 is great and 0 is bad.
* **Classification Results**: Displays a chart of actual results against predicted results, also known as a Confusion Matrix.

### Datasets

**Housing**

* Observable: "CHAS"
* Features: everything else. 

**Iris**

    | inputlookup iris.csv

* Observable: "species"
* Features: everything else. 

**Diabetes**

    | inputlookup diabetes.csv

* Observable: "response"
* Features: number_pregnant, glucose_concentration, BMI, diabetes_pedigree, age, blood_pressure

**Churn**

    | inputlookup churn.csv

* Observable: "Churn?"
* Features: Day Mins, Eve Mins, Night Mins, Night Charge, Int'l Plan, Intl Mins, Intl Calls, Intl Charge, CustServ Calls, VMail Plan

