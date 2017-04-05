Welcome to the Multi-view-Visual-Object-Pose-Estimation-Using-SLAM-Approach wiki!

# Ground truth generation 
Instructions are given below. Please watch the video below to know how this process looks like before doing anything.

* [Ideal example video](https://youtu.be/L6mZwxs3DQU)

* [Instructions general](https://www.dropbox.com/s/cuepwwgwh9im66a/Instructionstodothegroundtruthing.pdf?dl=0)

* [General video for help](https://youtu.be/ZS6g97NT0rQ)

## Step 1:
* Download blender

* Use mouse scroller to zoom in and out.

* Click on the mouse scroller and move the mouse to pan the camera of the UI.

* With “SHIFT” key pressed you can pan across space.

## Step 2:
* Load the *.obj file of the scene you are annotating.

* Select the object using right click.

* Press "n" to get pose and orientation on the object.

## Step 3:
* Load the tp_link.obj file of the object.

* Select the object using right click.


## Step 4: 
* Now press "g" and move the object in the 3D space. Press "Esc" to place it there.

* Press "r" to start rotating the object.

* Press "Ctrl+Alt+q" to get a 4 window view to position easily (Optional)

## Step 5:
* To write the object poses from the blender into a file (scale=1 in this case). `write_scene_state.py` is provided in the blender_ws folder. Use the below command in the command window. 

`blender file.blend -b -P ./write_scene_state.py -- scene_#_#_obj_pose.txt <scale>`