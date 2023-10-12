fMRIPrep preprocessed data for all participants with imaging data are now available to access through CBRAIN and Beluga. 
Preprocessing of the nearly 40k subjects has been completed using CBRAIN and the outputs have been packaged for user-level access.

**Prerequisite**: You need to get granted access to the UK Biobank to access the outputs.

### 1. Access the fMRI outputs in [CBRAIN](https://cbrain.ca/)

* Go to the project tab and search for **NH-UKBB-FMRIPrep**

<kbd>![image](https://github.com/neurohub/neurohub_documentation/assets/115739667/8532c980-f8bc-4127-b563-3c8679c2d7d5)</kbd>

* Select the type of files: _fMRIPrep output_

You will then have access to the 37732 fMRIPrep outputs:
 
<kbd>![image](https://github.com/neurohub/neurohub_documentation/assets/115739667/06c9b32d-0be1-4b56-942f-c33f4a361638)</kbd>

### 2. Access the fMRI outputs in Beluga

The dataset is available on Beluga to UK Biobank users at the following path:

> /project/6008063/neurohub/ukbb/derivatives/fmriprep

#### How to access the fMRI output data files

As explained in [section 5.2](5.2.Accessing-Imaging-Data), the imaging data is made available through a series of SquashFS files on the Beluga system of Compute Canada. These SquashFS files are filesystems, and need to be mounted via a Singularity container. 

More information can be found [here](https://github.com/aces/sing-squashfs-support)