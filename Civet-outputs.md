The original set of 39,207 CIVET outputs of the UK Biobank was constructed for participants with **session 2** scans.
We have just added 4,533 CIVET outputs for the participants with **session 3** scans.

The data are available to access, visualize and process through [CBRAIN](https://cbrain.ca/) but also with the [LORIS DQT](https://ukbb.loris.ca/).

### 1. Access the CIVET outputs in [CBRAIN](https://cbrain.ca/)

CIVET outputs data are directly available to vizualize and process in CBRAIN under the project NeuroHub-UK-Biobank.

From the project page, select the NeuroHub-UK-Biobank, and go to Files. Then you can filter by type of files and search by name (**ses2**/**ses3**)

<kbd>![image](https://user-images.githubusercontent.com/115739667/231553873-c49510f5-c0c3-4a10-99d7-f978ffef4842.png)<kbd/>

<kbd>![image](https://user-images.githubusercontent.com/115739667/231554225-81880d16-5878-4754-8201-be4fa3e2e866.png)<kbd/>

### 2. Query CIVET outputs with [LORIS DQT](https://ukbb.loris.ca/)

You can directly query CIVET outputs with the LORIS DQT.
The same way you query UK Biobank data, you can now query CIVET OUTPUTs data. 

**Note**: currently, only `ses-2` files are available in the DQT from `drvd1`.

The CIVET OUTPUTS is available under the following category:

<kbd>![image](https://github.com/neurohub/neurohub_documentation/assets/115739667/660a548d-06ac-4d18-87e4-6e33308c9527)
</kbd>

#### CIVET OUTPUTS DQT PROCESS

* Log in to the [LORIS DQT](https://ukbb.loris.ca/) and Create or Load an existing query

<kbd>![image](https://user-images.githubusercontent.com/115739667/231824725-77a73988-5eb2-45ed-ac1b-9b895aa4a8ae.png)</kbd>

* Type the category of your query: civet (_civet_outputs__0_1 _will pop out automatically)

<kbd>![image](https://user-images.githubusercontent.com/115739667/231826217-6a66aed7-9e40-4fa7-9b8e-0577f556b651.png)</kbd>

* Click on _collection_filename_ and select **drvd1** and the instances from the file collection of CIVET OUTPUTS you are interested :

<kbd>![image](https://github.com/neurohub/neurohub_documentation/assets/115739667/8def29d9-017d-4dcc-874f-fcb577632d5b)</kbd>

* Define filter(s) and add rule(s)

<kbd>![image](https://user-images.githubusercontent.com/115739667/231829746-773ad33a-608d-4420-bf27-9751a26c090e.png)</kbd>

* Run Query

Click on _Run Query_ and select your preference as **Cross-sectional** or **Longitudinal**

<kbd>![image](https://user-images.githubusercontent.com/115739667/231830398-95b2289e-c27d-4432-89da-a67a468486fe.png)</kbd>

The results will show up as below:

<kbd>![image](https://github.com/neurohub/neurohub_documentation/assets/115739667/9dba10a1-c743-4534-992e-2f21aeefada3)</kbd>

* Export the Query

Once the query is complete, you can download the results in a CSV table or export the results to CBRAIN with the API (refer to [Example#3 Export Data to Neurohub](2.4.LORIS-Data-Query-Tool-(DQT)#example-3-export-data-to-neurohub)).
Please choose to export as **Civet outputs**.

<kbd>![image](https://github.com/neurohub/neurohub_documentation/assets/115739667/ba37789f-4804-4362-a927-04f7bf223ae4)</kbd>

<kbd>![image](https://github.com/neurohub/neurohub_documentation/assets/115739667/0ed02369-825e-4592-85ed-0c3df51fd0b7)</kbd>

**NOTE**: The CBRAIN file list created will be automatically saved in your default private project. If preferred, you have the option to move it to any other of your project.

<kbd>![image](https://user-images.githubusercontent.com/115739667/231844246-24c4dd98-981a-4bc8-9aff-c7244df95012.png)</kbd>

* To view the CIVET OUTPUTS file, please click on the subject link:

<kbd>![image](https://github.com/neurohub/neurohub_documentation/assets/115739667/58e70294-3951-4d0f-b0b1-42d0128e164e)</kbd>

* You can visualize directly the CIVET OUTPUTS on the browser by changing the view and selecting _Surface viewer_:

<kbd>![image](https://user-images.githubusercontent.com/115739667/231847622-99960eb3-4d07-4652-9b4b-bd799b6a1da6.png)</kbd>

<kbd>![image](https://user-images.githubusercontent.com/115739667/231847903-3821b916-f1ae-4bbe-8fc0-ecd1dd5aad41.png)</kbd>