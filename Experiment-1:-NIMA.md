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
