![](https://github.com/harshasaranam/Python/blob/master/LAB-3/documentation/1.PNG)


import numpy as np
import pandas as pd
from sklearn.discriminant_analysis import LinearDiscriminantAnalysis
c = LinearDiscriminantAnalysis()
clas=np.array([3,2,1,3,2,1,3,2,1,3,2,1,3,2,1])
df = pd.DataFrame.from_csv("input.csv")
data_matrix = df.as_matrix()
print(data_matrix)
c.fit(data_matrix,clas)
print("Prediction for LDA:")
print(c.predict([[2, 12]]))



![](https://github.com/harshasaranam/Python/blob/master/LAB-3/documentation/2.PNG)


from sklearn import svm
from sklearn import datasets,metrics
from sklearn.model_selection import train_test_split
from sklearn.svm import LinearSVC

cds = datasets.load_breast_cancer()
a = cds.data
b = cds.target
at1,at2,bt1,bt2=train_test_split(a,b,test_size=0.2)


lsvc = svm.SVC(kernel='linear')
b_predic = lsvc.fit(at1,bt1).predict(at2)
print("linear kernel score is:")
print(lsvc.score(a,b))

print("linear kernel accuracy score :")
print(metrics.accuracy_score(bt2,b_predic))

rsvc = svm.SVC(kernel='rbf')
b_predic = rsvc.fit(at1,bt1).predict(at2)
print("Rbf kernel score is:")
print(rsvc.score(a,b))

print("Rbf kernel accuracy score :")
print(metrics.accuracy_score(bt2,b_predic))


![](https://github.com/harshasaranam/Python/blob/master/LAB-3/documentation/3.PNG)




from tokenize import tokenize

import nltk
from nltk.stem import WordNetLemmatizer
from nltk.tokenize import word_tokenize,sent_tokenize,wordpunct_tokenize
from nltk.util import ngrams
from collections import Counter, defaultdict

input="input.txt"
file = open('input.txt', 'r')
i= file.read()
tiles=[]
inp=i.split(" ")
lem = WordNetLemmatizer()
for word in inp:
     tiles.append(lem.lemmatize(word,"n"))  #lemmatization applied here
print(tiles)

data = sent_tokenize(i)
tiles1 = []
for words in data:
    tiles1.append(word_tokenize(words))   #Word tokenization applied here on sentences which were tokenized above.
print("Printing Tokenization")
print(tiles1)

words = nltk.word_tokenize(i)
bigram = ngrams(words,2)
print("Printing bigrams")
print(Counter(bigram))

count = defaultdict(int)
for n in ngrams(words, 2, False):
    count[n]=count[n]+1

print("Frequencies:")
for c, n in sorted(((c, n) for n, c in count.items()), reverse=True):
    print(c, n)

a = 0
b = 0
s = []

for line in i.splitlines():
    for a in range(5):

        if count[a] in line.split() and count[a] in line.split():
            # print("1")
            d = line.split().index(count[a])
            s.append(d)

print(s)


QUESTION-4:

The main metric with the k-nearest classification is Euclidean distance between the points. If the k value is 1, then from the center point, the distance is calculated to one nearest neighbor, it can have only one training set to perform. If the k value grows, the center point looks for the nearest k points and finds the distance for all k points, and it contains more training sets to consider, the accuracy decreases. So, if the k value increases, the accuracy gradually decreases.