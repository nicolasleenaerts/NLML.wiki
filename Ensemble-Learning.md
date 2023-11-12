At times, it can be interesting to combine several prediction models in an ensemble prediction model to improve predictive performance. As of yet, two functions are provided to find the best combination of a set of prediction models and to make predictions based on this combination.

## combineModels
The combineModels function uses a gradient descent algorithm to find a set of weights for the predictions of several prediction models which results in the lowest cost based on a log loss cost function. 

### Arguments

* models

A list of prediction models for which the weights will be found.

* outcome

A vector including the values for the outcome.

* predictors

A dataframe including the values for the predictors.

* learning_rate

A value indicating the size of the steps taken by the gradient descent algorithm. Default is 0.01.
 = 0.01

* threshold

A value indicating the threshold used to evaluate whether the gradient descent algorithm can stop. Default is 0.001.

* maxiter

A value indicating the maximum number of iterations after which the the gradient descent algorithm stops. Default is 1500.

* thetas

A vector of values the gradient descent algorithm starts with as weights. Default is NULL.

* bias

A value the gradient descent algorithm starts with as bias.

* method

A string ('logistic' or 'combination'), indicating whether a bias should be included in the models (i.e., 'logistic') or not (i.e.,'combination')

## predictModels
The predictModels function uses the output of the combineModels function to predict an outcome based on new data. It can do so with a sigmoid function (i.e., logistic regression), or by taking the weighted average.

### Arguments

* combineModels

A list including the output of the combineModels function.

* models

A list of prediction models for which the weights will be found.

* newdata

A data frame including values for the predictors.

* method

A string indicating whether a sigmoid function (i.e., 'logistic') or a weighted average (i.e., 'combination') is used.