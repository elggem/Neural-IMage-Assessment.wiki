## Motivation

For training learning based no-reference video or image quality estimation models objective full-reference methods for labelling the training data are used. Two such methods are VMAF and PSNR.

VMAF ...
PSNR ...

Since VMAF only works on a frame level, Partial PSNR is used to determine the quality and weight of how each patch contributed to the overall VMAF score. PSNR works as a metric, because it avoids any content bias or scaling adjustment.

## Theory

For the patch i of frame j, weight and quality are calculated as follows:

Weight: <img src="https://latex.codecogs.com/gif.latex?W_{(i,&space;j)}=P&space;P&space;S&space;N&space;R_{(i,&space;j)}&space;/&space;P&space;S&space;N&space;R_{j}" title="W_{(i, j)}=P P S N R_{(i, j)} / P S N R_{j}" />

Quality: <img src="https://latex.codecogs.com/gif.latex?V&space;M&space;A&space;F_{(i,&space;j)}=V&space;M&space;A&space;F_{j}&space;*&space;W_{(i,&space;j)}" title="V M A F_{(i, j)}=V M A F_{j} * W_{(i, j)}" />

## Code

Measurement of PSNR can be performed using [Tensorflow](https://www.tensorflow.org/api_docs/python/tf/image/psnr), [Scikit](http://www.scikit-video.org/stable/modules/generated/skvideo.measure.psnr.html) or [OpenCV](https://docs.opencv.org/master/d8/d0c/classcv_1_1quality_1_1QualityPSNR.html).



