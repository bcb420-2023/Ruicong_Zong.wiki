**Objective:** Pereration for A1\
**Time estimate:** 1h; **Taken:** 2h \
**Date started:** 2023-02-02 ; **Completed: 2023-02-02** 
***

**Procesure**
* Ways to sequencing genes.
* 1. DNA microarray: use chips that have wheels on it. On each wheel there are probes to attach to shredded DNAs. Sequences are measured through the illumination of the fluorescence on each wheel.
* 2. RNASeq: The next generation sequencing technique that sequence the shredded RNA directly through machine and align them to get the overall sequence. 
* a. We use Bulk RNASeq sequence for this course. It is relatively smaller amount of RNA compare to single cell RNASeq. \
* b. Bulk RNASeq analysis first takes the FASTQ files (shredded RNAs), which are generated directly from the machine and maps them into transcriptome based on reference genome. Then it uses quantification tools to count the number of read associated with each gene. Finally, normalization... 
* To sequencing protein, we use Mass spectrometry, which is similar to RNASeq in a sense. 
* The database we use to retrieve Gene expression data is Gene expression omnibus (GEO). 
* R-package that uses GEO is called GEOmetadb. They use metadata of GEO. 
* We can use SQL syntax in GEOmetadb to retrieve desired data from EGO using GEOmetadb
* Detailed R scripts for retrieving and processing data from GEO database using GEOmetadb will be uploaded to GitHub in the form of  [R NoteBook](https://github.com/bcb420-2023/Ruicong_Zong/blob/main/A1.Rmd) 
***

**Conclusion and Outlook**\
This unit provides us some very useful insights about how to retrieve and process data from GEO data base using GEOdatadb R package. 
***

**Reference**\
https://q.utoronto.ca/courses/294979
