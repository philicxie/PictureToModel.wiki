# PictureToModel
Welcome to the PictureToModel wiki!  
PictureToModel is a system use depth camera to construct items' 3D models
## Introduction
......
## Overview
......
## Algorithm
......
## Reference
**Datasets**:
http://vision.in.tum.de/data/datasets/rgbd-dataset/download

**Feature Matching**:  
SURF:  
http://opencv-python-tutroals.readthedocs.org/en/latest/py_tutorials/py_feature2d/py_surf_intro/py_surf_intro.html  

**Outlier rejection**:  
RANSAC:  
https://en.wikipedia.org/wiki/RANSAC  

**3D Registration**:  
Absolute orientation algorithm:（从Feature matching得到对应关系，算出两个深度图的转换关系，进行粗略拼接）  
[Horn, Berthold KP. "Closed-form solution of absolute orientation using unit quaternions." JOSA A 4.4 (1987): 629-642](http://people.csail.mit.edu/bkph/papers/Absolute_Orientation.pdf).  

Iterative Closet Point algorithm: （对应关系未知，用于进一步优化拼接）：  
https://en.wikipedia.org/wiki/Iterative_closest_point  

**RGBD-Mapping**: ( 整个流程）  
Henry, Peter, et al. "RGB-D mapping: Using depth cameras for dense 3D modeling of indoor environments." In the 12th   International Symposium on Experimental Robotics (ISER. 2010.）  



