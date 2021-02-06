# Overview

This page describes a data set on patent examiners who work at the US Patent and Trademark Office (USPTO), including raw data on the General Schedule (GS) grades of patent examiners who worked at the USPTO from 2000-2013. The data also includes a roster that links examiners' names to the art units<sup>[[1]](#footnote-1)</sup> they worked for from 1993-2014. This data was collected by [Michael Frakes](https://scholar.google.com/citations?user=6oqMLxsAAAAJ&hl=en) and [Melissa Wasserman](https://scholar.google.com/citations?user=dIyMIUoAAAAJ&hl=en) for their [paper](https://www.mitpressjournals.org/doi/abs/10.1162/REST_a_00605):

> Frakes, Michael D., and Melissa F. Wasserman. “Is the Time Allocated to Review Patent Applications Inducing Examiners to Grant Invalid Patents? Evidence from Microlevel Application Data.” The Review of Economics and Statistics, vol. 99, no. 3, July 2017, pp. 550–63.

<a name="footnote-1">[1]</a>: At the USPTO, art units are organizational units of patent examiners, each with a supervisory patent examiner. They are each responsible for a set of subclasses in the US Patent Classification System (USPC) and are staffed with personnel qualified to examine the technology covered by those subclasses ([USPTO, 2012](https://www.uspto.gov/sites/default/files/patents/resources/classification/overview.pdf)).

## Background information on patent examiners

At the [US Patent and Trademark Office (USPTO)](https://www.uspto.gov/), patent examiners examine patent applications for claims of new inventions. These examiners are tasked with determining patentability based on USPTO policies and judicial precedent. Patent examiners review applications to determine compliance with formatting and legal requirements, the scope of the invention being claimed, and the existence of similar earlier inventions before reaching a conclusion about the invention's patentability ([USPTO](https://www.uspto.gov/patents-getting-started/patent-process-overview#step6)).

# Related publications

* [Is the Time Allocated to Review Patent Applications Inducing Examiners to Grant Invalid Patents? Evidence from Microlevel Application Data](https://www.mitpressjournals.org/doi/abs/10.1162/REST_a_00605)
* [Crafting Intellectual Property Rights: Implications for Patent Assertion Entities, Litigation, and Innovation](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2838017)

# Data files

This data set includes several raw data files which can be processed into DTA files for use in analysis using Stata. The raw data files are:
* examiners_first_year.dta&mdash;contains information on patent applications numbers and their associated examiners' first years at the USPTO
* file_names_and_GS.dta&mdash;contains information on patent application numbers and general schedules of associated examiners at first office actions and dispositions of applications
* PositionFactorGS13_15&mdash;contains information on position factors and signatory authority of examiners of GS13-15 from 2000-2014
* Copy of examiner list.xlsx&mdash;roster of examiners from 1993-2014 with art unit information
* Copy of _FOIA_1224_History_FY00-13&mdash;roster of examiners from 2000-2013 with General Schedule information; each year is represented by a seperate Excel sheet

# Documentation

There are two files that document this data:

* frakes.pdf&mdash;documents email correspondence received with raw data from Michael Frakes
* pgshom_rfqsoo_v2.doc&mdash;contains information on the position factor variable in PositionFactorGS13_15 from the data files
