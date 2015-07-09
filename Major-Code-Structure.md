(For version 2.1.1, 2.1.0, 2.0.0)
* **fast.experimenter**: the package for customized experiments  
  * **Runner**  
    * **trainOneHMMOneRestart**: the method as an interface to learn parameters  
    * **testOneHMMOneRestart**: the method as an interface to do prediction 
    * **evaluateOneHMMOneRestart**: the method as an interface to do evaluation
  * **Options**: the class for configurations
  * **Logger**: the class for logging parameters, performance prediction (etc.)  

* **fast.featurehmm**: the package for learning, inference, pediction  
  * **Learner**: the class as as an interface to initialize and learn parameters 
  * **Predictor**: the class as an interface to do prediction (predict each observed state based on current hidden state and historical observed state)  
  * **FeatureHMM**: the class to store and retrieve HMM parameters, feature weights, probabilities  
  * **PdfFeatureAware, PdfFeatureAwareLogisticRegression**: the class for storing specific HMM parameters, feature weights, probabilities for initial, transition or emission probabilities.  
  * **BaumWelchLearner, BaumWelchScaledLearner**: the class for training HMM with and without features. In the M-step, it utilizes LBFGS class for training the logistic regressons. 
  * **LogisticRegression**: the class as an interface to call LBFGS methods. 
  * **LBFGS**: the class for training logistic regressons in M-step.  

* **fast.data**: the package for major data structures (storing datapoints, sequences).  

* **fast.evaluation**: the package for evaluation.  

* **fast.common**: the package for useful data structures and functions.  