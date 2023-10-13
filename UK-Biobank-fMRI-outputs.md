fMRIPrep preprocessed data for all participants with imaging data are available to access through CBRAIN and Beluga. 
Preprocessing of the nearly 40k subjects has been completed using CBRAIN and the outputs have been packaged for user-level access.

**Prerequisite**: UK Biobank granted access is required to access the output data.

### 1. Access the fMRI outputs in [CBRAIN](https://cbrain.ca/)

* Go to the project tab and search for **NH-UKBB-FMRIPrep** project.

<kbd>![image](https://github.com/neurohub/neurohub_documentation/assets/115739667/8532c980-f8bc-4127-b563-3c8679c2d7d5)</kbd>

* Select the type of files _fMRIPrep output_

37732 fMRIPrep outputs will be displayed:
 
<kbd>![image](https://github.com/neurohub/neurohub_documentation/assets/115739667/06c9b32d-0be1-4b56-942f-c33f4a361638)</kbd>

<img src= "https://user-images.githubusercontent.com/115739667/223515025-f546da2a-831c-4478-abec-4ae7f2db6942.png" width="50">**Tips**:

If you are interested in extracting only specific files from the fMRI outputs, consider running [SimpleFileExtractor](https://github.com/aces/cbrain/wiki/SimpleFileExtractor) in CBRAIN. As an example, you are looking into 20 fMRI Ouputs but only need thickness and surface files, then you can select those 20 Outputs and launch [SimpleFileExtractor](https://github.com/aces/cbrain/wiki/SimpleFileExtractor) directly in CBRAIN.

### 2. Access the fMRI outputs in Beluga

The dataset is available on Beluga to UK Biobank users at the following path:

> /project/6008063/neurohub/ukbb/derivatives/fmriprep

#### How to access the fMRI output data files

As explained in [section 5.2](5.2.Accessing-Imaging-Data), the imaging data is made available through a series of SquashFS files on the Beluga system of Alliance. These SquashFS files are filesystems, and need to be mounted via an Apptainer container. 

More information about SquashFS through Apptainer can be found [here](https://github.com/aces/sing-squashfs-support).

Once you are in the `fmri` directory, please note each SquashFS file contains about 200 subjects.
To access the files, kindly follow the steps:

1. Load the Apptainer module on Beluga: `module load apptainer-suid`
2. [Mounting a SquashFS file](https://github.com/neurohub/neurohub_documentation/wiki/5.2.Accessing-Imaging-Data#mounting-a-squashfs-file)   
      * Use the `--overlay `to mount files. The following will allow you to have a look at one file:

   `$ apptainer shell --overlay fmriprep_000_1xxxxx1-1xxxxx6.sqfs sing_squashfs.sif`    

      * To get multiple squashfs files you can `overlay` the files:

   `$ apptainer shell --overlay fmriprep_000_1xxxxx1-1xxxxx6.sqfs --overlay fmriprep_039_2xxxxx2-2xxxxx1.sqfs sing_squashfs.sif`

3. You can now look at the subjects, available under the path `/neurohub/ukbb/derivatives/fMRIPrep`
4. Exit to quit the container.

<img src= "https://user-images.githubusercontent.com/115739667/223515025-f546da2a-831c-4478-abec-4ae7f2db6942.png" width="50">**Note**:

More information on how to access the files is provided under `fMRI` in the `README `file.