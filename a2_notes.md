# Lecture 5 + 6 Notes
  * **Heatmap**: Graph that translates __numbers__ to __colour scale__ over many samples and measurements
    * Attempt 1: use normalized data as input
       * Result: only positive colour
    * Attempt 2: row normalize
       * General idea: (each value - mean) / (row SD)
       * In code: `t(scale(t(heatmap_matrix)))`
       * Result: both positive and negative colours available
  * "Is MUC16 **DE**?"
    * Method: Welch two sample t-test
       * h0: NO diff in means of each sample.
       * Assume: Both sample A & B are Normal distribution.
  * **Control variables**
    * **Limma**: Use linear models to define DE.
       * Eg. Have a set of measurements, want to know the function of best fit.
       * STEP 1: plotMDS - inspect data in general
       * STEP 2: Model - define groups based on plotMDS. `model.matrix(~ samples$cell_type)`
       * STEP 3: Create data matrix. `ExpressionSet()`: Container for high-throughput assays and experimental metadata
       * STEP 4: Fit data matrix to the model. `lmFit()`
       * STEP 5: Bayes - compute DE of the model. `eBayes()`
       * STEP 6: Search for topfit. `topTable()`
       * STEP 7: Sort by p-Val and Inspect data: 1) pass p-val thres < 0.05, 2) pass correction
       * STEP 8: Correction (= multiple hypothesis testing). Control for: increase rate of positive results due to chances alone. 1) family-wise error rate, 2) false-discovery rate.
          * Methods: 
             * Bonferonni: p-val * # comparisons
             * Benjamni
             * Benjamini
       * Attempt 3: add `which(%in% top_hits)`
          * Result: Clearer distinction
    * **EdgeR**: 
       * STEP 1: Raw -> (pre-filtered density+MDS)
       * STEP 2: Filtration -> (filtered density+MDS+boxplot)
       * STEP 3: Normalize -> (normalized density+boxplot)
       * STEP 4: set up edgeR object like in A1. Fit model, `glmQLFit()`
       * Attempt 4 heat map
       * STEP 7: Create threshold = 0.5 lists of genes: p-val * log(FC). Detect Up-regulated and Down-regulated genes. Up: p<0.05, FC >0. Down: p>0.05, FC<0
         * **Thresholded** list: enriched/over-rep, depleted/under-rep
           * DAVID, g:profiler
         * Non-thresholded list: ranked gene list. Are there any gene sets/pathways ranked super high/low
           * GSEA (A3)
       * STEP 8: Gene List Enrichment Analysis. 
           * Gene list[Fisher's Exact Test: binomial + chi-squared] + gene sets/pathways -> look for gene lists that are over-represented in the gene set.
       * STEP 9: Score 1) - `plotMeanVar()`: to show that the data is the way it should be to use edgeR
         * Black line: poisson line (neg binomial is similar to poisson distribution)
         * Showing the plot: The data is the way it should be to use edgeR
       * Step 10: Score 2) - Estimates dispersion: `plotBCV` 
         * Each dot is an individual gene, edgeR uses the "trend" line.
         * Often the count data follows Poisson distribution. Depends on the experiment.
         * Quasi-likihood: compares 2 samples/conditions, shows up and down-regulated. P=0.05 colors the two groups to show the up/down regulated genes.
         * represent as heat map: on the example, not to cluster, shows the desired separated samples
       * STEP 11: Score 3) - Use Quasi-likelihood models to fit data `glmQLFTest()` and QL F-test to test for DE 1)`MAplot()`, 2)heat map