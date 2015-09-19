# Custom search commands 

The Machine Learning Toolkit and Showcase App contain several custom search commands that implement classic machine learning and statistical learning tasks, including:

* `fit`: Fit and apply a machine learning model to search results.
* `apply`: Apply a machine learning model that was learned using the `fit` command.
* `summary`: Return a summary of a machine learning model that was learned using the `fit` command.
* `listmodels`: Return a list of machine learning models that were learned using the `fit` command.
* `deletemodel`: Deletes a machine learning model that was learned using the `fit` command.

##fit
Use the `fit` command to fit and apply a machine learning model to search results. 
####Syntax

    fit <algorithm> (<option_name>=<option_value>)* (<algorithm-arg>)+ (into <model_name>)? (as <output_field>)?

The first argument is the algorithm to use, and is required. The following algorithms are available by default: 
*LinearRegression
*LogisticRegression
*SVM
*PCA
*KMeans
*DBSCAN 

All algorithms require a list of fields to use when learning a model. For classification and regression algorithms, the first field is the field to predict (i.e. response field) and subsequent fields are the fields to use when making predictions (i.e. explanatory fields). The response field may optionally be followed by the `from` keyword, which is discarded. For unsupervised learning algorithms, the fields are the fields to learn the model on (i.e. for clustering, which fields to cluster over). 

Use the `as` keyword to rename the field added to search results by the model. 

Use the `into` keyword to store the learned model in an artifact that can later be applied to new search results with the `apply` command. Not all algorithms support saved models. 

Some algorithms support options that can be given as _name_=_value_ arguments. For example, _KMeans_ and _PCA_ both support a `k` option that specifies how many clusters or how many principal components to learn.

####Examples

Fit a _LinearRegression_ model to predict `errors` using `_time`:

    ... | fit LinearRegression errors from _time

Then, save it into a model named `errors_over_time`: 

    ... | fit LinearRegression errors from _time into errors_over_time

Fit a _LogisticRegression_ model to predict a categorical response from numerical measurements:

    ... | fit LogisticRegression species from petal_length petal_width sepal_length sepal_width
 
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