# Time Management
* Date: 2020-01-10
* Start: 08:54
* End: 09:15
* Time Used: 20min
# Objectives
* Spent some time to get familiarized with the indentations when taking notes.
* Read Introductory basic operations of R syntax;
* Work through examples for use of operators;
* Read through introduction variable names usage.
# Progress
* I will start from Basic R syntax
* Tried out TASK 11
* Read through the variables section, nothing new in particular.
# Conclusion and Outlook
* General Review of basic syntax
# Notes
1. Simple commands
* Modulo: `7 %% 2` = 1
* Integer division: `7 %/% 2` = 3
* Class Numeric: `a <- c(1, 2, 3, 4)`
  * Last num: `lastNum <- tail(a, 1)`
* Sampling: `num <- sample(1:20, 5)`
* Assign & print: `(num <- sample(1:20, 5))`
* **TASK 11**: 
  1. check whether lastNum is less than 6 or greater than 10: `((lastNum < 6) | (lastNum > 10))`
  2. check whether lastNum is in the interval [10, 20): `((lastNum >= 10) && (lastNum < 20))`
  3. output TRUE if following operation produces 2
2. Variables
* Avoid to assign to variables that are reserved.
* Avoid repetitive naming
# References
* Section 6 [Basics of R syntax](https://bcb420-2020.github.io/R_basics/r-snytax.html#overview-4)