Cell Ranger's pipelines analyze sequencing data produced from Chromium Single Cell Gene Expression. 
To know more about Cell Ranger please visit [10xgenomics](https://support.10xgenomics.com/single-cell-gene-expression/software/pipelines/latest/what-is-cell-ranger)!

This section gives you a step-by-step process of the [Cellranger count](https://support.10xgenomics.com/single-cell-gene-expression/software/pipelines/latest/using/count) tool.

## 1. Create YOUR project 

* Select _Create Project_

<kbd>![image](https://user-images.githubusercontent.com/115739667/234963069-b12b289b-43aa-4f52-8bb6-71a9d6096e5a.png)</kbd> 

A new window will pop up, allowing you to enter the name and description of your project 

<kbd>![image](https://user-images.githubusercontent.com/115739667/234963333-6819c164-09f2-4779-bf6f-bb2fd1ae4d16.png)</kbd>

* Click Create
* CBRAIN will confirm the project creation 
* The new project will be available on your Projects list view
* You can invite others to join by clicking on _Edit_ 

<kbd>![Screenshot 2023-04-27 at 2 55 13 PM](https://user-images.githubusercontent.com/115739667/234964476-74913960-171f-493e-9ae2-8fb42908e5cd.png)</kbd>

<kbd>![image](https://user-images.githubusercontent.com/115739667/234964772-e9dfd5d4-064b-42a4-bbb3-4c0e2049d338.png)</kbd>

## 2. Upload your file(s) to CBRAIN 

There are four ways to [Transfer data](How-to-Transfer-files) in and out of CBRAIN:
* Transfer files [one by one](Upload-files-one-by-one) using the Web browser (works only for small files)
* Upload or download files using a [SFTP](Upload-files-all-at-once-with-SFTP-server) client to a special Data Provider
* Ask the CBRAIN admins to configure one or several Data Providers directly on a user's machine or at a user's lab.
* [[Configure a private data provider]]

## 3. Launch Cellranger count task

* Select a [FASTQ](https://en.wikipedia.org/wiki/FASTQ_format) collection

For the purpose of this tutorial, the data have been downloaded directly from [10xgenomics](https://support.10xgenomics.com/single-cell-gene-expression/software/pipelines/latest/using/tutorial_ct) and available [here](https://cf.10xgenomics.com/samples/cell-exp/3.0.0/pbmc_1k_v3/pbmc_1k_v3_fastqs.tar).

<kbd>![image](https://user-images.githubusercontent.com/115739667/234977275-2860c0a1-7c7e-4f4e-b536-abc84978c49d.png)</kbd>

Note: In most cases, more than one file is needed to run your Cellranger project. 
However, new collection creation will not be required if you only use one file. Simply select the file and launch the task as it is.

 * Launch 

Click on the Launch button, select the **tool**, **execution server** and the version then **Launch cellranger count**

<kbd>![image](https://github.com/xmpham/CBRAIN_USERGUIDE_PXM/assets/115739667/2506a922-7554-4f4a-bf71-aa15a2c99620)</kbd>

If you want to run a quick run test, we recommend selecting Converter-1 or Converter-2.

<kbd>![Screenshot 2023-05-25 at 3 07 06 PM](https://github.com/xmpham/CBRAIN_USERGUIDE_PXM/assets/115739667/d091d8f9-59ed-496b-afcd-71074ddab18b)</kbd>

<kbd>![image](https://github.com/xmpham/CBRAIN_USERGUIDE_PXM/assets/115739667/90150777-ac1d-415c-b8f0-4a56d4859564)</kbd>

* Task parameters settings

1. Choose the data provider where you want to save your results (for example MainStore)
2. Choose your project
3. Set up your Task parameters (transcription path and FASTQS data and prefix)

<kbd>![image](https://user-images.githubusercontent.com/115739667/234977064-6ffa608f-52ba-4930-858f-ed6d6db3343e.png)</kbd>

4. Click Start cellranger-count

Once the task is running, you will get a notification advising the task is launched

<kbd>![image](https://user-images.githubusercontent.com/115739667/235202748-812000e4-809c-44d4-bdfc-7e171d278647.png)</kbd>

<kbd>![image](https://user-images.githubusercontent.com/115739667/235206198-52a43758-437a-4e87-aa30-b5653b0f1fdc.png)</kbd>

Note: 2 tasks are created as they are 2 FASTQ files in the FASTQ collection.

* click on **Tasks** to monitor the status of your task(s)

<kbd>![image](https://user-images.githubusercontent.com/115739667/235203252-78fc05d9-dddc-4dc1-a589-75c21d385b52.png)</kbd>

* Once your task is completed (or failed), you will get a new notification

* Go back to your task (by clicking on the task name) where you can see the information of your task including the input and output results

<kbd>![image](https://user-images.githubusercontent.com/115739667/235205394-3e7e1b22-f483-482c-8b6f-9183caa176ff.png)</kbd>

* Click on the Output files to view your results

<kbd>![image](https://user-images.githubusercontent.com/115739667/234685323-7570b03b-cd16-48e2-be05-40f960dc0d82.png)</kbd>

<kbd>![image](https://user-images.githubusercontent.com/115739667/234685379-18d7257b-9dfc-4cf5-ad13-211607f53f26.png)</kbd>

* Expand the outs file, as an example click on the web_summary_html and you will see the Cell Ranger counts results of your task


 