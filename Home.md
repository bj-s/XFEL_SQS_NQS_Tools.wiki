This module (XFEL_SQS_NQS_Tools) was developed at the European XFEL, SQS endstation, NQS instrument. It is supposed to help users deal with the data from the online stream and for analysis of the taken data, working on the maxwell offline cluster. 

The project originates (has been forked) from GitHub project skuschel/XFELMay2019. Significant contribution to that project has been made by M. Ware, S. Kuschel, C. Saladrigas et al. 

# General

## Terminology

Our terminology follows the terminology common at SQS

* Online Analysis: Analysis / mostly monitoring using the live data stream (~few seconds after event)

* Semi-Online Analysis or offline: Analysis at beamline using preprocessed h5 files (~few minutes after event)

* Offline Analysis: Analysis of data after the beamtime or at least some hours after data generation using the h5 files

## Software

The analysis is done with the help of a user-written python module called `sqs_nqs_tools`.

While the online analysis is based on scripts (see directory `scripts`), the semi-online and offline analysis is using jupyter notebooks (see directory `notebooks`). These notebooks are written in python aswell. 

In principle it is also possible to user jupyter notebooks with MATLAB2018b, as EuXFEL provides a kernel for it.

# Getting Started

## Setup

For initial setup per experiment see ...

For initial setup per user see [Initial Setup (User)](initial-setup-(user))

## GitLab / GitHub / Git

For beamline / experiment specific information / introduction see [Introduction git](Introduction---Git)

For a general introduction see https://guides.github.com/activities/hello-world/

## Online Analysis

Online analysis accesses the data stream via Karabo Bridge.

Various scripts based on python are available to monitor instruments while applying a fast first analysis.

**IMPORTANT : When you work with geany as a text editor to edit python files please tick the option "replace tabs with space"; This is located in Edit -> Preferences -> Files -> Saving files. Otherwise this will cause errors in exisiting files.**

More information can be found on the page [Online Analysis](online-analysis) and [Online Analysis in Browser](online-analysis-in-browser)

## Semi-Online / Offline Analysis

Based on jupyter notebooks. You can either access a jupyterhub server on maxwell server (not from control network) or launch a jupyterhub from an ONC node and access it from a control PCs browser.

For documentation of SQS NQS Tools semi-online and offline analysis see [Offline Analysis](offline-analysis)

Further, tools for matlab offline analysis using the ONC have been developed - see [Matlab Scripts](matlab-scripts) for details.

### Jupyter Notebooks

For a general introduction see [XFEL Workshop Jan 17](https://github.com/takluyver/jupyter-intro-xfel-jan17/blob/master/Index.ipynb)

You can access and run the jupyter notebooks from any internet connected PC there: http://max-jhub.desy.de

# Helpful Links

See also [XFEL May 2019 Wiki Page](old-contents)