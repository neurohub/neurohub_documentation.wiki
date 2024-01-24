### How to get to the UK Biobank tabular (clinical/phenotypic) data stored on Beluga

Please note you can also access the associated raw T1, FLAIR, and SWI imaging on Beluga.

#### Test case: SARS-CoV-2 data associated with changes in brain structure  

Problem is to identify the subjects who tested positive by correlating with the second-scan date

#### What we have in BELUGA:

**5061** participants with an ICD (International Classification Disease) code of **U07.1** (covid tested positive)

We are looking for participants who got Covid between their first and second scans.

The ICD and IDP(imaging-derived phenotypes) information are in a big CSV table (separate from the bulk data). 

The data field we are looking for is: 

_[Data field 41202](https://biobank.ndph.ox.ac.uk/ukb/field.cgi?id=41202)_

_This field is a summary of the distinct primary/main diagnosis codes a participant has had recorded across all their hospital inpatient records. Diagnoses are coded according to the International Classification of Diseases version-10 (ICD-10)._

### Step-by-step process:

* Go to the `Tabular` directory and look for the `current.csv` file which is the latest updated version.

`/lustre03/project/6008063/neurohub/ukbb/new/Tabular/current.csv`

* Running `xsv` with the option `headers`  will show you the headers of the CSV file aka the complete list of data fields available in Beluga. 

`xsv headers current.csv` 

The result is the list of Data fields and their column number.
Currently, 23 122 fields are associated with about 500K UK Biobank subjects  

* Looking for data field _41202_ with `grep`

`xsv headers current.csv | grep 41202`

Files that contain data on an individual participant are named in this fashion:

`<EID>_<FIELD-ID>_<INSTANCE-ID>_<ARRAY-ID>.<SUFFIX>`

Hence, you will get all the data fields 41202 (associated with each of its arrays, here a total of 79 arrays) 

```18503  41202-0.0
   18504  41202-0.1
   18505  41202-0.2
   18506  41202-0.3
   18507  41202-0.4
.......
   18579  41202-0.76
   18580  41202-0.77
   18581  41202-0.78
   18582  41202-0.79
```
* Extract the _41202_ data

You can use xsv and **select** the data from the range of column associated, here column 18503 to 18582.

`xsv select 18503 -18582 current.csv`

To get the subject (patient) number associated you can select 1, (as the patient number is the first column of the file)

`xsv select 1,18503-18582 current.csv `

* Looking for subjects associated with code _U071_

`xsv select 1,18503-18582 current.csv | grep U071`

* Looking for patients correlating with the second-scan date

_[Data field 41280](https://biobank.ndph.ox.ac.uk/ukb/field.cgi?id=41280)_

`xsv headers current.csv | grep 41280`
 
`grep` patients diagnosed in 2021 for example:

` xsv select 1,19888-20146 current.csv | grep 2021`

* Combine both results by selecting subjects tested `positive` after _2021-06_ (for example)

`xsv select  1,18503-18582,1,19888-20146 current.csv | grep U071 | grep 2021-06`