#### Writing Functions

- R functions go in their own individual .r file.
- The name of the file should be the same as the name of the function
- [Functions should have documentation using roxygen headers](https://github.com/CenterForPeaceAndSecurityStudies/MSSLStyleGuide/wiki/Function-Documentation)

### fromscratch

For long functions that create and output a dataframe, it may make sense to give it the parameter "fromscratch" to give the option of loading the most recent output from this function. 

```R
  if(fromscratch){
...loading code...
    saveRDS(mssl_genealogies_polities,
            paste0(here::here(), #Switching to the here package instead of getwd()
                   "/inst/extdata/","mssl_genealogies_polities.rds"))
} else {
    mssl_genealogies_polities <- readRDS(system.file("extdata", "mssl_genealogies_polities.rds", package = "NamedEntities"))
  }
```
...doing stuff code...