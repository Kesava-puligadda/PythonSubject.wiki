Video Link : https://drive.google.com/file/d/1XhxFdVd5Mahg6Zh99SBbFmyGVEo0B2RN/view?usp=sharing

### Program 1 --------- Change the classifier in the given source code to ----------
* SVM and see how accuracy changes
* Set the tfidf vectorizer parameter to use bigram and see how the accuracy changes Tfidf Vectorizer(ngram_range=(1,2))
* Set tfidf vectorizer argument to use stop_words='english' and see how accuracy changes

 ### Here initially we will import the required libraries 
```
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.datasets import fetch_20newsgroups, import metrics
```
### then we read the given data and transform it
```
twenty_train = fetch_20newsgroups(subset='train', shuffle=True)
train_tfidf = tfidf_Vector.fit_transform(twenty_train.data)
```
###  now we build the classifier , evaluate the data and find accuracy

```
clf = MultinomialNB()
predicted = clf.predict(X_test_tfidf) 
Mscore = metrics.accuracy_score(twenty_test.target, predicted)
```
### we can also change the classifier and check the accuracy for it, if we want.
###  Now we set tfidf vectorizer to use stop_words='english' and see how accuracy changes 
```
tfidf_Vector_stopwords = TfidfVectorizer(stop_words='english')
```
###  Using SVM and see how accuracy changes 

* acc_knn_model = round(svc.score(X_train_tfidf, twenty_train.target) * 100, 2)
* print("the SVC accuracy is:", acc_knn_model / 100)

## Program2

###  Import the required Lib files

```
import urllib.request
from bs4 import BeautifulSoup
```
### opening the given url and fetching data
```
url = "https://en.wikipedia.org/wiki/Google"
```
###  Saving the input text file
```
file = open('input.txt', 'a+', encoding='utf-8')
```
###  Tokenization
###  As we have two types of tokens , we see word tokens and sentence tokens 
```
stokens = nltk.sent_tokenize(matter)
wtokens = nltk.word_tokenize(matter)
```
### then we print the result as below
```
print (" word tokenization / sentence tokenization ")
```
###  POS

### First we determine lemmenization value and use it for POS

```
print('Lemmatizer:', lemmatizer.lemmatize(s))
```

###  then we print the result 

```
print('Sentence    : ', s)
print(nltk.pos_tag(t))
```

###  Stemming 

###  import the required lib 

```
from nltk.stem import PorterStemmer
from nltk.stem import LancasterStemmer
from nltk.stem import SnowballStemmer

``` 
### print the result 

```
print(PStemmer.stem(t))
print(LStemmer.stem(t))
print(SStemmer.stem(t))
```

###  Lemmenization 

###  Lemmenization also same as POS --------

```
lemmatizer = WordNetLemmatizer()
h = 0
for w in wtokens:
    h = h + 1
    if h < 4:
```

###  then print the result 

### Trigram 

```
from nltk.util import ngrams
token = nltk.word_tokenize(matter)
```
###  print the results

```
bigrams = list(ngrams(token, 4))
print('bigram     : ', bigrams)
trigrams = list(ngrams(token, 5))
print('trigram   : ', trigrams)
``` 


