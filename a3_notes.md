# Lecture 7 notes
* Pathway analysis by ORA vs. GSEA
* Step 1: Explore dataset - MDS plot + distribution (pre-filtered counts)
* Step 2: Clean data - remove low counts < smallest number of the given sample
  * does relationship change? 
* Step 3: normalization - box-plot more evident how normalization was doing
* Step 4: score data - edgeR if RNAseq, assumes the data follows a negative binomial distribution
  * Black line: poisson line (neg binomial is similar to poisson distribution)
  * Showing the plot: The data is the way it should be to use edgeR
  * Estimates dispersion - each dot is individual gene, edgeR uses the "trend" line.
  * Often the count data follows Poisson distribution. Depended on the experiment.
  * Quasi-likihood: comparing 2 samples/conditions, shows up and down regulated. P=0.05 colors the two groups to show the up/down regulated genes.
  * represent as heat map: on the example, not to cluster, shows the desired separated samples
* sort by p value, shows the strength, no indication of direction
* sign of log fold change shows the indication of direction
* GSEA(non thresholded)
  * thresholded only focused on the up and down regulated, those are taken into account in GSEA
  * create rank list (equation: makes real p val very big and considers FC), based on p val, and direction of DE
* GSEA: ranked, search from top -> down, down -> top.
  * ES statistics: a weighted KS statistic
  * how it works: give expression sets, but based on microarray, the only way is to use T-test. Or use your own ranked list, but can no long use their FDR.
* FDR: normalize enrichments score first.Given real NES, create a p val.
# Lecture 8 notes
* GSEA: entire list, convert p-val into a rank
* install Java 11 and GSEA 4.03
* GSEA has its own gene set (without IEA, if sparse -> get IEA)
* number of permutation: 1000
* chip: collapses chip names
* rename analysis name
* 200 max size exclude larger sets
* change directory, default=random
* output is a lots of files, run that command in R
* [cytoscape presentation](https://cytoscape.org/cytoscape-tutorials/presentations/intro-cytoscape-cs-2020-ucsf.html#/)
# Cytoscape and network biology summary:
* [ppt](https://cytoscape.org/cytoscape-tutorials/presentations/intro-cytoscape-cs-2020-ucsf.html#/)
* Major applications of network biology
  * Protein-protein
  * Protein-ligand
  * Domain-Domain
  * others: residue or atomic, cell-cell, epidemiology, social networks
* [Tutorial](tutorials.cytoscape.org)
  * Topics include: select hub genes, create subnetwork
* analytical approaches
  * degree, closeness centrality, betweenness centrality: info about single nodes
  * motif: >= 3 nodes
  * modules / communities: larger groups of nodes
* [Basic Data Visualization](https://cytoscape.org/cytoscape-tutorials/protocols/basic-data-visualization/#/)
* Tutorial for [loading networks](https://cytoscape.org/cytoscape-tutorials/protocols/loading-networks/#/)
* command line access
* integrate Cytoscape into bioinformatics pipelines
* where to find Cytoscape repos and developer materials
# Enrichment Map
* interpret g:profiler and GSEA
# Lecture 9
* Pathway in depth: Reactome app, Pathway commons, String and GeneMania
* Post analysis - transcriptome targets, miRNA
* Enrichment map dark matter - significant genes in dataset but not appear in pathways (maybe too small, filtered out) - if highly differential -> significant
* Enrichment map: translate enrichment results into a network
  * GSEA, g:profiler, DAVID, ...
  * Have their own gene sets
  * Bader lab: gmt file
  * Basics: each **node** is a gene set. Each **edge** is the similarity between two nodes (Jaccard, overlaps, both). The **thickness**.
  * Control panel: **Default**, **Map.**: define a rule, **Byp.**: do not want the default visual style. Continuous mapping: maps a cont. value to an attribute size.
  * Click on an individual/ group of nodes: y-axis: list of genes, x-axis: samples, color the samples according to class. In my case should be up- and down-regulated. Highlighted: leading edge - genes within the enrichment that come before reaching the max. Before the "max". If selected a group of geneset -> will not see the highlighted. Only works for GSEA
* Pathway details: 
  * [Reactome](reactome.org): associates a textbook picture, not entities. SMBL: computational format, BioPACX: pathway annotation.
  * Cytoscape reactome app: for example, interferon singling: no way to search for the pathway, so need to go to their website and search for it yourself.
  * wiki pathway: scientists can use it to create their own pathway
  * File -> import -> network from public db
  * pathway: a flow, network is not a flow
  * GO: difficult to interpret as they do not have topological info.
