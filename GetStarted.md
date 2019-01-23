###### [Back to home page](Home)

# Get started 

## Content    

[SOFTWARE REQUIREMENTS](#software-requirements)     
[INSTALL THE TOOLBOX](#install-the-toolbox)     
[FIRST TEST](#very-first-test)     
 
## Software requirements

### Matlab 

You'll need Matlab to run the MRI quality toolbox. Matlab versions from release R2012b (MATLAB 8.0) and more recent ones have been used to develop and test the software. Earlier versions are not supported.

### SPM

The MRI quality toolbox relies on SPM functionalities and has been developed based on [SPM12 (version 12.3 - r6906)](http://www.fil.ion.ucl.ac.uk/spm/software/spm12/). It is recommended to have the latest release of SPM at hand [(see new version)](http://www.fil.ion.ucl.ac.uk/spm/software/spm12/), and make sure you added the SPM root directory to your Matlab Path. In particular, Philips data won't be properly rescaled before SPM version 12.5 - r7487 (see Chenevert et al. 2014).

### hMRI toolbox & metadata functionalities

The MRI quality toolbox relies on the metadata functionalities as implemented for the [hMRI toolbox](http://hmri.info). You must have the hMRI toolbox installed to run the MRI quality toolbox. [Installation instructions](https://github.molgen.mpg.de/hMRI-group/Toolbox/wiki/GetStarted) are provided on the [hMRI toolbox wiki pages](https://github.molgen.mpg.de/hMRI-group/Toolbox/wiki).

## Install the toolbox

It is recommended to clone the MRIquality repository and keep your version regularly up-to-date. 
This can be fiddly if the toolbox has to be copied into the SPM/toolbox directory.
We provide a simple way to make the toolbox available while keeping it in a folder outside the SPM folder.
Just follow the instructions below!

NOTE: see the [git documentation pages](https://git-scm.com/doc) to get started with git if you are new to it.

### Clone the repository

The following command (git command line) will create an `MRIquality` toolbox directory in the current directory and clone 
the toolbox repository within that directory:     

```
git clone https://github.com/CyclotronResearchCentre/MRIquality.git MRIquality
```

### Redirection script

- Copy the `MRIquality/install/MRIquality` directory (containing the `tbx_cfg_mriq_redirect.m` file) to `<path-to-your-spm>/toolbox`
- Add the path to the full implementation of the MRIquality toolbox (the one you just cloned) to your Matlab Path.

### Very first test

- Start Matlab and the SPM (fMRI) user interface: `spm fmri`,        
- start the Batch GUI (Batch button in the SPM Menu),     
- check whether you can access the MRI Quality tools: `SPM > Tools > MRI Quality`

