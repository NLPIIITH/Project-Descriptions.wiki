## Goal: 
Given a pair of words and an attribute, determine if the attribute is a discriminative feature wrt the pair of words.
### Variants: 
Naive Bayes, Logistic Regression

## Baseline:
#### Naive Bayes
1) Embeddings + Cosine 
Find cosine similarities between embeddings of the words wrt the attribute. Determine threshold for difference between similarities for classifying.
2) Implement NB model on embeddings
#### Logistic Regression
1) Embeddings + Cosine
Find cosine similarities between embeddings of the words wrt the attribute. Determine threshold for difference between similarities for classifying.
2) Implement LR on embeddings

## Steps Forward:
1) SVM
2) Max entropy classfier
3) NNs
Other classifiers.

## Resources and Datasets
1) http://aclweb.org/anthology/S18-1117
2) https://github.com/dpaperno/DiscriminAtt
3) https://competitions.codalab.org/competitions/17326
