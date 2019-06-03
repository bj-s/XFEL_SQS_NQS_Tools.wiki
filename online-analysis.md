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

See also below the topic **"Files / Scripts"** for some instructions on how to run existing files and a description of some selected scripts.

# How to Code for Online Analysis: Pipelines, buffers, plotting, and how to use these scripts

For the upcoming introduction the following import statements were made in the head of the file:
```
import sqs_nqs_tools.online as online
import sqs_nqs_tools as tools
``` 

## Pipelines
The online analysis uses a pipeline paradigm for processing data. If you aren't used to it, it looks a little odd. The essential idea is that every function is wrapped to become a 'generator', which takes in a stream of data, adds to it or does something to it, and then send it to the next step. Here is an example to read some data, then plot it up:

   
```
    ds = online.servedata(source) #get the datastream
    ds = online.getTof(ds) #get the tofs 
    ds = online.getImage(ds) #get the image from it
    ds = online.getSomeDetector(ds, name='phoFlux', spec0='SA3_XTD10_XGM/XGM/DOOCS', spec1='pulseEnergy.photonFlux.value') #get a random piece of data
    
    #iterate through and run a plot function
    for data in ds:
        plotHits(data)
```


In this code:
* first we open the datastream to Karabo
* Next, we add a few different devices into that stream
* Then, we iterate through the stream and run our plotting function.

The key to remember with the pipeline construction is that nothing happens until we execute the `for` loop. All the lines with `ds = ...` simply tell python what should be done next with the datastream. It's only when we start looping that those functions are actually called.

At all times, the data being passed through the pipeline is a `dict`, with `data` and `meta` elements from the Karabo stream. Any other data we can add as we see fit.

You can also make a filter to drop uninteresting events. 

If you want to make your own code fit into the pipeline stream, you write it as if it takes in dict with data, and then returns that dict again. Then you wrap it into a pipeline. Take a look at `dataaccess.py` to see how.

## Buffers

The sqs_nqs_tools give a few data structures for making live analysis easier. These are:

### Buffers

Buffers are ring buffers which hold a fixed number of elements. These can be single values, or ndarrays like tofs and images. When the buffer is full, the oldest element is thrown out.

Use these to show the last n shots/hits, or put scalar values in for plotting integrals

Initialize with just the buffer length: 

```
#1. setup some plots and buffers
imBufferLength = 4
hitBuffer = tools.DataBuffer(imBufferLength) #a buffer to store images in
tofBuffer = tools.DataBuffer(imBufferLength) #a buffer to store tofs in 
```

Add an item by calling the buffer object :

```
    hitBuffer(d['image']) #add the image to the hit buffer
    tofBuffer(d['tof']) #add the tof to the tof buffer
```

### Sorted buffers

These are like the buffers, but each element has an associated value. Items are only added if this value is larger than the lowest currently in there.

Use these to show a set of the best shots/hits.

Initialization is the same as normal buffers. Adding to these also requires a value:

```
bestTof(d['tof'], -np.min(d['tof'])) #add the tofs with the biggest peaks
```
Note that this always sorts by max, so if you want to find the smallest (like above), negate your values.

### Rolling average

These gives you the average of all the items in the buffer. Use to get a rolling average of the last n tofs/images/scalars. Usage is the same as for normal buffers

## Plotting

### Buffer plots

`ImBufferPlotter` and `TofBufferPlotter` are used for plotting up buffers of images or tofs. Use these to show the last or best images/tofs from some buffer. 

To use, first, outside your plot function define the figures:

```
hitsFig = online.ImBufferPlotter(imBufferLength, title='4 newest')
tofFig = online.TofBufferPlotter(imBufferLength, title='4 newest')

```

Then, in the plotting function call the plot functions, passing the buffer:


```
    hitsFig.plotImBuffer(hitBuffer) #plot up the hits
    tofFig.plotTofBuffer(tofBuffer) #plot up the tofs
```

### Histograms

`HistogramPlotter` lets you easily plot up histograms of data as it comes in. First, outside the function define a histogram, with a start, end, and number of bins:

