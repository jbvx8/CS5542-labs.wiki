Jackie Batson <br>
Class ID: 4 <br>
Lab 4 <br>

This lab is for image classification, including training and testing a dataset, using the Decision Tree algorithm.  I used several categories of images: airplane, car, cat, horse, person, and train (image source: [http://www.di.ens.fr/willow/events/cvml2011/materials/practical-classification/](http://www.di.ens.fr/willow/events/cvml2011/materials/practical-classification/)<br><br>

My resulting confusion matrix and accuracy:<br>
![](https://github.com/jbvx8/CS5542-labs/blob/master/Documentation/Lab4-ImageClassificationOutput.jpg)<br><br>

My accuracy ended up being only about 36%, which isn't great, although the tutorial was only 14%.  I think many, many more images are needed for this to become more accurate, but I didn't have a lot of space.  The purpose of the image classification problem is to train an algorithm with representative labeled images.  Then unlabeled images should be identifiable by the correct label.  This program generates the Kmeans clusters, feature vectors, and histograms for the images and also tests the algorithm for accuracy and provides a resulting confusion matrix.