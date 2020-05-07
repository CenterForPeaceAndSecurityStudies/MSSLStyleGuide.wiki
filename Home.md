Research projects at the cPASS Machine-Learning for Social Science Lab (MSSL) are complex in terms of authors, methods, and data. MSSL has adopted a project management system based on Github, RStudio, and Latex that is:

* efficient - everyone has access to every part of the project.
* organized - establishes a central repository for data, analysis, issues, and tasks.
* transparent - changes are tracked and previous iterations can be instantly recalled.
* replicable - when ready the repository can be made public and serve as the replication package.

This Github repository titled MSSLStyleGuide documents this system as it develops and guides new users in setting up a work station, joining a project, and developing and documenting content.



## Setup

* [Workstation Setup](https://github.com/CenterForPeaceAndSecurityStudies/MSSLStyleGuide/wiki/Workstation-Setup) - how to install and setup the software that you will use.
* [Repository Setup](https://github.com/CenterForPeaceAndSecurityStudies/MSSLStyleGuide/wiki/Repository-Setup) - how to get started on a specific project.
* [Project/Package Setup](https://github.com/CenterForPeaceAndSecurityStudies/MSSLStyleGuide/wiki/Project-Setup) - initial setup for a new project / package.
* [Writing Setup](https://github.com/CenterForPeaceAndSecurityStudies/MSSLStyleGuide/wiki/Setup-for-Writing) - alternative setup and workflow instructions for those who will only be contributing to papers and will not need R/RStudio.
* [Project Organization](https://github.com/CenterForPeaceAndSecurityStudies/MSSLStyleGuide/wiki/Project-Organization) - some guidelines on where to keep what.

## Documentation

Documentation for MSSL projects should be kept in one of four places:

* [Functions Documentation](https://github.com/CenterForPeaceAndSecurityStudies/MSSLStyleGuide/wiki/Function-Documentation) - ROxygen comments describing the function's purpose, usage, and parameters
* [Issues](https://github.com/CenterForPeaceAndSecurityStudies/MSSLStyleGuide/wiki/Issues) - anything that needs action, including data coding, code writing, analysis, paper writing, and admin.
* [R-Notebooks](https://github.com/CenterForPeaceAndSecurityStudies/MSSLStyleGuide/wiki/RNotebooks)  and [README](https://github.com/CenterForPeaceAndSecurityStudies/MSSLStyleGuide/wiki/README)  - documentation related to data and analysis.
* [Wiki](https://github.com/CenterForPeaceAndSecurityStudies/MSSLStyleGuide/wiki/Wiki) - information relevant to the project that doesn't need action and isn't tied to the code or data.

## Datawork

* [Loading and Storing Data](https://github.com/CenterForPeaceAndSecurityStudies/MSSLStyleGuide/wiki/Loading-and-Storing-Data) - how to read-in and save datasets in a clear and reproducible manner.
* [Writing Functions](https://github.com/CenterForPeaceAndSecurityStudies/MSSLStyleGuide/wiki/Writing-Functions) - how to automate operations. 
* [General Coding Practices]()
* When naming objects, use underscores ("_"), not periods (".") or CamelCase.

* Check out the [styler](https://cran.r-project.org/web/packages/styler/index.html) package for more information. 


### Functions in R

#### Calling Functions

* As a lab, we'll be using the :: operator every single time we call a function from an external package, e.g. glue::glue, plyr::dplyr. See [here](http://kbroman.org/pkg_primer/pages/depends.html) for more information on calling functions from packages. 
* There are two exceptions. Markdown files should load *magrittr* for the "pipe" (%>%) function, and *ggplot2* for visualizing data. 


#### Packages

* All calls to external packages should made on the Imports and Suggests lines in the DESCRIPTION file. Any calls to library() in the analysis should be commented out.
* See the [Packrat](https://rstudio.github.io/packrat/) documentation for more information on reproducible package management. 

### Analysis in R-Notebook

* All analysis should be in an R-Notebook.
* R-Notebooks can be accessed in File -> New File -> R Notebook.

### R-Markdown

* Each R-Markdown should be self-contained with unique outputs. 
* See [here](https://github.com/CenterForPeaceAndSecurityStudies/MSSLStyleGuide/wiki/RNotebooks) for an outline of the suggested preamble for R-Markdown files.

### Plots

* See the Wiki page for [plots and visualizations](https://github.com/CenterForPeaceAndSecurityStudies/MSSLStyleGuide/wiki/Plots) in R and other software. 

### Tables

* See the Wiki page for [tables](https://github.com/CenterForPeaceAndSecurityStudies/MSSLStyleGuide/wiki/Tables) in R and LaTex.

### Tools

* See the Wiki page for [tools](https://github.com/CenterForPeaceAndSecurityStudies/MSSLStyleGuide/wiki/Tools) in R. 

## [Paper Writing guide](https://github.com/CenterForPeaceAndSecurityStudies/MSSLStyleGuide/wiki/Paper-Writing)

MSSL writes with TeX, but prefers the document processor [LyX](https://www.lyx.org/), a sort of Word for Latex. If you use LyX for editing, you should still save/export as a .tex file to push to the Github repo. 

LyX 2.3.0 is out and easy to install on Linux, but doesn't have an official easy-install version for Windows, but you can use the unofficial [LyXWinInstaller](https://sourceforge.net/projects/lyxwininstaller/?source=navbar), which will also update MikTex. [This link](http://ftp.lyx.de/LyXWinInstaller/LyX2.3.0/LyX-230-Installer-6.exe) will download the updater. 

The [Paper Writing](https://github.com/CenterForPeaceAndSecurityStudies/MSSLStyleGuide/wiki/Paper-Writing) page discusses workflow, templates, and best practices.