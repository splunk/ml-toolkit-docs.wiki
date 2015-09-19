# Custom search commands 

The Machine Learning Toolkit and Showcase App contain several custom search commands that implement classic machine learning and statistical learning tasks, including:

* `fit`: Fit and apply a machine learning model to search results.
* `apply`: Apply a machine learning model previously learned using the `fit` command.
* `summary`: Return a summary of a machine learning model previous learned using the `fit` command.
* `listmodels`: Return a list of machine learning models learned using the `fit` command.
* `deletemodel`: Deletes a machine learning model learned using the `fit` command.

For each of these tasks, the user (or model being referred to) specifies an "algo" that implements a specific machine learning algorithm or procedure (e.g. Linear Regression, Decision Trees, K-Means, etc.).

The interface between the "ML-SPL" search commands and these "algo" implementations is something we are tentatively calling the "ML-API", which is a Python interface class that vaguely resembles Scikit-Learn's Estimator class protocol.

## Fit
The fit command is used to fit a model to training data. After fitting, it will output the result of applying the model to the training data.

    ... | fit <algo> [into <modelname>] [as <outputfield>] [by <splitfield>] [<arg> | <param>=<value>]* | ...

The basic syntax is as given above. The algo name must be the first argument to the fit command. The into, as, and by keywords are all optional and may all be anywhere in the argument list.

Each algo may interpret args and params as they wish. For estimators (e.g. regressors like Linear Regression and classifiers like SVM), the typical syntax is:

    ... <field_to_predict> [~ | from] <explanatory_fields>+ ...

The params are typically just reflected directly to the underlying scikit-learn estimator. For instance, "gamma" can be set as a parameter to SVM, and "l1_ratio" as a parameter to ElasticNet.

The into keyword specifies a name for storing the model for later use by the apply command.
The as keyword specifies the output field name to use for estimators. By default, estimators will use "predicted(<field>)".

The by keyword specifies a field to use to split input data for use as a conditional model. For instance, ...by server... would fit a separate model for each value of the field "server".

**Examples**

    ... | fit LinearRegression into housing MEDV from AGE CHAS CRIM NOX PTRATIO RM | table MEDV predicted(MEDV)

    ... | fit LinearRegression MEDV from AGE CHAS CRIM NOX PTRATIO RM | table MEDV predicted(MEDV)

    ... | fit LinearRegression MEDV ~ AGE CHAS CRIM NOX PTRATIO RM | table MEDV predicted(MEDV)

    ... | fit LinearRegression MEDV AGE CHAS CRIM NOX PTRATIO RM | table MEDV predicted(MEDV)

    ... | fit LogisticRegression species as p from petal_length petal_width sepal_length sepal_width | stats count by species p | xyseries species p count

    ... | fit PCA k=2 petal_length petal_width sepal_length sepal_width | table pca_components*

    ... | fit SVM gamma=10 species from petal_length petal_width sepal_length sepal_width | stats count by species predicted(species)

 
##apply
Use the `apply` command to compute predictions for the current search results based on a model that was previously learned by the `fit` command. The `apply` command can be used on different search results than those used when fitting the model, but they should have an identical list of fields.

Use the `as` keyword to rename the field added to search results by the model.

####Syntax

    apply <model_name> (as <output_field>)?

####Examples

Apply a previously learned _LinearRegression_ model to predict errors using `_time`: 

    ... | apply errors_over_time

Rename the output of the model: 

    ... | apply errors_over_time as predicted_errors
 
##summary

Use the `summary` command to return a summary of a machine learning model that was previous learned using the `fit` command. The summary is algorithm specific. For example, the summary for the _LinearRegression_ algorithm is a list of coefficients. The summary for the _LogisticRegression_ algorithm is a list of coefficients for each class.

####Syntax

    summary <model_name>

####Examples

Inspect a previously learned _LinearRegression_ model to predict errors using `_time`:

    | summary errors_over_time
 
##listmodels

Use the `listmodels` command to return a list of machine learning models that were learned using the `fit` command. The algorithm and arguments given when `fit` was invoked are displayed for each model. Models may be deleted with `\\`.

####Syntax

    listmodels

####Examples

List all models:

    | listmodels

 
##deletemodel

Use the `deletemodel` command to delete a machine learning model learned using the `fit` command. To get a list of all models, use `listmodels`.

####Syntax

    deletemodel <model_name>

####Examples

Delete the errors_over_time model: 

    | deletemodel errors_over_time