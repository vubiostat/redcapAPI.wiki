If you haven't already installed the package, you should start by running

```r
install.packages('redcapAPI')
library(redcapAPI)
```

Once the package is loaded, there are a couple of global options you may consider using.

### `options('redcap_api_url')`

By storing your institution's API url in this option, you can avoid having to enter it when you call `redcapConnection`. Whether or not you should do this is mostly a matter of preference.  If you are only working with a single project, you probably have very little to gain by using the option as it would take no more effort to enter the URL into `redcapConnection`.

If you will be working with multiple projects, on the other hand, setting the option will make it easier to define your connection objects.  Whereas it is unusual to work with more than one project, it probably makes little difference which approach you take.

### `redcapProjectInfo()`

Some of the parameter checking and error prevention methods in the `redcapAPI` package rely on having information about the project available. The specific tables that can referenced are the meta data (data dictionary), users, events, arms, form-event mappings, and version number (currently, only the meta data, events, and version number are used).  If these are loaded into memory, it can potentially reduce the number of calls to the API (and thus reduce the number of logged events for audit).  It should be noted, however, that loading these tables into memory requires six API calls.  In comparison, `exportRecords`, `importRecords`, `exportFiles`, `importFiles`, and `deleteFiles` each make three API calls.  Thus, if you only need to export the data once, you perform fewer API calls by not running `redcapProjectInfo`. If you will run any two of those functions, then you can perform fewer API calls by using `redcapProjectInfo`.

`redcapProjectInfo` will call the appropriate API functions to load the project information into and object with class `c("redcapProject", "list")`.

### Minimizing API Calls
For a REDCap project in production, it could be important to minimize the number of API calls. Each call is logged in the project, and in an audit, a large number of API exports could raise suspicions.  

The most common cause of excessive API calls is probably exporting the data each time a script is run.  This is especially likely while you are developing your analysis script.  You can protect against multiple API calls by placing your data export code in a block that can only be run interactively.  This can be done with the structure:

```r
if (FALSE){

}
```

The `if` always evaluates to `FALSE` and so the code within the braces will never run.  The data can be exported with the following code that can be modified to your needs.  You only need to run the code in the braces once and then the data will remain available any time you run the full script afterward.  Rerun the code in the braces interactively any time you need to refresh the data. 

```r
rcon <- redcapConnection([your_api_url], [your_api_token])
if (FALSE){
  myProject <- redcapProjectInfo()
  yourData <- exportRecords(rcon, proj=myProject)
  save(yourData, myProject, file=[save_location].Rdata)
}

load([save_location].Rdata)
```

### Preserving your data exports

Unlike with the interactive tools, the API exports are not preserved in a way that you can duplicate an export. If you need to preserve the data so that it remains static even after data are added to the database, you should time stamp your file names when using the `save` function. A simple time stamp can be made as:

```r
save([data], 
     paste([filename], format(Sys.time(), format="%Y-%m-%d %H:%M"), sep="_"))
```