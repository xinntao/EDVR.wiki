We organize the training datasets in [LDMB](https://lmdb.readthedocs.io/en/release/) (Lightning Memory-Mapped Database) format for **faster IO speed**.

Besides the standard lmdb folder, we add an extra `meta_info.pkl` file to record the meta information of the dataset, such as the dataset name, keys and resolution of each image in the dataset.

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

## How to Prepare
### REDS

### Vimeo90K
The description of the Vimeo90K can be found in [Open-VideoRestoration](https://xinntao.github.io/open-videorestoration/rst_src/datasets_sr.html#vimeo90k) and [the official webpage](http://toflow.csail.mit.edu/).<br/>
There is a `sep_trainlist.txt` file recording the training samples in the download zip file.
1. Download the dataset<br/>
Download the [`Septuplets dataset --> The original training + test set (82GB)`](http://data.csail.mit.edu/tofu/dataset/vimeo_septuplet.zip). This is the **Ground-Truth (GT)**.
2. Generate the GT dataset in LMDB format<br/>
Use the script [`data_scripts/create_lmdb_mp.py`](https://github.com/xinntao/EDVR/blob/master/codes/data_scripts/create_lmdb_mp.py) to generate the lmdb file. Note that: 1) you need to modify the configurations in the script; 2) the script will read all the image into the memory first, so it consumes lots of memory. You need to modify it.
3. Generate the low-resolution images<br/>
The low-resolution images in the Vimeo90K test dataset are generated with the MATLAB bicubic downsampling kernel. Use the script [``]() (run in MATLAB) to generate the low-resolution images.
4. Generate the LR dataset in LMDB format<br/>
Same as Step 2.

We will try to give the download link of the pre-processed dataset if we could find a place to store the large dataset.