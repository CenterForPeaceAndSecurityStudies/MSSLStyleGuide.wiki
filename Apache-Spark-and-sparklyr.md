## Installation

### Update RStudio
Before installing Spark, it's a good time to update your RStudio if you haven't recently. Do this within RStudio go to Help -> Check for Updates or by going to [RStudio Downloads](https://www.rstudio.com/products/rstudio/download/#download) and getting the relevant version.

### Install Spark
You can install from R following the directions on the [sparklyr page](http://spark.rstudio.com/). Check for the most recent version of Spark with the command `spark_available_versions()` (as of 4/20/18 it was 2.3.0).

```{r}
# Installation
install.packages("sparklyr")
library(sparklyr)
spark_install(version = "2.3.0")

# Connecting to Spark
sc <- spark_connect(master = "local")
```




