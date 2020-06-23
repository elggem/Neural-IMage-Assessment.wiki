Below are summaries of papers relevant to the project.


## DEMI: Deep Video Quality Estimation Model using Perceptual Video Quality Dimensions

### Introduction

DEMI is a no-reference based quality estimation model using a CNN for frame-level quality prediction and a random forest algorithm for video-level quality prediction. It uses three major components and training phases. It is trained and evaluated using multiple gaming video and image quality estimation datasets.


### Perceptual Video Quality Dimensions

The ITU-T Rec. P.918 introduced three perceptual video quality dimensions which are also considered in DEMI

  - Fragmentation (FRA): Torn and blockiness for example from low coding bitrate.
  - Unclearness (UCL): Unclear and blurry image for example from upscaling a low resolution.
  - Discontinouty (DIC): Interruptions in flow of the video, for example due to low framerate.

### Model Architecture

Three components in the model:

  1. CNN to predict the frame level blurriness and blockiness
  2. Temporal complexity index which is based on Block motion esitmation and Temporal Index.
  3. The predicted blockiness, blurriness, TI and BM for multiple patches of a video is pooled using a random forest model to predict the video quality.

Training the model happens in three phases:
  1. VMAF Training
    - For training an objective full-reference video quality metric called VMAF is used.
    - GVSET, KUGVD, NFLX-PD are used.
    - Underlying CNN architecture DenseNET-121 is chosen.
    - Since VMAF only works on a frame level, Partial PSNR is used to determine the quality and weight of how each patch contributed to the overall VMAF score. For the patch i of frame j, weight and quality are calculated as follows:
      - Weight: <img src="https://latex.codecogs.com/gif.latex?W_{(i,&space;j)}=P&space;P&space;S&space;N&space;R_{(i,&space;j)}&space;/&space;P&space;S&space;N&space;R_{j}" title="W_{(i, j)}=P P S N R_{(i, j)} / P S N R_{j}" />
      - Quality: <img src="https://latex.codecogs.com/gif.latex?V&space;M&space;A&space;F_{(i,&space;j)}=V&space;M&space;A&space;F_{j}&space;*&space;W_{(i,&space;j)}" title="V M A F_{(i, j)}=V M A F_{j} * W_{(i, j)}" />
      - PSNR works as a metric, because it avoids any content bias or scaling adjustment.
  2. Fine-tuning
    - Once the model is trained on VMAF, it is fine-tuned using MOS contained in GISET using blockiness and blurriness subjective ratings using transfer learning: 33 layers of DenseNet-121 are retrained.
	- The same Partial PSNR weighting method is applied.
  3. Video-level
	- A Random Forest training algorithm is used to fine-tune the model using temporal features for better prediction at the video level.
	- GVSET, KUGVD, NFLX-PD and a subset of CGVDS are used.
	- Nine patches and every 20th frame are considered.

The final model with all three components and training phases is called DEMI and evaluation is performed. CGVDS and Live-NFLX-1 are used for testing the model performance.


### Datasets used for evaluation

