---- from 1.1.0 to 1.1.1  ------  
* fast.experimenter.Run  
[1.1.1] public void predictOneHmm(FeatureHMM hmm, String kcName,
			ArrayList<String> aHmmSequence, ArrayList<Double> probs,
			ArrayList<Integer> labels, ArrayList<Integer> actualLabels,
			ArrayList<Integer> trainTestIndicators, ****ArrayList<String> students,****
			****ArrayList<String> kcs,**** ArrayList<double[]> features)  
[1.1.0, deprecated] 
public void predictOneHmm(FeatureHMM hmm, String kcName,
			ArrayList<String> aHmmSequence, ArrayList<Double> probs,
			ArrayList<Integer> labels, ArrayList<Integer> actualLabels,
			ArrayList<Integer> trainTestIndicators, ArrayList<double[]> features)  
* fast.experimenter.Predict  
[1.1.1] public int doPredict(FeatureHMM hmm, StudentList testSequences,
			ArrayList<Double> probs, ArrayList<Integer> labels,
			ArrayList<Integer> actualLabels, ArrayList<Integer> trainTestIndicator,
			int lineID, String KCName)  
[1.1.0, deprecated]
public int doPredict(FeatureHMM hmm, StudentList testSequences,
			ArrayList<Double> probs, ArrayList<Integer> labels,
			ArrayList<Integer> actualLabels, ArrayList<Integer> trainTestIndicator,
			int lineID, String KCName)
