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
|    name    |                'REDS_train_sharp_wval'                    |
|    keys    |   [ '000_00000000', '000_00000001', ..., '269_00000099' ] |
| resolution |                       [ '3_720_1280' ]                    |

## How to prepare
### REDS

### Vimeo90K