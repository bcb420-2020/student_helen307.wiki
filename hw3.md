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
* Selected my gene sets database from 2.
* set Collapse to "no collapse"
* number of permutation = 1000
* max size = 200, min size = 15
# Interpretation question
* Explain the reasons for using each of the above parameters.
* What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? 
* For each of the genesets answer the below questions:
  * What is its pvalue, ES, NES and FDR associated with it.
  * How many genes in its leading edge?
  * What is the top gene associated with this geneset.