| Name and Link | Reference Data | Distorted Data | Labels |
|---------------|----------------|----------------|--------|
| [GVSET](https://kingston.app.box.com/v/GamingVideoSET): GamingVideoSET | 24 videos from 12 games, 30s duration, 1080p @ 30fps. | multiple resolution/bitrate pairs using H264, 576 distorted video sequences | Subjective ratings for 90 sequences and per-frame scores for several FR/RR metrics of the whole dataset. |
| KUGVD	| Six reference video sequences from [here](https://ieeexplore.ieee.org/document/8727887) | 144 distorted video sequences  | Per-frame FR and RR metrics and OS scores for 90 sequences. |
| [NFLX-PD](https://drive.google.com/drive/folders/0B3YWNICYMBIweGdJbERlUG9zc0k): Netflix Public Datasets | 9 non-gaming source video sequences 1080p @ 24/25/30 fps. | multiple resolution/bitrate pairs  | |
| [NFLX-SVQD](https://live.ece.utexas.edu/research/LIVE_NFLX_II/live_nflx_plus.html): LIVE-NFLX-II Subjective Video QoE Database 	| 15 source videos  | multiple resolution/bitrate pairs using H264, 420 distorted sequences | includes objective and subjective quality ratings. |
| [GISET](https://github.com/stootaghaj/GISET): GamingImageSET | Derived from 164 images extracted from GVSET | Three encoded images per reference, one with blockiness, blurriness and mix | 
| [CGVDS](https://drive.google.com/open?id=1wfiuShlLcbpjMkQ3ZkIlJAYcZeEwlifl): Cloud Gaming Video Datasets 	| large number of cloud gaming recordings @ 60fps | 480p, 720p, 1080p @ 20/30/60fps	| Results from five different subjective studies |



## NIMA: Neural Image Assessment

[NIMA](https://arxiv.org/pdf/1709.05424.pdf) uses a Convolutional Neural Network (CNN) to perform aesthetic and technical quality estimation of images.

### Overview
  - NIMA is a single-image, semantic- and perceptually-aware, no-reference quality assessment tool.
  - In comparison to other approaches, NIMA predicts the full distribution of human opinion scores using a CNN.
  - This allows the network to predict the standard deviation as well as the mean score.
  - In the case of the aesthetic quality estimation the standard deviation can be seen as a measure of non-conventionality of pictures.
  - NIMA is significantly simpler to other methods with same performance.
  - The authors also apply the classification results of NIMA to photo enhancement algorithms.

### Datasets used

Three datasets are used in the paper for the two tasks:

  - Aesthetic assessment task (about judging the subjective quality of a picture based on human raters considering the aesthetic quality of an image): 
    - [AVA](http://refbase.cvc.uab.es/files/MMP2012a.pdf): It contains 255.000 images, rated by 200 people on average for visual aesthetic. The dataset contains the full distribution of human ratings. Presumably images with a high score variance tend to be subject to interpretation, whereas images with low variance have more conventional styles.
  	- [LIVE](https://live.ece.utexas.edu/research/quality/subjective.htm): 1167 photos captured by mobile devices, each image is rated by an average of 175 unique subjects. Labels are provided as mean and standard deviation.
  - Technical assessment task (about judging the quality of an image by technical standards such as compression artifacts or low resolution. Typically datasets are generated by algorithms)
  	- [TID2013](http://www.ponomarenko.info/tid2013.htm): Contains 3000 images generated from 25 clean images, with 24 types and 5 levels of distortions each. Human ratings are acquired through 985 forced choice experiments. Labels are provided as mean and standard deviation of the ratings.

### Architecture and Training

  - The authors evaluate multiple architectures as a baseline model, pretrained from ImageNet Data: VGG16, Inception-v2, MobileNet
  - The last layer of this base network is replaced with a FC layer followed by a Softmax activation.
  - For training, images are scaled to 256 and then random crops of size 224 are extracted.
  - The goal is to predict the distribution of ratings, given an empirical probability mass function.

### Loss function

  - Soft-max cross-entropy widely used in classification tasks, however in the case of ordered-classes lacks the inter-class relationships between score buckets.
  - Could be learned through a regression task, however Hou et al. 2016 and Golik et al. 2013 show that classification frameworks outperform regression models.
  - Hou et al. 2016 show that training on datasets with intrinsic ordering can benefit from the Earth Movers or Wasserstein Distance (EMD), which penalize mis-classifications according to class distances.
  - “EMD is defined as the minimum cost to transport the mass of one distribution (histogram) to the other”


### Results

  - Experimental setup: The authors evaluate 2 different models for the AVA, TID2013 and LIVE datasets for 6 models total. They are implemented using Tensorflow, with the baseline weights pre-trained on ImageNet and the last FC layer randomly initialized. Momentum is set to 0.9, dropout to 0.75.

  - On the aesthetic task NIMA outperforms a more complex method by Ma et al. which is significantly more computationally expensive. 
  - In the technical task on TID2013, NIMA with VGG-16 as a base model does not outperform but performs closely to two other methods.
  - When evaluating models on different datasets than the ones they are trained on, NIMA shows the best results with AVA as a baseline. It seems that due to the fact that AVA has 250x more training examples as compared to the other datasets these models are better able to generalize.
  - NIMA can be used to rank photos according to their visual aesthetic quality, some results for this are shown in the paper.
  - NIMA can also be used to guide the parameters of image enhancement algorithms to make pictures more visually appealing automatically.



## The Unreasonable Effectiveness of Deep Features as a Perceptual Metric

In [this paper](http://openaccess.thecvf.com/content_cvpr_2018/papers/Zhang_The_Unreasonable_Effectiveness_CVPR_2018_paper.pdf) deep features in pre-trained neural networks are evaluated for their effectiveness as a perceptual metric. For humans it is nearly effortless to assess perceptual similarity between two images, although the underlying processes are thought to be very complex. 

### Motivation

  - Most widely used metrics for perceptual image similarity like PSNR and SSIM are simple, shallow functions.
  - CNNs pretrained on ImageNet have been found to be useful as a training loss for image synthesis. 
  - But how useful are these features as perceptual losses?

### BAPPS dataset

  - The main contribution of this paper is a large-scale, highly varied, perceptual similariy dataset with 484k human judgements called Berkeley-Adobe Perceptual Patch Similarity (BAPPS) Dataset. 
  - It is derived from MIT-Adobe 5k and RAISE1k.
  - It uses a wide range of distortions on these base datasets (citation numbers from paper):
	  - *Traditional: photometric, noise, blur, spatial, compression
	  - *CNN: input corrupt, generator parameters, discriminator parameters, learning rate, etc.
	  - *Superresolution: 2017 NTIRE workshop [2], bicubic upsampling, 4 top performing deep methods [24,58,31,47]
	  - *Frame Interpolation: 3 variants of flow-based interpolation [33], CNN based interpolation [39], phase- based interpolation [37]. Random scaling.
	  - *Video deblurring*: From the deblurring dataset [52], Photoshop, Weighted Fourier Aggregation [11], three variants of deep methods [52]
	  - *Colorization*: pix2pix [22], Larsson et al. [30], variants from Zhang et al. [62]

  - The annotations are obtained via two methods:
    - The main data collection uses a forced choice experiment to ask which distorted patch is closer to the reference. 
    - The validation test asks if two patched are the same or different.

### Evaluation

  - Evaluation of deep features as a perceptual metric using SqueezeNet, AlexNet and VGG.
  - Additional evaluation of self-supervised methods, which use variants of AlexNet.
  - To calculate the distance between reference and distorted image patches in feature space, the activations from the layers are calculated, unit-normalized to the channel dimension and the l2 distance calculated. Then spatially averaged and summed channel-wise.
  - To predict perceptual judgement, a small network is trained to predict the labels from the two distances using cross-entropy loss.
  - To train on data three variants of Learned Perceptual Image Patch Similarity Metric (LPIPS) are considered:
    - *lin*: Keeping pre-trained weights and learn linear weights on top. 
    - *tune*: Allow pre-trained weights to be fine-tuned.
    - *scratch*: Initialie randomly and train entirely from new data.

### Key Results 

  - Tasks across a large spectrum (unsupervised, self-supervised) can induce representations which transfer to perceptual distances.
  - Networks trained on BAPPS/LPIPS using lin/scratch/tune perform better than others.
  - The stronger a feature set is at classification and detection, the stronger it is a model of perceptual similarity judgements.
  - Interesting link to perception in humans: “rational analysis” explanation of visual cognition [4], visual perception ad consequence of rational agent attempting to solve natural tasks.
