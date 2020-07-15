# USPTO Assignments Data

## Overview

The USPTO allows parties to record assignments of patents and patent applications to, as much as possible, maintain a complete history of claimed interests in a patent. The USPTO also permits recording of other documents that affect title (such as certificates of name change and mergers of businesses) or are relevant to patent ownership (such as licensing agreements, security interests, mortgages, and liens). This /raw/ directory processes patent assignments .dta files downloaded from
https://bulkdata.uspto.gov/data2/patent/assignment/economics/[last_year]/ automatically on a yearly interval. The 2019 update to the Patent Assignment Dataset contains detailed information on 8.6 million patent assignments and other transactions recorded at the USPTO since 1970 and involving roughly 14.9 million patents and patent applications. It is derived from the recording of patent transfers by parties with the USPTO.

## Directory Structure

There are six components of this directory:
* process_assignments.do
                - processes the six zipped .dta files in /data/dta.zip and saves them for use in /dta/.
* process_assignments.log
                - log of process_assignments.do
* README.txt
                - a file giving much of the same information as this page about the directory
* /data/ - a folder containing dta.zip, a zip file that contains the six original data files built by USPTO (add in what year when figure out). The data is covered in more detail in the Data Files section of this guide (link)

* /dta/ - contains the six processed versions of the original data files from /data/
* /docs/ -
                
    * USPTO_Patents_Assignment_Dataset_WP.pdf
                        - a working paper from USPTO that describes the creation of the files in /data/
                        and provides some summary statistics about the data sets. NOTE: The summary
                        statistics in this working paper are current for the data through 2014--we are
                        using data through 2015.
    * pat_assign_dataset_schema.pdf
                        - data schema that shows how the six .dta files relate on the variable rf_id. Good
                        reference for which variables are in each data set.
