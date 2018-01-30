Header code for README.Rmd:

```R
---
output: github_document
---
<!-- README.md is generated from README.Rmd. Please edit that file -->

```{r, echo = FALSE}
knitr::opts_chunk$set(
  collapse = TRUE,
  comment = "#>",
  fig.path = "README-"
)``` 

```

To link to a notebook:

```R
[00_displayed_text](Link)
```

The link will take the format:

```R
https://CenterForPeaceAndSecurityStudies.github.io/NAME_OF_REPO/NAME_OF_NOTEBOOK.nb.html

For example: https://CenterForPeaceAndSecurityStudies.github.io/NamedEntities/0x_googlesheet_validation.nb.html
```