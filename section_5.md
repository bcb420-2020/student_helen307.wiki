# Time Management
* Date: 2020
* Start: 11:25
* End: 11:40
* Time Used: 15 min
# Objectives
* Read through notes on R lists
* Read through basic operations on R lists
# Progress
* Read through the entire notes
* Tried the task. Forgot the function `lapply` and went to the solution page.
# Conclusion and Outlook
* Creating R list is important.
# Notes
1. Background
* R lists can contain elements of different types, and they can have different size.
2. Creating list
* `pUC19 <- list(size=2686, marker="ampicillin", ori="ColE1", accession="L01397", BanI=c(235, 408, 550, 1647) )`
3. TASK 
* `pACYC184 <- list(size=4245, marker=c("Tet", "Cam", ori="p15A")`
* `plasmidDB <- list()`
* `plasmidDB[["pUC19"]] <- pUC19`
* `pACYC184 <- rbind(pACYC184, plasmidDB)`
* `plasmidDB[["pBR322"]] <- list(size=4361, marker=c("Amp", "Tet"), ori="ColE1")`
* `plasmidDB[["pACYC184"]]`
* `lapply(plasmidDB, function(x) {return(x$ori)})` (hint from [Boris Steipe BCH441 notes](http://steipe.biochemistry.utoronto.ca/abc/index.php/RPR-Objects-Lists)). (This function iterates)
* `x <- unlistlapply(plasmidDB, function(x) {return(x$ori)})`
* min(x)
# References
* Section 9[R lists](https://bcb420-2020.github.io/R_basics/r-data-frames.html)