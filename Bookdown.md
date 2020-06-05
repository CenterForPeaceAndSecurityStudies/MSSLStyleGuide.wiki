#### Overview 
* Bookdown is an R package that allows to create articles, dissertations, and books in R.
* Bookdown's infrastructure is similar to Blogdown, so those who have made their own websites with R/Hugo/Blogdown will be familiar with the mix of .Rmd, .yml, and .html files, as well as the overall project structure. 
* The writing portion of Bookdown takes place in an .Rmd file, and any analysis and relevant outputs go inside an R chunk. 

#### Packages
* There are several packages that are well integrated into the Bookdown infrastructure. 
   * ```knitr::kable``` and ```kableExtra::``` allow you to integrate LaTeX and html tables with R. See [here](https://github.com/CenterForPeaceAndSecurityStudies/MSSLStyleGuide/wiki/Tables) for a guide on producing tables in R markdown files. 
* Of course, ```ggplot2``` objects and other visualization packages can be easily formatted in .Rmd and Bookdown.

#### Creating bibliographies
* Back to ```knitr::kable``` and ```kableExtra::```. 

#### Possible issues
* put prefer to use Rmarkdowns and can refresh on the chrome browser
* with bookdown have to manually knit each chapter, sometimes have to knit index chapter first
* Rex's flow: write each chapter as a Rmarkdown, and then turn into bookdown book

#### Examples
* [How to be Careful with Covid-19 Counts: A Practical Guide for Data Scientists](https://rexdouglass.github.io/How_to_be_Careful_with_Covid19_Counts/index.html)

#### Further resources
* [Bookdown GitHub](https://github.com/rstudio/bookdown-demo) - clone to your personal computer and create your own books! 
* [Authoring books in Bookdown](https://bookdown.org/yihui/bookdown/) - a step-by-step guide on how to create a high quality book or manuscript in R. 
* [Bookdown video](https://rstudio.com/resources/webinars/introducing-bookdown/) - for those who are audio and visual learners. 