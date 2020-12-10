# Overview

The data described on this page is used to construct a crosswalk between USPTO Patent Art Units and Technology Centers using information from the [United States Patent and Trademark Office's](https://www.uspto.gov/) (USPTO). 

## USPTO Patent Technology Centers (TC)
The USPTO Patent Technology Centers provide examination for patent applications and play an important role in the [USPTO's patent process](https://www.uspto.gov/patents-getting-started/patent-process-overview). Each Technology Center is responsible for examining applications related to specific subject matter areas as identified by Art Units. The USPTO lists the technology centers, their numbers, and the subjects they cover on [this webpage](https://www.uspto.gov/patent/contact-patents/patent-technology-centers-management). Patent Technology Centers are also called Patent Examining Group Centers ([USPTO](https://www.uspto.gov/about-us/organizational-offices/office-commissioner-patents/office-deputy-commissioner-patent)). Technology Centers are identified by 4 digit codes.

## USPTO Patent Art Units (AU)
The USPTO's Art Units, also known as Group Art Units are groups of patent examiners. Each Art Unit is responsible for determining patentability for a specific set of patent classes ([USPTO](https://www.uspto.gov/sites/default/files/documents/caau.pdf)). Art units are identified by 4 digit codes.

# Related publications

* [Are All Patent Examiners Equal? Examiners, Patent Characteristics, and Litigation Outcomes](https://www.nap.edu/read/10770/chapter/3#19)
* [Examining Patent Examination](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=1485011)
* [Is the Patent Office a Rubber Stamp?](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=999098)

# Data construction

## Original source
All of the information needed to construct the Art Unit-Technology Center crosswalk is available online from the USPTO [here](https://www.uspto.gov/patent/contact-patents/patent-technology-centers-management) and through the links on that page. 

## Construction and processing
One way to construct the crosswalk is hand enter the information from the USPTO into a data set where each observation is a Technology Center and an Art Unit it is responsible for. In case the web page changes or moves, it may be helpful to save an HTML file of the website as it is at the time the crosswalk is constructed. This will allow the cross walk to be validated or reproduced in the future from a stable source.

Once the data is hand entered, it may be helpful to do some additional processing to prepare it for use. Although the vast majority of technology center numbers and art unit numbers are usable as they originally appear on the webpage, there are a few suggested exceptions:
1. Art units numbered in the 2000s and 2900s are assigned to the technology centers 2000 (further subdivided according to point 2 below) and 2900.
2. Technology center numbers which do not uniquely identify technology centers have been appended a lowercase letter to distinguish between technology centers (starting with "a", then "b", etc.).
3. Art units 2863 and 2865 were assigned to both technology centers 2800b and 2800c. One possibility is to assign them to 2800c because (as of June 20, 2016) all other art units in the 1860s are assigned to 1800c.


