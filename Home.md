The aim of this project is to investigate Deep Learning approaches for estimation of image quality in transcribed video transmissions from video games. Video games use 2D or 3D graphics engines to draw a scene using a graphics processing unit. In the case of cloud gaming, these images are rendered on a remote server and transmitted to the client by compressing them as a video stream. Compression of video can have artefacts such as blockiness (due to low bitrate), or blurriness (due to low resolution). Given an appropriate dataset of images from real-world video transmissions alongside an objective quality score, can we accurately judge the quality of the pictures using a neural network?

## Table of Contents

### Practical
  - [[Progress Report]]: Project progress report and diary.
  - [[Computational Resources]]: Practical considerations about computational resources used in this project.
  - [[Gameplay Transmission Test Samples Dataset]]: Description of the dataset used in this project.

### Theory
  - [[Literature Review]]: Summaries of relevant papers.
  - [[Annotation of quality and weight of individual image patches]]: Determining quality and weight of individual patches using full-reference methods Partial PSNR and VMAF.
  - [[Using Video Datasets with 3D Convolutions]]: Preliminary investigations on how to potentially use videos for evaluation instead of images and analyse spatiotemporal features using 3D convolutions.

### NIMA Experiment
  - [[Why we chose this NIMA implementation]]: Report on using NIMA for accurately scoring blockiness and blurriness based on full-reference metrics.
  - [[Experiment 2: Training NIMA on Patch Quality Distributions]]: Report on training NIMA on Patch Quality Distribution Labels and optimizing using EMD distance.
  - [[Readme of original NIMA code used in this repository|Original Implementation Readme]].
