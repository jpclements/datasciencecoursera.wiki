# R Programming Class Notes

## Week 1

### Overview and History of R

* R is based on S
* S was created by John Chambers at Bell Labs in 1976
* R was created in New Zealand at the by Ross Ihaka and Robert Gentleman at the Department of Statistics at the University of Auckland
* R's first public announcement was in 1993
* CRAN is the public repository of R and R packages

### R Console Input and Evaluation

* ```<-``` is the assignment operator
* ```#``` is for comments. R only has one line comments. It does not have multi-line comments
* ```:``` creates sequence of integers

### Data Types - R Objects and Attributes

* R has 5 basic/atomic classes of objects (data types)
  * character
  * numeric
  * integer
  * complex
  * logical
* The most basic object is a vector. vectors
  * can only contain objects of the same class
  * the exception is list which is represented as a vector but can contain objects of different classes
  * ```vector()``` creates an empty vector
* by default numbers are numeric
* if you want an integer you must define the value with the 'L' suffix - ```1L```
* ```Inf``` - infinity
* ```Nan``` - undefined values
* objects have attributes
  * name, dimnames
  * dimensions (matrices, array)
  * class
  * length
  * other user-defined/metadata
* attributes are accessed using the ```attributes()``` function

### Data Types - Vectors and Lists

#### Creating Vectors

* ```c()``` creates vector of objects

```R
> x <- c(0.5, 0.5)      ## numeric
> x <- c(TRUE, FALSE)   ## logical
> x <- c(T, F)          ## logical
> x <- c("a", "b", "c") ## character
> x <- 9:29             ## integer
> x <- c(1+0i, 2+4i)    ## complex
```

* ```vector()``` defines a vector

```R
> x <- vector("numeric", length = 10)
> x
 [1] 0 0 0 0 0 0 0 0 0 0
```

#### Mixing Objects

* You can mix objects when defining a vector but coercion will happen so every element is the same class. R uses the least common denominator when coercing.

``` R
> y <- c(1.7, "a")  ## character
> y <- c(TRUE, 2)   ## numeric
> y <- c("a", TRUE) ## character
```

* Coercion to the least common denominator follows this list. The least being the first.
  * character
  * numeric
  * integer
  * complex
  * logical

#### Explicit Coercion

* You can do explicit coercion using the ```as.*``` functions if available.

```R
> x <- 0:6
> class(x)
[1] "integer"
> as.numeric(x)
[1] 0 1 2 3 4 5 6
> as.logical(x)
[1] FALSE TRUE TRUE TRUE TRUE TRUE TRUE
> as.character(x)
[1] "0" "1" "2" "3" "4" "5" "6"
```

* Nonsensical coercion results in ```Nan```

```R
> x <- c("a", "b", "c")
> as.numeric(x)
[1] NA NA NA
Warning message:
NAs introduced by coercion
> as.logical(x)
[1] NA NA NA
> as.complex(x)
[1] NA NA NA
Warning message:
NAs introduced by coercion
```
#### Matrices

* Matrices are vectors with a dimension attributes
* The dimension attribute is an integer vector of length 2 (nrow, ncol)

```R
> m <- matrix(nrow = 2, ncol = 3)
> m
 [,1] [,2] [,3]
[1,] NA NA NA
[2,] NA NA NA
> dim(m)
[1] 2 3
> attributes(m)
$dim
[1] 2 3
```

* They are constructed column-wise

```R
> m <- matrix(1:6, nrow = 2, ncol = 3)
> m
      [,1] [,2] [,3]
 [1,]   1    3    5
 [2,]   2    4    6
```

* They can also be created from vectors by adding a dimension attribute

```R
> m <- 1:10
> m
[1] 1 2 3 4 5 6 7 8 9 10
> dim(m) <- c(2, 5)
> m
     [,1] [,2] [,3] [,4] [,5]
[1,]   1    3    5    7    9
[2,]   2    4    6    8   10
```

* They can be create by _column-binding_ (```cbind()```) or _row-binding_ (```rbind```)

```R
> x <- 1:3
> y <- 10:12
> cbind(x, y)
 x y
[1,] 1 10
[2,] 2 11
[3,] 3 12
> rbind(x, y)
  [,1] [,2] [,3]
x   1    2    3
y  10   11   12
```

#### Lists

* Lists are a special kind of vector that can contain elements of different classes

```R
> x <- list(1, "a", TRUE, 1 + 4i)
```

### Data Types - Matrices

* Matrices are vectors with a dimension attributes
* The dimension attribute is an integer vector of length 2 (nrow, rcol)

```R
> m <- matrix(nrow = 2, ncol = 3)
> m
     [,1] [,2] [,3]
[1,]  NA   NA   NA
[2,]  NA   NA   NA
> dim(m)
[1] 2 3
> attributes(m)
$dim
[1] 2 3
```

* Matrices are constructed column-wise

```R
> m <- matrix(1:6, nrow = 2, ncol = 3)
> m
      [,1] [,2] [,3]
 [1,]   1    3    5
 [2,]   2    4    6
```

* They can also be constructed from vectors by adding a dimension attribute

```R
> m <- 1:10
> m
[1] 1 2 3 4 5 6 7 8 9 10
> dim(m) <- c(2, 5)
> m
     [,1] [,2] [,3] [,4] [,5]
[1,]   1    3    5    7    9
[2,]   2    4    6    8   10
```

* They can be created by _column-binding_ (```cbind()```) or _row-binding_ (```rbind()```)

```R
> x <- 1:3
> y <- 10:12
> cbind(x, y)
 x y
[1,] 1 10
[2,] 2 11
[3,] 3 12
> rbind(x, y)
  [,1] [,2] [,3]
x   1    2    3
y  10   11   12
```

