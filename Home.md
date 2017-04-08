Welcome to the Multi-view-Visual-Object-Pose-Estimation-Using-SLAM-Approach wiki!

## Instructions to use the online object modelling code base

### Step 1: Install vl_feat library.

* [Download](http://www.vlfeat.org/download.html) from source and follow instructions for matlab. 
* Don't forget to do the `vl_setup` after the installation.

### Step 2: The dataset to be used for ground truthing should have the following data.

* The data is assumed to be collected using Fetch robot.
* The object being modelled is expected to be resting on a table (which can be filtered).
* `scene_#.png` (the rgb image) of the scene
* `scene_#.pcd` (the point cloud with respect to the camera).
* `scene_#_odom.pcd` (the point cloud with respect to the odom frame).
* `transformation_odom_to_cam.txt` (the transformation of camera with respect to odom frame)

### Step 3: Do the ground truthing for the dataset you are using to model the object

### Step 4: Run the below code to get the hash table of 3D features built out of 2D visual features