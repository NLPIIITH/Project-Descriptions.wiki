## Goal
Given two tweets, predict whether they are paraphrases of each other

## Variants
1. Embeddings

## MVPs
### Embeddings
1. Obtain a set of features capturing the similarity between two tweets. Examples of these features are -
    * TF-IDF based similarity between the two tweets
    * Cosine distance between sentence vectors
    * Word Mover's Distance between the two tweets
    * Wordnet based similarity between nouns of the tweets
2. Combine these features into a feature vector which represents the given pair of tweets. 
3. Classify this feature vector using Naive Bayes to obtain the similarity score between tweets.
4. Classify using a Multi Layer Perceptron.

## Future Work
Recurrent Encoder
Encode tweets using RNN based encoder followed by binary classification using softmax activation.

## Dataset
https://drive.google.com/file/d/0B1P1xW5xNISsTG1PV3VVMzg5cXc/view