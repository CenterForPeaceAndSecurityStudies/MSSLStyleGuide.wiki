#### Calling Functions

* As a lab, we'll be using the :: operator every single time we call a function from an external package, e.g. glue::glue, plyr::dplyr. See [here](http://kbroman.org/pkg_primer/pages/depends.html) for more information on calling functions from packages. 
* There are two exceptions. Markdown files should load *magrittr* for the "pipe" (%>%) function, and *ggplot2* for visualizing data. 
* All calls to external packages should made on the Imports and Suggests lines in the DESCRIPTION file. Any calls to library() in the analysis should be commented out.
* See the [Packrat](https://rstudio.github.io/packrat/) documentation for more information on reproducible package management. 

#### Package Paths

There are three main ways to store data in a R package:
* data/ - example datasets
* inst/extdata - raw data
* R/sysdata - data that functions need

Resources for further information:
* http://r-pkgs.had.co.nz/data.html


