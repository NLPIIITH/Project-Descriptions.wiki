**Goal** : Given a passage and some questions, generate/select answers. A variation could be to generate questions. Another could actually be to generate the passage itself.

**Methods/Variants** : Similarity Approach for answering questions, Framenet approach, Question Generation
**Datasets** : McTest, CNN, Lambada .. lot many
## Baselines
* **Similarity Approach Baseline** :
  - Build an embedding model. Get the closest sentence from the passage, find the missing word, output it
  - Build Triples (S,V,O) (First without parser and then with) - Find the triples (embeddings) that match with the question and output them.
  - Build Triple-Embeddings - Convert the data into sequence of triplets and then embed them. See if this performs better
  - Build a logistic regression model that outputs the answer from N-Best match triples from the passage.

* **Framenet Approach:**
  - Run FrameNet both on the passage and the question. Find similar frames, Do matching/rules to retrieve the answer. (http://demo.ark.cs.cmu.edu/parse)
  - Build a classifier with framenet roles. Map between framenet roles of the question and the answer (most similar sentence helps here)
  - Build Framenet Embeddings (Word_Role - Exclude Stop words). Do the approach with this.

* **Question Generation:**
    - Find out which sentences are 'important' : TF-IDF (can be refined). Write simple rules to convert the sentence to a question.
    - Build an embedding model, find similar sentences from question to passage. Now, learn a model, which classifies importance.
    - Learn a transformation model (From sentence deptags to question deptags) - Use viterbi. Generate the question.
    - Using the above approach, figure out the answer too.
    
## Taking this forward:
* **Similarity** - Memory net is a good logical conclusion. Triples could be stored or sentences even.
* **Framenet** - Attention/MatchLSTM based on frame embeddings.
* **Question Generation** - Seq2Seq model from Sentence to Question

### Dataset
https://rajpurkar.github.io/SQuAD-explorer/
http://www.msmarco.org/