### Goal
The goal of the project is to detect duplicate questions or questions with same intent. 

***
### Baselines
 - Ngram match between the two questions using a similarity score like Jaccard’s. If the similarity is above a threshold value, consider it a duplicate.
- A basic neural network whose inputs are two vectors of questions and output is the score of similarity. Each vector is the average of word embeddings in the question.


### Dataset and Resources
https://www.kaggle.com/quora/question-pairs-dataset