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

### Model choices

  - Network Architecture: VGG-16