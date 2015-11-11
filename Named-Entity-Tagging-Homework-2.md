### Code Explanation


**Predication History**
  

Here is the implementation of [Prediction History](https://github.com/csong27/emorynlp/blob/master/src/main/java/edu/emory/mathcs/nlp/emorynlp/component/util/PredictionHistory.java), where I created a singleton class and it will store the count of previous predictions for each token. It was called by function **next** in [NERState](https://github.com/csong27/emorynlp/blob/master/src/main/java/edu/emory/mathcs/nlp/emorynlp/ner/NERState.java#L125). Every time we train or decode the corpus, we also need to re-initialize the predication history in [NERTrain](https://github.com/csong27/emorynlp/blob/master/src/main/java/edu/emory/mathcs/nlp/bin/NERTrain.java#L92). It was used in [NERFeatureTemplate](https://github.com/csong27/emorynlp/blob/master/src/main/java/edu/emory/mathcs/nlp/emorynlp/ner/features/NERFeatureTemplate.java#L92) as a feature.

**Gazetteer**



**Word Embedding**
