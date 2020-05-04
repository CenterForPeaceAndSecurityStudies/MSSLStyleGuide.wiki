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

# Preliminaries
```{r setup, include=FALSE}
rm(list=ls())
knitr::opts_chunk$set(echo = TRUE)
```
# Set up
```{r}
library(magrittr)
library(ggplot2)
```

```