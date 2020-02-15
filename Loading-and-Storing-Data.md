## Loading Data

Functions to load data will vary depending on whether the data can be pulled directly from the internet and the size of the data.

The typical loading function will have the following structure:

`
> load_dataname <- function(fromscratch = T){
>   if(fromscratch = T){
>     LOAD RAW DATA DIRECTLY FROM INTERNET
>     STANDARDIZE AND CLEAN
>     SAVE STANDARDIZED DATA
>   }else{
>     LOAD STANDARDIZED DATA
>   }
> }
`






To guarantee that data loading works across the team, almost always be loaded from either the github repository or from the dropbox folder "MSSL".

There are a few ways to do this using the function ```here::here()``` or ```system.file()``` so that it will work across machines. The examples below use ```readRDS()``` as an example, or other functions like ```read.csv2()``` will work similarly. Just be sure that the path is correct and machine neutral (assuming that everyone on the team has set-up their dropbox and github folders as per the [Workstation Setup directions](https://github.com/CenterForPeaceAndSecurityStudies/MSSLStyleGuide/wiki/Workstation-Setup).

### Reading from Dropbox
df <- readRDS(file=paste0(here::here(),'/../../MSSL/projects/package_name/data/file_name.Rds')

### Reading from github repository
df <- readRDS(system.file("extdata", "file_name.Rds", package = "BenchmarkingWar"))

## Storing Data

Data files that are over 100MB, or are proprietary or otherwise private, should not be saved to a Github repository. Instead, they should be saved to the Dropbox folder named "MSSL" if they need to be accessed by teammates or they should be kept on a personal machine with a note on that project's README or wiki and a warning in any R functions of who to contact for that datafile. 

Files that are kept on the github repository should be saved in the folder inst/extdata, as suggested in the [R manual](https://cran.r-project.org/doc/manuals/R-exts.html#Data-in-packages). In this case, inst stands for "installed files", and extdata stands for "external data". To save a file in R to extdata, use the code:

```R 
saveRDS(R_object_name, paste0(here::here(), "/inst/extdata/","save_name.rds"))
```

Note that ```saveRDS()``` is used instead of ```save()``` because it makes loading easier.
  