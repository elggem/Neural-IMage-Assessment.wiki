# NIMA EMD PQ Experiments

In these experiments we generate patch quality distributions for each sample/reference pair in our dataset and train NIMA on it using the Earth Movers Distance.

# Data Labeling

Given to us is a set of reference images and samples compressed with various combinations of resolution and bitrate. We also have VMAG scores for each of the samples. We perform the following steps in order to produce the patch quality (PQ) labels:

  1. Generate a list of sample/reference image pairs available in our dataset (we obtained 6324 pairs with the data provided)
  2. For each pair do:
     1. Extract a stack of overlapping patches from sample and reference frame. (We use a stride of `image_size/4` obtaining 496 patches for each 1080p frame).
     2. Calculate the Partial PSNR for each patch in the stack.
     3. Store the sample name, mean, standard deviation and normalized histogram from Partial PSNR.
 
We then split these labels into training and test data as follows:

  1. Extract all samples from the game "CSGO" and save in test set, also extract one/two/three samples from each of the other games and save in test set.
  2. Extract one/two/three samples from each of the other games and save in validation set.

Using this method we obtain XXX training, XXX validation and XXX test labels in the files `pq_labels_train/val/test.csv`.