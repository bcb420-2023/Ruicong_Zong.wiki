**Objective:** Pereration for A2\
**Time estimate:** 1h; **Taken:** 1h \
**Date started:** 2023-03-14 ; **Completed: 2023-03-14** 
***

**Procesure**
1. After cleaning and normalization our data in A1, in this assignment we will differentiate and run over-representation analysis on our genes.\
2. To differentiate our data we will use limma package. We first design a matrix that categorize/gouping the tests and controls in out dataset for future differentiate. \
3. Apply empirical Bayes to compute differential expression. Then using Benjamini & Hochberg model as multiple hypothesis correction method.\
4. Look at the genes passing the threshold p-value < 0.05 and corrections. \
5. We plot the significantly differentiated genes with heat-map.
6. Run thresholded over-representation analysis three times.
7. First use the upraguated genes which are significantly differentiated and have negative log fold change. 
8. Second use downraguated genes which are significantly differentiated and have positive log fold change.
9. Finally, use run over-representation analysis on all genes. 
10. Compare and contract these analysis. 

***

**Conclusion and Outlook**\
This assignment has touched main purpose of the RNASeq analysis, for which we are going to see how significantly differentiated genes are actually involved in different biological pathways. From which we can make assumptions about how test and controls are expressed and invoked differently in different biological pathways.  
***

**Reference**\
https://q.utoronto.ca/courses/294979
