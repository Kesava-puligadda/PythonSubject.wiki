Video Link : https://drive.google.com/file/d/1XhxFdVd5Mahg6Zh99SBbFmyGVEo0B2RN/view?usp=sharing

### **Program #1 --------- Change the classifier in the given source code to ----------
### **a. SVM and see how accuracy changes**
### **b. Set the tfidf vectorizer parameter to use bigram and see how the accuracy changes Tfidf Vectorizer(ngram_range=(1,2))**
### **c. Set tfidf vectorizer argument to use stop_words='english' and see how accuracy changes**

####### Here initially we will import the required libraries #######

 * from sklearn.feature_extraction.text import TfidfVectorizer
 * from sklearn.datasets import fetch_20newsgroups

###### Same way we will import required lib files #######

* sklearn.naive_bayes import MultinomialNB
* sklearn import metrics, sklearn import svm

##### Here we set the tfidfvectorizer to use bigram and find accuracy #######

* twenty_train = fetch_20newsgroups(subset='train', shuffle=True)

* tfidf_Vect = TfidfVectorizer()
* tfidf_Vect1 = TfidfVectorizer(ngram_range=(1, 2))

##### Now we set tfidf vectorizer argument to use stop_words='english' and see how accuracy changes ########

* tfidf_Vect2 = TfidfVectorizer(stop_words='english')

####### Now we Extract the following web URL text using BeautifulSoup and save the result in a file “input.txt” ###########

* URL : https://en.wikipedia.org/wiki/Google

###### Using SVM and see how accuracy changes ######

* acc_knn = round(svc.score(X_train_tfidf, twenty_train.target) * 100, 2)
* print("SVC accuracy is:", acc_knn / 100)


# **### ## # *************** PROGRAM 2 ******************

######## Import the required Lib files ###########

* import urllib.request
* from bs4 import BeautifulSoup

####### Given Url and opening it ######## 

* url = "https://en.wikipedia.org/wiki/Google"
* source_code = urllib.request.urlopen(url)

####### Saving the input text file ########

* if search == 'q' or search == 'Q':
*     print(".....")
*     exit()
* else:
*     print("Creating .txt file ...")
*     file = open('input.txt', 'a+', encoding='utf-8')

###### Tokenization Using saved file #######

* As we have two types of tokens , we see word tokens and sentence tokens 

* stokens = nltk.sent_tokenize(sentence)
* wtokens = nltk.word_tokenize(sentence)

* ---- then we print the result as----------
* print (" word tokenization / sentence tokenization ")

########### POS ############

* -----First we determine lemmenization value and use it for POS -----

* With POS=a:", lemmatizer.lemmatize(t, pos="a"))

* ---- then we print the result -----------

######### Stemming ##########

====== import the required lib ======

* from nltk.stem import PorterStemmer ,LancasterStemmer , SnowballStemmer

* ============ PStemmer = PorterStemmer()============
* =============LStemmer = LancasterStemmer()==================
* =============SStemmer = SnowballStemmer('English')============

* ------------print the result ------------

* print(PStemmer.stem(t), LStemmer.stem(t), SStemmer.stem(t))

############# Lemmenization ##########

* ---- Lemmenization also same as POS --------

*  ---from nltk.stem import WordNetLemmatizer
* -------lemmatizer = WordNetLemmatizer()

* ========= then print the result =========

########### Trigram and Named Entity Recognition ########

* from nltk.util import ngrams
* from nltk import word_tokenize, pos_tag, ne_chunk
* token = nltk.word_tokenize(sentence)

======================== print the results for both of them =============

* print("The text:", s, "\nword_tokenize:", token, "\nbigrams:", bigrams, "\ntrigrams", trigrams)

* -----------------------------------------------------------------------------------------------------

* ---------- print (ne_chunk(pos_tag(word_tokenize(s))))---------------

* -----------after printing all the results , we get english words , sentences and all the result below-----------

