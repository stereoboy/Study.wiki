## Contents
* [Project 01: HMM Tagger](#project-01)
* [Project 02: Machine Translation](#project-02)
* [Project 03: DNN Speech Recognizer](#project-03)

## Project 01
### HMM Tagger (Hidden Markov Model Part of Speech tagger project)
* https://github.com/stereoboy/hmm-tagger

### AIND-NLP: https://github.com/stereoboy/AIND-NLP.git
* Text Processing
  * Cleaning
    * `from bs4 import BeautifulSoup`
  * Normalization
    * Lower() & Punctuation Removal
  * Tokenization
    * NLTK: Natural Language ToolKit
    * Named Entity Recognition
  * Stemming & Lemmatization

### NLP-Exercises: https://github.com/stereoboy/NLP-Exercises.git

### Viterbi Algorithm
  * Dynamic Programming to get an optimal path with the highest proboblity
### Further Reading: Language Processing by Daniel Jurafsky and James H. Martin.
* Chapter9 Sequence Processing with Recurrent Networks
  * https://web.stanford.edu/~jurafsky/slp3/9.pdf
* Chapter10 Encoder-Decoder Models, Attention, and Contextual Embeddings: 
  * https://web.stanford.edu/~jurafsky/slp3/10.pdf
### HMM-Tagger: https://github.com/stereoboy/hmm-tagger/
* Speech and Language Processing (3rd ed. draft)
  * Dan Jurafsky and James H. Martin
  * https://web.stanford.edu/~jurafsky/slp3/
* References
  * AI in Practice: Identifying Parts of Speech in Python 
    * https://medium.com/@brianray_7981/ai-in-practice-identifying-parts-of-speech-in-python-8a690c7a1a08
  * Learning POS Tagging & Chunking in NLP
    * https://medium.com/greyatom/learning-pos-tagging-chunking-in-nlp-85f7f811a8cb
  * Part-Of-Speech Tagging for Social Media Texts
    * https://link.springer.com/chapter/10.1007/978-3-642-40722-2_15

## Project 02
### Lesson 01: Feature extraction and embedding
* Keywords
  * Bag of wors/TF-IDF
  * One-hot-encoding
  * Word Embeddings/Word2Vec/GloVe
  * t-SNE
### Lesson 02: Topic Modeing
* Latent Dirichlet Allocation (http://www.jmlr.org/papers/volume3/blei03a/blei03a.pdf)
* Jupyter Notebook Exercise
  * https://github.com/stereoboy/NLP-Exercises/tree/master/2.2-topic-modeling

### Lesson 05: Deep Learning Attention
* Additive or multiplicative attention
  * Neural Machine Translation by Jointly Learning to Align and Translate
    * https://arxiv.org/abs/1409.0473
  * Effective Approaches to Attention-based Neural Machine Translation
    * https://arxiv.org/abs/1508.04025

#### Super interesting computer vision applications using attention:
* Show, Attend and Tell: Neural Image Caption Generation with Visual Attention [pdf]
  * https://arxiv.org/pdf/1502.03044.pdf
* Bottom-Up and Top-Down Attention for Image Captioning and Visual Question Answering [pdf]
  * https://arxiv.org/pdf/1707.07998.pdf
* Video Paragraph Captioning Using Hierarchical Recurrent Neural Networks [pdf]
  * https://www.cv-foundation.org/openaccess/content_cvpr_2016/app/S19-04.pdf
* Every Moment Counts: Dense Detailed Labeling of Actions in Complex Videos [pdf]
  * https://arxiv.org/pdf/1507.05738.pdf
* Tips and Tricks for Visual Question Answering: Learnings from the 2017 Challenge [pdf]
  * https://arxiv.org/pdf/1708.02711.pdf
* Visual Question Answering: A Survey of Methods and Datasets [pdf]
  * https://arxiv.org/pdf/1607.05910.pdf

####  NLP Application: Google Neural Machine Translation

The best demonstration of an application is by looking at real-world systems that are in production right now. In late 2016, Google released the following paper describing Google’s Neural Machine Translation System:

* Google’s Neural Machine Translation System: Bridging the Gap between Human and Machine Translation [pdf]
  * https://arxiv.org/pdf/1609.08144.pdf

This system later went into production powering up Google Translate.

Take a stab at reading the paper and connecting it to what we've discussed in this lesson so far. Below are a few questions to guide this external reading:

> * Is the Google’s Neural Machine Translation System a sequence-to-sequence model?
> * Does the model utilize attention?
> * If the model does use attention, does it use additive or multiplicative attention?
> * What kind of RNN cell does the model use?
> * Does the model use bidirectional RNNs at all?

* Text Summarization:
  * Abstractive Text Summarization using Sequence-to-sequence RNNs and Beyond
    * https://arxiv.org/pdf/1602.06023.pdf

* Other Attention Methods
  * Transformer
    * https://youtu.be/VmsR9FVpQiM
    * https://youtu.be/F-XN72bQiMQ
    * Paper: Attention Is All You Need 
      * https://arxiv.org/abs/1706.03762
    * Talk: Attention is all you need attentional neural network models – Łukasz Kaiser 
      * https://www.youtube.com/watch?v=rBCqOTEfxvg

### Lesson 6: RNN Keras Lab, Deciphering Code with Character-Level RNN
* https://github.com/stereoboy/NLP-Exercises/tree/master/2.6-rnn-keras-lab
### Main Project: Machine Translation
* https://github.com/udacity/aind2-nlp-capstone

## Project 03
### Lesson 3: Speech Recognition
* Sound: https://en.wikipedia.org/wiki/Sound
* Signal Analysis: Cassidy, Steve. "Speech recognition." Sydney Australia (2002): Chapter 3.
  * http://web.science.mq.edu.au/~cassidy/comp449/html/ch03.html
* Fourier Analysis: Fourier Transforms – the most important tool in mathematics?. (2014). IB Maths Resources from British International School Phuket.
  * https://ibmathsresources.com/2014/08/14/fourier-transforms-the-most-important-tool-in-mathematics/
* Spectrograms: Marcus, Mitch. "CIS 391 Artificial Intelligence." Philadelphia (2015). Seas.upenn.edu.
  * http://www.seas.upenn.edu/~cis391/Lectures/speech-rec.pdf

#### 04 References: Signal Analysis
### Main Project: DNN Speech Recognizer
* [LibriSpeech dataset](http://www.openslr.org/12/)