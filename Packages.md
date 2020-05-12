#### Calling Functions

* As a lab, we'll be using the :: operator every single time we call a function from an external package, e.g. glue::glue, plyr::dplyr. See [here](http://kbroman.org/pkg_primer/pages/depends.html) for more information on calling functions from packages. 
* There is one exception. Markdown files should load *ggplot2* for visualizing data. 
* All calls to external packages should made on the Imports and Suggests lines in the DESCRIPTION file. Any calls to library() in the analysis should be commented out.
* See the [Packrat](https://rstudio.github.io/packrat/) documentation for more information on reproducible package management. 

#### Magrittr
* MSSL makes use of the "pipe" (%>%) operator in analysis files. Running magrittr::`%>%` is inefficient so we have devised a way to call the pipe function with ease. In the preliminaries section of the notebook, run: 
```{r}
`%>%` <- magrittr::`%>%`
```

#### Package Paths

There are three main ways to store data in a R package:
* data/ - example datasets
* inst/extdata - raw data
* R/sysdata - data that functions need

Resources for further information:
* http://r-pkgs.had.co.nz/data.html


