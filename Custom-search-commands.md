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

## Apply
The apply command is used to make predictions on new data using models created using the fit command on training data.

    ... | apply <modelname> [as <outputfield>] | ...

The basic syntax is as given above. The model name must be provided; the algo is read from the model. apply will by default use whatever outputfield was used with fit.

**Examples**

    ... | head 100 | fit SVM into iris species from petal_length petal_width

    ... | tail 100 | apply iris as p | stats count by species p | xyseries species p count

## Summary
The summary command is used to retrieve relevant details about a fitted model. Each algo is free to return whatever data appropriate. For example, LinearRegression might return regression coefficients and feature importances. The summary command is a generating command; it should not be used in the middle of an SPL search string.

    | summary <modelname>

**Examples**

     | summary LinearRegression

     | summary LogisticRegression

 
##listmodels

The `listmodels` command returns a list of machine learning models learned using the `fit` command. For each model, it displays the algorithm and arguments given when fit was invoked. Models may be deleted with the `\\`.

####Syntax

    listmodels

Syntax	Description
term	variable
term	literal keyword
()	logical group
()?	optional group
()+	one or more group
()*	zero or more group
|	or

####Examples

List all models:

    | listmodels

 
##deletemodel

Use the `deletemodel` command to delete a machine learning model learned using the `fit` command. To get a list of all models, use `listmodels`.

####Syntax

    deletemodel <model_name>

> Syntax	Description

> term	variable

> term	literal keyword

> ()	logical group

> ()?	optional group

> ()+	one or more group

> ()*	zero or more group

> |	or

####Examples

Delete the errors_over_time model: 

    | deletemodel errors_over_time