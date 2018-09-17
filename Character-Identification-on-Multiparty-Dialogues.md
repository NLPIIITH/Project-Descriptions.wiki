**Goal** : Given a multiparty dialogue setting task is to link mentions with appropriate character.

**Method/Variants** : Id features leading to classification, learn embedding for characters (Entity x speaker x vocab x time)

#### Baselines:
* Id features leading to classification
* Given mention of a character in a dialogue; replace pronoun with entity; learn embedding on such a corpus which also includes who mentioned the entity and when

#### Taking This Forward:
* Introduction of neural networks for classification.
#### Datasets and other resources:
* Dataset: https://github.com/emorynlp/semeval-2018-task4
* http://www.lattice.cnrs.fr/sites/itellier/articles/Blois2015.pdf
* http://www.aclweb.org/anthology/W03-1015
* http://www.aclweb.org/anthology/P15-1136
* http://www.aclweb.org/anthology/K/K17/K17-1023.pdf
