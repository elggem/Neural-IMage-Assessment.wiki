In these experiments we evaluate the performance of three different training methods for a convolutional neural network for predicting the visual quality of images. We base our work on the Neural Image Assessment (NIMA) model, which uses the Earth Movers Distance (EMD) metric for training. We evaluate three different data labelling methods: In a first step, we generate Patch Quality Distributions using the provided VMAF labels, an overlapping patch sampling process and the Partial PSNR measure. The model is then trained to predict these distributions from a resized version of the original image. To evaluate the effectiveness of training the model on these full patch quality distributions we also generate normal distributions from the mean and standard deviation and train the model on these. Thirdly, we generate normal distributions from the mean in step one and a fixed standard deviation, which could be obtained from VMAF alone. To evaluate performance we use a dataset of reference images from gameplay and distorted samples via compression with different resolution/bitrate pairs. We also use provided VMAF scores to calculate the patch quality distributions. We measure the performance of the model in predicting the mean patch quality for five different combinations of resolution and bitrate configurations. With this we evaluate the effectiveness of the model to detect blockiness and blurriness and to measure their effect on patch quality.

## Dataset and labelling using Patch Quality Distributions (PQD)

Given to us is a set of reference images and distorted samples that are compressed with various combinations of resolution and bitrate. We also have VMAF scores for each of the samples. We perform the following steps in order to produce the patch quality (PQ) labels:

  1. Generate a list of sample/reference image pairs available in our dataset (we obtained 6324 pairs with the data provided)
  2. For each pair do:
     1. Extract a stack of overlapping patches from sample and reference frame. (We use a stride of `image_size/4` obtaining 496 patches for each 1080p frame).
     2. Calculate the Partial PSNR for each patch in the stack.
     3. Store the sample name, mean, standard deviation and normalized histogram from Partial PSNR.
 
We then split these labels into training and test data as follows:

  1. Extract all samples from the game "CSGO" and save in test set, also extract one/two/three samples from each of the other games and save in test set.
  2. Extract one/two/three samples from each of the other games and save in validation set.

Using this method we obtain XXX training, XXX validation and XXX test labels in the files `pq_labels_train/val/test.csv`.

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

