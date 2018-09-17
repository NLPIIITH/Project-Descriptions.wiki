**Goal** : Given a query/statement to system a response should be generated.

**Methods/Variants** : Statistical MT Approach, Encoder-Decoder Approach, Classification of appropriate response given a query.

#### Baselines:
* **Statistical MT Baseline** :
   - P(word from response | word from query) - First do a naive bayes on this.
   - Then, incorporate sequence P(word2 from response | word1 from response) - Use HMM.
   - Instead of unigrams, do it for trigrams.
* **Classification of appropriate response given a query** :
   - Maximize P(response_k|query) such that response_k given query is most appropriate response
* **Neural Conversation Model** :
   - An encoder-decoder based model which also embeds personas in distributed embeddings that capture individual characteristics.

#### Taking This Forward(respective to order in which variants are introduced):
* Introducing RNN for dialog generation
* Finding out which features would help in identifying correct response, using neural network for classification.
* Add persona to neural conversation model.

#### Datasets and other resources(respective to order in which variants are 
* https://github.com/dialogtekgeek/DSTC6-End-to-End-Conversation-Modeling or https://fangj.github.io/friends (will need to clean data and get data) ;
* https://github.com/IBM/dstc7-noesis ; http://workshop.colips.org/dstc7/proposals/Track%201%20Merged%20Challenge%20Extended%20Desscription_v2.pdf
* https://github.com/dialogtekgeek/DSTC6-End-to-End-Conversation-Modeling or https://fangj.github.io/friends (will need to clean data and get data) ; https://arxiv.org/pdf/1603.06155v2.pdf