## Testing
1. Download the pre-trained model from [wiki-Model Zoo](https://github.com/xinntao/EDVR/wiki/Model-Zoo).
2. Download the [testing datasts](https://drive.google.com/open?id=1EwEXDYImflknnZS0rJy8gD1zOi8ZgEXa).
3. Run `test_Vid4_REDS4_with_GT.py`

You can also test the DUF and TOFlow models. 

## Training
We use distributed training with eight GPUs.

`python -m torch.distributed.launch --nproc_per_node=8 --master_port=4321 train.py -opt options/train/train_EDVR_woTSA_M.yml --launcher pytorch`

We provide the training configurations for a moderate model with channel size = 64 and back residual block number = 10.

1. Train with the config `train_EDVR_woTSA_M.yml`. [[ Example of training log](https://drive.google.com/open?id=1_qRwexMyKQbLSfxA8-TKroA0LEzn3s4Y) ], [ [Pre-trained model](https://drive.google.com/open?id=1ProhBk4FtSb5pWT2g5PhVH9GecZB_T_6) ]
2. Train with the config `train_EDVR_M.yml`, whose initialization is from the model of Step 1. [ [Example of training log](https://drive.google.com/open?id=1JmlbKxF8Xz9hb0hR5sCKXYMjvu15x04J) ], [ [Pre-trained model](https://drive.google.com/open?id=1PVlzQ2UiGBzCvZxIFQo6EA5uf2LDVJwy) ]