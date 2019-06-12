## Testing

1. Download the pre-trained model from [wiki-Model Zoo](https://github.com/xinntao/EDVR/wiki/Model-Zoo).

2. Download the [testing datasts](https://drive.google.com/open?id=10-gUO6zBeOpWEamrWKCtSkkUFukB9W5m).

3. Run `test_Vid4_REDS4_with_GT.py`

## Training
Distributed training with eight GPUs

`python -m torch.distributed.launch --nproc_per_node=8 --master_port=4321 train.py -opt options/train/train_EDVR_woTSA_M.yml --launcher pytorch`