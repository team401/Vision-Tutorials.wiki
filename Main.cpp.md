[Main.cpp](src/main.cpp) is the core vision file used in FRC Team 401's Vision code.

Setup: Lines 18-80

These lines set up the basic variables and configuration for the code which can be configured for each team's needs.
 
Set custom values on the following lines:

Debug: 15

```cpp
 //Enable to see debug windows and print statements
 bool debug = true;
 ```

Current Camera: 26
```cpp
// Type $(ls /dev/video*) into a terminal to find out what number should be inside cap()
cv::VideoCapture cap(1);
```

HSV ranges: 42 - 44
```cpp
// Place the lower bound in [0] and the upper in [1]
int H[2] = {58, 62};
int S[2] = {253, 255};
int V[2] = {120, 185};
```
    
Focal Length: 52
```cpp
// You can find this value by running flCalculator
double focalLength = 524.9;
```
    
Image Width, Height, and Camera FOV: 55 - 57
```cpp
// Our camera has a view of 640x480 pixels and a FOV of 75 degrees
int imageWidth = 640,
    imageHeight = 480;
double cameraFOV = 75.0, 
```
    
Contour Filtering: 69 - 79
```cpp
// Parameters can be found using GRIP
double minArea = 57,
   minPerimeter = 50,
   minWidth = 25,
   maxWidth = 1000,
   minHeight = 4,
   maxHeight = 1000,
   solidity[] = {62, 100},
   maxVertices = 1000000,
   minVertices = 4,
   minRatio = 1.0,
   maxRatio = 6.0;
```
           
>For GRIP use the following pipeline
>-- Camera > HSV Filter > Find Contours > Filter Contours