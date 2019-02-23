
# Big Data Analytics and Applications Lab 1

**Submitted On 02/22/2019**

**Submitted by:**

**Name : Pallavi Desai**

**Class ID : 5**

## Contents of this document

1.	Introduction
2.	Objective
3.	Approaches
5.	Input/Output Screenshot
6.	Conclusion
7.	References

## Introduction

* This document is a part of Lab Assignment #1 submitted by Pallavi Desai(Class Id 5), graduate student at University of Missouri Kansas City. 
* The lab assignment carried out under Python and BigData Analytics and Application course(CS5542) taught by Dr. Yungyug Lee along with Mayanka, Rohit and Shravanthi.
* This document contains documentation of creation of dataset(Traffic caption and images) for our project using SBU dataset and performimg SIFT on traffic image.

## Objective

* To filter SBU datset using traffic keyword and create our own dataset for our project.
* To perform basic NLP (Tokenization, Lemmatization) on top of image captions
* To performing image Statistics based on each word after the processing
* To perform SIFT Feature Extraction on traffic image 

## Approach 

### Data set used : SBU Dataset

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/Lab1/docs/dataset.JPG)

* SBU data set caption text file is read using .read(). 
* Each line of the file is a single caption. 
* We will split each lines, perform tokenization and lemmatization and filter captions 

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/Lab1/docs/openfile_sbu.PNG)

* Stop words are downloaded from nltk. Now stop_words will contain all stop words of English 

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/Lab1/docs/stopword1.PNG)

* All the Punctuation - ? : ! . , ; are initialized , in next steps these are removed from captions when filtering   

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/Lab1/docs/punct1.PNG)

* Each line in the file is Tokenized using word_tokenize() and the line is broken into tokens and stored in lists.

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/Lab1/docs/Tokenisation.PNG)

* Punctuaion and stop words are removed from tokenized list. 

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/Lab1/docs/stopword2.PNG) 

* Each tokenized word is passed to lemmatizer.lemmatize() function, where each word is lemmatized.
* Each lemmatized word is filtered by using traffic keywords.
* I have filtered it for 5 keywords they are Signal, Sign, Stop, Parking, exit
* The caption which contains these keywords are written to the new output file 
* Corresponding image url is written to other text file.

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/Lab1/docs/lemmit.PNG)

* Number of captions captured for each keywords are counted and passed to pie chart and bar chart and plotted using matplot library.

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/Lab1/docs/matplotlib.PNG)

## Input and Output Screenshots

### Output 

Filtered caption dataset 

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/Lab1/docs/output1.PNG)

Filtered Image dataset

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/Lab1/docs/output2.PNG)

### Statistics 

### Image Statistics based on each word(Signal, Sign, Stop, Parking, exit) after the processing.

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/Lab1/docs/piechart.PNG)

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/Lab1/docs/Statistics1.PNG)

### Number of captions filter out of total dataset 

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/Lab1/docs/Statistics1.PNG)

## SIFT - Scale Invariant Feature Transform

* SIFT solves the complexity of matching features with  changing scale and rotation.
* It is used widely for recognizing  objects from large image databases
* Since we want to detect a object using database in our project, we will perform SIFT 

## Code of SIFT

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/Lab1/docs/SIFTCode1.PNG)

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/Lab1/docs/SIFTCode2.PNG)

## SIFT Output

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/Lab1/docs/sift1.PNG)

### Finding the characteristic scale of the blob

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/Lab1/docs/sift2.PNG)

### Key point matching

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/Lab1/docs/sift3.PNG)

### Threshold on value at DOG peak and on ratio of principal curvatures

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/Lab1/docs/sift4.PNG)

## Conclusion

* We prepared own own dataset for project by filtering SBU dataset 
* We used basic NLP (Tokenization, Lemmatization) on top of image captions to achieve that 
* We successfully performed SIFT Feature Extraction

## References 

* https://matplotlib.org/gallery/pie_and_polar_charts/pie_features.html#sphx-glr-gallery-pie-and-polar-charts-pie-features-py

* https://www.datacamp.com/community/tutorials/stemming-lemmatization-python




 

