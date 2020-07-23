## Overview

The [United States Patent and Trademark Office](https://www.uspto.gov/) (USPTO) keeps an assignments dataset, which allows parties to record the assignments of patents and patent applications to maintain a history of claimed interests in a patent. The USPTO also permits recording of other documents that affect title (such as certificates of name change and mergers of businesses) or are relevant to patent ownership (such as licensing agreements, security interests, mortgages, and liens). **(footnote here)** While such recordings are optional, it is thought that the transfer of patent ownership is most often recorded because assignments are not legally binding unless filed with the USPTO. **(Serrano footnote here)**  The USPTO Assignments .dta files are downloaded from https://bulkdata.uspto.gov/data/patent/assignment/economics/[last_year]/ automatically on a yearly interval. So, the 2019 data are downloaded from https://bulkdata.uspto.gov/data/patent/assignment/economics/2019/. The 2019 update to the Patent Assignment Dataset contains detailed information on 8.6 million patent assignments and other transactions recorded at the USPTO since 1970 and involving roughly 14.9 million patents and patent applications. It is derived from the recording of patent transfers by parties with the USPTO. **(USPTO footnote here)**

## Directory Structure

There are six components of this directory:
* process_assignments.do
                - processes the six zipped .dta files in /data/dta.zip and saves them for use in /dta/.
* process_assignments.log
                - log of process_assignments.do
* README.txt
                - a file giving much of the same information as this page about the directory
* /data/ - a folder containing dta.zip, a zip file that contains the six original data files built by USPTO in the previous year. The data is covered in more detail in the [Data Files](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/USPTO-Assignments-Data#data-files) section of this guide.

* /dta/ - contains the six processed versions of the original data files from /data/
* /docs/ -
                
    * USPTO_Patents_Assignment_Dataset_WP.pdf
                        - a working paper from USPTO that describes the creation of the files in /data/
                        and provides some summary statistics about the data sets. NOTE: The summary
                        statistics in this working paper are current for the data through 2014.
    * pat_assign_dataset_schema.pdf
                        - data schema that shows how the six .dta files relate on the variable rf_id. This is a good
                        reference for which variables are in each data set.

## Data Files

Dta.zip - When inflated, produces six .dta files:
* assignee.dta  - assignee data built by USPTO from XML files.
* assignment.dta - assignment data built by USPTO from XML files: mostly administrative variables
* assignment_conveyance.dta - data set constructed by the USPTO from assignment.dta: standardizes conveyance text
                                and provides an indicator for employer assignments.
* assignor.dta - assignor data built by USPTO from XML files.
* documentid.dta - property (application and patent) data built by USPTO from XML files.
* documentid_admin.dta - data set constructed by the USPTO from documentid.dta and internal USPTO data. It
                                provides corrections to some missing and mistaken application and patent numbers
                                in documentid.dta.

## Data Construction
This /raw/ directory processes six .dta files from the USPTO. For all six, all
string variables were trimmed and made uppercase, and duplicates were dropped.
For assignment.dta and assignment_conveyance.dta, nonsensical rf_ids (assignment
transaction identifers) were dropped. These nonsensical rf_ids do not appear in the
other four .dta files and hence couldn't have been integrated by merging anyways.
For documentid.dta, I made rf_id, appno_doc_num (application number), and grant_doc_num
(patent number) key variables by dropping observations with missing publication numbers
when there existed an identical rf_id-appno_doc_num-grant_doc_num with a non-missing
publication number.




