Data files that are over 100MB, or are proprietary or otherwise private, should not be saved to a Github repository. Instead, they should be saved to the Dropbox folder named "MSSL" if they need to be accessed by teammates or they should be kept on a personal machine with a note on that project's README or wiki and a warning in any R functions of who to contact for that datafile. 

Files that are kept on the github repository should be saved in the folder inst/extdata, as suggested in the [R manual](https://cran.r-project.org/doc/manuals/R-exts.html#Data-in-packages). In this case, inst stands for "installed files", and extdata stands for "external data". To save a file in R to extdata, use the code:

```R 
saveRDS(R_object_name, paste0(here::here(), "/inst/extdata/","save_name.rds"))
```

Note that ```saveRDS()``` is used instead of ```save()``` because it makes loading easier.