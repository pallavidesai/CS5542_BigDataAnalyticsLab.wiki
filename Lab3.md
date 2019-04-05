# CS5542 Big Data Analytics and App
# Lab Assignment #3

### Submitted By : Pallavi Desai

### Student ID : 5

***


## Introduction 

* This document contains explanation about lab 3 implementation 
* We have built show and tell model for our data set 
* We are also doing unsupervised learning on our dataset as part of our lab. 

## Objective 

### Image Caption Generator
* To create our own Show and Tell Model using dataset
* To generate captions for own dataset using the Show and Tell model
* Report accuracy in BLEU, CIDER, METEOR and ROGUE measures
### Data Analytics based on Unsupervised Learning
* Perform analytics on our own dataset using a Machine Learning and Deep Learning based Unsupervised Learning

## Approach 

* First step to our building show and tell model begins with feeding the images into VGG model to extract the image features.
* In this the last layer has been removed 
* Extracted features are stored in Features.pkl

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/extractFeatures.JPG)

* Extracting features from set of all images 

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/extractFeatures1.JPG)

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/extractFeaturesOutput.JPG)

## Preprocessing

* We are getting our data from SBU dataset 
* Clean this data set by making it all lower case and remove punctuations

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/preprocess.JPG) 

* We will then save the image ID along with description in a text file 

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/save.JPG)

## Training 

* Output of features.pkl file and contents of description.txt is fed to the model

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/loadClean.JPG)

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/11.JPG)

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/22.JPG)

## Model

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/77.JPG)

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/33.JPG)

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/44.JPG)

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/55.JPG)

## Generation of caption

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/66.JPG)

## Output of model 

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/1.JPG)

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/2.JPG)

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/3.JPG)

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/4.JPG)

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/5.JPG)

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/6.JPG)

## Caption generated and BLEU score 

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/7.JPG)

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/8.JPG)
 
## Data Analytics based on Unsupervised Learning 

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/9.JPG)

## Output 

* We are doing classification using k-means clustering 
* Caption data is fed is fed as input 
* Number of clusters is equal to 5
* K-means clustering does classification and assign each caption to it's appropriate categories. 

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/10.JPG)




