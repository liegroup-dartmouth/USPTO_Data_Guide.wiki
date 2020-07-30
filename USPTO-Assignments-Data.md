## Overview

The [United States Patent and Trademark Office](https://www.uspto.gov/) (USPTO) keeps an assignments dataset, which allows parties to record the assignments of patents and patent applications to maintain a history of claimed interests in a patent. The USPTO also permits recording of other documents that affect title (such as certificates of name change and mergers of businesses) or are relevant to patent ownership (such as licensing agreements, security interests, mortgages, and liens) ([USPTO Assignments Data website](https://www.uspto.gov/learning-and-resources/electronic-data-products/patent-assignment-dataset)). While such recordings are optional, it is thought that the transfer of patent ownership is most often recorded because assignments are not legally binding unless filed with the USPTO ([Serrano 2010](https://onlinelibrary.wiley.com/doi/abs/10.1111/j.1756-2171.2010.00117.x)).  The data files can be downloaded from https://www.uspto.gov/learning-and-resources/electronic-data-products/patent-assignment-dataset. The 2019 update to the Patent Assignment Dataset contains detailed information on 8.6 million patent assignments and other transactions recorded at the USPTO since 1970 and involving roughly 14.9 million patents and patent applications. It is derived from the recording of patent transfers by parties with the USPTO ([USPTO Assignments Data website](https://www.uspto.gov/learning-and-resources/electronic-data-products/patent-assignment-dataset)).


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





