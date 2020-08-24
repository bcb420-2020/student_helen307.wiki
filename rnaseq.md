# Part 1: Clean and normalize data
## Step 1: expression data selection
* Data retrieved from metaDB
* Dataset: GSE84054
 * Transcriptome profiling of ER+ breast cancer primary tumor and its tumorsphere derivative
 * Overview: We profiled RNA expression in the ER+ primary tumor and the matching tumorspheres. The objective was to find genes differentially expressed between the tumorspheres and bulk tumor.
## Step 2: Clean data and map to HUGO symbols
* Check duplication
* Clean data
 * Problems we want to solve: any duplications? any non-genes? can we exclude them?
 * Check duplications: We do not remove them because collapsing them might increase overall counts. But we have to filter out genes that have low counts.
 * Filtration: We need to filter weakly expressed and noninformative (non-aligned) features. edgeR recommends to remove features without at least 1 read per million in n of the samples, where n is the size of the smallest group of replicates. We need to inspect whether the filteration step solve the duplication issue.
* Check duplication -> 17 unmapped gene ids are duplicates. The reason why the previous check did not catch them was because if we change the “R” to “0”, they can be detected. (They are exactly same, except locating on the Y chromosome).
* Identifier mapping
 * Map onto hg19
 * 0 duplication
