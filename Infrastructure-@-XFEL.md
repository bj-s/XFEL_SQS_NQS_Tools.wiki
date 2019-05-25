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