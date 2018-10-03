## Goal
Given a tweet, predict the most likely emoji that was used along with it.

## Variants
1. Classification
2. Emoji Embeddings

## MVPs
### Classification
1. Train an embedding model (character or word) on the tweets.
2. Get tweet embeddings using averaging/any other method.
3. Classify tweets using KNN Naive Bayes.
4. Classify tweets using simple MLP.

### Emoji Embeddings
1. Train an embedding model on the tweets **along with the emojis**.
2. Given a tweet without emoji, find its embedding (averaging of word embeddings).
3. Find closest emoji to it.

## Taking it forward
1. Recurrent networks
Train a simple single-layer RNN with softmax activation for classification.
Use the embeddings obtained from the RNN model and see how they perform with MVPs.

## Dataset
https://github.com/fvancesco/Semeval2018-Task2-Emoji-Detection/blob/master/dataset/Semeval2018-Task2-EmojiPrediction.zip?raw=true