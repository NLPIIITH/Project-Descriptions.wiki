## Goal: 
To incorporate the benefits of multiple MT systems into one, so as to improve upon the performances of the individual baseline systems.

## Variants:
1. HMM
2. Attention-based models

## Approach 1 (HMM): 

### MVP:

* For a given bilingual corpus, train a translation system using Moses (or any online PBSMT API will do too, in case Moses is hard to set up). 
* Translate the test corpus, and run BLEU  to score the translation. 
* Similarly, using OpenNMT or Tensor2Tensor (any NMT framework), train an attention model, and run it on the test corpus. Again, run BLEU  to score the translation. 
* Compare both the scores obtained. 
* Obtain a monolingual corpora (maybe even the target side of the bilingual corpora) of the target language, and train a language model (preferably with KenLM). 
* For each translated sentence of the test corpus (using both PBSMT and NMT), evaluate the perplexities of both using the LM, and pick the better translated sentence. (Also find percentage of choosing translations of both systems.)
* Again, run BLEU to score this newly created mixed set of translations. 
* Observe improvements in BLEU scores, if any.

### Steps Forward:

* For each translated sentence of the test corpus (using both PBSMT and NMT), use both as observation sequences, and train a HMM model that predicts the hidden sequence. (Here, the hidden sequence implies a final sentence, which captures the best of both the translations.)
* Observe improvements in BLEU scores on the set of final sentences, if any. 

## Approach 2 (Attention-based models): 

### MVP: 

* For a given bilingual corpus, train a translation system using Moses (or any online PBSMT API will do too, in case Moses is hard to set up). 
* Translate the test corpus, and run BLEU  to score the translation. 
* Use a Deep Learning Framework (pytorch or keras probably) to code up an attention model. Train this model on the bilingual corpus, and run it on the test corpus. Again, run BLEU  to score the translation. 
* Compare both scores obtained. 

### Steps Forward:

* Implement the Neural System Combination for Machine Translation paper (https://arxiv.org/pdf/1704.06393.pdf)
* Essentially, feed the pre-translations (already obtained in the above steps) of both systems as inputs, and run an attention on each to obtain 2 context vectors. Now, run another attention on these 2 context vectors, to obtain a final context vector, which then goes through the conventional decoding step. This model outputs a final sentence, which captures the best of both the translations. 
* Train this model, and run it on the outputs obtained previously. Again, run BLEU  to score the new translations.
* Observe improvements in BLEU scores, if any. 

## Datasets & Resources:
 
* SMT Readings:
1. PBSMT slides: http://www.ims.uni-stuttgart.de/institut/mitarbeiter/schmid/SNLP/SMT1.pdf
* NMT Readings:
1. Seq2Seq: https://arxiv.org/pdf/1409.3215.pdf
2. Bahdanau's Attention:  https://arxiv.org/pdf/1409.0473.pdf
* English-Hindi Corpora: 
1. IIT-B Parallel Corpora: http://www.cfilt.iitb.ac.in/iitb_parallel/
2. ILCI Parallel Corpora: Will be given later.
* Pre-Processing Tools:
1. English: Git clone the [Moses decoder repository](https://github.com/moses-smt/mosesdecoder), and you will find everything needed under the scripts/tokenizer section. 
Refer [here](http://www.statmt.org/moses/?n=moses.baseline) for instructions on how to run the scripts. (Check out the Corpus Preparation section.) 
2. Hindi: Git clone the [IndicNLP repository](https://github.com/anoopkunchukuttan/indic_nlp_library), and you will find everything needed under the src/indicnlp section. Make sure to first export the appropriate path variables. 
Refer [here](https://anoopkunchukuttan.github.io/indic_nlp_library/) for instructions on how to run the scripts.