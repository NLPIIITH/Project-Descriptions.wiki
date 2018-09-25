## Goal
Given scientific documents annotated for entities, classify the relations between these entities into one of the six categories provided.

### Variants:  Dependency Trees, Word Embeddings

## Baseline
#### Dependency Trees
Dependency tree based features, with Naive Bayes on top.
#### Word Embedding
Train embeddings on scientific corpus, and then build a multi-layer perceptron on entity embeddings.  

## Further Approaches
1) Use other classifiers
2) 1 improves 2, and vice versa

## Dataset and Resources
1) https://lipn.univ-paris13.fr/~gabor/semeval2018task7/
2) 