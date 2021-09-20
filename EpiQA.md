# EPI TOOLS > Quality assurance

Tools for EPI quality assurance, including SNR and stability estimates, based on the FBIRN protocol.     

## Goals and usage

Temporal stability is assessed from EPI data acquired on phantom. SNR and temporal SNR, signal drift and signal correlation are derived and prove to be key parameters in monitoring a scanner's performance over time, comparing scanners and acquisition protocols, checking for interference with new equipment in the scanner room and detecting hardware problems early.


## Acquisition procedure

The QA can be repeated for several hardware configurations (various coils, scanners, additional equipment, ...) and various EPI protocols, according to your own needs. A standard QA run flows as follows:

- 10 minutes acquisiton of EPI images
- 5 additional volumes acquires without RF pulses (noise measurement).

The data are acquired preferably on an agar gel phantom. Phantoms filled with liquid are not recommended, since the fluid movements will spoil the stability purpose of the test. If no agar gel phantom available, place the water phantom in place 30 minutes before starting the acquisition, to let the liquid stabilize. 

## Processing the data

### Manual procedure

![BatchEpiQA](uploads/723c751679273f9f01f9d84dfb934666/BatchEpiQA.png)

In SPM Batch GUI: 
- `SPM > Tools > MRI Quality > Configure`: provide configuration file to define working, results and archiving directories (not mandatory)
- `SPM > Tools > MRI Quality > EPI Tools > Quality assurance`: provide EPI time series, noise images, etc...

Then `Run`!

### Automated procedure

- Define a config file for processing automatically your data (again: working, results and archiving directories, plus additional source directory)
- Run `mriq_run_auto_qa(<my_autoqa_config_file.mat>)`

You may make this running automatically e.g. every week, if data are acquired on a weekly basis

## Results and interpretation

Refer to Friedman and Glover (see below) and to references cited in `epi\qa\qa_snr_mb.m`.

## Evolution over time and QA report

![BatchEpiQAReport](uploads/574855741836d7b9b6db260478e5dff2/BatchEpiQAReport.png)

Results saved over time can be compiled as a time course using `SPM > Tools > MRI Quality > EPI Tools > Quality report` and selecting manually the results to be compiled. Results can be filtered according to scanner and/or coil. Customization can be necessary and will require editing the `epi\qa\mriq_run_epi_qareport.m` script.

## References
### Contributors

- Nikolaus Weiskopf, MPI, Leipzig
- Chloe Hutton, WTCN UCL, London
- Oliver Josephs, WTCN UCL, London
- Evelyne Balteau, CRC, Liège

### Bibliography

*Please always cite the following reference when using the MRI quality toolbox !*

- Friedman L and Glover G (2006) Report on a Multicenter fMRI Quality Assurance
Protocol, *JMRI* 23:827–839.