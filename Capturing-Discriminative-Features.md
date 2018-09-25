## Goal: 
Given a pair of words and an attribute, determine if the attribute is a discriminative feature for the given pair of words. For example, given the word pair of apple and banana, is the word red a discriminative attribute?
- `(apple, banana, red)` -->> `1` (Since red is a discriminative feature, output is 1)
- `(apple, banana, square)` -->> `0` (Since square is not a discriminative feature, output is 0)
Please refer to the SemEval-18 Task 10 paper[<sup>^1</sup>] for more details.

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
[^1]: http://aclweb.org/anthology/S18-1117
2) https://github.com/dpaperno/DiscriminAtt
3) https://competitions.codalab.org/competitions/17326
