# XFEL Infrastructure

## Overview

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

There is an experiment directory from which the folders `usr` and `raw` are in sync on both clusters. `scratch` is not synced, *the user home directories are not synced!*

![XFEL_dataflow__2_](/uploads/9a54920d05a5b2a385daf46b890f109f/XFEL_dataflow__2_.png)

## The Data

Data from the experiments are stored on the online and maxwell server. The folder structure is identical on both clusters. 

`/gpfs/exfel/exp/SQS/201802/p002150/` <br>
In this case `201802` is the proposal call and `p002150` is the proposal number. These numbers have to be replaced with the numbers corresponding to the respective experiment.


## Some important URLS <br> 
git https://in.xfel.eu/gitlab  <br>
elog https://in.xfel.eu/elog  <br>
Metadata Catalogue MyMDC https://in.xfel.eu/metadata/ <br>
Readthedocs https://in.xfel.eu/readthedocs/