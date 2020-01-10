# Time Management
* Date: 2020
* Start: 11:15
* End: 11:24
* Time Used: 10 min
# Objectives
* Read R data frame notes
* Basic operations in data frames
# Progress
* Read the notes
# Conclusion and Outlook
* Should be more familiar with the data frame operations. I should have used some of the easier ways.
# Notes
1. Load data
* `a <- read.table(file.path(filename), sep='t', header=TRUE, stringAsFactors=FALSE)`
* General info: `objectInfo(a)`, fields includes: object contents, structure of object, attributes.
2. Basic operations
* Use col 1 as rowname: `rownames(a) <- a[ , 1]`
* `nrow()`, `ncol()`
* Retrieve one row: `a["pBR322", ]`
* Add a row at the end: `a <- rbind(a, x)`
# References
* Section 8[data frames](https://bcb420-2020.github.io/R_basics/r-data-frames.html)