# Time Management
* Date: 2020-01-19
* Start: 11:10
* End: 11:26
* Time Used: 15 min
# Objectives
* 
# Progress
*
# Conclusion and Outlook
* 
# Notes
1. Conditional expression
* Vectorized: `|`, `&` 
  * `x > 3 &  x < 17 # FALSE FALSE  TRUE: all comparisons`
* Short-circuit: `||`, `&&`
  * `x > 3 && x < 17  # FALSE: stop at the first FALSE`
2. `ifelse`
* `ifelse(5 > 7, TRUE, FALSE)`
* Vectorized
  * `ifelse(runif(3) > 0.2, "caution", " to the wind")`
  * `[1] "caution"      " to the wind" "caution"`
3. Execution times
* `N <- 1000000                 # Set N to a large number`
* `x <- runif(N)                # get N uniformily distributed random numbers`
* `startTime <- Sys.time()      # save start time`
* `y <- sqrt(x)                 # sqrt() is vectorized!`
* `Sys.time() - startTime       # time it took`
* Memory of y is pre-allocated
4. `seq_along()` and `:`
* `seq_along()`: builds a vector of indices over its argument
# References
* Section x[Basics of R syntax](https://bcb420-2020.github.io/R_basics/r-snytax.html#overview-4)