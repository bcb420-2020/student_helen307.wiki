# Homework 3: Practise using GSEA

Given the ranked list comparing mesenchymal and immunoreactive ovarian cancer subtypes(mesenchymal genes have positive scores, immunoreactive have negative scores). perform a GSEA preranked analysis using the following parameters:

* [mesenchymal vs immuno rank file](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk)
* genesets from the baderlab geneset collection from February 1, 2020 containing GO biological process, no IEA and pathways.
* maximum geneset size of 200
* minimum geneset size of 15
* gene set permutation
# Progress
* 1. Downloaded[mesenchymal vs immuno rank file](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk)
* 2. Downloaded [from Bader Lab](http://download.baderlab.org/EM_Genesets/February_01_2020/Human/symbol/Human_GOBP_AllPathways_no_GO_iea_February_01_2020_symbol.gmt)
* Downloaded [GSEA](https://www.gsea-msigdb.org/gsea/index.jsp)
* Load my two files.
* go to "RunGSEAPreranked"
* Selected my gene sets database from ii)
* set Collapse to "no collapse"
* number of permutation = 1000
* max size = 200, min size = 15
* After it finished running, I opened the "index.html" file, it shows the pos (Mesenchymal) and neg (Immunoreactive) along with more detailed information if I click on "Detailed enrichment results in html format".
* Moved the file to BCB420
# Interpretation question
* Explain the reasons for using each of the above parameters.
  * max size = 200, min size = 15 : We set the max to 200 because it will be better for GSEA to normalize as it is not able to normalize extremely large datasets, plus it can run faster. The min is default: 15, to avoid GSEA normalizing extremely small datasets.
  * gene set permutation = 1000: the greater the permuation number, the stabler the estimation. Therefore, I left the permutation as default.
* What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? 
  * HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDB_C2%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION
    * pvalue = 0.0, ES = 0.86, NES =2.61 and FDR = 0.0
    * How many genes in its leading edge: 193
    * top gene associated with this geneset: FBN1
  * HALLMARK_INTERFERON_ALPHA_RESPONSE%MSIGDB_C2%HALLMARK_INTERFERON_ALPHA_RESPONSE
    * pvalue = 0.0, ES = -0.86, NES = -2.98 and FDR = 0.0
    * How many genes in its leading edge: 94
    * top gene associated with this geneset: PROCR

# Reference
* GSEA permutation: http://resources.qiagenbioinformatics.com/manuals/clcgenomicsworkbench/650/Gene_set_enrichment_analysis.html