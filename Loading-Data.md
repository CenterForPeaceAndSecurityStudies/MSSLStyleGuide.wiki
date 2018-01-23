To guarantee that data loading works across the team, data should almost always be loaded from either the github repository or from the dropbox folder "MSSL".

There are a few ways to do this using the function ```here::here()``` or ```system.file()``` so that it will work across machines. The examples below use ```readRDS()``` as an example, or other functions like ```read.csv2()``` will work similarly. Just be sure that the path is correct and machine neutral (assuming that everyone on the team has set-up their dropbox and github folders as per the [Workstation Setup directions](https://github.com/CenterForPeaceAndSecurityStudies/MSSLStyleGuide/wiki/Workstation-Setup).

### Reading from Dropbox
df <- readRDS(file=paste0(here::here(),'/../../MSSL/projects/package_name/data/file_name.Rds')

### Reading from github repository
df <- readRDS(system.file("extdata", "file_name.Rds", package = "BenchmarkingWar"))
  