# Predict Categorical Fields assistant

[[/images/showcase_classification.png|width=200px]]

The Predict Categorical Fields assistant displays a type of learning commonly known as _classification_, using the Logistic Regression algorithm. A classification algorithm learns the tendency for a data to belong to one category or the other based on related data.

### Algorithm
* Logistic Regression

### Workflow

To predict categorical fields, you must fit and train a model. The basic steps are as follows:

1. Enter a search to retrieve your data, then click the search button to run it.
1. Select the categorical field you want to predict. This list of fields is populated by the search you just ran.
1. Select a combination of fields you want to use for predicting the categorical field. This list contains all of the fields from your search except for the field you selected to predict.
1. Specify how much of your data to use for training (fitting the data model) versus testing (validating the model afterwards). The data is divided randomly into two groups. The default split is 50/50.
1. Name the model. This name and the settings you select are saved in the history.
1. Click **Fit Model**.

### Interpret and validate

After you fit the model, review the Validate Model section to see how well the model predicted the categorical field. In this analysis, metrics are related to misclassifying the field, and are based on false positives and negatives, and true positives and negatives.

* **Raw Data Preview**: Displays the raw data from the search.

* **Precision**: Displays the percentage of the time a predicted class is the correct class.

* **Recall**: Displays the percentage of time that the correct class is predicted.

* **Accuracy**: Displays the overall percentage of correct predictions.

* **F1**: Displays a weighted average of precision and recall, where 1 is great and 0 is bad.

* **Classification Results**: Displays a chart of actual results against predicted results, also known as a Confusion Matrix.

    Interpretation: The shaded diagonal numbers should be high (closer to 100%), while the other numbers are better when closer to 0.

### Refine the model

After you have validated the model, the way to refine the model is by adjusting which fields you use to predict the categorical field and fit the model again:
* Remove fields that might generate a distraction.
* Try adding more fields. In the **Load Existing Settings** tab, which displays a history of models you have fitted, sort by the statistics to see which combination of fields yielded the best results.

### Deploy the model

Once you have validated and refined a model and are satisfied with it, review the options in the Deploy Model section:
* Clicking any title takes you to a new Search tab, filled out with a search query that uses all data (not just the training set).
* **Fit Model in Search** shows you the search query that was used to fit the model. For example, you could use this same query on a different data set.
* Some options show interesting data, such as coefficients.