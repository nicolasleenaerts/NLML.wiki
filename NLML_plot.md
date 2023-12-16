The NLML_plot function allows you to make a plot which uses the results from the elastic net wrappers to show the estimates of a certain percentage of top predictors or all predictors. The function displays the mean estimate for a predictor, as well as the estimates within a 95% range around the mean.   

Though the function was created to work with the output of the wrappers, it can still make a plot with any dataframe that consists of columns with numeric values.

The function was originally based on the Tidy Tuesday plot of Liam Bailey: https://github.com/LiamDBailey/TidyTuesday/blob/1a881c7e191bccc3ee178f3ca375b914f68acb59/plots/2022/Week33.png

## Arguments

* results_estimates

Dataframe with only the results concerning the estimates.

* percentile

A number which is used to determine the cut-off for the top predictors. For example, a percentile of 0.90 will result in a plot of the top 10 predictors. The default is 0.90.

* range

A logical indicating whether a bar showing the estimates within a 95% range around the mean should be displayed. The default is TRUE.

* title

A string which allows you to give a title to the plot. The default is NULL, meaning that there is no title.

* subtitle

A string which allows you to give a subtitle to the plot. The default is NULL, meaning that there is no subtitle.

* xlim

A vector which allows you to specify the range of the x-axis that will be displayed. The default is NULL, which will cause the x-axis to range from the lowest estimate to the highest estimate.

* ylab

A sting which will be used to label the y-axis. The default is 'Predictor'.

* xlab

A sting which will be used to label the y-axis. The default is 'Estimate'.

* gradient_values

A vector which is used to set certain values to the color gradient. The default is c(-1.5,-1,-0.5,0,0.25,0.5,0.75,1,1.5,2,2.5).

## Example
`setwd('/User/test/NLML')` \
`results_estimates <- read.xlsx('elastic_net_results_pooled.xlsx')[,6:14] # Make a dataframe that only includes the estimates`\
`plot_all_predictors <- NLML_plot(results_estimates,percentile=0,title='Outcome')`\
`plot_top_10_predictors <- NLML_plot(results_estimates,percentile=0.90,title='Outcome')`\
`plot_no_range <- NLML_plot(results_estimates,percentile=0.90,range=F,title='Outcome')`\
`plot_other_xlim <- NLML_plot(results_estimates,xlim=c(-1,1),title='Outcome')`