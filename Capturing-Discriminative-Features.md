## Goal: 
Given a pair of words and an attribute, determine if the attribute is a discriminative feature for the given pair of words. For example, given the word pair of `apple` and `banana`, is the word `red` a discriminative attribute?
- `(apple, banana, red)` -->> `1` (Since red is a discriminative feature, output is 1)
- `(apple, banana, square)` -->> `0` (Since square is not a discriminative feature, output is 0)

Please refer to the SemEval-18 Task 10 paper<sup>[^1]</sup> for more details. The dataset<sup>[^2]</sup> is available on github. You can see how other SemEval teams performed on Codalab<sup>[^3]</sup>.

### Variants: 
Our current approaches are 
 - Naive Bayes, and
 - Logistic Regression

## Baseline:
For both the variants, the first step is common. We need to find word embeddings of the words and the relevant attribute, and then find cosine similarities between the attribute and each of the words. Then we need to find the difference between both these similarities, and classify based on a threshold value of this difference.
After that:
#### Naive Bayes
Implement a Naive Bayes classifier on the embeddings of the words/attribute, and compare results.
#### Logistic Regression
Implement a logistic regression model on embeddings of the words/attribute, and compare results.

## Steps Forward:
The obvious improvement is to implement other classifiers and see if they make a difference. We could try using SVM, Max Entropy Classfiers, neutral nets, and so on. Can you think of other ways to improve the system?

## Resources and Datasets
1) http://aclweb.org/anthology/S18-1117
2) https://github.com/dpaperno/DiscriminAtt
3) https://competitions.codalab.org/competitions/17326#results

[^1]: http://aclweb.org/anthology/S18-1117
[^2]: https://github.com/dpaperno/DiscriminAtt
[^3]: https://competitions.codalab.org/competitions/17326#results
