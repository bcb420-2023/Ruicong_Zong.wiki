**Objective:** Run GSEA analysis with given dataset\
**Time estimate:** 1h; **Taken:** 1h \
**Date started: 2023-04-21** ; **Completed: 2023-04-21** 
***

**Procedure**
1. Download GSEA program 
2. Download provided dataset and data GO database for pathway searching.
3. Use provided parameters to run ranked GSEA test.
4. Analyst the result. 
 
**Answers for questions**
1. Explain the reasons for using each of the above parameters.\
-Using maximum geneset size of 200 and minimum geneset size of 15, because the result return by GSEA test will be normalized. Thus gene sets that are greater than 200 or smaller than 15 will be relative inaccurate. \
-Using default 1000 as permutation peremeter because this will provide us an optimal run time. \
Using  

2. What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? For each of the gene-sets answer the below questions:\
-Mesenchymal sub type ： HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION \
-Immunoreactive subtype： HALLMARK_INTERFERON_ALPHA_RESPONSE\

3. What is its pvalue, ES, NES and FDR associated with it.\
0.87, 2.6, 0 \
0.86, -2.96, 0\

4. How many genes in its leading edge?\
147\
79\
5. What is the top gene associated with this geneset.\
FBN1\
PROCR
***

**Conclusion and Outlook**\
Very useful insights about how to use GSEA. 
***
