# Control and DAQ

For details and common fixes see:
[Infrastructure @ xfel](infrastructure-@-xfel-(karabo))

## Frequent Used Commands

### Checkout and status of the current live datastream
checkout what is reaching us in the data stream (bash)
```
karabo-bridge-glimpse tcp://10.253.0.142:6666
```

### look into h5 files
how to open hdfview gui
```
module load xray
hdfview [filename]
```
### Start an emulated live stream from existing h5 raw data
```
module load anaconda3/5.2
karabo-bridge-serve-files [h5 data path] [port > 1000]
```

# Online Analysis Scripts

...