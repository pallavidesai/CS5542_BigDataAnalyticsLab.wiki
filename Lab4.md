# Big Data Analytics Lab 4

### Submitted By: Pallavi Desai 
### Class ID: 5


## Objective 

* To perform image segmentation on training images 
* After performing image segmentation these images are passed to show and tell model.
* To Caption is generated using show and tell model 
* To calculate accuracy using BLEU score 

## Introduction 

* We need to do image localization when there are many objects in one image. We need to identify the location of a single object in the given image using image localization.
* To do this we need to use the concept of object detection
* Before doing object detection we need to image segmentation for the purpose to achieve
* This lab work includes work that does image segmentation using clustering concept. 

## What is image segmentation

* Image are divided into various parts called segments.
* By dividing the image into segments, we can make use of the important segments for processing the image.
* Grouping together the pixels that have similar attributes using image segmentation is being done here. 
* Image segmentation creates a pixel-wise mask for each object in the image. 
* This technique gives us a far more granular understanding of the object in the image.

## Comparison 

### Case 1 : Results of show and tell model before doing image segmentation 

## BLEU Score before segmentation of training data : 0.1776

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/Lab4/documents/2.JPG)
 
### Case 2 : Results of show and tell model before doing image segmentation 

## BLEU Score after segmentation of training data : 0.887

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/Lab4/documents/3.JPG)

## Approach 

* k-means can segment the objects in the image and give impressive results.
* This code snippet shows number of clusters it takes and how it divides into clusters of pixel.

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/Lab4/documents/1.JPG)

* For example this image is fed to the model 

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/Lab4/documents/4.JPG)

* Segmented output using clustering (output of the model)

![](https://github.com/pallavidesai/CS5542_BigDataAnalyticsLab/blob/master/Lab4/documents/5.JPG)

* These images are then fed to show and tell model.


## Conclusion 

* Image segmentation of training images increased accuracy of our model


## References 

* https://www.analyticsvidhya.com/blog/2019/04/introduction-image-segmentation-techniques-python/