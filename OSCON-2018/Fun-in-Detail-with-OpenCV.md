# Fun in Detail with OpenCV

https://github.com/xperience-ai/oreilly_opencv_workshop2018

Gary Bradsky (arraiy.com), Anna Petovicheva (Xperience.ai), Satya Mallick (LearnOpenCV.com)

Open Source Vision Foundation OSVF.org

- OpenDV.org - Open Source Comupter Vision
- Open3D.org - 3D point cloud library (lidar, etc)
- CARLA.org - Autonmous driving simulator
- SVDLG - Silicon Valley Deep Learning Group

He's going to start a new conference CV DevCon. 

Open CV 4 is coming

Halide - http://halide-lang.org/
Halide is a new programming language designed to make it easier to write high-performance image processing code on modern machines.

OpenCV has bindings in almost every language. 

Seems like C++ and Python are the first class clients though. 

The Java binding is a native C++ binding. 

OpenCV JS is transpiled from C++.  

## Running the examples

I had a problem running the python example in the repo because i have both python 2.7 and 3.x installed. I installed opencv-python and it seems to have installed it into 2.7, but apparantly my `python` command it linked to the v3 python so every time I tried to run an example file, it would tell me `cv` wasn't defined. 

## Examples

### Aligning images to a template

Basically, it looks for defined `edges` (or keypoints) in an image and then tries to match those edges in both images. 

You can use the CV stitcher to create a panorama in 2 lines of code. 

### Object Tracking

There are multiple trackers implemented in OpenCV. 

It's pretty cool that you can track objects in real time video. Most the trackers just need an inital frame and a bounding box around the object to track. Then it can track the object through the scene. 

### Object Detection

You can load models from other things like TensorFlow into CV.  

Could use this to detect all the things in a scene, cars, people, etc  It will tell you where and what they are. 

### Other places

OpenCV is used in most image processing algorithims, in embedded hardware, etc. It's used all other the place. 






