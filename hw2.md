# Time management
* 2020-02-19
# Homework 2
* Use this list: [genelist.txt](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt) as query set and run a [g:profiler](https://biit.cs.ut.ee/gprofiler/gost) enrichment analysis with the following parameters:
  * _Data sources_ : Reactome, Go biologoical process, and Wiki pathways
  * _Multiple hypothesis testing_ - Benjamini hochberg

* Answer the questions:
  1. **What is the top term returned in each data source?**
  2. **How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)**
  3. **How many genes from our query are found in the above genesets?**
  4. **Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?**
  5. **Which of the 4 ovarian cancer expression subtypes do you think this list represents?**
  6. **Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with in g:profiler?**
