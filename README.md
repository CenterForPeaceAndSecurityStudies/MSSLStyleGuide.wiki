Header code for README.Rmd, dropping that final period.


```{r}
---
output: github_document
---
<!-- README.md is generated from README.Rmd. Please edit that file -->

```{r, echo = FALSE}
knitr::opts_chunk$set(
  collapse = TRUE,
  comment = "#>",
  fig.path = "README-"
)
&#96
\`\`\` 
```




To link to a notebook:

```r
[00_displayed_text](Link)
```

The link will take the format:

```R
https://NAME_OF_OWNER_OR_ORG.github.io/NAME_OF_REPO/NAME_OF_NOTEBOOK.nb.html
```

For example: 
```R
[01_geochron_shapefiles](https://CenterForPeaceAndSecurityStudies.github.io/NamedEntities/01_geochron_shapefiles.nb.html)
```