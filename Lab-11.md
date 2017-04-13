Jackie Batson <br>
Class ID: 4<br>
Lab 11<br><br>

TensorFlow Image Captioning<br>
[Source code here.](https://github.com/jbvx8/CS5542-labs/tree/master/Source/Lab11) Some files had to be deleted due to size restrictions on github.<br><br>

I used two images, one of J.C. Nichols fountain (like our project) and one of a baseball player swinging.  The output is as follows:<br><br>

![](https://github.com/jbvx8/CS5542-labs/blob/master/Documentation/Lab11-tf-output.png)<br><br>

The output for the baseball player was accurate and nearly identical for the first two captions, but the last two captions were way off.  The third was closer because it was about baseball at least, but the fourth was not close at all.  For the fountain, I think the model recognized the statues in the fountain as people instead of statues.  In this case, the last caption, "a group of people are standing in the middle of a large fountain", is the most accurate.