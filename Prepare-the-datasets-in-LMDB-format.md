We use LDMB datasets for faster IO speed. 

### file structure
```
- train_sharp_wval.lmdb
|--- data.mdb
|--- lock.mdb
|--- meta_info.pkl
```

### meta information
|     Key    |                           Value                           |
|:----------:|:---------------------------------------------------------:|
|    name    |                `REDS_train_sharp_wval`                    |
|    keys    |   [ `000_00000000`, `000_00000001`, ..., `269_00000099` ] |
| resolution |                       [ `3_720_1280` ]                    |

### cached keys
| cached keys | key example | total number |
|:----------:|:----------:|:----------:|
| REDS_trainval_keys.pkl | `00001_0001` | 64,612 |
| Vimeo90K_train_keys.pkl | `239_00000094` | 27,000 |

## How to prepare
### REDS

### Vimeo90K