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
