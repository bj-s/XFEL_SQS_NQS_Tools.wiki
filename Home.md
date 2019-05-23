The project originates (has been forked) from GitHub project skuschel/XFELMay2019. Significant contribution to that project has been made by M. Ware, S. Kuschel, C. Saladrigas et al. 

# General

## Terminology

Our terminology follows the terminology common at SQS

* Online Analysis: Analysis / mostly monitoring using the live data stream (~few seconds after event)

* Semi-Online Analysis: Analysis at beamline using preprocessed h5 files (~few minutes after event)

* Offline Analysis: Analysis of data after the beamtime or at least some hours after data generation using the h5 files

# Getting Started

## Setup

For initial setup per experiment see ...

For initial setup per user see [Initial Setup (User)](initial-setup-(user))

## GitLab / GitHub / Git

For a general introduction see ...

For beamline / experiment specific information / introduction see [Introduction git](Introduction---Git)

## Online Analysis

Online analysis accesses the data stream via Karabo Bridge.

Various scripts based on python are available to monitor instruments while applying a fast first analysis.

**IMPORTANT : When you work with geany as a text editor to edit python files please tick the option "replace tabs with space"; This is located in Edit -> Preferences -> Files -> Saving files. Otherwise this will cause errors in exisiting files.**

More information can be found on the page [Online Analysis](online-analysis)

## Semi-Online Analysis

Based on jupyter notebooks. Not directly accessible from control pcs.

http://max-jhub.desy.de

### Jupyter Notebooks

For a general introduction see [XFEL Workshop Jan 17](https://github.com/takluyver/jupyter-intro-xfel-jan17/blob/master/Index.ipynb)

See ...

# Helpful Links

See also [XFEL May 2019 Wiki Page](old-contents)