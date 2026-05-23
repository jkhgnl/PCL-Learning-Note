
在3D点云中特征点以**（x,y,z）** 三维坐标作为主要的区分依据，但是对比不同的点云数据图来说相同坐标的两个点不一定是同一个点，每个点都有相应的边缘，棱角等特征，因此我们需要通过
## 判别特征好坏依据


1. **Rotation/Translation Invariance**:特征向量*vector*和3D变换无关
2. **Sampling Density Invariance**:特征向量*vector*和噪声强度无关
3. **Noise Robustness**:特征向量*vector*和点的采样强度无关
![PCL特征图](https://pcl.readthedocs.io/projects/tutorials/en/master/_images/good_features.jpg)
## PCL中特征的存储
在PCL当中，**pcl::Feature**类专门用来存储点云数据的特征。
### PCL里的操作方法
1. `setInputCloud`可以计算出给出点云数据中每一个点的特征。
2. 