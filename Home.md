# QC NM Center of Rotation module for Siemens Symbia and Intevo cameras

## Summary
This module analyzes the Siemens auto-QC images for the Head Alignment and Multi Head Registration protocols.

## Status
Not released.

## Dependencies
### Packages (apt/yum)

None

### Packages (pip)
* numpy
* scipy
* pydicom
* scikit-image
* matplotlib

## Acquisition protocol
Use standard Siemens QC protocol for Head Alignment Verification / Calibration or Multi Head Registration


## Selector


### input data
The analysis module expects a dicom_series: images of both detectors are combined in a multi-frame dicom file (1 instance)

### config

The config describes 3 different actions for the module:

* **acqdatetime** Extracts the correct data/time for the analysed dicom file. Does not take any parameters.
* **header_series** Extracts the Collimator name from the dicom header based on the collimator ID.
* **qc_series** The actual image analysis. 

### meta


### rules


## Analysis
### Axial Shift
### Center of rotation
### System resolution at 20cm

## Results
<FIXME!>