```
#a histogram for tof heights
lowestTof = online.HistogramPlotter(0, 500, 50, title='tof height')
```

Updating and plotting happens in one go, just send in every value you want to add to the histogram:

```
lowestTof(-np.min(d['tof'])) #add tof height to the histogram
```

# Files / Scripts

**IMPORTANT : When you work with geany as a text editor to edit python files please tick the option "replace tabs with space"; This is located in Edit -> Preferences -> Files -> Saving files. Otherwise this will cause errors in exisiting files.**

**Usage**

recent scripts (those using the parser from the python module) should be started by:
```
python [script] [tcp://ip-adress:port or live or offline]
```
*If no argument is given the script will use the defaults specified in the python module file `sqs_nqs_tools/experimentDefaults.py`. Also the values for live or offline can be set in that file.*

older scripts may not support `[offline]` or no argument or no argument may lead to a hard coded default.

**Folder Structure**

***please make use of `git mv` when you move files around***

`scripts` is the main directory - directly in there you should find / put working scripts, these shall be documented in the following subsections. These scripts should work for every normal user without requiring some extra installations or so ...

`scripts/dev` here you find ideas or things that are still incomplete and thus in development

`scripts/Archive` contains script that typically aren't used anymore and may are not up to date or have some parameters that you do not expect hard coded, some of them still work just fine - a few are documented below in the **Archive** section.

`scripts/bokeh_live` is a folder that accommodates another set of tools and scripts for live analysis - these require some special installations which are not provided to people at XFEL by default. You will need to as CAS first for assistance to install the required python modules. See [Online Analysis in Browser](online-analysis-in-browser) for details and documentation of the tools. As the title already says the display of the generated graphs is provided by a browser. Therefor the browser of any control pc might be used, while the computational things occur on an ONC node. (Maybe controlled from another terminal than the one displaying it)


## A simple live TOF viewer `tofLive_simple.py`

Displays a live TOF signal. This is a good script to get started with the online analysis based on pyqt. A range for the TOF trace (first sample, last sample to be plotted) may is specified at the top of the file by changing the variable `tof_range`.

![Screenshot_from_2019-06-03_21-09-35](/uploads/9cbe4d6f7730edebfed94a63f579c5cd/Screenshot_from_2019-06-03_21-09-35.png)

## An online hit analysis `tofLive_HitAnalysis.py`

This was the tool of choice in the recent weeks of beamtime.

It provides you with a history of the tof heights and integrals (rolling) as well as a all-time histogramm of the tof heights. Whether a hit occured is determined by a threshold on the ToF trace height (max abs value of trace). The ToF trace of the last hit is shown as well as a hitrate history, while for each hitrate calculation the last 100 shots are taken into account. (This can be changed in the code)

![Screenshot_from_2019-06-03_23-58-24](/uploads/3cf84dd55e730c5bb983a29632569fbe/Screenshot_from_2019-06-03_23-58-24.png)

## `tofLive_integral_and_statistics.py`
Shows the overall 4 brightest shots, shows the 4 most recent tof traces, shows a histogram of tof heights over all collected shots, shows the 100 most recent integral values of the tof traces. TOF range taken into account is read from experimentDefaults, but can also be specified in the head of the file.

** NOTE: there is some bug in the integral plot, when the buffer length has been reached and it starts to roll over ... **

![Screenshot_from_2019-06-03_22-18-33](/uploads/01af0cc24250faa7b02421a95f5956cc/Screenshot_from_2019-06-03_22-18-33.png)


## Status of DataStream `daqalive.py`

Displays a window showing either a red (no data stream) or green (data stream incoming) box. Please take care to reconfigure the hard coded function `isAlive(ds)` - otherwise the output may not be useful. (except: If no datastream available at all program may not start)

![Screenshot_from_2019-06-03_20-31-05](/uploads/1dded6692d454d6c7555ef68dea82498/Screenshot_from_2019-06-03_20-31-05.png)

## Archived Scripts/Files from SQS 2430 and SQS 2170 (May 2019)

