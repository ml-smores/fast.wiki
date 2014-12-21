---- from 1.1.0 to 1.1.1  ------  
* fast.experimenter.Run  
[1.1.1] public void predictOneHmm(FeatureHMM hmm, String kcName,
			ArrayList<String> aHmmSequence, ArrayList<Double> probs,
			ArrayList<Integer> labels, ArrayList<Integer> actualLabels,
			ArrayList<Integer> trainTestIndicators, **ArrayList<String> students**,
			**ArrayList<String> kcs**, ArrayList<double[]> features)  
_[1.1.0, deprecated] _
_public void predictOneHmm(FeatureHMM hmm, String kcName,_
			_ArrayList<String> aHmmSequence, ArrayList<Double> probs,_
			_ArrayList<Integer> labels, ArrayList<Integer> actualLabels,_
			_ArrayList<Integer> trainTestIndicators, ArrayList<double[]> features) _ 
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
