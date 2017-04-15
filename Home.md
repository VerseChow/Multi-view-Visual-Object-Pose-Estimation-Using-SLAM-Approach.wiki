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
* `scene_#_cam_tf.txt` (the transformation of camera with respect to odom frame)

### Step 3: Do the ground truthing for the dataset you are using to model the object

* Use the instructions [here](https://github.com/VerseChow/Multi-view-Visual-Object-Pose-Estimation-Using-SLAM-Approach/wiki/Ground-truth-generation) to do the ground truthing of the model object.
* If `DATASET_ROOT_PATH` is the folder with above mentioned files, then `DATASET_ROOT_PATH/poses/` is where the corresponding `scene_#_obj_poses.txt` file is expected.

### Step 4: Run the below code to get the hash table of 3D features built out of 2D visual features

* `hash_table = objectModelling(folder_path, hash_table_name)`

### Step 5: To run the pipeline, you need to do following steps
* include vlfeat-0.9.20 into /matlab/ekf/
* include dataset into /matlab/ekf/

1. run readData.m
2. run runsim.m in /matlab/ekf/ 

### To run icp:
* Go to /matlab_ws/icp
* Run demo_standard.m to see the standard ICP algorithm.
* Change parameters based on comments to test different ICPs
