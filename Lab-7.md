Jackie Batson <br>
Class ID: 4<br>
Lab 7<br><br>

Linear Regression in Tensor Flow<br><br>

For this lab, I used the Boston housing dataset suggested in the assignment. (Data source [here](https://archive.ics.uci.edu/ml/datasets/Housing))  It includes various data categories, such as crime rate, proportion of industrial area, pollution measures, student-teacher ratio, etc. and uses these variables to predict median house value.  I followed the tutorial [here](https://aqibsaeed.github.io/2016-07-07-TensorflowLR/) that also uses this dataset.  My source code is [here](https://github.com/jbvx8/CS5542-labs/blob/master/Source/Lab7.py).<br><br>

First the Boston dataset is read into separate arrays for features and labels.  The features are then normalized and appended with a bias value of 1.  The features are then reshaped and fed into TensorFlow.  The data are divided into a training and test dataset.  Next, the features matrix is multiplied by the weights matrix for prediction.  The cost is calculated and then a gradient descent optimization to minimize the cost.  The linear regression model is then trained.  The matplot graph of the cost over the number of iterations is shown below:<br><br>

![](https://github.com/jbvx8/CS5542-labs/blob/master/Documentation/Lab7-costPlot.png)<br><br>

The model is then used to predict housing values (in $1000s) based on the test data.  The predicted values can then be compared to the actual measured values in the test data.  A graph of predicted vs. actual is shown below:<br><br>

![](https://github.com/jbvx8/CS5542-labs/blob/master/Documentation/Lab7-predictVsActual.png)<br><br>

The final output also shows the mean squared error for the test data set, which was 28.52.  It wasn't that great at predicting values.<br><br>

![](https://github.com/jbvx8/CS5542-labs/blob/master/Documentation/Lab7-final.png)<br><br>