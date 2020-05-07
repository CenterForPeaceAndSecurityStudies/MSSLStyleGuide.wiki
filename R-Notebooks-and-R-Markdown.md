#### Analysis in R-Notebook

* All analysis should be in an R-Notebook.
* R-Notebooks can be accessed in File -> New File -> R Notebook.

#### R-Markdown

* Each R-Markdown should be self-contained with unique outputs. 
* See [here](https://github.com/CenterForPeaceAndSecurityStudies/MSSLStyleGuide/wiki/RNotebooks) for an outline of the suggested preamble for R-Markdown files.


R-Notebooks and R-Markdown files should be formatted in line with the example below.

#### Preamble

These settings ensure that the file compiles to HTML correctly. 

```R

---
title: "01_Notebook_Name"
author: "Your Name"
date: "January 1, 2000"
output:
  html_document:
    toc: yes
  html_notebook:
    toc: yes
    toc_float: yes
editor_options:
  chunk_output_type: inline
---

<style>
body {
    position: absolute;
    left: 0px;
    max-width: 2000px;
    }
body .main-container {
    max-width: 2000px;
}
</style>
```

#### Document Set Up

After specifying the preamble, one should specify whether to include R code chunks (echo = TRUE) and to clear the global environment. Then, any essential packages that need to be loaded can be done in the next chunk. 

```R
# Preliminaries
rm(list=ls())
knitr::opts_chunk$set(echo = TRUE)

# Set up
library(magrittr)
library(ggplot2)
```