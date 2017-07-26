# Task

Input of the project is one text file. Use the simple approach below to summarize a text file:
**1.Read the file**
**2.Remove all the words like “a the ! ? ...” Which does not have meaning using stopwords in NLTK**
**3.Using Lemmatization, apply lemmatization on the remaining words**
**4.Using POS, remove all the verbs**
**5.Calculate the word frequency of the remining words**
**6.Choose top five words that has been repeated most**
**7.Go through the original text that you had in the file**
**8.Find all the sentences with those most repeated words**
**9.Extract those sentences and concatenate**
**10.Enjoy the summarization**

_Screenshots:-_

![](https://github.com/mandar301190/Python-Programming/blob/master/Lab%20assignment%207/Documentation/1.png)
* This code shows implementation of **Text Analysis** using `Natural Language Toolkit` which is used to provide different operations on text such as removing words, verbs, adverbs, nouns, lemmatization, stemming, concatenation, name entity recognization etc. 
* As an input i have taken .txt file and all processes has been done on that text file instead of processing on few sentences.
![](https://github.com/mandar301190/Python-Programming/blob/master/Lab%20assignment%207/Documentation/2.png)
* Above result shows implementation of removing unwanted repeated words which does not have any meaning in sentence. This can be done by using **stopwords** module which will find most repeated words in given text file and print those words in output.
![](https://github.com/mandar301190/Python-Programming/blob/master/Lab%20assignment%207/Documentation/3.png)
* Next task is to remove all verbs from text file such as run, go, draw, eat etc. which defines meaning for that sentence. Without verbs, any sentence cannot complete meaning. To do the same we are using **Part of Speech** key word. This is a command used to remove those words such as verbs, noun, pronoun, adverb, adjective etc. Part of speech is a process of making a text(corpus) as corresponding to particular part of speech.
![](https://github.com/mandar301190/Python-Programming/blob/master/Lab%20assignment%207/Documentation/4.png)
* Next task is to apply lemmatization on remaining words in text file. Lemmatization is the process of returning base or root word from given phrase. It returns the root of particular word by finding its dictionary meaning, by doing vocabulary use and morphological analysis of words. Hence it is more time consuming process than stemming. Stemming and Lemmatization both are similar, difference is that stemming returns base word of single word without knowing its meaning.
![](https://github.com/mandar301190/Python-Programming/blob/master/Lab%20assignment%207/Documentation/5.png)
* This is the result of Lemmatization.
![](https://github.com/mandar301190/Python-Programming/blob/master/Lab%20assignment%207/Documentation/6.png)
* Above result shows counting word frequency of words from given text file and generates most repeated words with their frequency in text file.
![](https://github.com/mandar301190/Python-Programming/blob/master/Lab%20assignment%207/Documentation/7.png)
* Here we have printed top 5 most repeated words with their frequency.
![](https://github.com/mandar301190/Python-Programming/blob/master/Lab%20assignment%207/Documentation/8.png)
* Next task is to print those sentences which contains those top 5 most repeated words. Fig shows one word for example as `and` which is one of the most repeated word in text file.
![](https://github.com/mandar301190/Python-Programming/blob/master/Lab%20assignment%207/Documentation/9.png)

![](https://github.com/mandar301190/Python-Programming/blob/master/Lab%20assignment%207/Documentation/10.png)

![](https://github.com/mandar301190/Python-Programming/blob/master/Lab%20assignment%207/Documentation/11.png)
* This above result shows frequency of each word present in text file. Process of lemmatization takes time as it search for root word of every word in file and does vocabulary analysis of each one. Hence for large text file, most of the time stemming process is always preferable. 