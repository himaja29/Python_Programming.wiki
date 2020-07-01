ICP7
## 1. Change the classifier in the given code to
Code:
![](https://github.com/himaja29/Python_Programming/raw/master/ICP7/Documentation/Task_1.1_code.png)
a. SVM and see how accuracy changes

* Importing the Libraries

* Preparing training & testing data using TFIDF transformation

* SVM Model training

* Predicting and calculating Scores using SVM model                                                                                                      
Output:
![](https://github.com/himaja29/Python_Programming/raw/master/ICP7/Documentation/Task_1.1_output.png)
***

## b. change the tfidfvectorizer to use bigram and see how the accuracy changes TfidfVectorizer(ngram_range=(1,2))

c. Setargument stop_words='english'and see how accuracy changes
Code:
![](https://github.com/himaja29/Python_Programming/raw/master/ICP7/Documentation/Task_1_2-code1.png)
![](https://github.com/himaja29/Python_Programming/raw/master/ICP7/Documentation/Task_1_2_code2.png)

* Changing the TFIDF to use Bigram and TFIDF with argument stop_words='english'

* Preparing testing and training data using Bigram TFIDF and with argument stop_words='english'

* Navie Bayes Model training on TFIDF transformation

* Predicting with TFIDF and getting score

* Navie Bayes Model training with Bigram TFIDF

* Predicting with Bigram TFIDF and getting score

* Navie Bayes Model training with TFIDF stopwords english

* Predicting with TFIDF stop words english and getting score
Output:![](https://github.com/himaja29/Python_Programming/raw/master/ICP7/Documentation/Task_1_2_output.png)
***
## 2. Extract the following web URL text using BeautifulSoup https://en.wikipedia.org/wiki/Google

## 3. Save it in input.txt
Code and output:
![](https://github.com/himaja29/Python_Programming/raw/master/ICP7/Documentation/Task_2.png)

***

## 4. Apply the following on the “input.txt”and show output:
a. Tokenization : Applied word_tokenization and sentence_tokenization on the file.
![](https://github.com/himaja29/Python_Programming/raw/master/ICP7/Documentation/Tokenization_output.png)
b. POS : Applied POS using nltk.pos_tag() method after tokenization.
![](https://github.com/himaja29/Python_Programming/raw/master/ICP7/Documentation/POS.png)
c. Stemming : Applied PorterStemmer, LancastersStemmer and SnowballStemmer algorithms.
![](https://github.com/himaja29/Python_Programming/raw/master/ICP7/Documentation/Stemming_2.png)
d. Lemmatization : Applied Lemmatization on the tokenized content.
![](https://github.com/himaja29/Python_Programming/raw/master/ICP7/Documentation/Lemmetization.png)
e. Trigram : Applied ngrams with count 3 on the tokenized content.
![](https://github.com/himaja29/Python_Programming/raw/master/ICP7/Documentation/Trigrams.png)
f. Named Entity Recognition : Applied Name Entity Recognization
![](https://github.com/himaja29/Python_Programming/raw/master/ICP7/Documentation/Named_entity.png)