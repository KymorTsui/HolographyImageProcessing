详情可看Wiki页面
# HolographyImageProcessing
A complete set of interface-based hologram processing programs, including phase retrieval, holographic reconstruction, and phase unwrapping.

I. Hologram Calculation Interface

Load the reference hologram, i.e., the blank image without the measured object.
Load the hologram of the measured object.
A mask can then be selected. Based on the Fourier transform method, the signal is decomposed into low and high frequency components: the low-frequency components (background and noise) are shifted to the center, while the high-frequency components, which are generally centrosymmetric about the origin, contain the required phase information.
In addition to single processing, batch processing is supported. It is typically applied to holograms continuously acquired under dynamic collection, yielding a series of phase result images. Batch saving is also available.

II. Holographic Reconstruction Function

This interface realizes the most prominent feature of holography—holographic reconstruction. The complete information of the measured object can be obtained from a single exposure, which is the origin of the term “holography”.
This function is mainly implemented based on the angular spectrum method. The reconstructed image obtained by this method is not limited by pixel size, and achieves a balanced speed: although not the fastest, it is the most efficient.
Parameters such as laser wavelength and reconstruction step size can be set. The reconstructed images at different step sizes can be previewed, and the corresponding images can be saved as needed.

III. Phase Map Processing Function

The phase map obtained by calculation is a wrapped phase. Due to the nature of the calculation formula, the results are constrained within the range of −π to π.
Therefore, this interface is mainly designed for phase unwrapping to restore the true phase.
Three main methods are provided: DCT method, Goldstein method, and reliability-ordered method. Among them, the DCT method is the most commonly used, as it provides better performance for processing discontinuity points.
After restoring the wrapped phase to the true phase, 3D display of the result is supported, allowing straightforward observation of the 3D topography of the measured object.



一、全息图计算功能界面
  1：加载参考全息图，即没有被测物时的空白图像；
  
  2：载入被测物的全息图；
  
  3：此时可以选取Mask掩模，逻辑即基于傅里叶变换法，得到高低频，将低频（背景、噪声）移至中心，然后高频一般关于原点中心对称分布，此时的高频中包含我们需要的相位信息；
  
  4：除了可以单次处理以外，还可以批量处理，一般的应用场景即，在动态采集下连续获取的全息图，可以得到一系列的相位结果图。还可以选择批量保存；
  
二、全息再现功能
  1：该界面实现了全息图最突出的特征，即全息再现，即通过一次曝光可以获得被测物的全部信息，这也是“全息”名称的由来；
  
  2：该功能主要基于角谱法实现全息再现的功能，角谱法得到的再现图像，即不受限于像素尺寸的大小，并且速度也取了折中，虽然不是最快的，但是最有效率的；
  
  3：可以设置激光波长、再现步长等参数，还可以预览不同步长下的再现图像，并可以选择保存相应再现图像；
  
三、相位图处理功能

  1：求解得出的相位图是包裹相位，是因为由于求解公式的缘故，导致结果都会被包裹在-π到π之间；
  
  2：所以本界面主要是为了实现相位图的解包裹操作，还原真实相位；
  
  3：主要有三种方式，DCT法、GOLDSTEIN法、可靠度排序法，其中最常用的就是DCT法，该法可以针对跳变点有更好的处理效果；
  
  4：将包裹相位还原成真实相位后，还可以对该结果进行3D显示，可以简单看出被测物体的三维形貌信息。
  
