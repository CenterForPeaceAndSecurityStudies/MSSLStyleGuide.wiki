Research projects at the cPASS Machine-Learning for Social Science Lab (MSSL) are complex in terms of authors, methods, and data. MSSL has adopted a project management system based on Github, RStudio, and Latex that is:

* efficient - everyone has access to every part of the project
* organized - establishes a central repository for data, analysis, issues, and tasks
* transparent - changes are tracked and previous iterations can be instantly recalled
* replicable - when ready the repository can be made public and serve as the replication package

This Github repository titled MSSLStyleGuide documents this system as it develops and guides new users in setting up a work station, joining a project, and developing and documenting content.


## Setup

[Workstation Setup](https://github.com/CenterForPeaceAndSecurityStudies/MSSLStyleGuide/wiki/Workstation-Setup) - How to install and setup the software that you will use

[Project Setup](https://github.com/CenterForPeaceAndSecurityStudies/MSSLStyleGuide/wiki/Project-Setup) - How to get started on a specific project

[Setup for Writing](https://github.com/CenterForPeaceAndSecurityStudies/MSSLStyleGuide/wiki/Setup-for-Writing) - Alternative setup and workflow instructions for those who will only be contributing to papers and will not need R/RStudio.


## Datawork

[Writing Functions](https://github.com/CenterForPeaceAndSecurityStudies/MSSLStyleGuide/wiki/Writing-Functions)

[Storing Data](https://github.com/CenterForPeaceAndSecurityStudies/MSSLStyleGuide/wiki/Storing-Data)

[Loading Data](https://github.com/CenterForPeaceAndSecurityStudies/MSSLStyleGuide/wiki/Loading-Data)

### General Coding

Underscores "_" not periods "."

Check out styler package

### Functions in R

#### Calling Functions

- [Calling functions from other packages](http://kbroman.org/pkg_primer/pages/depends.html)
- As a lab, we'll be using the :: operator every single time we call a function from an external package, e.g. glue::glue, plyr::dplyr

### Packages

- All calls to external packages should made on the Imports and Suggests lines in the DESCRIPTION file. Any calls to library() in the analysis should be commented out.
- [Packrat](https://rstudio.github.io/packrat/)

### Analysis in R-Notebook

All analysis should be in an R-Notebook.

select File -> New File -> R Notebook

### R-Markdown

Each R-Markdown should be self-contained with unique outputs 
