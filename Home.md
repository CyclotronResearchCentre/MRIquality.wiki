###### [Back to home page](Home)

# MRI quality tools - Wiki

The MRI quality toolbox is a collection of tools for routine quality assurance (QA) and post-acquisition quality control (QC) in MRI. They are currently mainly oriented towards EPI images (fMRI and DWI). Implemented initially as stand-alone scripts for various purposes, they are now taking advantage of the SPM framework and are gathered as a toolbox for more convenience and reusability. The modular structure of the toolbox makes it possible to extend it with new features and modules.

## About the wiki

This wiki is a collection of documentation and information about using the MRI quality toolbox. It is 
an on-going project that will be updated regularly. *Please do not print these pages. This online Wiki is meant to be browsed online!!* 

## Content

**[GET STARTED](GetStarted)**    
Dependencies and instructions to install the toolbox. 

**[CONFIGURE](Configure)**     
To configure input, output, results, working and archiving directories.

**[EPI TOOLS > Quality assurance](EpiQA)**     
Tools for EPI quality assurance, including SNR and stability estimates, based on the FBIRN protocol.

**[EPI TOOLS > Quality control > Sequential check](EpiQCSeqCheck)**     
Sequential display of EPI series to detect spikes, artefacts and head movements. Suitable for fMRI time series, resting-state, diffusion-weighted images.

**[EPI TOOLS > Quality control > Spike check (and correct)](EpiQCSpike)**     
Spike and outlier detection, optional (basic) spike correction.
Automated procedure for spike and outlier detection, optional (basic) spike correction to reduce the spurious variance introduced by spikes in an fMRI time series.

![MRIquality_BatchTree](uploads/437904e1af7117cebe87179e05a059d8/MRIquality_BatchTree.png)