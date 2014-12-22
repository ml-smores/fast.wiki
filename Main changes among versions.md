# from 1.1.0 to 1.1.1
## fast.experimenter.Run
1.1.1: Several places have been changed to  
`predWriter.write("actualLabel,predLabel,predProb,student,kc\n");`  
1.1.0, deprecated:  
`predWriter.write("actualLabel,predLabel,predProb\n");`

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

1.1.0, deprecated:
`public FeatureHMM trainOneHmm(int foldId, int runId, String currentKc_,
			int hmmId, ArrayList<String> aHmmSequences, Bijection devSkills,
			ArrayList<ArrayList<String>> devHmmsSequences)`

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

## fast.experimenter.Experimenter  
Following function has been removed:  
`public FeatureHMM doTrain(StudentList trainSequences, StudentList devSequences,
			String skillName)`  

## fast.experimenter.Opts  
Several options (not affecting .conf) have been deprecated (removed).

## fast.experimenter.Evaluation  
1.1.1:  
`public void doEvaluationAndWritePred(FeatureHMM hmm,
			StudentList testSequences, ArrayList<Double> probs,
			ArrayList<Integer> labels, ArrayList<Integer> actualLabels,
			ArrayList<Integer> trainTestIndicators, ArrayList<String> students,
			ArrayList<String> kcs, BufferedWriter predWriter,
			BufferedWriter trainPredWriter)`  
1.1.0, deprecated:  
`public int doEvaluationAndWritePred(ArrayList<Double> probs,
			ArrayList<Integer> labels, ArrayList<Integer> actualLabels,
			ArrayList<Integer> trainTestIndicator)`  

## fast.data
DataPointList.java: changed the constructor.  
DataPoint.java: changed constructors; added a new function getSkill().

## fast.hmmfeatures
BaumWelchLearner: following function is deprecated  
`public void writeDeltaPCorrect(FeatureHMM hmm,
			List<? extends List<DataPoint>> sequences)`


