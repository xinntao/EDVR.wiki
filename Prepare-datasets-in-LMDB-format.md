We organize the training datasets in [LMDB](https://lmdb.readthedocs.io/en/release/) (Lightning Memory-Mapped Database) format for **faster IO speed**. <br/>
Besides the standard lmdb folder, we add an extra `meta_info.pkl` file to record the **meta information** of the dataset, such as the dataset name, keys and resolution of each image in the dataset.

Take the REDS dataset for example, the folder structure and meta information are as follows:
#### folder structure
```
- train_sharp_wval.lmdb
|--- data.mdb
|--- lock.mdb
|--- meta_info.pkl
``` 
#### meta information in `meta_info.pkl`
`meta_info.pkl` is a python-pickled dict. If all the images in the lmdb file have the same resolution, Only one copy of `resolution` is stored. Otherwise, each key has its corresponding `resolution`.

|     Key    |                           Value                           |
|:----------:|:---------------------------------------------------------:|
|    name    |                `REDS_train_sharp_wval`                    |
|    keys    |   [ `000_00000000`, `000_00000001`, ..., `269_00000099` ] |
| resolution |                       [ `3_720_1280` ]                    |

We also include cached keys in our codebase. For example, the cached keys for REDS and Vimeo90K datasets are as follows:

#### cached keys
| name | key example | total number |
|:----------:|:----------:|:----------:|
| REDS_trainval_keys.pkl | `00001_0001` | 64,612 |
| Vimeo90K_train_keys.pkl | `239_00000094` | 27,000 |

# How to Prepare
## REDS
We re-group the REDS training and validation sets as follows:

| name | from | total number |
|:----------:|:----------:|:----------:|
| REDS training | the original training (except 4 clips) and validation sets | 266 clips |
| REDS4 testing | 000, 011, 015 and 020 clips from the *original training set* | 4 clips |

The description of the REDS dataset can be found in [Open-VideoRestoration](https://xinntao.github.io/open-videorestoration/rst_src/datasets_sr.html#reds) and the official webpage.

1. Download the datasets<br/>
The official REDS datasets have not been released yet. You can download them from the CodaLab-NTIRE19 after registration. The download links are sorted as follows:

**If you find the links are invalid, please refer to the official site: https://seungjunnah.github.io/Datasets/reds.html**

| track | links (training) | links (validation)|links (testing)|
|:----------:|:----------:|:----------:|:----------:|
| Ground-truth| [train_sharp - part1](https://data.vision.ee.ethz.ch/timofter/NTIRE19video/train_sharp_part1.zip), [part2](https://data.vision.ee.ethz.ch/timofter/NTIRE19video/train_sharp_part2.zip), [part3](https://data.vision.ee.ethz.ch/timofter/NTIRE19video/train_sharp_part3.zip) |[val_sharp](https://cv.snu.ac.kr/~snah/Deblur/dataset/REDS/REDS_validation_set/val_sharp.zip) | Not Available |- |
| [SR-clean](https://competitions.codalab.org/competitions/21482#participate-get_data)  | [train_sharp_bicubic](https://data.vision.ee.ethz.ch/timofter/NTIRE19video/train_sharp_bicubic.zip) | [val_sharp_bicubic](https://data.vision.ee.ethz.ch/timofter/NTIRE19video/val_sharp_bicubic.zip) |[test_sharp_bicubic](https://data.vision.ee.ethz.ch/timofter/NTIRE19video/test_sharp_bicubic.zip) |
| [SR-blur](https://competitions.codalab.org/competitions/21483#participate-get_data)  | [train_blur_bicubic](https://data.vision.ee.ethz.ch/timofter/NTIRE19video/train_blur_bicubic.zip) | [val_blur_bicubic](https://data.vision.ee.ethz.ch/timofter/NTIRE19video/val_blur_bicubic.zip) |[test_blur_bicubic](https://data.vision.ee.ethz.ch/timofter/NTIRE19video/test_blur_bicubic.zip) |
| [Deblurring](https://competitions.codalab.org/competitions/21475#participate-get-data)  | [train_blur - part1](https://data.vision.ee.ethz.ch/timofter/NTIRE19video/train_blur_part1.zip),  [part2](https://data.vision.ee.ethz.ch/timofter/NTIRE19video/train_blur_part2.zip), [part3](https://data.vision.ee.ethz.ch/timofter/NTIRE19video/train_blur_part3.zip) | [val_blur](https://data.vision.ee.ethz.ch/timofter/NTIRE19video/val_blur.zip) |[test_blur](https://data.vision.ee.ethz.ch/timofter/NTIRE19video/test_blur.zip) |
| [Deblurring - Compression](https://competitions.codalab.org/competitions/21476#participate-get_data)  | [train_blur_comp - part1](https://data.vision.ee.ethz.ch/timofter/NTIRE19video/train_blur_comp_part1.zip),  [part2](https://data.vision.ee.ethz.ch/timofter/NTIRE19video/train_blur_comp_part2.zip), [part3](https://data.vision.ee.ethz.ch/timofter/NTIRE19video/train_blur_comp_part3.zip) | [val_blur_comp](https://data.vision.ee.ethz.ch/timofter/NTIRE19video/val_blur_comp.zip) |[test_blur_comp](https://data.vision.ee.ethz.ch/timofter/NTIRE19video/test_blur_comp.zip) |
2. Re-group the datasets<br/>
We rename the clips in the original validation set, starting from 240 ... It can be acommplished by [`data_scripts/regroup_REDS.py`](https://github.com/xinntao/EDVR/blob/dev/codes/data_scripts/regroup_REDS.py).
Note that the REDS4 will be excluded in the data loader, so there is no need to remove the REDS4 explicitly.
3. Generate the datasets in LMDB format<br/>
Use the script [`data_scripts/create_lmdb_mp.py`](https://github.com/xinntao/EDVR/blob/master/codes/data_scripts/create_lmdb_mp.py) to generate the lmdb file. Note that: 1) you need to modify the configurations in the script; 2) the script will read all the image into the memory first, so it consumes lots of memory. If you decrease memory usage, you need to modify it.
```
@InProceedings{nah2019reds,
  author    = {Nah, Seungjun and Baik, Sungyong and Hong, Seokil and Moon, Gyeongsik and Son, Sanghyun and Timofte, Radu and Lee, Kyoung Mu},
  title     = {NTIRE 2019 challenges on video deblurring and super-resolution: Dataset and study},
  booktitle = {The IEEE Conference on Computer Vision and Pattern Recognition Workshops (CVPRW)},
  year      = {2019}
}
```

## Vimeo90K
The description of the Vimeo90K can be found in [Open-VideoRestoration](https://xinntao.github.io/open-videorestoration/rst_src/datasets_sr.html#vimeo90k) and [the official webpage](http://toflow.csail.mit.edu/).<br/>
There is a `sep_trainlist.txt` file recording the training samples in the download zip file.
1. Download the dataset<br/>
Download the [`Septuplets dataset --> The original training + test set (82GB)`](http://data.csail.mit.edu/tofu/dataset/vimeo_septuplet.zip). This is the **Ground-Truth (GT)**.
2. Generate the GT dataset in LMDB format<br/>
Use the script [`data_scripts/create_lmdb_mp.py`](https://github.com/xinntao/EDVR/blob/master/codes/data_scripts/create_lmdb_mp.py) to generate the lmdb file. Note that: 1) you need to modify the configurations in the script; 2) the script will read all the image into the memory first, so it consumes lots of memory. If you decrease memory usage, you need to modify it.
3. Generate the low-resolution images<br/>
The low-resolution images in the Vimeo90K test dataset are generated with the MATLAB bicubic downsampling kernel. Use the script [`data_scripts/generate_LR_Vimeo90K.m`](https://github.com/xinntao/EDVR/blob/dev/codes/data_scripts/generate_LR_Vimeo90K.m) (run in MATLAB) to generate the low-resolution images.
4. Generate the LR dataset in LMDB format<br/>
Same as Step 2.
```
@Article{xue2017video,
  author    = {Xue, Tianfan and Chen, Baian and Wu, Jiajun and Wei, Donglai and Freeman, William T},
  title     = {Video enhancement with task-oriented flow},
  journal   = {International Journal of Computer Vision},
  year      = {2017}
}
```
We will try to give the download link of the pre-processed dataset if we could find a place to store the large dataset.