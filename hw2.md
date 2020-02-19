# Time management
* 2020-02-19
# Homework 2
* Use this list: [genelist.txt](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt) as query set and run a [g:profiler](https://biit.cs.ut.ee/gprofiler/gost) enrichment analysis with the following parameters:
  * _Data sources_ : Reactome, Go biologoical process, and Wiki pathways
  * _Multiple hypothesis testing_ - Benjamini hochberg

* Answer the questions:
  1. **What is the top term returned in each data source?**
     * Under "Detailed Results"
     * _Reactome_: Immune response
     * _GO:BP_: Immune system
     * _WP_: TYPROBP Causal Network
  2. **How many genes are in each of the above genesets returned?**
     * Arrows next to "Detailed results": [T] #Genes in a term, [Q] #Genes in query, [T∩Q] #Genes in query that are also in your term
  3. **How many genes from our query are found in the above genesets?**
     |DATA SOURCE | top term | T | Q | T∩Q |
     | ------------- | ------------- | ------------- | ------------- | ------------- |
     | Reactome | Immune response | 2286 | 423 | 280 |
     | GO:BP | Immune system | 2146 | 323 | 217 |
     | WP | TYPROBP Causal Network | 61 | 257 | 27 |

  4. **Change g:profiler settings to limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?**
     * Yes the results changed.

     |DATA SOURCE | top term | T | Q | T∩Q |
     | ------------- | ------------- | ------------- | ------------- | ------------- |
     | Reactome | response to interferon-gamma | 196 | 423 | 48 |
     | GO:BP | immunoregulatory interactions between a lymphoid | 181 | 323 | 47 |
     | WP | TYPROBP Causal Network | 61 | 257 | 27 |

  5. **Which of the 4 ovarian cancer expression subtypes do you think this list represents?**
     * 
  6. **Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with in g:profiler?**
