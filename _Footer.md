PR2のkinectは
RGB: /kinect_head/rgb/image_rect_color
depth: /kinect_head/depth_registered/image_rect_raw
から
点群： /kinect_head/depth_registered/points
を作っています。
なので、上のRGBとdepth画像（＋camera_info)を自分のラップトップに持ってくると良いのですが、
さらに上の２つのトピックを圧縮したものも以下のようにパブリッシュされています。
RGB:  /kinect_head/rgb/image_rect_color/compressed
depth: /kinect_head_remote/depth_registered/image_rect_raw/compressedDepth
これをラップトップに持ってきて、rawトピックに復号してから点群に直すと、すぐできる中では一番通信コストは小さくなるということになります。
launchファイルにするなら、以下のようなものを作って（relay_kinect.launchとする）、
laptopで実行すると、

$ rossetmaster pr1012
$ rossetip
$ roslaunch relay_kinect.launch

RGB: /kinect_head_remote/rgb/image_rect_color
depth: /kinect_head_remote/depth_registered/image_rect_raw
点群： /kinect_head_remote/depth_registered/points
にlaptopで復号された速いトピックが出るようになると思います。

```xml
<launch>

  <arg name="camera" default="kinect_head_remote"/>
  <arg name="manager" default="$(arg camera)/$(arg camera)_nodelet_manager" />
  
  <include file="$(find openni_launch)/launch/openni.launch">
    <arg name="camera" value="$(arg camera)" />
    <arg name="rgb_frame_id" value="/head_mount_kinect_rgb_optical_frame" />
    <arg name="depth_frame_id" value="/head_mount_kinect_rgb_optical_frame" />
    <arg name="publish_tf" value="false" />
    <arg name="load_driver" value="false" />
    <arg name="depth_registration" value="true" />
  </include>

  <node name="relay_rgb_info" pkg="nodelet" type="nodelet"
        args="load jsk_topic_tools/Relay $(arg manager)">
    <remap from="~input" to="kinect_head/rgb/camera_info" />
    <remap from="~output" to="$(arg camera)/rgb/camera_info" />
  </node>

  <node name="relay_depth_info" pkg="nodelet" type="nodelet"
        args="load jsk_topic_tools/Relay $(arg manager)">
    <remap from="~input" to="kinect_head/depth_registered/camera_info" />
    <remap from="~output" to="$(arg camera)/depth_registered/camera_info" />
  </node>

  <node name="relay_depth_image" pkg="nodelet" type="nodelet"
        args="load jsk_topic_tools/Relay $(arg manager)">
    <remap from="~input" to="$(arg camera)/depth_registered/hw_registered/image_rect" />
    <remap from="~output" to="$(arg camera)/depth_registered/image_rect" />
  </node>

  <node name="rgb_decompress" pkg="image_transport" type="republish"
        args="compressed raw">
    <remap from="in" to="kinect_head/rgb/image_color" />
    <remap from="out" to="$(arg camera)/rgb/image_color" />
  </node>

  <node name="depth_decompress" pkg="image_transport" type="republish"
        args="compressedDepth raw">
    <remap from="in" to="kinect_head/depth_registered/image_raw"/>
    <remap from="out" to="$(arg camera)/depth_registered/image_raw" />
  </node>
</launch>
```
