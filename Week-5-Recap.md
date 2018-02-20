## Summary

Today's class started out with a brief detour into the world of Bitcoin prices. There is a package called **coindeskr** which has functions to access Bitcoin price history. It does more than that but that is what I wanted to do earlier today. Here is the code I showed. It created a simple plot of pricing over the past year.

```
library(coindeskr)
bc <- get_historic_price('USD','2017-02-014','2018-02-014') 

# Add the dates to the data frame
bc$Date <- as.Date(rownames(bc))

# Now plot the prices
plot(bc$Date,bc$Price/1000,type="l",
     xlab="2017-2018",ylab="Price $/1,000",
     main="Bitcoin prices over last year")
grid()
```
If I wanted to I could create a function to generalize this activity such that if I wanted to pass in arbitrary dates then I could do so easily:

```
# Define a function that uses the coindeskr package

bitcoin_graph <- function(range=c("2018-01-01","2018-02-01"),title="") {
    library(coindeskr)
    bc <- get_historic_price('USD',range[1],range[2])
    main <- paste("Bitcoin Prices From ",range[1],range[2],sep=" ")
    bc$Date <- as.Date(rownames(bc))
    plot(bc$Date,bc$Price/1000,type="l",
       xlab="Dates",ylab="Price $/1,000",
       main=main)
    grid()
}

#

bitcoin_graph(c(Sys.Date()-10,Sys.Date()))

```
## Loops

We looked at how to loop over vectors, lists, matrices, and data frames. As much as I would like to recommend using the various apply commands, (apply, sapply, lapply, tapply), there are still situations wherein writing a for loop will be helpful. For example let's look at this matrix:

```
set.seed(123)
nums <- round(rnorm(16,100,50),2)
mymat <- matrix(nums,4,4)

mymat
       [,1]   [,2]   [,3]   [,4]
[1,]  71.98 106.46  65.66 120.04
[2,]  88.49 185.75  77.72 105.53
[3,] 177.94 123.05 161.20  72.21
[4,] 103.53  36.75 117.99 189.35

```
How might we compute the sums of all the columns ? Well an easy way would be to use the **colSums** function that is part of Base R. 
```
colSums(mymat)
[1] 441.94 452.01 422.57 487.13
```
But if we use this function then we haven't learned much about the for-loop structure. Let's loop through this matrix to see if we can reproduce this result. Note that the **colSums** function returns a vector so we will also try to return a vector. It's easy, we know that we need to return a vector that is as long as the number of columns of mymat. We also know that we need to loop over the columns of the matrix so I would use **jj** as an index variable but pick whatever you want. For rows I would use **ii** but again that is up to you.

```
# Create a blank vector to hold the sums of each column
col_sums <- vector()

# Now we loop over the columns
for (jj in 1:ncol(mymat)) {
   col_sums[jj] <- sum(mymat[,jj])
}

col_sums
[1] 441.94 452.01 422.57 487.13

```
If you wanted to make the index variable even more obvious you could use a word like **column**

```
# Create a blank vector to hold the sums of each column
col_sums <- vector()

# Now we loop over the columns
for (column in 1:ncol(mymat)) {
   col_sums[column] <- sum(mymat[,column])
}

col_sums
[1] 441.94 452.01 422.57 487.13

```


## Compute the Column Sums Without Using the **sum** Function

I could make this problem harderby forbidding use of the **sum** function in which case we would have to work a little bit harder to solve the problem. As before I would have to create a vector to hold the column sums of the matrix but I would also need an accumulator variable to accumulate the sum of each row. Since we can't use the **sum** function we'll have to loop over the rows in addition to the columns. So for each column of the matrix we have to look at the value of each row in that column thus we need two for loops.

```
# Set up the col_sums vector and an accumulator variable
col_sums <- vector()
my_sum <- 0

# Now we loop over the columns
for (jj in 1:ncol(mymat)) {

  # With this column loop we want to loop over each row
  for (ii in 1:nrow(mymat)) {
    my_sum <- my_sum + mymat[ii,jj]
  }
  
  # Once we've processed all rows in a column, 
  # save the total in the col_sums vector
  col_sums[jj] <- my_sum

  # Reset the accumulator to zero and move onto the next column
  my_sum <- 0       
}

col_sums
[1] 441.94 452.01 422.57 487.13
```

You need to work through these examples to convince yourself that you know what is going on. It is rare that you have to use two for loops but I thought it important to show you what one looks like. Double for loops usually occur only with matrices. Most other structures (data frames, lists, vectors) require only a single for loop. 

## Always Provide a Useful Result

It's important to provide results of any computation within a usable data structure such as a vector, list, or data frame. For example, consider the following. We create an empty vector to capture the result of the if statement which will be a logical expression (TRUE or FALSE). This way we can use that vector within other expressions. So in the example below we create a logical vector that we can then use as input to the bracket notation in combination with the vector x to find all the even numbers.

```
set.seed(123)
x <- round(runif(10,1,20))

logvec <- vector()            # Setup an empty vector
for (ii in 1:length(x)) {
  if (x[ii] %% 2 == 0) {
    logvec[ii] <- TRUE
  }
  else {
    logvec[ii] <- FALSE
  }
}
logvec

x[logvec]
```