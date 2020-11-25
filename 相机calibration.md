在[[3D旋转]]中我给出了平滑相机旋转的公式，手机的陀螺仪提供了相机旋转信息R(t)，但我们还需要相机intrinsic matrix，
<p align="center">
  <img src="https://latex.codecogs.com/gif.latex?K=\left[&space;\begin{matrix}&space;f&&space;0&w/2\\&space;0&f&&space;h/2\\&space;0&0&1&space;\end{matrix}&space;\right&space;]"/>
</p>
也就是说我们需要焦距f。此外，视频的时间戳和陀螺仪的时间戳并不完全同步，存在时间差 <img src="https://latex.codecogs.com/gif.latex?\inline&space;t_d"/>，也就是说相机时间戳t时刻对应的旋转矩阵不是<img src="https://latex.codecogs.com/gif.latex?R(t)"/>而是 <img src="https://latex.codecogs.com/gif.latex?\inline&space;R(t+t_d)"/>。同时，考虑到卷帘快门的影响，我们还需要计算卷帘快门的时长<img src="https://latex.codecogs.com/gif.latex?t_s"/>。所以，我们需要通过相机calibration，估计焦距<img src="https://latex.codecogs.com/gif.latex?f"/>，延迟<img src="https://latex.codecogs.com/gif.latex?t_d"/>和卷帘快门时长<img src="https://latex.codecogs.com/gif.latex?t_s"/>。

为了估计这些参数，我们首先提取相邻两帧的特征并进行匹配，对第i帧和第j帧对应的特征点<img src="https://latex.codecogs.com/gif.latex?(x_i,x_j)"/>，我们有：
<p align="center">
  <img src="https://render.githubusercontent.com/render/math?math=x_j = KR(t(j,y_j))R^T(t(i,y_i))K^{-1}x_j"/>
</p>
我们可以通过最小化如下损失函数，来估计这些参数：
<p align="center">
  <img src="https://render.githubusercontent.com/render/math?math=J=\sum_{i,j}\|x_j-KR(t(j,y_j))R^T(t(i,y_i))K^{-1}x_j\|"/>
</p>
<img src="https://latex.codecogs.com/gif.latex?(x_i,x_j)"/>是相邻帧的对应特征点。经过calibration，我们可以把图像数据和陀螺仪数据同步对应。
<p align="center">
  <img src="https://render.githubusercontent.com/render/math?math=J=\sum_{i,j}\|x_j-KR(t(j,y_j))R^T(t(i,y_i))K^{-1}x_j\|"/>
</p>
<p float="center">
  <img src="https://github.com/ssrrjj/5D-video-stabilization/blob/main/cc2.png" />
  <img src="https://github.com/ssrrjj/5D-video-stabilization/blob/main/cc1.png" /> 
</p>
上面的两张图展示了calibration前后的效果。红线展示了特征点y方向的位置，蓝线展示了根据旋转矩阵计算的y方向移动。可以看到，作图中由于焦距比实际焦距小，并且没有考虑延迟，视频数据和陀螺仪数据无法对齐，经过calibration，我们可以成功同步这两个数据。

注意到这里我们假设相机只有旋转，没有平移，所以在实际应用中，我们需要先用手机拍摄一段10秒钟左右的视频，拍摄时转动手机，尽量减少平移。