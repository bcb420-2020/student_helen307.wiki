# Time Management
* Date: 2020-01-19
* Start: 11:28
* End: 12:10
* Time Used: 40 min
# Objectives
* 
# Progress
*
# Conclusion and Outlook
* 
# Notes
1. `plot()`
* Usage: `plot(x, y)`
* Add rug: `rug(x, side=2, col='red')`
2. `barplot()`
* Usage: `barplot(table(round(y)))`
3. `hist()`
* Usage: `h <- hist(x, breaks=seq(-3*s, 3*s, by=0.5*s),
          col=hcol,
          main="",
          xlab=expression(sigma),
          ylab="Counts")`
* Add `stripchart()` with actual values: `stripchart(x, pch="|", add=TRUE, col="red3", xlim=c(-3, 3), at=-0.5)`
* Get whole info: `info <- hist(x, breaks=5)`, includes `$breaks`, `$counts`, `$density`, `$mids`, `$xname`, `$equidist`, `attr(,"class")`
* Color: `hcol <- c("#4F47FD", "#6982FC", "#8AA6EF")`
* Text: `text(h$mids, h$counts, h$counts, adj = c(0.5, -0.5), col = hcol)`
4. Boxplot
* Usage: `x <- rnorm(200)` --> `boxplot(x)`
5. Others
* Color: by number, by name, hex-triplets
# References