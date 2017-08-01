# Common Output Errors or Warnings

* **"BacktrackingSearcher.minimize: stepSize underflow"**  
* * This can be caused by collinearity issue in the logistic regression component. Please make sure you remove features that gets activated in all data points within each HMM(KC) (except the basic intercept/bias feature), and features that are perfectly correlated. For highly correlated features, we also suggest to remove them, but we haven't done extensive experiments on it. Please contact us if you meet further problems.