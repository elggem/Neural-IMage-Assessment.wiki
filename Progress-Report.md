## Using Google Colab

In the initial stages of the project we decided to use Google Colab for our model training and evaluation. The motivation was to use the cheap available resources it provides and the capability to access large datasets using Google Drive, which is beneficial for us because we potentially have large video datasets later in this project.

Unfortunately our investigations found the performance in accessing files on Google Drive from Colab is very slow. Speed when accessing the individual images is only ~2MB/s, when accessing the dataset as a large 13GB archive it is ~35MB/s. For this reason we copied the entire dataset to the Colab instance prior to training. This presents a limitation because there is only ~35GB of free space available on a Colab GPU instance as of this time. During the investigations we reached a download quota built-in to Google Drive which made further investigations into the combination of Colab and Gdrive impossible.

As an alternative to Google Drive, Google Cloud Storage can be used as a persistent store for Colab. Some articles report much faster access times to these stores. We followed [this guide](https://ostrokach.gitlab.io/post/google-colab-storage/) to set up a GCS bucket and mount it in our Colab instance using `gcsfuse`. The guide also provides some performance measurements for different persistent storage options on Google Colab.

We measured the following speeds when accessing data on the different drives using an rsync copy command. Overall we can observe a 3x speed increase when accessing files from GCS instead of drive.

| Type               |  Google Drive               | Google Cloud Storage hosted in same region as Colab VM |
|--------------------|-----------------------------|--------------------------------------------------------|
| Individual Images  |  ~2MB/s  (big variance)     | ~6.67MB/s                                              |
| Single Archive     |  ~30MB/s (big variance)     | ~100MB/s (big variance)                                |

## Using TU Berlin HPC Cluster

Later in the project we also enabled computation using the TU Berlin HPC Cluster, which provides better performance and stability. Special care needs to be taken when setting up the Python environment, but overall the cluster is easy to use. Availability can be spotty when resources are taken up.

## Gameplay Transmission Test Samples (GTTS) Dataset

At the beginning of the project I received a dataset of images from video game transmissions alongside their respective Video Multimethod Assessment Fusion (VMAF) scores. VMAF is an objective full-reference video quality metric developed by Netflix for judging video transmissions.

Contained in the dataset is a folder called `Samples` which contains 432 folders. Each folder is named as such: `Samples/GAMENAME_FPS_CLIPLENGTH_PARTNUMBER_RESOLUTION_BITRATE_CODEC`. Each sample contains 18 images. The dataset contains samples for the following fields:

  - *GAMENAME*: CSGO, DiabloIII, Dota2, FIFA17, H1Z1, Hearthstone, HeroesOfTheStorm, LoL, PU, ProjectCar, ProjectCars, StarCraftII, WoW
  - *FPS*: 30fps, 30FPS (case difference for some games)
  - *CLIPLENGTH*: 30sec, 30Sec (case difference for some games)
  - *PARTNUMBER*: Part1, Part2
  - *RESOLUTION*: 640x480, 1280x720, 1920x1080
  - *BITRATE*: 300, 400, 500, 600, 750, 900, 1000, 1200, 1500, 1600, 2000, 2500, 3000, 4000, ...
  - *CODEC*: x264

The dataset is a subset of the available images in the full GISET dataset. Alongside the Samples folder was an Excel sheet, which contains the VMAF scores for all samples of the original dataset.

### Preprocessing steps

In order to train NIMA we performed several preprocessing steps on the provided dataset:

1. The provided Excel sheet was converted to CSV. The original label file contained scores for all images in the original dataset GTTS is derived from. Because we only train on a subset of the data here, we generate a file that contains scores only for those files that are present in our dataset. The code for this is in the project root in the file `data-preprocessing.py`.

2. We might want to investigate the posibility of resizing all images to a smaller size prior to training. We implemented this functionality in `data-preprocessing.py`.

3. We will implement functionality to split the dataset according to GAMENAME, BITRATE and RESOLUTION into training/validation/test datasets also in `data-preprocessing.py`. Exact specifications below in the results section.

4. We will investigate the possibility of different patch based cropping techniques to augment our dataset during training.

## Model

### Choosing the base NIMA code

We considered three publicly available implementations of NIMA for this project. To choose the best one we considered maturity of the code, available base models, compatability with our our dataset, availability of other loss functions, and portability to run on Google Colab. Based on our priorities we choose the *kentsyx* implementation for our work, and modify it for use with our dataset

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


### Modifications to NIMA Code

  - Reading our Dataset: Minimal modifications were necessary to modify our base model to be able to read the GTTS dataset instead of AVA. These modifications were done in the `dataset/dataset.py` and `model/model.py` files.
  - Running on Colab: To run the code on Colab there is an interactive Python script currently stored in Google Drive. It will be checked into the repository alongside instructions for how to run it later on.
  - Modifying Loss function: TODO
  - Evaluation Code: TODO

### Model choices

  - Network Architecture: VGG-16


## Experiments

We want to investigate several changes to the baseline NIMA:

  1. Loss Function: One of the primary contributions of the NIMA paper is that the authors use an EMD loss for training. This makes sense and provides a nice gradient when working with a distribution of ratings as available in the AVA dataset. The other datasets considered by the authors (TID2013 and LIVE) do not contain a full distribution but mean and standard deviation. In our dataset, however, we just get one VMAF
  2. Data Augmentation: In order to augment our dataset we can test different strategies for augmenting the dataset. Two possible strategies are considered:
    1. Taking random 224x224 crops from the fullsized original images during training.
    2. Resizing the images to a small size and then taking random crops from the scaled images.


## Results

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

TODO: Plot of average VMAF score with confidences for 9 values for evaluation.
