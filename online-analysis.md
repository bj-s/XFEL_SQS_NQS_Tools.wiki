[[_TOC_]]
# Control and DAQ

For details and common fixes see:
[Infrastructure @ xfel](infrastructure-@-xfel-(karabo))

## Frequent Used Commands

### Checkout and status of the current live datastream
checkout what is reaching us in the data stream (bash)
```
karabo-bridge-glimpse tcp://10.253.0.142:6666
```
checkout the emulated stream
```
karabo-bridge-glimpse tcp://127.0.0.1:[your chosen port here]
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

In general online analysis scripts can be run in 'real' live mode with the argument `live` and in emulated live mode with the argument `tcp://127.0.0.1:[your chosen port here]`

Online analysis scripts are located in the `scripts` directory.


**IMPORTANT : When you work with geany as a text editor to edit python files please tick the option "replace tabs with space"; This is located in Edit -> Preferences -> Files -> Saving files. Otherwise this will cause errors in exisiting files.**

## Status of DataStream `daqalive.py`

Displays a window showing either a red (no data stream) or green (data stream incoming) box.

## Live View TOF Data `toflive.py`

Displays 2 windows; one showing the history of certain integrals (limits set in code) over time and one window showing live tof together with a rolling average.

The range of the TOF spectrum that is shown can be changed in this script in the `main` function.

## Live View MCP Data `imagepreview.py`

...

### Some Comments 
(got this working with emulated stream of data from run 244 of experiment 2176)

Apparently depending on experiment situation the paths for the devices or even the data structure changes. Right now (22.05.19) these changes have to be made in the python module `sqs_nqs_tools` in the file `dataaccess.py`. 