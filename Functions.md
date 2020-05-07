#### Writing Functions

- R functions go in their own individual .r file.
- The name of the file should be the same as the name of the function
- [Functions should have documentation using roxygen headers](https://github.com/CenterForPeaceAndSecurityStudies/MSSLStyleGuide/wiki/Function-Documentation)

#### fromscratch

For long functions that create and output a dataframe, it may make sense to give it the parameter "fromscratch" to give the option of loading the most recent output from this function. This code will likely look like this:

```R
if(fromscratch){
  #### ...loading code...
  saveRDS(df_name,
    paste0(here::here(), "/inst/extdata/","save_name.rds"))
} else {
  df_name <- readRDS(system.file("extdata", "save_name.rds", package = "package_name"))
}

#### ...doing stuff code...
```

#### Function documentation

MSSL follows Hadley Wickham's guide to documenting functions as described at http://r-pkgs.had.co.nz/man.html:

1. Add roxygen comments to your .R files.

2. Run press Ctrl/Cmd + Shift + D in RStudio (or run devtools::document()) to convert roxygen comments to .Rd files. (devtools::document() calls roxygen2::roxygenise() to do the hard work.)

3. Preview documentation with ?.

4. Rinse and repeat until the documentation looks the way you want.

#### roxygen template

The simplest documentation should include the following:

```{r}
#' (Title of the documentation)
#'
#' (Description briefly describing what the function does)
#'
#' @param (parameter1 name) (description of parameter 1)
#' @param (parameter2 name) (description of parameter 2)
#' @param (parameter3 name) (description of parameter 3)
#'
#' @return (output name) (description of output) 
#'
#' @examples
#' (executable code that uses the function) 
#' 
```

#### roxygen sample 

This sample is straight from Hadley's guide. It shows code for the function sum(..., na.rm = FALSE). Note the use of formatting commands like \code and \link.

```{r}
#' Sum of vector elements.
#'
#' \code{sum} returns the sum of all the values present in its arguments.
#'
#' This is a generic function: methods can be defined for it directly
#' or via the \code{\link{Summary}} group generic. For this to work properly,
#' the arguments \code{...} should be unnamed, and dispatch is on the
#' first argument.
#'
#' @param ... Numeric, complex, or logical vectors.
#' @param na.rm A logical scalar. Should missing values (including NaN)
#'   be removed?
#' @return If all inputs are integer and logical, then the output
#'   will be an integer. If integer overflow
#'   \url{http://en.wikipedia.org/wiki/Integer_overflow} occurs, the output
#'   will be NA with a warning. Otherwise it will be a length-one numeric or
#'   complex vector.
#'
#'   Zero-length vectors have sum 0 by definition. See
#'   \url{http://en.wikipedia.org/wiki/Empty_sum} for more details.
#' @examples
#' sum(1:10)
#' sum(1:5, 6:10)
#' sum(F, F, F, T, T)
#'
#' sum(.Machine$integer.max, 1L)
#' sum(.Machine$integer.max, 1)
#'
#' \dontrun{
#' sum("a")
#' }
```

#### Calling Functions

* As a lab, we'll be using the :: operator every single time we call a function from an external package, e.g. glue::glue, plyr::dplyr. See [here](http://kbroman.org/pkg_primer/pages/depends.html) for more information on calling functions from packages. 
* There are two exceptions. Markdown files should load *magrittr* for the "pipe" (%>%) function, and *ggplot2* for visualizing data. 
