### Code Explanation


**Predication History**
  

Here is the implementation of [Prediction History](https://github.com/csong27/emorynlp/blob/master/src/main/java/edu/emory/mathcs/nlp/emorynlp/component/util/PredictionHistory.java), where I created a singleton class and it will store the count of previous predictions for each token. It was called by function **next** in [NERState](https://github.com/csong27/emorynlp/blob/master/src/main/java/edu/emory/mathcs/nlp/emorynlp/ner/NERState.java#L125). Every time we train or decode the corpus, we also need to re-initialize the predication history in [NERTrain](https://github.com/csong27/emorynlp/blob/master/src/main/java/edu/emory/mathcs/nlp/bin/NERTrain.java#L92). It was used in [NERFeatureTemplate](https://github.com/csong27/emorynlp/blob/master/src/main/java/edu/emory/mathcs/nlp/emorynlp/ner/features/NERFeatureTemplate.java#L92) as a feature.

**Gazetteer**
  

I used a HashMap to store the dictionary, the class for the dictionary is [here](https://github.com/csong27/emorynlp/blob/master/src/main/java/edu/emory/mathcs/nlp/emorynlp/component/util/Dictionary.java). To use the dictionary, I extract the entities for the nodes when initialize the state and store the ambiguity classes in the [state](https://github.com/csong27/emorynlp/blob/master/src/main/java/edu/emory/mathcs/nlp/emorynlp/ner/NERState.java#L48), and it can be used as features.


**Word Embedding**
  
I used [VectorLoader](https://github.com/csong27/emorynlp/blob/master/src/main/java/edu/emory/mathcs/nlp/emorynlp/component/util/VectorLoader.java) to store the word embedding vectors for each word. This class also contains clustering algorithms provided by [Smile](https://github.com/haifengl/smile). 
  
To concatenate the dense vectors, I added a global variable to store the dense features in [FeatureTemplate](https://github.com/csong27/emorynlp/blob/master/src/main/java/edu/emory/mathcs/nlp/emorynlp/component/feature/FeatureTemplate.java#L45). Also, I changed **getFeature** function [here](https://github.com/csong27/emorynlp/blob/master/src/main/java/edu/emory/mathcs/nlp/emorynlp/ner/features/NERFeatureTemplate.java#L75) to concatenate. Other [features](https://github.com/csong27/emorynlp/blob/master/src/main/java/edu/emory/mathcs/nlp/emorynlp/ner/features/NERFeatureTemplate.java#L155) were also added.