*to be found the sub directory Archive*

### Live View TOF Data `xfelmay2019-toflive.py`

Status 03.06.19 tested -> script still works with current module

Displays 2 windows; one showing the history of certain integrals (limits set in code) over time and one window showing live tof together with a rolling average.

The range of the TOF spectrum that is shown can be changed in this script in the `main` function.

Usage
```
python xfelmay2019-toflive.py [tcp://ip-adress:port or live]
```
![Screenshot_from_2019-06-03_20-40-29](/uploads/509ddd8ca2f0dbb7d760a1180267194e/Screenshot_from_2019-06-03_20-40-29.png)

### `showHits.py`

...

### Live View MCP Data `xfelmay2019-imagepreview.py`

...

## Some Comments 
(got this working with emulated stream of data from run 244 of experiment 2176)

Apparently depending on experiment situation the paths for the devices or even the data structure changes. Right now (22.05.19) these changes have to be made in the python module `sqs_nqs_tools` in the file `dataaccess.py`. 

# Troubleshooting


## How to use and fix the Karabo Bridge

Karabo bridge tutorial

- The Karabo bridge is based on ZeroMQ and streams data out of the control system for quick online analysis. We have set it up for the Remi experiments using Philipps Metro online tools. This is why it can also be called the Metro bridge or the ZeroMQ bridge.

- The bridge can be found SQS topic in the following sub project: AMAIN/ZMQ_BRIDGE/SQS_METRO. There are two devices, the train matcher SQS_REMI_METRO/DATA/TRAIN_MATCHER and the bridge SQS_REMI_METRO/DATA/BRIDGE. The train matcher device is collecting the data from the data sources and matching it using trainIDs. Then it is sending the data forward to the bridge device, which is sending the data to the online cluster. See att 1 for the devices.

- Note that there is another bridge calles SQS_AQS_VMIS/CAM/PHSCICAM_BRIDGE. This is currently not used and should be deactivated, or better shut down.

The configuration for the bridge is, at least from our side, straight forward:

SQS_REMI_METRO/DATA/BRIDGE
The bridge is set up to receive data from the train matcher and send it on to tcp://10.253.0.142:6666. There is nothing to configure here. The only thing we can do is Activate or Deactivate it. Make sure that the state is Active. Furthermore, there are numbers "Input updated", "Data received", "output timespan". These numbers should be changing if the bridge is running properly. See Att. 2

SQS_REMI_METRO/DATA/TRAIN_MATCHER
In the train matcher the "Channels" and "Sources" have to be set. To modify the "Channel" parameter, the device has to be shut down. We are using the following channels at the moment:

SQS_DAQ_DATA/DA/1:output
SQS_DAQ_DATA/DA/2:output
SQS_DPU_LIC/CAM/YAG_UPSTR:output
SQS_AQS_VMIS/CAM/PHSCICAM_MASTER:output
SQS_AQS_VMIS/CAM/PHSCICAM_SLAVE:output

The first two channels take the signal coming from the DAQ data aggregators. For receiving a signal here, the DAQ has to be running (Monitor data). The other three entries are the Basler camera reading out the MCP scattering detector and the Photonic Science Camera for the VMI. We cannot just take the data from the data aggregators for these cameras due to a bug. This will hopefully change in the future.

From these data channels we are using the following sources:
SA3_XTD10_XGM/XGM/DOOCS:output
SQS_DIGITIZER_UTC1/ADC/1:network
SQS_DPU_LIC/CAM/YAG_UPSTR:output
SQS_AQS_VMIS/CAM/PHSCICAM_MASTER:output
SQS_AQS_VMIS/CAM/PHSCICAM_SLAVE:output

These are the XTD10 XGM FEL pulse energy measurement, the digitizer output, the Basler camera output as well as the Photonic Science camera output.
When the train matcher is running, it should show a processing rate and the last trainID.

Summary: Start all data sources, start DAQ (Monitor Data), then the train matcher and the bridge should run and update parameters. If something is wrong it might help to restart the train matcher or bridge devices.
