The `redcapAPI` package is based on the [`redcap`](https://github.com/vubiostat/redcap) package written by Jeffrey Horner and Will Gray.  Their work included the `exportRecords`, `exportMetaData`, and `redcapConnection` functions, which remain in `redcapAPI` largely unaltered.  `exportRecords` has been modified to accept additional variable types from REDCap and allow for batching of exports.  

Jeffrey and Will also authored the `fieldToVar` function, which operates quietly in `exportRecords` and is the work horse responsible for converting the raw data into date, time, and factor objects.  

Many thanks go to Jeremy Stephens, who reviewed much of my early code for potential problems with back compatibility.

Will Beasley should also be recognized for helping me understand the importance of having the option to batch API calls, and for educating me about the issues surrounding SSL certificates.  His work on the [`REDCapR`](https://github.com/OuhscBbmc/REDCapR) has been a truly valuable resource.