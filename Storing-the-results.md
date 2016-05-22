# 5 Storing the results

There are several ways in which you can store the results of the `TenK_process` function. Here, I'll outline 4 ways to do this.

## 5.1 JavaScript Object Notation (JSON)

You can save R lists (this is what `TenK_process` returns) as JSON files:

```{r, eval=F}
library(rjson) # Install if you don't have it
# Convenience function
savetojson <- function(data, path) {
  # Write
  g <- toJSON(data)
  write(g, paste0(path, "/data.json"))
}
# Run
savetojson(res, "/users/jasper/desktop")
```

You can load the data as follows:

```{r}
library(rjson)
res <- fromJSON(file = "/users/jasper/desktop/data.json")
```

## 5.2 Postgresql

[Postgresql](http://www.postgresql.org/) is a stable, fast and flexible SQL database. Unlike MySQL, it is able to store large text files and is capable of storing terabytes of data. 

After installing postgresql, you can use the `RPostgreSQL` package to store and retrieve data.

### 5.2.1 Creating a table

The first step is to create a table with field names and data types. The example below does this for all metadata. In your own case, you may want to delete some of these fields if you don't require them.

```{r, include=FALSE, results="hide"}
library(RPostgreSQL)
# Open connection
db <- dbConnect(PostgreSQL(), user = "Jasper", host = "127.0.0.1")
# Drop db
dbSendQuery(db, "DROP TABLE IF EXISTS tenk_reports ;")
# Disconnect
dbDisconnect(db)
```

```{r}
# Install if you don't have this package
library(RPostgreSQL)
# Open connection
db <- dbConnect(PostgreSQL(), user = "Jasper", host = "127.0.0.1")
# Create table
q <- dbSendQuery(db, "CREATE TABLE tenk_reports (
                        cik integer,
                        arc bigint,
                        index_url VARCHAR(150),
                        company_name VARCHAR(150),
                        filing_date date,
                        date_accepted TIMESTAMP,
                        period_report date,
                        htm10kurl VARCHAR(150),
                        htm10kinfo_10K_url VARCHAR(100),
                        htm10kinfo_type CHAR(4),
                        htm10kinfo_size integer,
                        htm10kinfo_extension CHAR(3),
                        ftpurl VARCHAR(150),
                        report TEXT
                      );")
```

### 5.2.2 Writing data to the table

Once you've created your postgres table, you can append data to it by using the `dbWriteTable` function:

```{r}
# Add data - easiest way is to convert list to df
res_df <- as.data.frame(res, stringsAsFactors = F)
# This gives a df with 14 columns and 1 row
dim(res_df)
# Replace '.' with '_' and lowercase names
names(res_df) <- gsub("\\.", "_", names(res_df)) 
names(res_df) <- tolower(names(res_df))
# Write
dbWriteTable(db, "tenk_reports", res_df, append=T, 
             row.names = F)
```

The `htm10kurl` effectively functions as a unique ID for each report. As such, it is convenient to use it as a way to check if a given record already exists in a table:

```{r}
dbCheck <- function(conn, URL) {
  # Query
  q <- dbSendQuery(db, paste0("SELECT exists (SELECT 1 FROM tenk_reports WHERE htm10kurl = ",
                              "'",
                              URL, 
                              "'",
                              " LIMIT 1);"))
  # Fetch
  f <- fetch(q)
  # Clear result
  dbClearResult(q)
  # Return exists
  return( f$exists )
}
```

Before you store the record, you can run the check

```{r}
# Run check
check <- dbCheck(db, res$htm10kurl)
# Print
print(check)
```

If the function returns TRUE, the record already exists. If it returns FALSE, you can go ahead and store the record.

### 5.2.3 Querying data from the database

To query data from the database, you can use `dbReadTable`:

```{r}
res_query <- dbReadTable(db, "tenk_reports")
# Disconnect
dbDisconnect(db)
```

As you can see, the data types (which we set when creating the table) are also imported into R:

```{r}
str(res_query, nchar.max = 10)
```

## 5.3 Mongodb

[Mongodb](https://www.mongodb.com/) is a [NoSQL](https://en.wikipedia.org/wiki/NoSQL) database that excels at storing large documents and unstructured data (e.g. not column/row pairs). 

After installing MongoDB on your system, you can send and load data using the `rmongodb` package.

### 5.3.1 Creating a database

You don't need to explicitly state that you want to create a mongodb database; rather, you would just start using it *ad hoc*. Note that with mongodb, a *namespace* is a combination of the database and the collection (similar to SQL table).

```{r}
library(rmongodb) # install if you don't have it
# Details
database <- "tenk_reports"
col <- "records"
ns <- paste0(database,".",col)
print(ns)
# Create mongo connection
m <- mongo.create()
```

### 5.3.2 Storing a record

To store a record in the database, you can use `mongo.insert`:

```{r}
# Insert data
mongo.insert(m, ns, res)
```

Once again, it is a good idea to check if the record already exists in the database. You can do this as follows:

```{r}
recExists <- function(mongo_connection, ns, URL) {
  # Find
  q <- mongo.find.all(mongo_connection, ns, query = list("htm10kurl" = URL))
  # If len >0 , return TRUE, else return FALSE
  ifelse( length(q) > 0, return(TRUE), return(FALSE))
}
```

You can then call it like this:

```{r}
ex <- recExists(m, ns, res$htm10kurl)
print(ex)
```

### 5.3.3 Retrieving a record

To retrieve a record, you can use `mongo.find.one()` or `mongo.find.all()`

```{r}
# Find one record
res_mongo <- mongo.find.one(m, ns, query = list("htm10kurl" = res$htm10kurl))
# Note that the result is a mongo BSON 
class(res_mongo)
# We can turn it into an R list like this
res_mongo_list <- mongo.bson.to.list(res_mongo)
# We can also query all records at once - note that these get converted to a list immediately
res_mongo <- mongo.find.all(m, ns)
# Disconnect
mongo.destroy(m)
```

```{r, include=FALSE, results="hide"}
# Drop mongo collection
mongo <- mongo.create()
mongo.drop.database(mongo, "tenk_reports")
mongo.destroy(mongo)
```

Note that, unlike with postgresql, the data does not automatically have the right data type. This is a drawback of schema-less databases like mongo. 

```{r}
str(res_mongo, nchar.max = 10)
```

## 5.4 Rdata

An [Rdata](https://stat.ethz.ch/R-manual/R-devel/library/base/html/save.html) file is a flexible and secure way to store R objects in a highly compressed file on disk. You can save your results as follows:

```{r, eval=FALSE}
# Save to Rdata
save(results, file="/users/jasper/desktop/results.Rdata")
```

To load the data, execute the following:

```{r, eval=FALSE}
# Load
load(file="/users/jasper/desktop/results.Rdata")
```