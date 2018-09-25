**Goal** : Chunks have certain information and parts of speech tags capture another. Using only chunk tags, we lose out on the pos tag data. So, the task would be to model a system which will use both of them (probably an unsupervised or tree-based approach) to get the final chunk tags.

**Methods/Variants** : HMM-based approach in combination with probability models of certain contextual features for POS tagging and chunking of hindi sentences, CRF's, Tree based approach, Improved beam search algorithm


### Baselines
* Given a sentence, generate the optimal POS tagging sequence for the same.
* Identify chunks tags within the sentence independently.
* Now use both the POS tags and chunk tags generated to improve the chunk tags
* For Hindi a Simple Feed-Forward-Neural-Netwrok POS accuracy is 97.2, Chunk accuracy is 97.5 without POS features and ~99 with POS (Gold) features. Learning POS Tagging and Chunking in a joint model is expected to improve both POS and Chunk accuracy. Experiment with a NN for the same joint task

### Taking this forward
* Explore semi-supervised models for this joint modeling task.


# Resources for various approaches to model
- http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.484.3168&rep=rep1&type=pdf
- https://www.researchgate.net/publication/228943258_Part_of_speech_tagging_and_chunking_with_HMM_and_CRF
- http://www.cips-cl.org/static/anthology/CCL-2016/CCL-16-074.pdf