# Time Management
* Date: 2020-01-10
* Start: 09:40
* End: 10:27
* Time Used: 50min
# Objectives
* Read through notes on scalars, vectors and matrices;
* Try out vectorized operations;
* Review various ways of subsetting.
# Progress
* Read the notes.
# Conclusion and Outlook
* Be careful with Integers & floating point.
# Notes
1. Scalar data
* Definition: scalar are vectors of length 1
* Returns `[1] NA` if element DNE.
* Casting
  * Modes
     * logical: typeof(TRUE/FALSE)
     * integer: class(3L)
     * function: mode(print)
  * example: `as.integer("3")`, more examples are stored in RBasicSetup from BCH441 -- section7.R
* Integers & floating point confusions
  * If you specify number 2, it will be stored as floating point number.
  * BUT if it is generated from **range operator**, eg. `[1:2]`, it will be stored as integers.
  * Specify the number with "L" for it to be stored as an integer.
2. Vectors
* Vectors are created with `c()`
* All elements of a vector must be the same type. 
* If not the same type --> silently adjusted (usually characterified).
3. Subsetting
* `myVec[1]`, `myVec[length(myVec)]`, `myVec[1:4]`, `myVec[4:1]`, 
* `head(myVec, 1)`, `tail(myVec, 1)`
* `seq(from=2, to=6, by=2)`
* `myVec[myVec > 4]`
* Odd numbers: `(1:20)[c(TRUE, FALSE)]`
* `summary(myVec)["Median"]` -->`## Median` `##   10.5` (values `summary()` returns are named)
4. Excluding items through negative indexes
* `a <- -(1:4)`
* `myVec[a]` (first four elements are removed)
5. Operator "["
* It operates on whatever is attached to the left
6. Vectorized operations
* If you `+1` on the vector variable, then all elements in the vector `+1`.
* Vectors of the same length can be computed together
7. Matrices and higher-dimensional objects
* 2D: `dim(a) <- c(2, 6)` (creates a matrix with 2 rows and 6 cols, numbering row wise)
* 3D: `dim(a) <- c(2, 6, 3)` (3 2D matrices created, numbering continues to the next matrix)
* Bind: `m1 <- rbind(a, b)`
# References 
* Section 7[R scalars and vectors](https://bcb420-2020.github.io/R_basics/r-scalars.html)