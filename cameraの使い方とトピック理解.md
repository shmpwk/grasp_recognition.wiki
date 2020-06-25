## カメラの使い方の流れ

カメラから情報を取り込むために立ち上げとく
```
$ roslaunch openni2_launch openni2.launch
```
既にrosbagを撮ってあるとして，
```
$ roscore
$ rosbag play FILE.bag -l
```
カラー画像を表示
```
$ rosrun image_view image_view image:=/camera/rgb/image_raw
```
デプス画像を表示
```
$ rosrun image_view image_view image:=/camera/depth/image_raw
```

rvizをたちあげる
```
$
```
rvizの設定は
PontCloud2を選択，styleをpointsに設定
/camera/depth_registered/pointsを選択


## topic 理解
### カラー画像
/camera/rgb/image_raw

### デプス画像
/camera/depth/image_raw

### rect系
元の画像から修正された画像
トピック中にrectという単語が含まれる．rectified.

### registered系
/camera/depth_registered/decompress/points

RGB画像とDepth画像の座標系を揃える
1. Depth 画像を Rectify (歪み補正)
2. RGB 画像を Rectify (歪み補正)
3. Depth 画像を3次元空間にマッピング (deprojection)
4. 3次元空間上の点を RGB カメラの座標系にマッピング (projection)
このステップを経ることで、Depth と RGB の各画素で1対1の対応関係が取る．最終的に得られる Depth 画像の座標系・解像度は、入力の座標系・解像度に関わらず、RGB 画像と同じものになる．



## 参考
- カメラから点群処理をどう扱うかがよくわかる
[Kinect等の色距離センサを用いた点群処理と3D物体認識](https://staff.aist.go.jp/kanezaki.asako/pdf/SSII2016_AsakoKanezaki_tutorial.pdf)

- Depthのregistrationがよくわかった
[ROSのカメラ画像処理に関するメモ](https://qiita.com/ledmonster/items/0278fbdfe90755b94d32)