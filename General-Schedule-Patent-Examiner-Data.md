# Overview

This page describes a data set on patent examiners who work at the US Patent and Trademark Office (USPTO), including raw data on the General Schedule (GS) grades of patent examiners who worked at the USPTO from 2000-2013. The data also includes a roster that links examiners' names to the art units<sup>[[1]](#footnote-1)</sup> they worked for from 1993-2014. This data was collected by [Michael Frakes](https://scholar.google.com/citations?user=6oqMLxsAAAAJ&hl=en) and [Melissa Wasserman](https://scholar.google.com/citations?user=dIyMIUoAAAAJ&hl=en) for their [paper](https://www.mitpressjournals.org/doi/abs/10.1162/REST_a_00605):

> Frakes, Michael D., and Melissa F. Wasserman. “Is the Time Allocated to Review Patent Applications Inducing Examiners to Grant Invalid Patents? Evidence from Microlevel Application Data.” The Review of Economics and Statistics, vol. 99, no. 3, July 2017, pp. 550–63.

<a name="footnote-1">[1]</a>: At the USPTO, art units are organizational units of patent examiners, each with a supervisory patent examiner. They are each responsible for a set of subclasses in the US Patent Classification System (USPC) and are staffed with personnel qualified to examine the technology covered by those subclasses ([USPTO, 2012](https://www.uspto.gov/sites/default/files/patents/resources/classification/overview.pdf)).

## Background information on patent examiners

At the [US Patent and Trademark Office (USPTO)](https://www.uspto.gov/), patent examiners examine patent applications for claims of new inventions. These examiners are tasked with determining patentability based on USPTO policies and judicial precedent. Patent examiners review applications to determine compliance with formatting and legal requirements, the scope of the invention being claimed, and the existence of similar earlier inventions before reaching a conclusion about the invention's patentability ([USPTO](https://www.uspto.gov/patents-getting-started/patent-process-overview#step6)).

Patent examiners are assigned grades according to the General Schedule (GS) pay scale for federal employees ([USPTO](https://www.uspto.gov/jobs/become-patent-examiner#:~:text=Most%20agencies%20use%20the%20General,range%20is%20%2457%2C071%20to%20%2486%2C601.)). Grades determine examiners' salaries as well as their assigned expectancy (also known as their production goal). An examiner's assigned expectancy is the average amount of time they are expected to spend examining an application from First Action to Final Disposal, and is determined by the examiner's grade and the technology being examined. More complex technologies are expected to take longer, and patent examiners with higher grades (generally related to ore experience) are expected to review applications faster.

# Related publications

* [Is the Time Allocated to Review Patent Applications Inducing Examiners to Grant Invalid Patents? Evidence from Microlevel Application Data](https://www.mitpressjournals.org/doi/abs/10.1162/REST_a_00605)
* [Crafting Intellectual Property Rights: Implications for Patent Assertion Entities, Litigation, and Innovation](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2838017)

# Data files

This data set includes several raw data files, some of which can be processed into DTA files for use in analysis using Stata. The raw data files are:

## examiners_first_year.dta
This file contains information on patent applications numbers and their associated examiners' first years at the USPTO.
| Variable      | Description |
| ----------- | ----------- |
| file_name      | patent application number       |
| first_year2   | application examiner's first year at USPTO, left censored at 1992  |

## file_names_and_GS.dta
This file contains information on patent application numbers and general schedules of associated examiners at first office actions and dispositions of applications. This is a pre-processed version of the raw data shared by Michael Frakes.
| Variable      | Description |
| ----------- | ----------- |
| file_name      | patent application number       |
| grade   | grade level at time of application disposition  |
| exam | name of patent examiner|
|grade_foa| grade level at time of first office action |
|grade_alt| alternative grade level at time of application disposition (splitting out different types of GS-13s)|
|flag_redocket| flag indicating that the application had a redocketing event to a new examiner (exam indicates final examiner) |
|grade_foa_alt| alternative grade level at time of first office action (splitting out different types of GS-13s) |

## PositionFactorGS13_15
This file contains information on position factors and signatory authority of examiners of GS13-15 from 2000-2014.
| Variable | Description|
|------|------|
|FK_SWPP_FK_SWFY_NO| year |
|DN_EXMR_WRKR_NAME_TX| examiner name |
|DN_WOR_ROLE_CD| role |
| DN_GRD_CD | examiner grade<sup>[[2]](#footnote-2)</sup>)|
| DN_SWPF_NO | position_factor |

<a name="footnote-2">[2]</a>:In this table, the only examiner grades represented are 13 and 15. This differentiates between partial (13) and full (15) signatory authority. The USPTO lists some of the distinctions between these authorities [here](https://www.uspto.gov/web/offices/pac/mpep/s1005.html).

## Copy of examiner list.xlsx
This file is the roster of examiners from 1993-2014 with art unit information.
| Variable | Description|
|------|------|
|FK_SWPP_FK_SWFY_NO| year |
|DN_GAU_OU_CD| art unit<sup>[[1]](#footnote-1)</sup> |
|DN_EXMR_WRKR_NAME_TX| examiner name|

## Copy of _FOIA_1224_History_FY00-13

This file is a roster of examiners from 2000-2013 with General Schedule information; each year is represented by a seperate Excel sheet.
| Variable| Description|
|-----|-----|
|Employee Full Name | Examiner name |
|Fiscal Year|year|
|Pay Plan Code| code representing the pay plan of the employee, "GS" indicates General Schedule<sup>[[3]](#footnote-3)</sup>|
|Grade | examiner grade|


<a name="footnote-3">[3]</a>: For more on USPTO examiner salaries and the General Schedule, see the USPTO [examiner brochure](https://www.uspto.gov/sites/default/files/documents/Examiner%20brochure%202020%2011x17%20printable_NEW%20salary%20table.pdf).

# Documentation

There are two files that document this data:

* frakes.pdf&mdash;documents email correspondence received with raw data from Michael Frakes, includes details on pre-processed files including more detailed variable definitions and how they were constructed
* pgshom_rfqsoo_v2.doc&mdash;contains information on the position factor variable in PositionFactorGS13_15 from the data files. This document has very detailed information on how patent examiner careers progress, the definitions of grades, and the patent examination process.

# Combining with other data sets

To combine the GS Patent Examiner data with other data sources, you will most likely want to link observations based on patent application numbers. According to the [USPTO](https://www.uspto.gov/patents/apply/filing-online/tps-info-application-number#:~:text=An%20Application%20Number%20is%20a,is%20assigned%20by%20the%20USPTO.), "An Application Number is a unique identifier for the application which includes a two digit series code followed by a six digit serial number which is assigned by the USPTO."

If you are linking observations within the patent examiner data, you may want to use examiner names and first years at the USPTO to connect observations related to the same patent examiner.
