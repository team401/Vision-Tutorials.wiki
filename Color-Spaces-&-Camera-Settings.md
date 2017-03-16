You may have seen the term HSV appear in my code, this is a type of colorspace. The most common color space is RGB, or Red, Green, Blue. In OpenCV we swap the red and green and it is referred to as BGR. This is a very convient way to display color as those are the three colors of pixels in our screens. The color space can be represented by something like this.

![bgr](https://www.sessions.edu/wp-content/themes/divi-child/color-calculator/wheel-5-ryb.png)

HSV is just another way to get the same information, however it is easier to pick out the shade of your LED ring color out. HSV stands for Hue, Saturation, and Value, and the color space is more of a 3D space that looks like this.

![hsv](https://i.stack.imgur.com/mkq1P.png)

---------
LED Ring Color Choice
========
The most common color of LED Ring is generally a bright green. There are two main reasons for this choice.

1) The other two main colors, Red and Blue, are heavily used throughout gamepieces and bumpers which would throw off your vision calculations.

2) Cameras are meant to mimic the human eye, and there is a unique feature about our eyes that most people don't know. We actually have twice as many green receptors in our eyes compared to the red and blue. The current most common type of camera uses a Bayern filter, which has the same distribution of receptors in the camera. This feature in both cameras and humans allow us to distinguish more shades of green than any other color. This can be seen in the model below.

![bayern](http://www.sorinzweddingphotography.com/wp-content/uploads/2014/09/sensor-pixels.png)

Due to this, you can tune your HSV values to pick out a very specific shade of green more easily than you could do with say blue or red.