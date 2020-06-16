# Video Quality Estimation Task

Our investigations so far have focused on a subset of the GISET dataset and using a normal 2D CNN based network architecture called NIMA. Because the task of our project is video quality estimation we might want to consider approaches specifically for dealing with video data, that is, models that model the temporal dependencies between frames of a single sequence.

3D Convolutional layers have been shown to be suitable for spatiotemporal feature learning (see 2).

## Literature Review

### C3DVQA
[C3DVQA](https://arxiv.org/pdf/1910.13646.pdf)

  - Traditionally VQA is done by temporally aggregating frame scores.
  - Video quality has different characteristics from static image quality due to the existence of temporal masking effects. The temporal masking effect is related to the capability of the human visual system to detect stimuli with spatially or temporally complex behaviours. Also, motion distortions have an impact on the perceived quality.

  - Present C3DVQA, which uses 3D convolution kernels for full-reference VQA task.
  - Model Architecture: 2D convolutional layers to extract spatial features and 3D convolutional flayers to learn spatiotemporal features. 
  - Empiric findings that the 3D convolution layers are capable to capture temporal masking effects of videos. 

  - The model has three stages:
    - 2D convolutional layers to learn spatial features with inputs being Residual frames and Distorted frames
    - 3D convolutional layers to learn spatiotemporal features
    - Global average spatiotemporal average pooling layer
    - Fully connected regression layers

  - Experiments performed on two datasets:
    - LIVE: 10 reference videos and 150 distorted videos with four types of distortions:
      - wireless distortions
      - IP distortions
      - MJPEG-2 distortions
      - H264 distortions
    - CSIQ: 
      - 12 reference videos and 216 distorted videos generated from 6 distortion types:
        - H264/AVC compression
        - H264 video with packet loss rate
        - MJPEG compression
        - Wavelet compression
        - White noise 
        - HEVC compression


### References

1. In [Large-scale Video Classification with Convolutional Neural Networks](https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/42455.pdf) (2014) an empirical evaluation of CNNs on large scale video classification is performed using a dataset of YouTube videos with 487 classes. The authors study multiple approaches for extending the connectivity of a CNN in time domain to take advantage of local spatio-temporal information.
2. [Learning Spatiotemporal Features with 3D Convolutional Networks](https://www.cv-foundation.org/openaccess/content_iccv_2015/papers/Tran_Learning_Spatiotemporal_Features_ICCV_2015_paper.pdf)
3. [Deep Neural Networks for No-Reference Video Quality Assessment](https://ieeexplore.ieee.org/document/8803395) 