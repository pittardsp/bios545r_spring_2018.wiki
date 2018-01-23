## Summary

Yesterday I went to some length to explain to you why you should even bother with learning R. After all, for some it's just something you've been told you should pursue which is a reasonable motivation on its own. Still, keep in mind that the larger context involves the idea that the more independent you can become in terms of computation and analysis the better off you will be independently of your ultimate domain of interest. Learning R helps achieve this goal of independence although other languages such as Python have good qualities as well. While I'm confident that R is a great language to learn I just wanted ti impress upon you the idea that one must be open to learning other languages and frameworks as part of a growing professional career. 

## Rstudio

In the early days of R, (the late 90s), and up until say 2010 there weren't very many IDEs (Integrated Development Environments) available for R which meant one had to be productive with what was essentially a command line / console prompt. The Windows version of R had a built in window manager of sorts (it still does in fact) but it was still a bit difficult to navigate folders, find documentation, and managing one's environment. RStudio has changed that significantly and offers an excellent environment in which to develop code. In fact I rarely exit RStudio in my laptop and it's pretty much active all the time. I can also use it to develop Web and LaTeX based presentations which is a true convenience. Over time and with repeated use, you will become more comfortable with R. 

## CRAN and Installing Packages

One of the "selling points" of R relates to the abundance of packages that are available for downloading. Yesterday I think I had mentioned that there we around 6,000 packages in CRAN but when I checked today I saw that the actual number is [somewhere around 10,000](https://rviews.rstudio.com/2017/01/06/10000-cran-packages/) ! I had no idea that the number had grown so significantly but this is all to your advantage because it means that there are lots of neat packages available to you. As a reminder you can easily download and install packages using R Studio by using the Tools -> Install Packages menu item. You could also do this from the console by typing something like the following which would install the package named "acuar".

`` 
install.packages("actuar")
``

After you have installed the package you might want to know more about what is in the package. We talked about how to do that yesterday.

``
library(help="actuar")
``

You could also use the Help function in the lower right pane of RStudio to find this information also. Now, to actually USE the functions within the library one must first load the package contents by using the library function:

``
library(actuar)
``

when downloading a new package it is useful to see if there are "vignettes" available that provide specific examples of how to use the functions available within a given package. For example with respect to the "actuar" package one could type the following at the R Console prompt to see a guided walkthrough of the package. If a vignette is available there will be a web page loaded with the contents. These vignettes can also be access through [the CRAN web page](https://cran.r-project.org/web/packages/actuar/index.html) associated with the package.   

``
vignette("actuar")
``


## Accessing Files on the Internet

One of the cool things about R is that it can easily access data sources on the Internet. For example, let's download a .CSV file that represents the words contained in 8,000 tweets about "coffee". There are two columns with the first being the words and the second being the number of times that particular word shows up across all 8,000 tweets. How do we access this file ? Well in this case I am hosting it on the Github account associated with this class so you can get it as follows:

``
url <- 
coffee_df <- read.table

[[https://github.com/pittardsp/bios545r_spring_2018/blob/master/IMG/pic_recap_wordcloud.png|alt=octocat]]