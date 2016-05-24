For the years 2013-2016, `TenK` provides datasets containing FTP urls for each 10-K filing. These can be loaded in R as follows:

```{r}
data("filings10K2013") # Exchange 2013 for 2014, 2015 or 2016 for later years.
dim(filings10K2013)
```

For more information about these data, execute `?filings10K2013` in the R console.

The master.idx file for each year were converted to CSV using the following script:

<script src="https://gist.github.com/JasperHG90/b7bd9bee3eed6ad7332f5cbce76a6b5f.js"></script>