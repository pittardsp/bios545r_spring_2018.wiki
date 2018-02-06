## Summary

We took a tour of factors, matrices, and lists. These are all important data types which must be taken into account when analyzing data. One thing that might have escaped your attention (or not) is that vectors and matrices are for hosting only homogeneous data types. That is, either a vector is numeric, character, a data, or a factor. It cannot contain more than one type at a time. Look what happens when you try to add a character element to a pre-existing numeric vector. R doesn't know what to do so it turns the entire vector into a character vector. That's something to keep in mind. 

```
x <- 1:10
c(x,"11")
 [1] "1"  "2"  "3"  "4"  "5"  "6"  "7"  "8"  "9"  "10" "11"
```

## Matrices

Matrices can be thought of as a generalization of vectors. That is, if you have a vector with a sufficient number of elements you can use the **dim** function to impose dimensions. Bracket notation works with matrices just as it did with vectors and you will soon discover that bracket notation also works with data frames. So, as I've said before, you should become facile with using bracket notation ! 

## Character vectors

I discussed **grep** and how it can be used to ease searching for patterns within character vectors. This is important when given data that has lots of categories and factors. Many times you are interested in only a subset of data and being able to search through a lot of data using patterns can accelerate your analysis. I mentioned a couple of web pages that provide cheat sheets for regular expression work. The first one is available (here)[https://www.rstudio.com/wp-content/uploads/2016/09/RegExCheatsheet.pdf] The second one is (here)[http://www.cbs.dtu.dk/courses/27610/regular-expressions-cheat-sheet-v2.pdf] 

## Lists

Whereas vectors and matrices are limited to hosting only homogeneous data, lists are designed to accommodate different data types. This is necessary primarily because many of R's statistical functions will return structures in the form of lists. I presented the example of the linear modeling function.

```
mylm <- lm(mpg~.,data=,mtcars)

str(mylm,0)

names(mylm)
 [1] "coefficients"  "residuals"     "effects"       "rank"         
 [5] "fitted.values" "assign"        "qr"            "df.residual"  
 [9] "xlevels"       "call"          "terms"         "model"        

# We can access elements of the list 

mlym$residuals

mylm$effects
  (Intercept)           cyl          disp            hp          drat 
-1.136497e+02 -2.859568e+01  6.131391e+00 -3.061197e+00 -4.058009e+00 
           wt          qsec            vs            am          gear 
-8.802034e+00 -1.987287e+00  3.602342e-01  3.804502e+00 -9.857538e-01 
         carb                                                         
-6.377059e-01  2.679169e+00  2.072950e+00 -6.318915e-03 -1.254563e+00 
                                                                      
 2.453586e-02  4.730750e+00  5.654391e+00 -9.629859e-01  5.285476e+00 
                                                                      
-1.333950e+00 -9.287503e-01 -2.204646e+00 -7.723442e-01  3.228137e+00 
                                                                      
-2.849364e-01  2.549272e+00  4.116721e+00 -1.854365e+00  4.859340e-02 
                            
 9.356676e-01 -2.205753e+00 
```

We will look more at lists in several upcoming lectures. You might also look at a 
(Youtube playlist)[https://www.youtube.com/watch?v=Q1BJzvKWy9c&list=PL905DXZOAgwwj16m6C3ioh6aVKDDrEiiO]
where I work through list structures. 