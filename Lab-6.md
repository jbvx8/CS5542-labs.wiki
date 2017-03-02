Jackie Batson<br>
Class ID: 4<br>
Lab 6<br><br>

1. Spark Programming<br><br>

I used a sample video from youtube as input ([https://www.youtube.com/watch?v=XzCcRzEa83Uhttps://www.youtube.com/watch?v=XzCcRzEa83U](https://www.youtube.com/watch?v=XzCcRzEa83U).  I also captured three sample images as registered objects for the program: a monkey, cat, and goose image.  The first step was the Object Detection program ([source code here](https://github.com/jbvx8/CS5542-labs/tree/master/Source/Lab6-ObjectDetection)).  A snapshot of the program running:<br><br>

![](https://github.com/jbvx8/CS5542-labs/blob/master/Documentation/Lab6-ObjectDetectionRunning.jpg)<br><br>

I could tell while it was running that the polygons were not being drawn as well as in the tutorial video.  I don't know if the video was too low res or what.  This generated a feature vector as output for the training dataset:<br><br>

![](https://github.com/jbvx8/CS5542-labs/blob/master/Documentation/Lab6-ObjectDetectionOutput.jpg)<br><br>

Next I took a sample goose image from Google Images.  I ran that as input into the Feature Detection program.  That generated a testing set feature vector:<br><br>

![](https://github.com/jbvx8/CS5542-labs/blob/master/Documentation/Lab6-FeatureExtractionOutput.jpg)<br><br>

I then used these two vectors as input into the test and train datasets for the fuzzy Image Classification program ([source code here](https://github.com/jbvx8/CS5542-labs/tree/master/Source/Lab6-Classification)).  The output was not good for either Decision Tree or Random Forest.  First, the decision tree output:<br><br>

![](https://github.com/jbvx8/CS5542-labs/blob/master/Documentation/Lab6-DToutput.jpg)<br><br>

and the random forest output:<br><br>
![](https://github.com/jbvx8/CS5542-labs/blob/master/Documentation/Lab6-RFoutput.jpg)<br><br>

The output for both had an accuracy of 0% and did not report a confusion matrix.  I'm not sure what went wrong as I thought I followed the same steps as in the tutorial.  Perhaps my video and images were not high enough resolution.<br><br>

2. Android application<br><br>

I created an Android application that ran a test bonsai image through the Clarifai and Spark api ([source code here](https://github.com/jbvx8/CS5542-labs/tree/master/Source/Lab6-Android)).  Here is the launch page (run on Samsung Tab2 with Android 6.0.1):<br><br>

![](https://github.com/jbvx8/CS5542-labs/blob/master/Documentation/Lab6-Android-bonsai-launch.png)<br><br>

After the user presses the Clarifai button, the image is analyzed using the Clarifai api.  The response then prints at the bottom of the screen.  I just printed all of the words returned in the response:<br><br>

![](https://github.com/jbvx8/CS5542-labs/blob/master/Documentation/Lab6-ClarifaiAndroidOutput.png)<br><br>

If the user presses the Spark button, the request is sent to the Simple Http Server running on my local machine that we were given in class.  The image classification program is run and the response is returned and printed at the bottom of the screen:<br><br>

![](https://github.com/jbvx8/CS5542-labs/blob/master/Documentation/Lab6-Android-SparkResults.png)<br><br>

The sample dataset used for the spark api is the same as was used in the tutorial.  The Spark api outputs the class the image belongs to, while the Clarifai api gives a bunch of classes and the weights associated with each.<br><br>

