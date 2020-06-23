The aim of this project is to investigate Deep Learning approaches for estimation of image quality in transcribed video transmissions from video games. Video games use 2D or 3D graphics engines to draw a scene using a graphics processing unit. In the case of cloud gaming, these images are rendered on a remote server and transmitted to the client by compressing them as a video stream. Compression of video can have artefacts such as blockiness (due to low bitrate), or blurriness (due to low resolution). Given an appropriate dataset of images from real-world video transmissions alongside an objective quality score, can we accurately judge the quality of the pictures using a neural network?

<img src="https://latex.codecogs.com/gif.latex?W_{(i,&space;j)}=P&space;P&space;S&space;N&space;R_{(i,&space;j)}&space;/&space;P&space;S&space;N&space;R_{j}" title="W_{(i, j)}=P P S N R_{(i, j)} / P S N R_{j}" />

## Page Index
  - [[Progress Report]]: General notes about the progress.
  - [[Literature Review]]: Summaries of relevant papers.
  - [[Using Video Datasets with 3D Convolutions]]: Preliminary investigations on how to potentially use videos for evaluation instead of images and analyse spatiotemporal features using 3D convolutions.

  - [[Readme of the implementation this project is based on|Original Implementation Readme]].