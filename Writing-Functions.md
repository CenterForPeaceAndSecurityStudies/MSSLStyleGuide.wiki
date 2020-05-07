#### Writing Functions

- R functions go in their own individual .r file.
- The name of the file should be the same as the name of the function
- [Functions should have documentation using roxygen headers](https://github.com/CenterForPeaceAndSecurityStudies/MSSLStyleGuide/wiki/Function-Documentation)

### fromscratch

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

#### Calling Functions

* As a lab, we'll be using the :: operator every single time we call a function from an external package, e.g. glue::glue, plyr::dplyr. See [here](http://kbroman.org/pkg_primer/pages/depends.html) for more information on calling functions from packages. 
* There are two exceptions. Markdown files should load *magrittr* for the "pipe" (%>%) function, and *ggplot2* for visualizing data. 
