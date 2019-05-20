# EPI TOOLS > Quality assurance

Tools for EPI quality assurance, including SNR and stability estimates, based on the FBIRN protocol.     

## Goals and usage

Temporal stability is assessed from EPI data acquired on phantom. SNR and temporal SNR, signal drift and signal correlation are derived and prove to be key parameters in monitoring a scanner's performance over time, comparing scanners and acquisition protocols, checking for interference with new equipment in the scanner room and detecting hardware problems early.


## Acquisition procedure

The QA can be repeated for several hardware configurations (various coils, scanners, additional equipment, ...) and various EPI protocols, according to your own needs. A standard QA run flows as follows:

- 10 minutes acquisiton of EPI images
- 5 additional volumes acquires without RF pulses (noise measurement).

The data are acquired preferably on an agar gel phantom. Phantoms filled with liquid are not recommended, since the fluid movements will spoil the stability purpose of the test.

## Processing the data

## Results and interpretation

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
 

