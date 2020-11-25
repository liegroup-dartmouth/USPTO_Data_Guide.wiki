# Overview

The [United States Patent and Trademark Office](https://www.uspto.gov/) (USPTO) publishes a data set on maintenance payments made on US Patents from 1981 to the present. Maintenance fees are required to keep all utility and reissued utility patents based on applications filed on or after December 12, 1980 in force ([USPTO](https://www.uspto.gov/patents-maintaining-patent/maintain-your-patent)). Maintenance fees are paid by the patentee or by a person or organization on behalf of the patentee. Fees are paid according to the [USPTO fee schedule](https://www.uspto.gov/learning-and-resources/fees-and-payment/uspto-fee-schedule#Patent%20Maintenance%20Fee) and vary in amount based on the patentee's entity status and the age of the patent. Fee changes are announced in the Federal Register.

# Data Files

This data set has two files intended for analysis, listed below. Both of these are in the [Clean Data Files](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/USPTO-Fees-Data#Clean-Data-Files) section of this page. For more detailed descriptions of variables, check the documentation file available for download [here](https://bulkdata.uspto.gov/data/patent/maintenancefee/). The documentation file is also in the [Documentation](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/USPTO-Fees-Data#Documentation) section of this directory. The processed files are created by the Stata script import.do, described [here](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/USPTO-Fees-Data#Data-Construction).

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

# Directory Structure

## Clean Data Files

The subdirectory `/dta/` contains the files described in the [Data Files](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/USPTO-Fees-Data#Data-Files).

## Documentation

The subdirectory `/docs/` contains the file `MaintFeeEventsFileDocumentation.doc` which is also available for download [here](https://bulkdata.uspto.gov/data/patent/maintenancefee/).

## Unprocessed Data Files

The subdirectory `/data/` contains three files:
* `MaintFeeEvents.zip`&mdash;The zipped data downloaded from the [USPTO](https://bulkdata.uspto.gov/data/patent/maintenancefee/).
* `MaintFeeEventDesc_yyyymmdd.txt`&mdash;A text file with all event codes and their definitions. Date shows the last update from the USPTO.
* `MaintFeeEvents_yyyymmdd.txt`&mdash;Text file data set with one observation for each event. Contains all the information in [clean data file](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/USPTO-Fees-Data#Data-Files) `maintenance_full.dta`. Date shows the last update from the USPTO.

# Data Construction

# Related Publications
