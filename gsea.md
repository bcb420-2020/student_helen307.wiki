# General info
* **[Paper](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC1239896/)**
* **Title**: Gene set enrichment analysis: A knowledge-based approach for interpreting genome-wide expression profiles
* **PMID**: 16199517
* **Year**: 2005
# Notes
* Focus on: *gene sets* - groups of genes that share common biological function, chromosomal location, or regulation
* Overview: GSEA considers experiments with genomewide expression profiles from samples belonging to two classes
* Process
  * STEP #1: Calculate Enrichment Score (ES) 
    * Reflects the degree - set S is overrepresented at the extremes of the entire ranked list L.
    * Walking down L, increasing a running-sum statistic when we encounter a gene in S and decreasing it when we encounter genes not in S
  * STEP #2: Estimate Significance Level of ES
  * Step #3: Adjust for Multiple Hypothesis Testing
* The Leading-Edge Subset: genes in the gene set S that appear in the ranked list L at, or before, the point where the running sum reaches its maximum deviation from zero. (Everything before the peak)
* Conclusion
  * Rather than focus on high scoring genes, researchers can focus on gene sets - more reproducible and interpretable
  * When members of a gene set exhibit strong cross-correlation, GSEA can boost the signal-to-noise ratio and make it possible to detect modest changes in individual genes
  * Leading-edge analysis can help define gene subsets to elucidate the results.
# Reference
* Retrieved from: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC1239896/