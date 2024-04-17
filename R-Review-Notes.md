**Objective**: Review concepts, functions, and syntaxes in R in preparation for the R quiz.

_Estimated Time_: 2 hours

_Time Taken_: 6 hours

```
numbers <- c(16, 20, 3, 5, 9)
lastNum <- tail(numbers, 2)
lastNum
```
Returns `2    9`

```
numbers <- sample(1:20, 5)
```
Samples 5 random numbers from 1 to 20, inclusive
```
length(numbers)
```
Returns 5
- Can reverse indices
```
seq(from=2, to=6, by=2) 
```
```
## [1] 2 4 6
```

```
( x <- 1:3 )
x[7] <- 7; x
x
```
```
## [1] 1 2 3 NA NA NA 7
```