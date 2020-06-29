[kitchen_recognition#how-to-run-vegs-sample-with-coral](https://github.com/Kanazawanaoaki/cook_eyes/tree/master/kitchen_recognition#how-to-run-vegs-sample-with-coral)を試した．

## how to run
```
$ roslaunch grasp_recognition env_bag.launch 
$ roslaunch grasp_recognition depth2pcl.launch 
$ roslaunch coral_usb edgetpu_vegs_detector.launch INPUT_IMAGE:=/camera/rgb/image_raw
$ cd ~/coral_ws/src/coral_usb_ros/data/kanazawa
$ rosbag play vegs_test.bag -l
$  rosrun image_view image_view image:=/edgetpu_object_detector/output/image
```
![Screenshot from 2020-06-28 23-46-54](https://user-images.githubusercontent.com/42209144/85951004-2f214380-b99b-11ea-8a39-68e6c9006c14.png)
```
$ rosbag info vegs_test.bag 
path:        vegs_test.bag
version:     2.0
duration:    6.8s
start:       Jun 07 2020 00:03:01.22 (1591455781.22)
end:         Jun 07 2020 00:03:08.02 (1591455788.02)
size:        574.7 MB
messages:    1003
compression: none [589/589 chunks]
types:       rosgraph_msgs/Log      [acffd30cd6b6de30f120938c17c593fb]
             sensor_msgs/CameraInfo [c9a58c1b0b154e0e6da7578cb991d214]
             sensor_msgs/Image      [060021388200f6f0f447d0fcd9c64743]
             tf2_msgs/TFMessage     [94810edda583a504dfda3829e70d7eec]
topics:      /camera/depth_registered/camera_info                197 msgs    : sensor_msgs/CameraInfo
             /camera/depth_registered/sw_registered/image_rect   196 msgs    : sensor_msgs/Image     
             /camera/rgb/camera_info                             196 msgs    : sensor_msgs/CameraInfo
             /camera/rgb/image_raw                               196 msgs    : sensor_msgs/Image     
             /camera/rgb/image_rect_color                        196 msgs    : sensor_msgs/Image     
             /rosout                                              18 msgs    : rosgraph_msgs/Log      (15 connections)
             /tf_static      
```