# Overview

The [United States Patent and Trademark Office](https://www.uspto.gov/) (USPTO) publishes a data set on maintenance payments made on US Patents from 1981 to the present. Maintenance fees are required to keep all utility and reissued utility patents based on applications filed on or after December 12, 1980 in force ([USPTO](https://www.uspto.gov/patents-maintaining-patent/maintain-your-patent)). Maintenance fees are paid by the patentee or by a person or organization on behalf of the patentee. Fees are paid according to the [USPTO fee schedule](https://www.uspto.gov/learning-and-resources/fees-and-payment/uspto-fee-schedule#Patent%20Maintenance%20Fee) and vary in amount based on the patentee's entity status and the age of the patent. Fee changes are announced in the Federal Register.

# Related publications

* [Patents as Options: Some Estimates of the Value of Holding European Patent Stocks](https://www.jstor.org/stable/1912835)
* [Estimates of the Value of Patent Rights in European Countries During the Post-1950 Period](https://www.jstor.org/stable/2233173)
* [The Dynamics of the Transfer and Renewal of Patents](https://doi.org/10.1111/j.1756-2171.2010.00117.x)

# Data files

This data set is downloaded as one ZIP file containing two TXT files. For more detailed descriptions of variables, check the documentation file available for download [here](https://bulkdata.uspto.gov/data/patent/maintenancefee/). The documentation file is described also in the [documentation](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/USPTO-Fees-Data#Documentation) section of this page. One potential list of steps for processing the downloaded data is described described [here](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/USPTO-Fees-Data#Data-construction).

## MaintFeeEvents_yyyymmdd.txt

This file contains data on the following variables:

| Variable Name  | Type  |  Definition | 
|---|---|---|
| patnum  | string  |  U.S. patent number. For Utility patents, this is 13 digits right justified with leading zeros. For Reissued patents, this is "RE" followed by 5 digits, also right justified with leading zeros. |
| appnum  | string  |  U.S. application number. 8 digit numeric identifiers. |
| entity  | string  |  Identifies the current entity status of the patent owner. "Y" represents a small entity, "M" represents a microentity, "N" represents a large entity. Any other character or a missing value indicates that the entity status is not available. |
| appdate  | numeric  | Application date, yyyymmdd |
| issue date  | numeric  | Issue date, yyyymmdd |
| eventdate| numeric  | Maintenance fee event entry date, yyyymmdd |
| eventcode| string  |Up to 5-character alphanumeric code, may have trailing spaces. Contains codes describing each event. Definitions in [documentation file](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/USPTO-Fees-Data#Documentation) and in `MaintFeeEventsDesc_yyyymmdd.txt`.|

## MaintFeeEventsDesc_yyyymmdd.txt
This file contains the definitions of the event codes used in `MaintFeeEvents_yyyymmdd.txt'.

| Variable Name  | Type  |  Definition | 
|---|---|---|
| eventcode| string  |Up to 5-character alphanumeric code, may have trailing spaces. Contains codes describing each event.|
| description| string  |Alphanumeric field that contains the description associated with the event code.|


# Directory structure

## Documentation

The file `MaintFeeEventsFileDocumentation.doc` is available for download [here](https://bulkdata.uspto.gov/data/patent/maintenancefee/). It describes the TXT files and includes additional information on variables and code definitions.

## Data files

The data is packaged as a ZIP file:
* `MaintFeeEvents.zip`&mdash;The zipped data downloaded from the [USPTO](https://bulkdata.uspto.gov/data/patent/maintenancefee/).

When unzipped, this ZIP file produces:
* `MaintFeeEventDesc_yyyymmdd.txt`&mdash;A text file with all event codes and their definitions. Date shows the last update from the USPTO.
* `MaintFeeEvents_yyyymmdd.txt`&mdash;Text file data set with one observation for each event. Date shows the last update from the USPTO.

# Data construction

## Original source

The [data files](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/USPTO-Fees-Data#Data-files) are updated weekly and can be downloaded from the [USPTO](https://bulkdata.uspto.gov/data/patent/maintenancefee/).

## Summary of Stata code

One possible set of steps to process the TXT files to prepare them to be used in analysis is as follows:

1. We import the data from `/data/MaintFeeEvents_yyyymmdd.txt` in fixed format.
2. We immediately save it in DTA format to have an easily accessible copy of the full data set.
3. We drop all events that are **not** expirations (expirations are marked by an `eventcode` value of "EXP"). 
4. We take the dates of these expiry events as our `expdate` variable and save only the patent numbers and expiry dates as a simpler DTA format file that focuses on expirations.


