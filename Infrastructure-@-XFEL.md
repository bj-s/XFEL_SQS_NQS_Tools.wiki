**XFEL Infrastructure**

At the European XFEL, control network and the internet are strictly separated. In between, there are the internal websites https://in.xfel.eu/ , which can be accessed from both worlds.

The digitizers pass the data from the measuring devices to the online cluster, where the data is saved. From the online server we can get access to the live data stream via the karabo bridge.
To access the saved files, one has to migrate the data to the (offline) maxwell cluster via the metadata catalogue. 

To work on the servers, the `ssh` command has to be used as follows 

online servers from control PCs  
```
ssh USER@exflonc##
```
'##' can be 30-36 during beamtime, 36 at all times (SQS)

(offline) maxwell server from internet PC
```
ssh USER@bastion.desy.de
ssh max-exfl
```

There is an experiment directory from which the folders `usr` and `raw` are in sync on both clusters. `scratch` is not synced, *the user home directories are not synced!**


![XFEL_dataflow__3_](/uploads/58506b80f603945a5112d2b32533e5e9/XFEL_dataflow__3_.png)



One of the most important URLS are the git https://in.xfel.eu/gitlab, the elog https://in.xfel.eu/elog, the Metadata Catalogue MyMDC https://in.xfel.eu/metadata/ and the Readthedocs https://in.xfel.eu/readthedocs/ .


**HOW TO USE AND FIX THE KARABO BRIDGE**

Karabo bridge tutorial

- The Karabo bridge is based on ZeroMQ and streams data out of the control system for quick online analysis. We have set it up for the Remi experiments using Philipps Metro online tools. This is why it can also be called the Metro bridge or the ZeroMQ bridge.

- The bridge can be found SQS topic in the following sub project: AMAIN/ZMQ_BRIDGE/SQS_METRO. There are two devices, the train matcher SQS_REMI_METRO/DATA/TRAIN_MATCHER and the bridge SQS_REMI_METRO/DATA/BRIDGE. The train matcher device is collecting the data from the data sources and matching it using trainIDs. Then it is sending the data forward to the bridge device, which is sending the data to the online cluster. See att 1 for the devices.

- Note that there is another bridge calles SQS_AQS_VMIS/CAM/PHSCICAM_BRIDGE. This is currently not used and should be deactivated, or better shut down.

- The configuration for the bridge is, at least from our side, straight forward:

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
When the train matcher is running, it should show a processing rate and the last trainID. See attachment 3.

- Summary: Start all data sources, start DAQ (Monitor Data), then the train matcher and the bridge should run and update parameters. If something is wrong it might help to restart the train matcher or bridge devices.