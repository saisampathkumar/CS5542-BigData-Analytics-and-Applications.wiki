# Lab Assignment 2:

### **Name**: Sai Sampath Kumar Raigiri

### **Class Id**: 22

### **Mail Id**: srtwr@mail.umkc.edu

### **Professor**: Yug Yung Lee

### **Course**: Big Data Applications and Analytics

## Team Details:
* Sai Sampath Kumar Raigiri : Class ID 22
* Veeresh Thotigar : Class ID 26

## Assignment Objective:

The objective is to create Image Caption Generator using show and tell model

## Steps:
 - Firstly extracted the feature from the whole dataset
 - Run description generating a model to create the vocabulary
 - Using training set, trained the show and tell the model
 - Again created the new captions for the dataset
 - BLEU scores generated using the train and test tokens
 - K means clustering the captions and finding the nearest cluster.

# Image Caption Generator

## Feature extraction

![](https://github.com/saisampathkumar/CS5542-BigData-Analytics-and-Applications/blob/master/Lab%20Assignment%203/Documentation/extract%20features%20code.PNG)

## Generate Descriptions

![](https://github.com/saisampathkumar/CS5542-BigData-Analytics-and-Applications/blob/master/Lab%20Assignment%203/Documentation/Description_code.PNG)

![](https://github.com/saisampathkumar/CS5542-BigData-Analytics-and-Applications/blob/master/Lab%20Assignment%203/Documentation/Description.PNG)

## Model Training



### Caption generator

![](https://github.com/veereshthotigar/CS5542-big-data-analytics-and-apps-ICP/blob/master/Lab_3/screenshots/caption_generator_2.png)

### Evaluation

![](https://github.com/veereshthotigar/CS5542-big-data-analytics-and-apps-ICP/blob/master/Lab_3/screenshots/evaluation_2.png)

# Data Analytics based on Unsupervised Learning

- Code

![](https://github.com/veereshthotigar/CS5542-big-data-analytics-and-apps-ICP/blob/master/Lab_3/screenshots/kmeans_1.png)

- Output

![](https://github.com/veereshthotigar/CS5542-big-data-analytics-and-apps-ICP/blob/master/Lab_3/screenshots/kmeans_2.png)

![](https://github.com/veereshthotigar/CS5542-big-data-analytics-and-apps-ICP/blob/master/Lab_3/screenshots/kmeans_3.png)

## References:

* Show and Tell Model Tutorial PPT : https://umkc.box.com/s/d64c1wkij58xbw7xsrvvmsc7nr4h68ow
* Show and Tell Model Source Code : https://umkc.box.com/s/6oxwvogjtbr6pvdvbhohon2twp4fv3r6
* SciKit Learn ML-Clustering Algorithms : 
https://scikit-learn.org/stable/modules/clustering.html
* Example of Clustering Usage : 
http://tweettopicexplorer.neoformix.com/#n=NYTimes


