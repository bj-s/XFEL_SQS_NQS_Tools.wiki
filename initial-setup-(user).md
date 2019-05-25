# General Info

There are two servers / clusters in separate networks, where the analysis is done on. (ONC for online analysis and maxwell for offline and semi-online analysis)

There is an experiment directory from which the folders `usr` and `raw` are in sync on both clusters. `scratch` is not synced, *the user home directories are not synced!**


To access the online servers from control PCs  
```
ssh USER@exflonc##
```
'##' can be 30-36 during beamtime, 36 at all times (SQS)

access to (offline) maxwell server from internet PC
```
ssh USER@bastion.desy.de
ssh max-exfl
```

# Setup the Code
Everybody is supposed to have his/her own working copy of the code, that can be synced via push and pull from the xfel gitlab repository.

## Get the Code

A good idea might be to set up a directory for code in the home folder and load the code there:
```
cd ~
mkdir code
cd code
```
Load code there for the first time

```
git clone https://git.xfel.eu/gitlab/SQS/XFEL_SQS_NQS_Tools.git
```

This will create a sub directory `XFEL_SQS_NQS_Tools` where the code is located.

Changing the directory to that folder `cd XFEL_SQS_NQS_Tools` will enable usage of git commands to manage the code. (sharing you new code with others, get the latest version from the code)

Turn on saving of credentials indefinitely from next login on

```
git config credential.helper store
```

Therefore see ...

## Prepare to run the code

To be able to use the code you need to install the python module from the git. As of now (21.05.19) this is called 
>  sqs_nqs_tools

Also, the anaconda module needs to be loaded

### Load anaconda
This needs to be done after each new login / for each opened shell seperately. See recommendation / ideas section for automization.

Execute the following command in the shell:
```
module load anaconda3/5.2
```

### Install python module and scripts

*  Go to code directory
*  Make INSTALL.sh executable - `chmod +x INSTALL.sh`
*  Execute INSTALL.sh - `./INSTALL.sh`

# Recommendations / Ideas 

## .zshrc

Automatize some things when opening a new shell. Therefore you can add to the end of file ~/.zshrc:

### Aliases for most used directories 

last line: personal directory where git was cloned to (may need to be changed)

```
alias goexp="cd /gpfs/exfel/exp/SQS/201802/p002195/"
alias goraw="cd /gpfs/exfel/exp/SQS/201802/p002195/raw/"
alias gousr="cd /gpfs/exfel/exp/SQS/201802/p002195/usr/"
alias goscratch="cd /gpfs/exfel/exp/SQS/201802/p002195/scratch/"
alias gocode="cd ~/code/XFEL_SQS_NQS_Tools"
```
you then change directory to eg experiment directory just by calling `goexp`

### Automatically load anaconda3 module
```
module load anaconda3/5.2
```

### Apply Changes

To make changes effective you need to run `source ~/.zshrc`.
Please note that these steps have to be done twice - once on maxwell and once on ONC since personal directories are not in sync
