## Goal
Given scientific documents annotated with entities, classify the relations between these entities into one of the six categories provided: 
 - `USAGE` Methods, tasks, and data are linked by usage relations.
 - `RESULT` An entity affects or yields a result.
 - `MODEL` An entity is a analytic characteristic or abstract model of another entity.
 - `PART WHOLE` Entities are in a part-whole relationship.
 - `TOPIC` This category relates a scientific work with its topic.
 - `COMPARISON` An entity is compared to another entity.

Read the proceedings of SemEval 2018 for Task-7 for more details.

### Variants:  
We have two approaches to capture the semantics of the entities for this problem. One, using Dependency Trees, the other using Word Embeddings.

## Baseline
First issue - how do you choose which entities to compare, to start off with? After that:
#### Dependency Trees
Build dependency trees for the documents, extract relevant features, and then implement a Naive Bayes classifier on these features to classify the relations into one of the six categories. You have the option of using resources like FrameNet for this baseline.
#### Word Embedding
Train word embeddings on a scientific corpus at first, and then use this model to extract word vectors for the relevant entities. Then build a multi-layer perceptron on these entity vectors to classify into the given classes.  

## Further Approaches
What other classfiers can we use to improve our F1-scores? Also, we can combine both the approaches, and see if it improves results.

## Dataset and Resources
1) https://lipn.univ-paris13.fr/~gabor/semeval2018task7/
2) https://competitions.codalab.org/competitions/17422
3) http://www.aclweb.org/anthology/S18-1111