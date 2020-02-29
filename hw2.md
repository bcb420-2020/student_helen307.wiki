# Time management
* 2020-02-19
* 15:00 - 4:20
# Answers to questions on [student wiki](https://github.com/bcb420-2020/Student_Wiki/wiki)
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
     | REAC | Immune response | 2146 | 323 | 217 |
     |  | Adaptive Immune System | 800 | 323 | 108 |
     |  | Innate Immune System | 1091 | 323 | 110 |
     | GO:BP | Immune system | 2286 | 423 | 280 |
     | | immune system process | 3214 | 423 | 305 |
     | | regulation of immune system process | 1671 | 423 | 204 |
     | WP | TYPROBP Causal Network | 61 | 257 | 27 |
     | | Allograft Rejection | 88 | 257 | 31 |
     | | Microglia Pathogen Phagocytosis Pathway | 40 | 257 | 18 |

  4. **Change g:profiler settings to limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?**
     * Yes the results changed.

     |DATA SOURCE | top term | T | Q | T∩Q |
     | ------------- | ------------- | ------------- | ------------- | ---------- |
     | REAC | Immunoregulatory interactions between a Lymphoid... | 181 | 323 | 47 |
     |  | Interferon gamma signaling | 87 | 323 | 27 |
     |  | Antigen processing-Cross presentation | 99 | 323 | 28 |
     | GO:BP | response to interferon-gamma | 196 | 423 | 48 |
     | | T-cell proliferation | 192 | 423 | 47 |
     | | cellular response to interferon-gamma | 177 | 423 | 45 |
     | WP | TYPROBP Causal Network | 61 | 257 | 27 |
     | | Allograft Rejection | 88 | 257 | 31 |
     | | Microglia Pathogen Phagocytosis Pathway | 40 | 257 | 18 |

  5. **Which of the 4 ovarian cancer expression subtypes do you think this list represents?**
     * It is a cancer related to immunoreactive, differentiated, mesenchymal, proliferative. The four substypes were mentioned in [lecture 5 P59](https://risserlin.github.io/BCB420-lectures-public/lecture5_differential_expression.html#65)

  6. **Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with in g:profiler?**
# Reference
 * https://biit.cs.ut.ee/gprofiler/gost