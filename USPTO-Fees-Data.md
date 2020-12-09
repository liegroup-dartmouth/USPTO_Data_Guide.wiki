# Overview

The [United States Patent and Trademark Office](https://www.uspto.gov/) (USPTO) publishes a data set on maintenance payments made on US Patents from 1981 to the present. Maintenance fees are required to keep all utility and reissued utility patents based on applications filed on or after December 12, 1980 in force ([USPTO](https://www.uspto.gov/patents-maintaining-patent/maintain-your-patent)). Maintenance fees are paid by the patentee or by a person or organization on behalf of the patentee. Fees are paid according to the [USPTO fee schedule](https://www.uspto.gov/learning-and-resources/fees-and-payment/uspto-fee-schedule#Patent%20Maintenance%20Fee) and vary in amount based on the patentee's entity status and the age of the patent. Fee changes are announced in the Federal Register.

# Related publications

* [Ariel Pakes. “Patents as Options: Some Estimates of the Value of Holding European Patent Stocks.” Econometrica 54, no. 4 (July 1986): 755–84.](https://www.jstor.org/stable/1912835)
* [Schankerman, Mark, and Ariel Pakes. “Estimates of the Value of Patent Rights in European Countries During the Post-1950 Period.” The Economic Journal96 384 (December 1986): 1052–76.](https://www.jstor.org/stable/2233173)
* [Serrano, Carlos J. “The Dynamics of the Transfer and Renewal of Patents.” The RAND Journal of Economics 41, no. 4 (2010): 686–708.](https://doi.org/10.1111/j.1756-2171.2010.00117.x)

# Data files

This data set has two files intended for analysis, listed below. Both of these are in the [clean data files](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/USPTO-Fees-Data#Clean-Data-Files) section of this page. For more detailed descriptions of variables, check the documentation file available for download [here](https://bulkdata.uspto.gov/data/patent/maintenancefee/). The documentation file is also in the [Documentation](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/USPTO-Fees-Data#Documentation) section of this directory. The processed files are created by the Stata script import.do, described [here](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/USPTO-Fees-Data#Data-Construction).

## maintenance_full.dta

This file contains all of the variables from the [Unprocessed Data Files](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/USPTO-Fees-Data#Unprocessed-Data-Files).

| Variable Name  | Type  |  Definition | 
|---|---|---|
| patnum  | string  |  U.S. patent number. For Utility patents, this is 13 digits right justified with leading zeros. For Reissued patents, this is "RE" followed by 5 digits, also right justified with leading zeros. |
| appnum  | string  |  U.S. application number. 8 digit numeric identifiers. |
| entity  | string  |  Identifies the current entity status of the patent owner. "Y" represents a small entity, "M" represents a microentity, "N" represents a large entity. Any other character or a missing value indicates that the entity status is not available. |
| appdate  | numeric  | Application date, yyyymmdd |
| issue date  | numeric  | Issue date, yyyymmdd |
| eventdate| numeric  | Maintenance fee event entry date, yyyymmdd |
| eventcode| string  |Up to 5-character alphanumeric code, may have trailing spaces. Contains codes describing each event. Definitions in [documentation file](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/USPTO-Fees-Data#Documentation) and in `MaintFeeEventsDesc_yyyymmdd.txt` in the [Unprocessed Data Files](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/USPTO-Fees-Data#Unprocessed-Data-Files).|

## expiry_maintenance.dta

This file contains patent numbers and their expiration dates.

| Variable Name  | Type  |  Definition | 
|---|---|---|
| patnum  | string  |  U.S. patent number. For Utility patents, this is 13 digits right justified with leading zeros. For Reissued patents, this is "RE" followed by 5 digits, also right justified with leading zeros. |
| expdate  | numeric  |  Expiration date, yyyymmdd|

# Directory structure

## Clean data files

The subdirectory `/dta/` contains the files described in the [Data Files](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/USPTO-Fees-Data#Data-Files).

## Documentation

The subdirectory `/docs/` contains the file `MaintFeeEventsFileDocumentation.doc` which is also available for download [here](https://bulkdata.uspto.gov/data/patent/maintenancefee/).

## Unprocessed data files

The subdirectory `/data/` contains three files:
* `MaintFeeEvents.zip`&mdash;The zipped data downloaded from the [USPTO](https://bulkdata.uspto.gov/data/patent/maintenancefee/).
* `MaintFeeEventDesc_yyyymmdd.txt`&mdash;A text file with all event codes and their definitions. Date shows the last update from the USPTO.
* `MaintFeeEvents_yyyymmdd.txt`&mdash;Text file data set with one observation for each event. Contains all the information in [clean data file](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/USPTO-Fees-Data#Data-Files) `maintenance_full.dta`. Date shows the last update from the USPTO.

## import.do

This file is a Stata script that takes in the [unprocessed files](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/USPTO-Fees-Data#Unprocessed-data-files) and outputs [processed versions](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/USPTO-Fees-Data#Data-files) that are ready for analysis.  The steps are described [below](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/USPTO-Fees-Data#Summary-of-Stata-Code).

# Data construction

## Original source

The [unprocessed data files](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/USPTO-Fees-Data#Unprocessed-Data-Files) are updated weekly and can be downloaded from the [USPTO](https://bulkdata.uspto.gov/data/patent/maintenancefee/). We automatically download these files annually and re-process them to build the [cleaned data files](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/USPTO-Fees-Data#Data-Files).

## Summary of Stata code

In order to create the [data files](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/USPTO-Fees-Data#Data-Files) in `/dta/`, we perform the following steps:

1. We import the data from `/data/MaintFeeEvents_yyyymmdd.txt` in fixed format.
2. We immediately save it in DTA format as `/dta/maintenance_full.dta`.
3. We drop all events that are **not** expirations (expirations are marked by an `eventcode` value of "EXP"). 
4. We take the dates of these expiry events as our `expdate` variable and save only the patent numbers and expiry dates in `/dta/expiry_maintenance.dta`.

The code to perform these steps is in `import.do`.


