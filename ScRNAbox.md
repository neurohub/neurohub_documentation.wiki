ScRNAbox is a single-cell RNA sequencing (scRNAseq) pipeline specifically designed for analyzing data under a High-Performance Computing (HPC) systems using the [Slurm Workload Manager](https://slurm.schedmd.com/). The scRNAbox pipeline leverages the Seurat v4 framework and incorporates eight analytical steps into a comprehensive scRNAseq analysis that provides the foundation for further investigations. The eight analytical steps are outlined below.

More information can be found on the [ScrNabox tool page](https://neurobioinfo.github.io/scrnabox/site/).

For this example, we used the tutorial available on the [ScrNabox](https://neurobioinfo.github.io/scrnabox/site/Dataset1/). It illustrates the steps taken to analyze the midbrain dataset ([Smajic et al. 2022](https://academic.oup.com/brain/article/145/3/964/6469020)) that was presented in the [pre-print manuscript](https://www.biorxiv.org/content/10.1101/2023.11.13.566851v1). This dataset describes single-nuclei transcriptomes from the post-mortem midbrains of five individuals with Parkinson’s disease (PD) and six controls sequenced separately.

* To create your project and upload your files, please follow steps 1 and 2 from the [Cell Ranger Count](https://github.com/neurohub/neurohub_documentation/wiki/Cellranger-Count) illustrated in the previous section.

* For more information about [Downloading the midbrain dataset](https://neurobioinfo.github.io/scrnabox/site/midbrain_download/), please visit their documentation.

## Launch ScRNAbox task

File requirement: file(s) has to be registered as a [FASTQ](https://en.wikipedia.org/wiki/FASTQ_format) collection and follow the [FASTQ file naming convention](https://support.10xgenomics.com/single-cell-gene-expression/software/pipelines/latest/using/fastq-input).

### File(s) selection

From the _Files_ tab, select the required file(s) and click _launch_.

<kbd>![image](https://github.com/neurohub/neurohub_documentation/assets/115739667/490db55e-2a53-4d0f-b9f6-6a2a44420bbc)
</kbd>

### Tool selection

From the tool box, select the **tool**, **execution server** and the version then **Launch scRNABbox count**

If you want to run a quick run test, we recommend selecting Converter-1 or Converter-2.

<kbd>![image](https://github.com/neurohub/neurohub_documentation/assets/115739667/70b012c7-092b-44d9-9df9-602f47a900b4)
</kbd>

###  Task control setting

1. Choose the data provider where you want to save your results (for example MainStore)
2. Choose your project
3. Set up your Task parameters 

<kbd>![image](https://github.com/neurohub/neurohub_documentation/assets/115739667/c513949a-2eef-43b6-97fe-4e420fe36a51)
<kbd/>

###  Task parameters setting

**Notes:**

* For this exercise, we will go through steps 1-2
* The task parameters values follow the [ScrNabox github page](https://neurobioinfo.github.io/scrnabox/site/Dataset1/) tutorial
* Every option marked with a red asterisk is mandatory.

<kbd>![image](https://github.com/neurohub/neurohub_documentation/assets/115739667/e99f983f-9fce-4c28-a48c-24c3396c6f10)</kbd>

* Step 1

<kbd>![image](https://github.com/neurohub/neurohub_documentation/assets/115739667/969d7b99-35e0-46ef-9f90-e25d0f0e546c)<kbd/>

<kbd>![image](https://github.com/neurohub/neurohub_documentation/assets/115739667/36c802b4-9b18-4a11-9b26-59e1288c9ad0)<kbd/>

* Step 2

<kbd>![image](https://github.com/neurohub/neurohub_documentation/assets/115739667/ac0a4b14-c79f-4567-8e87-2cedc01481da)<kbd/>

## Task results

* Click on **Tasks** to monitor the status of your task(s)

* Once your task is completed (or failed), you will get a new notification

<kbd>![image](https://github.com/neurohub/neurohub_documentation/assets/115739667/f4691e3c-9d2d-43de-8862-9a77b26711c7)
</kbd>

* Click on the task to get the results

<kbd>![image](https://github.com/neurohub/neurohub_documentation/assets/115739667/34ddfb69-3f41-42a5-b378-0e0d5c72b16f)</kbd>

* Click on the Output files to view your results

You can go deeper into the files by clicking on _Expand_

<kbd>![image](https://github.com/neurohub/neurohub_documentation/assets/115739667/36c370ff-aa25-4733-93a1-953cbebf3fca)</kbd>

<kbd>![image](https://github.com/neurohub/neurohub_documentation/assets/115739667/6dac18f0-528b-4383-ac4b-2d0b1e2fce25)</kbd>



