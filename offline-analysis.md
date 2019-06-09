# Setup

2 options
## Working on an internet connected PC
use http://max-jhub.desy.de
## Working on control network pc
open a terminal and do the following
```
ssh [user]@exflonc[nr]
jupyterhub
```
open a browser on control network pc and type URL:
```
exflonc[nr]:8000
```
login with upex credentials. This can be used only by one  user at a time. If another user wants to start jupyterhub on the same node - he/she maybe has to specify an alternative port. You can start working on the notebook. Ignore the outputs you get in the terminal window that has been opened in the beginning.

# Introduction

see Jupyter notebook `SQS_NQS_Tools offline intro.ipynb`. 

Tells also how to work with tof data.



# Matlab Scripts
In the following, the so far available Matlab scripts for offline analysis are listed and briefly explained.

## General
```
path = get_path(instrument_cycle, proposal_nr, location, run);
```
Returns the path to the current run for given instrument cycle, proposal number, run number and a specified data location (e.g. location = 'raw' or 'proc').


## PNCCD scripts
```
pnccd = pnccd_read(path)
pnccd = pnccd_read(path, 'files', files)
pnccd = pnccd_read(path, 'trainId', trainId)
```
Returns all pnccd images contained in the specified path or only the images in the specified files or images for given trainIds. The returned structure includes a 1024x1024xN object of the images and a list of the respective trainIds. All images are transposed to match the orientation of the images in the online analysis tools.


## TOF scripts
```
tof = tof_read(path)
```
Returns all tof traces in the specified path. The returned structure includes a 1024xN object of the images and a list of the respective trainIds.

