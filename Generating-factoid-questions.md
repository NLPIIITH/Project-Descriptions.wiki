### Goal
Given a paragraph or a document, generate factoid questions.
***
**Methods/Variants** : 
 - Rule-based (using NER tags , Dependency parsing,Semantic Role Labelling) Hidden Markov Models(HMM's),Conditional Random Fields(CRF's), 
Baselines:
 - Generate factoid questions covering not just the basic Who,when etc., but also the       descriptive questions like What, How, etc.,
 - Over generating the questions would require you to rank the questions

### Take it forward:
 - Target sentences for question generation can be identified using an information score metric for the given sentences
 - Ranking of the questions generated in the same fashion as mentioned in the paper https://pdfs.semanticscholar.org/8b8b/c447119b4428da46b80eca9cda0e7b89c553.pdf 
 - Incorporating anaphora resolution in the model to capture basic context around the sentences 
