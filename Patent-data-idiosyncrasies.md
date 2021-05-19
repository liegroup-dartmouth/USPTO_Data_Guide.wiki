# Overview

Due to the complex and disaggregated nature of the many patent data resources, there are a few idiosyncrasies in the data that can trip up new users. This page documents some of those common pit-falls, where they come up, and how to accurately handle them in analysis of the data.

# Check digits

# Classification systems

# Withdrawn patents

Some of the patent data sets include patents that have been withdrawn while others exclude them. Withdrawn patents can be looked up by number in the [USPTO online search tool](https://patft.uspto.gov/netahtml/PTO/srchnum.htm) but the resulting page will have no information other than the withdrawn patent number and the issue date. According to the [USPTO](https://www.uspto.gov/web/offices/pac/mpep/s1308.html), https://www.uspto.gov/patents/search/withdrawn-patent-numberspatents can be withdrawn at the initiative of either the USPTO or the patent applicant. 

The USPTO will initiate a patent withdrawal for one of the following reasons:
1. A mistake made by the USPTO,
2. If the application is found to be illegal,
3. If one of the claims in the application is unpatentable, or
4. Based on an interference or derivation proceeding.

An applicant can petition for withdrawal based on the following reasons:
1. If the application has an unpatentable claim,
2. Consideration of a request for continued examination, or
3. Abandoning the application.

The USPTO maintains a [list](https://www.uspto.gov/patents/search/withdrawn-patent-numbers) of withdrawn patents that can be downloaded as a TXT file. You can use this list to ensure that withdrawn patents are handled the same way in any data sources you're using.