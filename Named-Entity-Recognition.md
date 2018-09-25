**Goal** : Given a document or sentence, corresponding named entities should be labeled. 

**Methods/Variants** : Hidden Markov Models(HMM's), Conditional Random Fields(CRF's), Maximum Entropy Markov Models(MEMM's)

#### Baselines:
* Find named entity mentions(Entity detection) in given text.
* Disambiguate among the candidates to select the best candidate for each mention(Entity Classificaion).
* Use any of the above 3 variants to build the model. Further tweaks can be done at will
* Evaluate your model against the baseline model for NER currently and make a comparison report of the 2 models

#### Take it forward:
* Find if the mention has a corresponding entity present in the knowledge base. If not, then the link for that mention is 'NIL'. (Entity Linking)


#### Datasets and resouces:
* Dataset: https://www.kaggle.com/abhinavwalia95/entity-annotated-corpus
* Named Entity Recognition Task: https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=3&cad=rja&uact=8&ved=2ahUKEwi_2oftnszdAhVNWisKHfKtC9kQFjACegQIBhAC&url=https%3A%2F%2Fis.cuni.cz%2Fwebapps%2Fzzp%2Fdownload%2F120258144&usg=AOvVaw2mZURF8ilWUQl49LtCTe6l