## Seminar/Lab Sentiment Analysis

## INTRODUCTION

We are now going to look at specific social media posts to determine opinions.  Using the R software package you are going to analyse a set of microblog posts that were made in 2016 at a Danish art installation held on the beach.  Visitors moved around the exhibit and posted comments using a mobile app that was triggered by a QR code.  You can find some data on BBL that will be used for this analysis (download this onto your PC and take a look at it).
    
We will be creating a number of visualisations today, you should reflect later on using lab session techniques as a means to analyse customer opinions. For example, could you use social media to calculate emotion at stages of a customer journey (thinking of buying, buying, post purchase).   

The lab aims to cover a number of activities: 1) Introductory use of R and the Syuzhet Package (see ftp://cran.r-project.org/pub/R/web/packages/syuzhet/vignettes/syuzhet-vignette.html) 2) basic data analysis and 3) emotion detection.  Throughout the lab, try to think about how data and specific visualisations can be used to better understand a market, customer or product experience.

### A QUICK AND EASY WORDCLOUD

Word clouds are a useful 1st visualisation in many cases.  Load the wadden.csv file (copy file from Blackboard to h:\emotext.csv) and review the text microblogs in an editor or Excel.  Create a wordcloud using one of the online tools (e.g. https://tagul.com/)
 
How many objects and variables were loaded (see Output – Environment) - explore some of the data.  This WordCloud gives you some basic insight into what people are posting, using the ever popular word frequency. Why not change the colours?



### R – A STATS AND GRAPH PACKAGE

R is a language and environment for statistical computing and graphics.  Similar to many development environments, it allows the user to add specific packages (which in our case will be sentiment analysis). The same analysis carried out today can be used with a CSV file of tweets extracted using NodeXL. 

### GETTING STARTED

Find R  and start it to get the user interface:

We will be editing R code and running it in this console. But first need to make sure that all the libraries are available to use:
Try “library(ggplot2)” in the Source code window and Run.
If the package is not available, go to Packages  Install Packages and install ggplot2. 

### TEMPORAL ANALYSIS

The art installation was on the beach for 6 weeks and it would be interesting to see the number of posts on each day.
We will now use some new libraries:

library(ggplot2)  // A data visualisation library
library(lubridate)// Helper library for dealing with dates and times
library(scales)   // A scaling library for visualisation

You can install these packages (and others we will use later) by entering the following into the console window:

install.packages("ggplot2") – If not already installed
install.packages("lubridate")
install.packages("scales")
install.packages("syuzhet")
install.packages("reshape2")

See code emotext.R and try to run with your csv file:

location,date,time,text

Well done! You finished the lab.

Think about how you could use sentiment analysis for:

•	Brand Health
•	Manage a crisis with a product or service
•	Competitive Research
•	Evaluate Initiatives
•	User or experience Research (Coursework – personas & jounaeys)

You can also find more interesting discussion on sentiment (including the library you used):
-	http://blog.revolutionanalytics.com/2016/01/twitter-sentiment.html
-	http://www.matthewjockers.net/2016/08/11/more-syuzhet-validation/


