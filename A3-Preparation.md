**Objective:** Pereration for A3\
**Time estimate:** 1h; **Taken:** 1h \
**Date started:** 2023-03-29 ; **Completed: 2023-03-29** 
***

**Procesure**
- In the first part of the assignment, the data set was first cleaned by checking duplication and removing the low gene counts and outliers. Then the mixed NCBI gene ids and HGNC ids are merged and mapped into HGNC id. Finally, the data was normalized by TMM to be better used in the future.
- In the second part of the assignment, we calculate the differential expression of the genes by categorizing them into two types, test and control. Then, we calculate their differential p value to find the significantly differentiated genes and identify them being up-ragulated ot down-regulated through their fold change. Finally, we use G:profiler a thresholded gene set enrichment analysis to see the pathways where these significantly differentiated up-regulated genes and down-regulated genes are participate in.
- In the third part of the assignment, we will run a non-thresholded gene set enrichment analysis with GSEA and visualize the result with Cytoscape and analysis these pathways.  
1. Run Non-thresholded Gene set Enrichment Analysis (GSEA)
2. Get the result and compare it to G:profiler result. 
3. Visualize your Gene set Enrichment Analysis in Cytoscape with the help of Enrichment map app. 
4. Annotate the network with AutoAnnotate app.  
5. Collapse your network to a theme network.
6. Interpretation and detailed view of results, in which I will choose one of the pathways to interoperate more detailedly. 
7. I will choose SYNAPSE ORGANIZATION pathway [GO:0050808](https://www.ebi.ac.uk/QuickGO/term/GO:0050808), because this pathways is up-regulated in the test group, which aligns with the discoveries in the paper. And more importantly, this pathway contains the APOE gene which is the centre of our analysis.
8. Conclude our analysis to see if it aligns with the discoveries in the paper where we get our data from. 
***

**Conclusion and Outlook**\
This assignment is the last pice of the RNASeq analysis. There has been some very interesting and promising results that both aligns the paper discoveries and promoting some new insights about Alzheimer's that the original paper didn't mention. Through this coruse I have really learnt a lot about what bioinformatician would do in the real world research, and abundant RNASeq analysis skills that I believe will be very useful in my future studies.  
***

**Reference**\
https://q.utoronto.ca/courses/294979
