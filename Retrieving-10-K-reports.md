To retrieve a report, use the `TenK_process` function. It has the following parameters:

1. **URL**: (character) FTP or HTML url of the 10-K report
2. **metadata**: (boolean) If FALSE, the function will not return any metadata other than the 10-K HTML url and the report. Defaults to TRUE.
3. **meta_list**: (list) List containing the fields You want to query for the metadata. If empty, all metadata will be returned.
4. **retrieve**: (character) Return either full report ("ALL") or just the business description ("BD")

## 4.1 Retrieve business description with all metadata

Retrieving all metadata plus the report is straightforward. This is demonstrated in the code block below. 

```r
# Retrieve business description
res <- TenK_process(filings10K2013$ftp_url[1], retrieve = "BD")
# Print
print(names(res))
```

You can retrieve a similar result when using a direct HTML url:

```r
# Retrieve business description
res2 <- TenK_process(res$htm10kurl, retrieve = "BD")
# Print
print(names(res2))
```

As you can see, this query does not return the 'FTPurl' field. 

The names of these results correspond to the following metadata:

<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg .tg-yw4l{vertical-align:top}
</style>
<table class="tg">
  <tr>
    <th class="tg-031e">Variable</th>
    <th class="tg-031e">Description</th>
    <th class="tg-031e">Optional (yes/no)</th>
  </tr>
  <tr>
    <td class="tg-031e">CIK</td>
    <td class="tg-031e">Central Index Key (CIK) of the company. CIK numbers are unique identifiers that the SEC assigns to all entities and individuals that file disclosure documents. (source: https://www.sec.gov/investor/pubs/edgarguide.htm)</td>
    <td class="tg-031e">No</td>
  </tr>
  <tr>
    <td class="tg-031e">ARC</td>
    <td class="tg-031e">SEC accession number. The accession number is a unique number that EDGAR assigns to each submission as the submission is received. You cannot use accession numbers to filter for types of filings. (source: https://www.sec.gov/investor/pubs/edgarguide.htm)</td>
    <td class="tg-031e">No</td>
  </tr>
  <tr>
    <td class="tg-yw4l">Index.url</td>
    <td class="tg-yw4l">Company filings index url. For an example, see: https://goo.gl/n8jUXm</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">company_name</td>
    <td class="tg-yw4l">Name of the company</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">filing_date</td>
    <td class="tg-yw4l">Date on which the report was filed to the SEC</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">date_accepted</td>
    <td class="tg-yw4l">Date/time on which the SEC accepted the report</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">period_report</td>
    <td class="tg-yw4l">Fiscal year to which the report belongs.</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">htm10kurl</td>
    <td class="tg-yw4l">URL pointing to the HTML version of the report.</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">htm10kinfo</td>
    <td class="tg-yw4l">Meta information about the HTML version of the report. Contains file name, report type, file size and file extension</td>
    <td class="tg-yw4l">No</td>
  </tr>
  <tr>
    <td class="tg-yw4l">FTPurl</td>
    <td class="tg-yw4l">URL pointing to the FTP version of the report</td>
    <td class="tg-yw4l">No</td>
  </tr>
  <tr>
    <td class="tg-yw4l">report</td>
    <td class="tg-yw4l">Either the business description or the full report</td>
    <td class="tg-yw4l">No</td>
  </tr>
</table>

Optional fields can be manually selected/deselected.

## 4.2 Retrieve business descriptions with selected metadata

If you want to select optional metadata fields, you can do so by passing a list to the 'meta_list' parameter. This is demonstrated in the code block below.

```r
# Retrieve business description - select metadata fields
res_select <- TenK_process(filings10K2013$ftp_url[1], 
                           meta_list = list("filing_date" = 1,
                                            "date_accepted" = 1,
                                            "htm10kinfo" = 1), 
                           retrieve = "BD")
print(names(res_select))
```

## 4.3 Retrieve business description without metadata

If you don't desire any metadata, you can turn this off by setting the 'metadata' parameter to FALSE:

```r
# Retrieve business description without metadata
res_no_metadata <- TenK_process(filings10K2013$ftp_url[1], metadata = FALSE)
# Print
print(names(res_no_metadata))
```