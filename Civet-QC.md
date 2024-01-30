The [Computational Brain Anatomy Laboratory](https://www.cobralab.ca/) at the Douglas Institute has done tremendous manual Civet OUTPUT Quality Control for UK BioBank 40,000 users.

The data are now available on NeuroHub for our users as part of the project NeuroHub-UK-Biobank.

The rating guidelines can be found here.
[https://github.com/CoBrALab/documentation/wiki/CIVET-Quality-Control-Guidelines](https://can01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fgithub.com%2FCoBrALab%2Fdocumentation%2Fwiki%2FCIVET-Quality-Control-Guidelines&data=05%7C01%7Cxuan.m.pham%40mcgill.ca%7C7c0e0e6b76a04908b7c008dbcf500751%7Ccd31967152e74a68afa9fcf8f89f09ea%7C0%7C0%7C638331715030232920%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=ZrDGIeMSl8C9IaddE%2BkcTtdp6KEaFz%2FAJmuRTnBNwy0%3D&reserved=0)
[https://github.com/CoBrALab/documentation/wiki/Motion-Quality-Control-(QC)-Manual](https://can01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fgithub.com%2FCoBrALab%2Fdocumentation%2Fwiki%2FMotion-Quality-Control-(QC)-Manual&data=05%7C01%7Cxuan.m.pham%40mcgill.ca%7C7c0e0e6b76a04908b7c008dbcf500751%7Ccd31967152e74a68afa9fcf8f89f09ea%7C0%7C0%7C638331715030389133%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=xeBGsg29IdET4LTBMhqIIZ39torEhUcdR2g6rPvs1WE%3D&reserved=0)

### 1. Access the CIVET Manual QC (Quality Control) in [CBRAIN](https://cbrain.ca/)

current manual QC DB.

Mapping is
0 - fail
1 - marginal
2 - pass



(Note scales have been inverted and merged as needed to match above)

Columns for motion in T1s
t1w_motion_olivier
t1w_motion_manuela
t1w_motion_grace
t1w_motion_daniela

Columns for motion in FLAIR
flair_motion_daniela
flair_motion_olivier

CIVET output evaluation
civet_manuela
civet_grace

Names correspond to which individual did the QC work, there are overlapping and non-overlapping subjects.


CIVET Manual QC data are directly available to visualize and process in CBRAIN under the project NeuroHub-UK-Biobank.

From the project page, select the NeuroHub-UK-Biobank, go to Files and filter by type of files: CIVET output

<kbd>![image](https://github.com/neurohub/neurohub_documentation/assets/115739667/cbfbeba0-b59a-4e70-b97a-6969c5a6339e)</kbd>

From the CIVET output files, you can select the Manual QC of your choice: 

<kbd>![image](https://github.com/neurohub/neurohub_documentation/assets/115739667/25308c26-0878-4722-b79a-1439e1583fae)</kbd>



<img src= "https://user-images.githubusercontent.com/115739667/223515025-f546da2a-831c-4478-abec-4ae7f2db6942.png" width="50">**FILE NAME** 

* CIVET OUTPUTS `session 2` includes files whose names include **_ses-** and **ses2**.

Currently, a total of 38,201 + 988 files = 39,189.

* CIVET OUTPUTS `session 3`, currently a total of 4,532 files.
 
<kbd>![image](https://user-images.githubusercontent.com/115739667/231553873-c49510f5-c0c3-4a10-99d7-f978ffef4842.png)<kbd/>

<kbd>![image](https://user-images.githubusercontent.com/115739667/231554225-81880d16-5878-4754-8201-be4fa3e2e866.png)<kbd/>

### 2. Query CIVET outputs with [LORIS DQT](https://ukbb.loris.ca/)

CIVET outputs are now available to query with the LORIS DQT and export to NeuroHub. 

**Note**: currently, only `ses-2` session (drvd1) is available in the DQT to include derived data.

The CIVET outputs can be found under the following category with their filename as field (collection_filename).

<kbd>![image](https://github.com/neurohub/neurohub_documentation/assets/115739667/660a548d-06ac-4d18-87e4-6e33308c9527)
</kbd>

#### CIVET outputs DQT process

* Log in to the [LORIS DQT](https://ukbb.loris.ca/) and Create or Load an existing query

<kbd>![image](https://user-images.githubusercontent.com/115739667/231824725-77a73988-5eb2-45ed-ac1b-9b895aa4a8ae.png)</kbd>

* Type the category of your query: civet (_civet_outputs__0_1 _will pop out automatically)

<kbd>![image](https://user-images.githubusercontent.com/115739667/231826217-6a66aed7-9e40-4fa7-9b8e-0577f556b651.png)</kbd>

* Click on _collection_filename_ , select **drvd1** and the instances from the file collection you are interested in:

<kbd>![image](https://github.com/neurohub/neurohub_documentation/assets/115739667/8def29d9-017d-4dcc-874f-fcb577632d5b)</kbd>

* Define filter(s) and add rule(s)

<kbd>![image](https://user-images.githubusercontent.com/115739667/231829746-773ad33a-608d-4420-bf27-9751a26c090e.png)</kbd>

* Run Query

Click on _Run Query_ and select your preference as **Cross-sectional** or **Longitudinal**

<kbd>![image](https://user-images.githubusercontent.com/115739667/231830398-95b2289e-c27d-4432-89da-a67a468486fe.png)</kbd>

The results will show up as below:

<kbd>![image](https://github.com/neurohub/neurohub_documentation/assets/115739667/5fb3d61a-0b23-4cec-ac91-c765b075a1bb)</kbd>

* Export the Query

Once the query is complete, you can download the results in a CSV table or export the results to CBRAIN with the API (refer to [Example#3 Export Data to Neurohub](2.4.LORIS-Data-Query-Tool-(DQT)#example-3-export-data-to-neurohub)).
Please choose to export as **Civet outputs**.

<kbd>![image](https://github.com/neurohub/neurohub_documentation/assets/115739667/ba37789f-4804-4362-a927-04f7bf223ae4)</kbd>

The CIVET outputs CBRAIN List of files will be created instantaneously:
 
<kbd>![image](https://github.com/neurohub/neurohub_documentation/assets/115739667/84156f77-cee7-43bf-91c0-386e5be72f3f)
</kbd>

**NOTE**: The CBRAIN file list created will be automatically saved in your default private project. If preferred, you have the option to move it to any other of your project.

* To view the CIVET outputs file, please click on the Id file link:

<kbd>![image](https://github.com/neurohub/neurohub_documentation/assets/115739667/58e70294-3951-4d0f-b0b1-42d0128e164e)</kbd>

* You can visualize directly the CIVET outputs on the browser by changing the view and selecting _Surface viewer_:

<kbd>![image](https://user-images.githubusercontent.com/115739667/231847622-99960eb3-4d07-4652-9b4b-bd799b6a1da6.png)</kbd>

<kbd>![image](https://user-images.githubusercontent.com/115739667/231847903-3821b916-f1ae-4bbe-8fc0-ecd1dd5aad41.png)</kbd>