fMRIPrep preprocessed data for all participants with imaging data are available to access through CBRAIN and Beluga. 
Preprocessing of the nearly 40k subjects has been completed using CBRAIN and the outputs have been packaged for user-level access.

**Prerequisite**: UK Biobank granted access is required to access the output data.

### 1. Access the fMRIPrep outputs in [CBRAIN](https://cbrain.ca/)

To access the outputs in CBRAIN, you will have to be a member of the project NeuroHub UK Biobank. 

* Go to the project tab and search for **NeuroHub-UK-Biobank** project.

<kbd>![image](https://github.com/neurohub/neurohub_documentation/assets/115739667/4793435b-e3b3-458f-891e-3356f28fb6cb)</kbd>

* Select the File Type _fMRIPrep Output_

The 37,732 fMRIPrep outputs will be displayed:
 
<kbd>![image](https://github.com/neurohub/neurohub_documentation/assets/115739667/6cf249d1-136c-47c7-b9e5-b7d391c123bd)</kbd>

<img src= "https://user-images.githubusercontent.com/115739667/223515025-f546da2a-831c-4478-abec-4ae7f2db6942.png" width="50">**Tips**:

If you are interested in extracting only specific files from the fMRIPrep outputs, consider running [SimpleFileExtractor](https://github.com/aces/cbrain/wiki/SimpleFileExtractor) in CBRAIN. As an example, you are looking into 20 fMRIPrep Ouputs but only need thickness and surface files, then you can select those 20 outputs and launch [SimpleFileExtractor](https://github.com/aces/cbrain/wiki/SimpleFileExtractor) directly in CBRAIN.

### 2. Access the fMRIPrep outputs in Beluga

The dataset is available on Beluga to UK Biobank users at the following path:

> /project/6008063/neurohub/ukbb/derivatives/fmriprep

#### How to access the fMRIPrep output data files

As advised in [section 5.2](5.2.Accessing-Imaging-Data), the imaging data is made available through a series of **SquashFS** files on the Beluga system of Alliance. These SquashFS files are filesystems and need to be mounted via an Apptainer container. 

More information about **SquashFS through Apptainer** can be found [here](https://github.com/aces/apptainer-squashfs-support).

Once you are in the `fmriprep` directory, please note each SquashFS file contains about 200 subjects.
To access the files, kindly follow the steps:

1. Load the Apptainer module on Beluga: `module load apptainer`
2. [Mounting a SquashFS file](https://github.com/neurohub/neurohub_documentation/wiki/5.2.Accessing-Imaging-Data#mounting-a-squashfs-file)   
      * Use the `--overlay `to mount files. The following will allow you to have a look at one file:

   `$ apptainer shell --overlay fmriprep_000_1xxxxx1-1xxxxx6.sqfs sing_squashfs.sif`    

      * To get multiple squashfs files you can `overlay` the files:

   `$ apptainer shell --overlay fmriprep_000_1xxxxx1-1xxxxx6.sqfs --overlay fmriprep_039_2xxxxx2-2xxxxx1.sqfs sing_squashfs.sif`

3. You can now look at the subjects, available under the path `/neurohub/ukbb/derivatives/fMRIPrep`
4. Type `exit` to quit the container.

<img src= "https://user-images.githubusercontent.com/115739667/223515025-f546da2a-831c-4478-abec-4ae7f2db6942.png" width="50">**Note**:

More information on how to access the files is provided directly under `fmriprep` folder in the `fmriprep_README.txt `file.