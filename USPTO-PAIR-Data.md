# Overview
The USPTO maintains the Patent Examination Research Dataset on patent applications. The data is from the Public Patent Application Information Retrieval (Public PAIR) system. The data files include information on applications' characteristics, prosecution history, continuation history, claims of foreign priority, patent term adjustment history, publication history, and correspondence address information ([USPTO bulk data page](https://bulkdata.uspto.gov/)). The USPTO PAIR data is intended for easy viewing of the status of patent applications and related documents. There are public and private versions of the data ([USPTO PAIR resources](https://www.uspto.gov/patents-application-process/checking-application-status/pair-resources)). This page describes the public version of the data.

# Related publications

* [What is the Probability of Receiving a U.S. Patent?](https://digitalcommons.law.yale.edu/cgi/viewcontent.cgi?referer=&httpsredir=1&article=1113&context=yjolt)

* [Examining Patent Examination](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=1485011)

* [Is the Patent Office a Rubber Stamp?](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=999098)

* [Patent Statistics as Economic Indicators: A Survey](https://www.nber.org/books-and-chapters/rd-and-productivity-econometric-evidence/patent-statistics-economic-indicators-survey)

# Data files

The data files are updated annually. The last few years of data are posted by the USPTO [here](https://www.uspto.gov/learning-and-resources/electronic-data-products/patent-examination-research-dataset-public-pair) along with the relevant documentation files. The data is downloaded as ZIP files and is available in CSV and DTA format. For example, the 2019 version of the data (available [here](https://bulkdata.uspto.gov/data/patent/pair/economics/2019/)) lists the many different files that can be downloaded individually. You can also download all the DTA files at once as `dta.zip` or all of the CSV files at once as `csv.zip`. The individual data files each correspond to a tab on the [Public PAIR web portal](https://portal.uspto.gov/pair/PublicPair). The rest of this page discusses processing suggestions for `dta.zip` but the steps should translate easily to the CSV version or the individual data files.

The data files listed below are usually related using the key variable `application_number`.

## application_data
This file contains information on the applications themselves. This includes the application numbers, filing dates, inventors, examiners, examiners' group art units, application classification, status, patent number, and small-entity status indicator. More information on this data set is available in Appendix A of the [documentation](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2702637).

## all_inventors
This file contains information on the names and locations of inventors for the applications listed in `application_data`.

## transactions
This file contains information on several different types of events, or transactions, that can happen for an application. It includes variables on the application number, event code, the recorded date of the transaction, sequence number (used to order the transactions), and status code (for transactions that trigger a change in status). The most recent status of an application is the one indicated in `application_data`, so `transactions` documents the status histories of the applications.

## event_codes
This file describes the event codes used in `transactions`.

## status_codes
This file describes the status codes used in `application_data` and `transactions`.

## continuity_parents
This file contains information on the application numbers and filing dates of all previous applications from which a given application claims benefit.

## continuity_children
This file contains information on all subsequent applications that claim benefit of a given application.

## foreign_priority
This file includes variables on US application numbers, and identifier for non-US applications from which the given application is claiming priority, the filing date of the non-US application, and the country in which the non-US patent was filed.

## pat_term_adj
This file provides information on application numbers, transaction histories, any delays caused by the USPTO, and any delays caused by the applicant.

## pta_summary
This file includes application numbers, some other variables on delays, and the calculated final patent term adjustment based on the following formula:

> `patent_term_adjustment = nonoverlap_pto_delay + pto_manual_adjustment – applicant_delay` ([PAIR Documentation Appendix E.3](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2702637))

## pte_summary
This file is not discussed in the documentation.

## correspondence_address
This file includes application numbers and contact information for the entity with which the USPTO is meant to correspond with regarding a given application.

## attorney_agent
This file includes correspondence information on the attorneys or patent agents who are/were handling the case for a given application.

# Directory structure

## Documentation

The documentation for the Public PAIR data is available [here](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2702637). This file describes all of the individual data files in detail including how they relate to one another.

## Data files

The files can be downloaded individually or all together in either CSV or DTA format. The downloadable files are in ZIP format.




