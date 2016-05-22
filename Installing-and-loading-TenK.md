To install the `TenK` package, open up Rstudio and execute:

```r
# Install if not present
if(!require(devtools)) install.packages("devtools")
# Load
library(devtools)
# Install TenK from github
install_github("JasperHG90/TenK")
```

You can then load the package as follows:

```r
library(TenK)
```