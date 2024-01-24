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

You can find a [[Step-by-step process]] for your reference.
