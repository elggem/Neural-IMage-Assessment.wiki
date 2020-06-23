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