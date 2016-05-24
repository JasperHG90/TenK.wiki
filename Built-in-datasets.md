For the years 2013-2016, `TenK` provides datasets containing FTP urls for each 10-K filing. These can be loaded in R as follows:

```{r}
data("filings10K2013") # Exchange 2013 for 2014, 2015 or 2016 for later years.
dim(filings10K2013)
```

For more information about these data, execute `?filings10K2013` in the R console.

The script used to scrape the master.idx file for 10-K report urls can be found [here](https://gist.github.com/JasperHG90/b7bd9bee3eed6ad7332f5cbce76a6b5f)