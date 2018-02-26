## Summary 

There is an art to writing functions in that the more you do it the better you get. I don't know anyone who is good with R (or Python, SAS, MATLAB, etc) who is not also good at writing functions. This doesn't mean that the functions you are writing are complex, long, and/or tedious (at times they can be). It's usually the case that functions are written to make some aspect of your ongoing work easier. 

There is no need to keep writing the same statements over and over if you can encapsulate the code into a 
function and pass data to it as needed. Better yet you can share the code more easily with your colleagues if you have a collection of functions. They can read them into their environment and start using them. Better yet you could write a package but that will come later. 

## A Specific Example

Let's  look at an example. Write a function that takes one or more numeric values that 
represent the temperature on the Celius scale and converts that to a temperature in degrees 
Fahrenheit. A first pass might look something like this:

```
cel_to_fahr <- function(temp=0) {
#
# cel_to_fahr: A function to convert temp from C to F
# INPUT:  temp - a single numeric value or vector of temperatures in C
# OUTPUT: retvec - a vector of C temperatures converted to F
#
  retvec <- vector()
  for (ii in 1:length(temp)) {
    retvec[ii] <- (temp*1.8) + 32
  }
  return(round(retvec,2))
}
```

And if you run it with the default argument then all looks well:

```
> cel_to_fahr()
[1] 32
```

But what about running it on a range of temperatures ? Say from 0 to 10

```
> cel_to_fahr(0:10)
 [1] 32 32 32 32 32 32 32 32 32 32 32
There were 11 warnings (use warnings() to see them)
```

## Find the "Bug"

What happened ? Can you find the "bug" here ? We'll learn more about debugging next week
but for now I'll just go ahead and tell you that the bug is that in the part where we
compute the temp we forgot to use an index to the temp variable. So it never changes.
This kind of thing happens ALL THE TIME so get used to it. Debugging functions is also
an art and you have to work with functions a lot to become experienced at working with them.
One way to fix the problem is:

```
cel_to_fahr <- function(temp=0) {
#
# cel_to_fahr: A function to convert temp from C to F
# INPUT:  temp - a single numeric value or vector of temperatures in C
# OUTPUT: retvec - a vector of C temperatures converted to F
#
  retvec <- vector()
  for (ii in 1:length(temp)) {
    retvec[ii] <- (temp[ii]*1.8) + 32
  }
  return(round(retvec,2))
}

> cel_to_fahr(0:10)
 [1] 32.0 33.8 35.6 37.4 39.2 41.0 42.8 44.6 46.4 48.2 50.0
```

## Name the Results

Okay that looks better although it isn't clear what temperature in Celius corresponds
to what temperature in Fahrenheit. At least not to me. While this isn't a bug it is 
confusing to read so we need to apply some names to the return vector. We don't have to 
but if we want people to use our function then perhaps we should. 

```
cel_to_fahr <- function(temp=0) {
#
# cel_to_fahr: A function to convert temp from C to F
# INPUT:  temp - a single numeric value or vector of temperatures in C
# OUTPUT: retvec - a vector of C temperatures converted to F
#
  retvec <- vector()
  for (ii in 1:length(temp)) {
    retvec[ii] <- (temp[ii]*1.8) + 32
  }
  names(retvec) <- temp
  return(round(retvec,2))
}

 cel_to_fahr(0:10)
   0    1    2    3    4    5    6    7    8    9   10 
32.0 33.8 35.6 37.4 39.2 41.0 42.8 44.6 46.4 48.2 50.0 
```

## Make Your Function "Idiot Proof"

This much better because we can now easily see, for example, that 10 degrees Celsius 
corresponds to 50 degrees Fahrenheit. Now are we done ? Well it depends. We need to 
check the input to the function to make sure that what someone is giving us actually is
a numeric quantity.

```
cel_to_fahr <- function(temp=0) {
#
# cel_to_fahr: A function to convert temp from C to F
# INPUT:  temp - a single numeric value or vector of temperatures in C
# OUTPUT: retvec - a vector of C temperatures converted to F
#
  if (!is.numeric(temp)) {
    stop("Sorry - I need a numeric value(s) to do my job")
  }
  retvec <- vector()
  for (ii in 1:length(temp)) {
    retvec[ii] <- (temp[ii]*1.8) + 32
  }
  names(retvec) <- temp
  return(round(retvec,2))
}

> cel_to_fahr(letters)
Error in cel_to_fahr(letters) : 
  Sorry - I need a numeric value(s) to do my job
```

## Add More Capability ? 

What else could we do ? Well we could make the function go the other way - like
make it accept temperatures in Fahrenheit and then return temperatures in Celsius.
We would then need an argument to indicate what scale the input temperature is in. 

```
cel_to_fahr <- function(temp=0,scale="c") {
#
# cel_to_fahr: A function to convert temp from C to F
# INPUT:  temp - a single numeric value or vector of temperatures in C
# .       scale - a "c" or "f" to indicate the scale of "temp"
# OUTPUT: retvec - a vector of C temperatures converted to F
#
  if (!is.numeric(temp)) {
    stop("Sorry - I need a numeric value(s) to do my job")
  }
  retvec <- vector()
  for (ii in 1:length(temp)) {
    if (scale == "c") {
        retvec[ii] <- (temp[ii]*1.8) + 32
    } else {
        retvec[ii] <- (temp[ii]-32)/1.8
    }
  }
  names(retvec) <- temp
  return(round(retvec,2))
}

> cel_to_fahr(32:45,scale="f")
  32   33   34   35   36   37   38   39   40   41   42   43   44   45 
0.00 0.56 1.11 1.67 2.22 2.78 3.33 3.89 4.44 5.00 5.56 6.11 6.67 7.22 

```

## Keep Cleaning Up 

This is great but technically we still have problems. Our code just assumes that if 
the "scale" argument is anything but "c" then it must be "f". For example look what happens
if I supply a non sensical value for the scale argument. It just assumes that if the value isn't "c"
then it must be "f". We get some output that looks correct but we should really code around
this. 

```
> cel_to_fahr(32:45,scale="zzzzz")
  32   33   34   35   36   37   38   39   40   41   42   43   44   45 
0.00 0.56 1.11 1.67 2.22 2.78 3.33 3.89 4.44 5.00 5.56 6.11 6.67 7.22 
> 
```

## When Are You Finished ? 

In the end you are never really done. You have to anticipate all the things someone
could do to the function to mess it up. Usually people are not trying to be mean - it's
just that they assume that your function will work in all circumstances. So the burden is
on you to make your code resistant to strange and incorrect input. You also have to 
look for possible problems in your logic such as that which we just found. So no - you 
are never really done. It also depends who the code if for. If you are making a package
then you really need to make sure your functions are robust and resistant to errors. 