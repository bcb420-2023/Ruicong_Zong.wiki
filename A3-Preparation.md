**Objective:** Pereration for A3\
**Time estimate:** 1h; **Taken:** 1h \
**Date started:** 2023-03-29 ; **Completed: 2023-03-29** 
***

**Procesure**
- In the first part of the assignment, the data set was first cleaned by checking duplication and removing the low gene counts and outliers. Then the mixed NCBI gene ids and HGNC ids are merged and mapped into HGNC id. Finally, the data was normalized by TMM to be better used in the future.
- In the second part of the assignment, we calculate the differential expression of the genes by categorizing them into two types, test and control. Then, we calculate their differential p value to find the significantly differentiated genes and identify them being up-ragulated ot down-regulated through their fold change. Finally, we use G:profiler a thresholded gene set enrichment analysis to see the pathways where these significantly differentiated up-regulated genes and down-regulated genes are participate in.
- In the third part of the assignment, we will run a non-thresholded gene set enrichment analysis with GSEA and visualize the result with Cytoscape and analysis these pathways.  
1. Run Non-thresholded Gene set Enrichment Analysis (GSEA)

3016 / 5126 gene sets are up-regulated\
733 gene sets are significant at FDR < 25%\
339 gene sets are significantly enriched at nominal p-value < 1%\
691 gene sets are significantly enriched at nominal p-value < 5%\
The top pathway is CADHERIN SIGNALING PATHWAY with NOM p-value of 0.000

2110 / 5126 gene sets are down-regulated\
737 gene sets are significantly enriched at FDR < 25%\
335 gene sets are significantly enriched at nominal pvalue < 1%\
601 gene sets are significantly enriched at nominal pvalue < 5%\
The top pathway is MITOCHONDRIAL TRANSLATION INITIATION with NOM p-value of 0.000

2. Get the result and compare it to G:profiler result. 

In the result from G:profiler, there are 82 pathways with p-value <= 0.05 in the significantly differentiated up-ragualted genes. In the result form GSEA, there are 691 pathways with p-value <= 0.05 are up-regualted.  In the result from G:profiler, there are 3 pathways with p-value <= 0.05 in the significantly differentiated up-ragualted genes. In the result form GSEA, there are 601 pathways with p-value <= 0.05 are down-regualted. 

If we compare the two methods quality wise, even though the number of pathways returned by GSEA are significantly more than G:profiler, the overall quality of the results are both promising. The reason why GSEA returns more pathways than G:profiler is that GSEA analysis also include the genes that are not significantly differentiated in the tests and controls. Thus, these non-significantly differentiated genes will compose more pathways together with significantly differentiated genes in both up and down regulated genes. 

Since we are interested in the Alzheimer’s disease target genes and pathways, thus we are more interested in the pathways that are related to neural transmitting. The top result from GSEA up-regulated genes is CADHERIN SIGNALING PATHWAY which is the pathway that highly involved in cell-cell interactions such as neural signal transmitting. The top result form G:profiler up-regulated genes is neuron migration, which is also highly involved in neurons. 

These two method are both insightful in enrichment analysis. However, this is not a straight forward comparison. As I mentioned above, GSEA analysis also include the genes that are not significantly differentiated in the tests and controls, while G:profiler only consider genes that are significantly differentiated. In other words, these two methods are performed on the same foundation.

3. Visualize your Gene set Enrichment Analysis in Cytoscape with the help of Enrichment map app. 
4. Annotate the network with AutoAnnotate app.
5. Collapse your network to a theme network.
6. Interpretation and detailed view of results, in which I will choose one of the pathways to interoperate more detailedly. 
7. I chose the SYNAPSE ORGANIZATION pathway [GO:0050808](https://www.ebi.ac.uk/QuickGO/term/GO:0050808) to investigate more detail, because this pathways is up-regulated in the test group, which aligns with the discoveries in the paper. And more importantly, this pathway contains the APOE gene which is the center of our analysis. According to GO, “this pathway is carried out at the cellular level which results in the assembly, arrangement of constituent parts, or disassembly of a synapse, the junction between a neuron and a target (neuron, muscle, or secretory cell).” In the original paper where these RNASeq data was published. Researchers observed increased miniature excitatory postsynaptic current (mEPSC) frequencies with indistinguishable mEPSC amplitudes in APOE4 neurons compared to APOE3 controls suggesting increased release of neurotransmitter or elevated synaptic density in APOE4 neurons.(Lin et al. 2018) And “increased synaptic activity has been shown to correlate with increased Ab production”(Bero et al. 2011). Ab production is believed to be one of the the causes of Alzheimer’s disease. Therefore, the up-regulation of SYNAPSE ORGANIZATION pathway potentially caused by APOE4 gene variant can feasibly increase the synapses density causing Ab elevation thus contributing to the Alzheimer’s disease, which is essentially what we are discovering in this assignment.
8. Conclude our analysis to see if it aligns with the discoveries in the paper where we get our data from. 
***

**Conclusion and Outlook**\
This assignment is the last pice of the RNASeq analysis. There has been some very interesting and promising results that both aligns the paper discoveries and promoting some new insights about Alzheimer's that the original paper didn't mention. Through this coruse I have really learnt a lot about what bioinformatician would do in the real world research, and abundant RNASeq analysis skills that I believe will be very useful in my future studies.  
***

**Reference**\
https://q.utoronto.ca/courses/294979
