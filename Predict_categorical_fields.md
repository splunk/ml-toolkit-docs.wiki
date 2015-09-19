# Predict Categorical Fields

The Predict Categorical Fields showcase displays a type of learning commonly known as _classification_, using the Logistic Regression algorithm. A classification algorithm learns the tendency for a data to belong to one category or the other based on related data. 

###Algorithm
* Logistic Regression

###Showcase examples
**Predict Telecom Customer Churn**

Using cell phone data, predicts whether a customer will change providers (denoted as Churn) based on the usage pattern of customers: which plan they have, calls made at different times of the day, number of international calls, amount spent on their data plan, etc. The algorithm predicts whether customers will switch 76% of the time.

**Predict Species of Iris from Physical Measurements**

Determines the likelihood of a flower being Iris Setosa, Iris Virginica, or Iris Versicolor, based on knowing values of sepal length, sepal width, petal length, and petal width. The flower type is predicted with a 96% accuracy.

**Predict Incidence of Diabetes from Health Metrics**

Predicts whether a patient has diabetes based on the following indicators: number of times pregnant, plasma glucose concentration, skin thickness, insulin level, body mass index, and pedigree. Logistic Regression is able to predict whether a patient has diabetes with a 71% accuracy.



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

