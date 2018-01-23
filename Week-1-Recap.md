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

One of the cool things about R is that it can easily access data sources on the Internet. For example, let's download a .CSV file that represents the words contained in 8,000 tweets about "coffee". There are two columns with the first being the words and the second being the number of times that particular word shows up across all 8,000 tweets. How do we access this file ? Well in this case I am hosting it on the Github account associated with this class so you can get it as follows. Note that when viewing the code below you can scroll to the right to
see the complete URL:

```
url <- 'https://raw.githubusercontent.com/pittardsp/bios545r_spring_2018/master/SUPPORT/coffee_df.csv'
coffee_df <- read.table(url)

# Let's get rid of the row names as we don't need them

rownames(coffee_df) <- NULL

# Let's look at the first 15 lines. These are the words that occur most 
# frequently across all 8,000 tweets.

head(coffee_df,15)

      word freq
1     like  561
2  morning  492
3      get  469
4     good  394
5      day  392
6     need  372
7    drink  337
8      can  333
9      now  328
10    time  311
11   today  297
12     one  291
13    dont  286
14    shop  252
15    love  249

```

## Word Cloud

A better way to represent this information is to create something known as a "word cloud" which is a graphic representation of word frequency counts. As always, humans respond to pictures more than words and numbers. Lucky for us there is a package called *wordcloud* that will help us. You will need to install it because it is not part of the base R installation. So go ahead and do that first. We will also use a package called *RColorBrewer* that will help us generate an attractive color palette which can be used to represent the words. So go ahead and install that also.

```
# Load the supporting package libraries for later work

library(wordcloud)
library(RColorBrewer)

# Pick 4 colors from the Dark2 color palette
color_palette <- brewer.pal(4,"Dark2") 

# Now draw the wordcloud. We'll plot only the 90 most frequently 
# occurring terms

wordcloud(coffee_df$word,
          coffee_df$freq,
          max.words = 90,
          colors = color_palette)
```

You should see something like the following. The larger the word the more significant it is relative to the 8,000 tweets. So you can get some idea about what people are saying about "coffee". Notice that the words "morning" and "like" stick out in a big way which suggests, not so surprisingly, that people like to have coffee in the morning. 

A more subtle observation relates to the idea that word "starbucks" shows up, (though less significantly than "morning" and "like"), which might be encouraging to the Starbucks chain since it appears that people equate "coffee" to "Starbucks" - at least as far as these 8,000 tweets are concerned. This is interesting because what might happen if there were, for example, a negative event at Starbucks - like a food poisoning outbreak or some ongoing negative corporate practice that just came to light ? So perhaps attempting to use Twitter to gauge short term or "for the day" sentiment might be reasonable but perhaps not in the longer term for the simple reason that things can change rapidly.

[[https://github.com/pittardsp/bios545r_spring_2018/blob/master/IMG/pic_recap_wordcloud.png|alt=octocat]]

## Katy Perry 

I don't think it is particularly mind blowing that people who drink coffee in fact like it - or that they might enjoy drinking it in the morning. Let's look at another example that might be more interesting. Yesterday I  mentioned Katy Perry as an example of someone who might be the subject of a given Tweet especially if she has a new album out. Publicists and record companies care very much about what the public thinks about a recording artist so they invest a lot of time and energy into mining comments. They employ data scientists to do lots of analysis on how an artist is being perceived. I've made a available a data frame containing some words extracted from tweets about Katy Perry. The process to read the file and make a word cloud is quite similar to that above. 

One does not need to know much about Katy Perry to see that many of the individuals who are tweeting about her
might think that she has had plastic surgery or are perhaps responding to suggestions of such. To make this determination would require more in depth analysis but you get the over all point.

```
url <- 'https://raw.githubusercontent.com/pittardsp/bios545r_spring_2018/master/SUPPORT/katy_perry.csv'
kp_df <- read.table(url,header=TRUE)

head(kp_df,15)

# Pick 4 colors from the Dark2 color palette

color_palette <- brewer.pal(4,"Dark2") 

# Now draw the wordcloud. We'll plot only the 90 most frequently 
# occurring terms

wordcloud(kp_df$word,
          kp_df$freq,
          max.words = 90,
          colors = color_palette)
```
[[https://github.com/pittardsp/bios545r_spring_2018/blob/master/IMG/pic_wordcloud_kp.png|alt=octocat]]

