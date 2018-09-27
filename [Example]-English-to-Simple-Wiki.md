**Goal** : Given a paragraph/document in english wiki, 'translate' it into simple wiki - Should work even for docs out of wiki.

**Methods/Variants** : Statistical MT Approach, Encoder-Decoder/WordEmbeddings Approach.
**Datasets** : http://www.cs.pomona.edu/~dkauchak/simplification/ (Aligned data)

## Baselines
* **Statistical MT Baseline** :
  - P(word from simple | word from en) - First do a naive bayes on this.
  - Then, incorporate sequence P(word2 from simple | word1 from simple) - Use HMM.
  - Instead of unigrams, do it for trigrams.
  - Given a sentence, Classify whether simple or complex - Use Logistic Regression
* **Encoder-Decoder/Word Embeddings Approach**:
  - Combine both the wikis and train an embedding model - Substitute complex words to simple words
  - For the simple wiki model, create a matrix of EmbeddingSizeXSentenceSize (Add up sentence vectors) - Nth column in the matrix is the Nth Wiki Sentence. Given a Query, make a sentence vector and compare with the matrix (do a dot product) and get the top sentence
  - For document level transfer, for each sentence, take K-Best and do a viterbi to pick the sentence sequence.
  - Instead of that big Matrix, cluster the sentences and do it hierarchially.
## Taking this Forward:
* **Statistical MT** : Go anywhere Moses goes -> Phrase based or Factor based (add more logistic regression stuff)
* **Encoder/Decoder** : Implement BOW vector - RNN, then encoder-decoder. 