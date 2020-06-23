## Motivation

Fo learning based no-reference video or image quality estimation models, objective full-reference methods for labelling the training data are used. Two such methods are VMAF and PSNR.

[Video Multimethod Assessment Fusion](https://en.wikipedia.org/wiki/Video_Multimethod_Assessment_Fusion) (VMAF) is an objective full-reference video quality metric developed by Netflix in collaboration with academia. It is based on existing image quality metrics and other features. It outperforms other image and video quality metrics in terms of predicting subjective ratings. However, VMAF is not scale invariant, and so it cannot be used to determine the quality of individual patches in an image.

[Peak signal-to-noise ratio](https://en.wikipedia.org/wiki/Peak_signal-to-noise_ratio) (PSNR) is the ratio of the maximum power of a signal and the power of noise corrupting it. It is easily defined as the MSR between a reference image and its noisy counterpart. PSNR does not predict the subjective rating of an image well, however compared to more complex quality measures such as VMAF it is scale invariant.

Since VMAF only works on a frame level, Partial PSNR is used to determine the quality and weight of how individual patches contribute to the overall VMAF score of a given frame. PSNR works as a metric, because it avoids any content bias or scaling adjustment.

## Partial PSNR

For the patch i of frame j, weight and quality are calculated as follows:

Weight:
<img src="https://latex.codecogs.com/gif.latex?W_{(i,&space;j)}=P&space;P&space;S&space;N&space;R_{(i,&space;j)}&space;/&space;P&space;S&space;N&space;R_{j}" title="W_{(i, j)}=P P S N R_{(i, j)} / P S N R_{j}" />

Quality:
<img src="https://latex.codecogs.com/gif.latex?V&space;M&space;A&space;F_{(i,&space;j)}=V&space;M&space;A&space;F_{j}&space;*&space;W_{(i,&space;j)}" title="V M A F_{(i, j)}=V M A F_{j} * W_{(i, j)}" />

## Code

Measurement of PSNR can be performed using [Tensorflow](https://www.tensorflow.org/api_docs/python/tf/image/psnr), [Scikit](http://www.scikit-video.org/stable/modules/generated/skvideo.measure.psnr.html) or [OpenCV](https://docs.opencv.org/master/d8/d0c/classcv_1_1quality_1_1QualityPSNR.html). We chose Tensorflow for our implementation and the code can be found [here](https://github.com/elggem/Neural-IMage-Assessment/blob/master/data-preprocessing/partial-psnr.py). The Partial PSNR is calculated like this:

```
def get_patch_weight(sample, reference, sample_patch, reference_patch):
    partial_psnr = tf.image.psnr(sample_patch, reference_patch, max_val=255).numpy()
    psnr = tf.image.psnr(sample, reference, max_val=255).numpy()
    return partial_psnr / psnr

def get_patch_quality(sample, reference, sample_patch, reference_patch, score):
    return score * get_patch_weight(sample, reference, sample_patch, reference_patch)

``` 



