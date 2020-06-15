

## Using Google Colab

Within this project we decided to use Google Colab for our model training and evaluation. Colab can access large datasets stored on Google Cloud, which is beneficial for us because we potentially have very large datasets.

Unfortunately the performance in accessing files on Google Drive from Colab is very slow. For this reason we copy the entire dataset to the Colab instance prior to training. This presents a limitation because there is only ~35GB of free space available on a Colab GPU instance as of this time. In the future we might investigate migrating the project from Colab for this reason.

Copy speed with little small files ~2.3MB/s, access speed with one large tar file ~35MB/s

Another solution to this might be to use Google Cloud Storage instead of Drive as a persistent store, as it seems to have much better performance.

## GISET_IMAGES Dataset

At the beginning of the project I received a dataset of images from video game transmissions alongside their respective Video Multimethod Assessment Fusion (VMAF) scores. VMAF is an objective full-reference video quality metric developed by Netflix for judging video transmissions.

Contained in the dataset is a folder called `Samples` which contains 432 folders. Each folder is named as such: `Samples/GAMENAME_FPS_CLIPLENGTH_PARTNUMBER_RESOLUTION_BITRATE_CODEC`. Each sample contains 18 images. The dataset contains samples for the following fields:

  - GAMENAME: CSGO, DiabloIII, Dota2, FIFA17, H1Z1, Hearthstone, HeroesOfTheStorm, LoL, PU, ProjectCar, ProjectCars, StarCraftII, WoW
  - FPS: 30fps, 30FPS (case difference for some games)
  - CLIPLENGTH: 30sec, 30Sec (case difference for some games)
  - PARTNUMBER: Part1, Part2
  - RESOLUTION: 640x480, 1280x720, 1920x1080
  - BITRATE: 300, 400, 500, 600, 750, 900, 1000, 1200, 1500, 1600, 2000, 2500, 3000, 4000, ...
  - CODEC: x264

Alongside the Samples folder is an Excel sheet, which contains the VMAF scores for every sample in the dataset.

### Preprocessing steps

  - Preprocessing the score labels:
    - First, the provided Excel sheet was converted into a CSV file.
    - The original label file contained scores for all images in the original GISET. Because we only train on a subset of the data here, we generate a file that contains scores only for those files that are present in our dataset.
  - Resizing the images
    - It might be beneficial to rescale all images to a specific smaller size prior to training. We implemented this functionality in an notebook that can rescale the images directly on Google Drive.
  - Splitting the dataset into test/val/training data
    - TODO picking out resolution/bitrate for testing
    - TODO important what is the strategy here?

#### Preprocessing ideas

  - Instead of resizing original images, why dont we extract random 224x224 crops from the images and train on that? During evaluation make patch based approach.


## Model

### Choosing the base NIMA code

We considered three publicly available implementations of NIMA for this project. To choose the best one we considered maturity of the code, available base models, compatability with our our dataset, availability of other loss functions, and portability to run on Google Colab.

  - [master/nima](https://github.com/master/nima) (The original NIMA implementation)
    - Maturity: Very simple research code, not very well organized.
    - Base models: Inception V2 implemented, possible to use others.
    - Data compatability: Uses TFRecord based approach, pretty complex preprocessing.
    - Other loss functions: EMD implemented, extension possible
    - Portability: Simple TF, uses Tensorboard

  - [idealo/image-quality-assessment](https://github.com/idealo/image-quality-assessment)
    - Maturity: Very mature, can use tf_serving, config files, etc.
    - Base models: MobileNet implemented, extension unclear.
    - Data compatability: Can be done, examples for AVA and TID2013
    - Other loss functions: EMD implemented, extension possible
    - Portability: Uses complicated Docker setup, would need to be stripped down for use on Colab

  - [titu1994/neural-image-assessment](https://github.com/titu1994/neural-image-assessment)
    - Maturity: Pretty unorganized, research code.
    - Base models: MobileNet, Inception Resnet, NASNet
    - Data compatability: Generator based code, can be done a bit complicated.
    - Other loss functions: EMD implemented, extension possible
    - Portability: Simple TF, uses Tensorboard

  - [kentsyx/Neural-IMage-Assessment](https://github.com/kentsyx/Neural-IMage-Assessment)
    - Maturity: Relatively small and compact implementation, not many features. Based on PyTorch.
    - Base models: VGG-16, extension simple
    - Data compatability: Simple loading of CSV/Image based, can do transforms/resize in code.
    - Other loss functions: EMD implemented, extension possible
    - Portability: Simple Pytorch implementation, should run fine. Tensorboard compatability.

Based on our priorities we choose the *kentsyx* implementation for our work, and modify it for use with our dataset

### Modifications to NIMA Code

  - Reading our Dataset: TODO describe
  - Modifying Loss function: TODO describe
  - Running on Colab: TODO describe
  - Evaluation Code: TODO describe

### Model choices

  - Network Architecture: VGG-16

### Possible Problems with NIMA

  - One of the primary contributions of the NIMA paper is that the authors use an EMD loss for training. This makes sense and provides a nice gradient when working with a distribution of ratings as available in the AVA dataset. The other datasets considered by the authors (TID2013 and LIVE) do not contain a full distribution but mean and standard deviation. In our dataset, however, we just get one VMAF



# Results

We evaluate the dataset to test wether or not it can accurately score images based on their blockiness (bitrate) and blurriness (resolution). These labels are included in the dataset.

For the evaluation we first define the following categories:

  - Bitrate:
    - Low:    <1000
    - Medium: 1000-2000
    - High:   >2000
  - Resolution:
    - Low:    640x480
    - Medium: 1280x720
    - High:   1920x1080

We then perform our evaluation on the combinations of subsets of the test data:

| Experiment  | Resolution | Bitrate | Expectation            | Avg. VMAF |
|-------------|------------|---------|------------------------|-----------|
| 1           | High       | High    | expected best score    |           |
| 2           | High       | Medium  |                        |           |
| 3           | High       | Low     | res. or vbr comparison |           |
| 4           | Medium     | High    |                        |           |
| 5           | Medium     | Medium  | expected medium score  |           |
| 6           | Medium     | Low     |                        |           |
| 7           | Low        | High    | res. or vbr comparison |           |
| 8           | Low        | Medium  |                        |           |
| 9           | Low        | Low     | expected lowest score  |           |

Plot of average VMAF score with confidences for 9 values for evaluation.
