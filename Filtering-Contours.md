Lots of vision programmers have problems with either noise or detecting the wrong object on accident, both of these can be fixed with contour filtering. Filtering allows us to create very specific rules and only let the shapes we want to pass through. This is especially helpful when there are other green objects that you don't want to detect. 

For example, several years ago at a competition in Virginia, there was a giant Virginia Lottery sign that some teams locked onto instead of the goals.

![valotto](http://bloximages.chicago2.vip.townnews.com/insidenova.com/content/tncms/assets/v3/editorial/a/ad/aad3c034-73bb-11e3-9c2a-001a4bcf887a/52c57a3f382b1.image.jpg)

A very easy way to figure out what the best contour filtering values you want is to use [GRIP](https://github.com/WPIRoboticsProjects/GRIP), which is a wonderful and easy way to rapidly test vision pipelines before implementing it into your own code. For example, we can quickly find the best filtering parameters and see the result live. 

![GRIP](http://i.imgur.com/sqnp5lr.png)

**NOTE:** Realize the image above has a _**huge**_ Hue range and normally it would be much tighter and almost all of that noise wouldn't be there, this is to demonstrate the power of contour filtering.