# Changes from 1.1.0 to 1.1.1
## fast.experimenter.Run

1.1.1:  
`public void predictOneHmm(FeatureHMM hmm, String kcName,
			ArrayList<String> aHmmSequence, ArrayList<Double> probs,
			ArrayList<Integer> labels, ArrayList<Integer> actualLabels,
			ArrayList<Integer> trainTestIndicators, ArrayList<String> students,
			ArrayList<String> kcs, ArrayList<double[]> features)`  
1.1.0, deprecated:  
`public void predictOneHmm(FeatureHMM hmm, String kcName,
			ArrayList<String> aHmmSequence, ArrayList<Double> probs,
			ArrayList<Integer> labels, ArrayList<Integer> actualLabels,
			ArrayList<Integer> trainTestIndicators, ArrayList<double[]> features)` 

## fast.experimenter.Predict

1.1.1:  
`public void doPredict(FeatureHMM hmm, StudentList testSequences,
			ArrayList<Double> probs, ArrayList<Integer> labels,
			ArrayList<Integer> actualLabels, ArrayList<Integer> trainTestIndicator,
			ArrayList<String> students, ArrayList<String> kcs)`  
1.1.0, deprecated:  
`public int doPredict(FeatureHMM hmm, StudentList testSequences,
			ArrayList<Double> probs, ArrayList<Integer> labels,
			ArrayList<Integer> actualLabels, ArrayList<Integer> trainTestIndicator,
			int lineID, String KCName)`  

1.1.1:  
`public void doPredict(FeatureHMM hmm, StudentList testSequences,
			ArrayList<Double> probs, ArrayList<Integer> labels,
			ArrayList<Integer> actualLabels, ArrayList<Integer> trainTestIndicator,
			ArrayList<String> students, ArrayList<String> kcs,
			ArrayList<double[]> features)`  
1.1.0, deprecated:  
`public int doPredict(FeatureHMM hmm, StudentList testSequences,
			ArrayList<Double> probs, ArrayList<Integer> labels,
			ArrayList<Integer> actualLabels, ArrayList<Integer> trainTestIndicator,
			int lineID, String KCName, ArrayList<double[]> features)`

1.1.1:  
`public void doPredict(FeatureHMM hmm, StudentList testSequences,
			ArrayList<ArrayList<Double>> studentListProbs,
			ArrayList<ArrayList<Integer>> studentListLabels,
			ArrayList<ArrayList<Integer>> studentListActualLabels,
			ArrayList<Integer> studentIndexList)`  
1.1.0, deprecated:  
`public void doPredict(FeatureHMM hmm, StudentList testSequences,
			ArrayList<ArrayList<Double>> studentListProbs,
			ArrayList<ArrayList<Integer>> studentListLabels,
			ArrayList<ArrayList<Integer>> studentListActualLabels,
			ArrayList<Integer> studentIndexList, String KCName)`  

1.1.1:  
`public void doPredictAndWritePredFile(FeatureHMM hmm,
			StudentList testSequences, ArrayList<Double> probs,
			ArrayList<Integer> labels, ArrayList<Integer> actualLabels,
			ArrayList<Integer> trainTestIndicators, ArrayList<String> students,
			ArrayList<String> kcs, BufferedWriter predWriter,
			BufferedWriter trainPredWriter)`  
1.1.0, deprecated:  
`public void doPredictAndWritePredFile(FeatureHMM hmm, StudentList testSequences,
			ArrayList<Double> probs, ArrayList<Integer> labels,
			ArrayList<Integer> actualLabels, ArrayList<Integer> trainTestIndicators,
			int lineID, String KCName, BufferedWriter predWriter,
			BufferedWriter trainPredWriter)`  

## fast.data
DataPointList.java: changed the constructor.  
DataPoint.java: changed constructors; added a new function getSkill().


