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
