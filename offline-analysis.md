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

## Hit finder
The script
```
simple_hit_finder_V2.m
```
Finds hits in the pnccd data. It needs the number of the run and the corresponding background run. The background run should be located in the database files; as soon as
```
load_and_save_backgrounds_add.m
```
was used once for the given background run.
The script finds the hits using the function **find_hits_hist.m** and then looks for massive ionizing particles with **is_MIP.m**. For these two parts of the hit finders, the two parameters fac_hit and *mip_th* are important. A smaller *fac_hit* means a more sensitive hit finding. A small *mip_th* means a smaller threshold to identify hits as MIPs (care: if it is too small, hits may be classified as MIPs).

Afterwards it plots the hits and saves the trainIDs of the hits into the database (*save_db_flag*). Therefore the ID of the dark run is needed to ensure database completeness. In addition, the script can save the pnncd data of hits as .mat files (*save_mat_flag*).


## Load and save hits
The script
```
load_and_save_images.m
```
Exports all hits from the list *runs_to_export* into the path *image_save_path* as .png files from the database. For plotting, the colorbar limit *clim_lo* and *clim_hi* as well as the *gap_size* (in mm) have to be specified.

## Radial integral
```
[radiusAxis,radiusInt] = get_radial_integral(imgInt,imgMask,minval,center,nrad)
```
This function calculates the radial integral of a scattering image *imtInt*. And gives back the radius axis in pixels.
*  *imtMask* Is a mask to mask unwanted areas for the integration. Areas that are zero get cut away, areas that are one will be used. Also one can use the function **mask_from_img** to calculate a mask from an image.
*  *minval* is the minimum value used for radial integration. Everything below it is set to zero.
*  *center* is the center of the image
*  *nrad* is the number of ticks of the radial axis