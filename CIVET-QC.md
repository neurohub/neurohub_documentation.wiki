The [Computational Brain Anatomy Laboratory](https://www.cobralab.ca/) at the Douglas Institute has done tremendous manual CIVET Output QC (Quality Control) for UK BioBank 40,000 users.

The data are now available on NeuroHub, for members of the project `NeuroHub-UK-Biobank.`

The [Computational Brain Anatomy Laboratory](https://www.cobralab.ca/) provided the rating guidelines, available [here](https://github.com/CoBrALab/documentation/wiki/Motion-Quality-Control-(QC)-Manual) for reference.

### 1. Access the CIVET Manual QC (Quality Control) in [CBRAIN](https://cbrain.ca/)

CIVET Manual QC data are directly available to visualize and process in CBRAIN under the project `NeuroHub-UK-Biobank`.

From the project page, select the NeuroHub-UK-Biobank, go to Files and filter by type of files: _Civet Output_

<kbd>![image](https://github.com/neurohub/neurohub_documentation/assets/115739667/d7bc2457-0e60-485f-a97c-69fea77eb55a)
</kbd>

From the CIVET output files, click on `Tags` and the list of manual CIVET QC will drop down.
From that list, select the CIVET QC of your choice. 

<img src= "https://user-images.githubusercontent.com/115739667/223515025-f546da2a-831c-4478-abec-4ae7f2db6942.png" width="50"> **NOTE**:
Names (Olivier, Grace, Manuella..) correspond to which individual did the QC work, there are overlapping and non-overlapping subjects.

<kbd>![image](https://github.com/neurohub/neurohub_documentation/assets/115739667/25308c26-0878-4722-b79a-1439e1583fae)</kbd>

### 2. Query CIVET Outputs with [LORIS DQT](https://ukbb.loris.ca/) (**Available soon**)

**Note**: currently, only `ses-2` session (drvd1) is available in the DQT to include derived data.

The CIVET outputs can be found under the following category with their filename as field (collection_filename).

#### CIVET manual QC DQT process

* Log in to the [LORIS DQT](https://ukbb.loris.ca/) and Create or Load an existing query

<kbd>![image](https://user-images.githubusercontent.com/115739667/231824725-77a73988-5eb2-45ed-ac1b-9b895aa4a8ae.png)</kbd>

* Type the category of your query: civet (_civet_outputs__0_1 _will pop out automatically)

