#### Evaluation

In the evaluation, we include all the input frames and do not crop any border pixels unless otherwise stated.

## EDVR

**Name convention**<br/>
EDVR\_(training dataset)\_(track name)\_(model complexity)

- track name. There are four tracks in the NTIRE 2019 Challenges on Video Restoration and Enhancement:
    - **SR**: super-resolution with a fixed downsampling kernel (MATLAB bicubic downsampling kernel is frequently used). Most of the previous video SR methods focus on this track.
    - **SRblur**: the inputs are degraded with motion blur.
    - **deblur**: standard deblurring (motion blur).
    - **deblurcomp**: motion blur + video compression artifacts.
- model complexity
    - **L**: # of channels = 128, # of back residual blocks = 40. This setting is used in our competition submission.
    - **M**: # of channels = 64, # of back residual blocks = 10.

[Download Models from Google Drive](https://drive.google.com/open?id=1Zpc7YLcNYVXq2jOYngi1M5Iyxz4QNWCa)

| Model name |[Test Set] PSNR/SSIM | 
|:----------:|:----------:|
| EDVR_Vimeo90K_SR_L | [Vid4]  | 
| EDVR_REDS_SR_L | [REDS]  | 
| EDVR_REDS_deblur_L | [REDS]  |
| EDVR_REDS_deblurcomp_L | [REDS]  | 

## DUF
The models are converted from the [officially released models](https://github.com/yhjo09/VSR-DUF).

[Download Models from Google Drive](https://drive.google.com/open?id=1seY9nclMuwk_SpqKQhx1ItTcQShM5R50)

| Model name | [Test Set] PSNR/SSIM | Official Results |
|:----------:|:----------:|:----------:|
| DUF_x4_52L | [Vid4]  | |
| DUF_x4_28L | [Vid4]  | |
| DUF_x4_16L | [Vid4]  | |

## TOF
