**Objective:** Use the given list of genes as query set and run a gprofiler enrichment analysis\
**Time estimate:** 1h; **Taken:** 1h \
**Date started:** 2023-03-07 ; **Completed: 2023-03-08** 
***

**Answers for questions**
1. What is the top term returned in each data source?\
GO:BP - Immune System Process\
REAC - Immune System\
WP - Alloqraft rejection, WP2328

2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term\
GO:BP - 2683 genes\
Reactome - 2041 in this geneset\
WP - 88

3. How many genes from our query are found in the above genesets?\
GO:BP - 287\
Reactome - 217\
WP - 32

4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?\
Wikipathways changed to WP3945, the Reactome changed to REAC:R-HSA-198933,the Go biological pathways changed to GO:0019882.\

5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?
Immunoreactive, proliferative, differentiated, and mesenchymal. \
6. Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?\
Yes, it is found annotated only in GO:BP\

***

**Conclusion and Outlook**\
Finding data base for different biological data is an essential skill in bioinformatics.  
***
