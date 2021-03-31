# Overview

The US [Food and Drug Administration](https://www.fda.gov/) (FDA) grants a special status to certain drugs or biological products that treat rare diseases or conditions. This status is referred to as "orphan designation" or "orphan status" and can be granted upon request of a sponsor ([FDA, 2020](https://www.fda.gov/industry/developing-products-rare-diseases-conditions/designating-orphan-product-drugs-and-biological-products)). This status was created by the [Orphan Drug Act (ODA)](https://www.fda.gov/industry/designating-orphan-product-drugs-and-biological-products/orphan-drug-act-relevant-excerpts). Read more about the history of the ODA [here](https://www.fda.gov/industry/orphan-products-development-events/story-behind-orphan-drug-act) and search for orphan drug designations and approvals [here](https://www.accessdata.fda.gov/scripts/opdlisting/oopd/).

Orphan status can be granted via the Orphan Drug Designation Program to drugs and biological products that treat, diagnose, or prevent diseases and disorders that affect fewer than 200,000 people in the US or those that affect more than 200,000 people but are not expected to generate enough revenue to cover development and marketing costs ([FDA, 2019](https://www.fda.gov/about-fda/office-clinical-policy-and-programs/office-orphan-products-development)).

The Orphan Drug Designation Program is overseen by the FDA [Office of Orphan Products Development](https://www.fda.gov/about-fda/office-clinical-policy-and-programs/office-orphan-products-development) (OOPD). The OOPD "evaluates data submissions from sponsors to identify and designate products as promising for rare disease and to further advance scientific development of such promising medical products" ([FDA, 2019](https://www.fda.gov/about-fda/office-clinical-policy-and-programs/office-orphan-products-development)). The Orphan Drug status of a product does not affect standard regulations and processes for market approval ([FDA](https://www.fda.gov/industry/developing-products-rare-diseases-conditions/designating-orphan-product-drugs-and-biological-products)).

The OOPD also provides incentives for sponsors to develop such products and administers extramural grants programs. The [Orphan Products Grants Program](https://www.fda.gov/industry/developing-products-rare-diseases-conditions/orphan-products-grants-program) provides funding for clinical trials and natural history studies to support the development of medical products that address rare diseases. Seventy products have received marketing approval after receiving support from the Grants Program for clinical trials ([FDA, 2020](https://www.fda.gov/industry/developing-products-rare-diseases-conditions/orphan-products-grants-program)). More information about the Orphan Products Grants Program is available from the FDA [here](https://www.fda.gov/industry/developing-products-rare-diseases-conditions/about-orphan-products-grants).

# Related publications
* [The Orphan Drug Act at 35: Observations and an Outlook for the Twenty-First Century](https://www.journals.uchicago.edu/doi/full/10.1086/699934?journalCode=ipe)
* [Assessing the economic challenges posed by orphan drugs](https://pubmed.ncbi.nlm.nih.gov/17234015/)
* [The economics of orphan drug policy in the US. Can the legislation be improved?](https://pubmed.ncbi.nlm.nih.gov/10160072/)
* [How Orphan Drugs Became a Highly Profitable Industry](https://www.the-scientist.com/features/how-orphan-drugs-became-a-highly-profitable-industry-64278)

# Data files

The data is downloaded in XLS format from the [FDA](https://www.fda.gov/industry/designating-orphan-product-drugs-and-biological-products/instructions-searchable-designation-database) as described in the [data construction](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/FDA-Orphan-Drugs-Data#data-construction) section below. This Excel file requires some manipulation to be combined with other drugs data. The data includes drugs that have been designated as orphan drugs and/or approved for orphan indication. The data file includes the following variables:

| Variable name     | Description |
| ----------- | ----------- |
| generic name      | the generic name of the drug in question, may be a chemical formula      |
| trade name   | the brand name of the drug if it has been approved         |
| date designated   | date the drug received its orphan drug designation        |
| orphan designation   | description of the condition that the orphan drug aims to treat|
| orphan designation status   | orphan designation status of the drug, can be a combination of designated, approved, and/or withdrawn |
| FDA orphan approval status | indicates whether the FDA has approved the drug for its orphan indication |
| approved labeled indication   | if the drug has been approved, the labeled indication it was approved with |
| marketing approval date   | the drug's marketing approval date, if it has been approved |
| exclusivity end date   | if the drug is approved with exclusivity protection, the end date of the exclusivity |
| exclusivity protected indication| the indication protected by exclusivity, if any|
| sponsor company | the sponsor that initiated the OOPD evaluation for orphan status, as mentioned in the [overview](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/FDA-Orphan-Drugs-Data#overview)|
| sponsor address 1  | first line of sponsor address        |
| sponsor address 2| second line of sponsor address        |
| sponsor city| more sponsor address information        |
| sponsor state| more sponsor address information        |
| sponsor zip| more sponsor address information        |
| sponsor country| more sponsor address information        |
| CF grid key| for FDA purposes only       |

As mentioned in the [data construction](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/FDA-Orphan-Drugs-Data#data-construction) section, this original data file can be cleaned, filtered, and merged with other drugs data if needed.

# Documentation

* [Instructions for Searchable Designation Database (FDA)](https://www.fda.gov/industry/designating-orphan-product-drugs-and-biological-products/instructions-searchable-designation-database)

# Data construction

## Original source

The data is available for download from the FDA [here](https://www.accessdata.fda.gov/scripts/opdlisting/oopd/index.cfm#Search_param_field#Search_param_field) by selecting "All designations" from the dropdown menu next to "Search results" and "Download Excel file" from the dropdown menu next to "Output format". More detailed download instructions are available [here](https://www.fda.gov/industry/designating-orphan-product-drugs-and-biological-products/instructions-searchable-designation-database). The data is downloaded as an XLS file. These links are operational as of January 6, 2021.

## Summary of Stata code

In order to prepare the downloaded Excel file for analysis, there are a few helpful changes:

1. Convert the XLS file to a CSV (for easier importing in Stata).
2. Trim excess characters off of string variables.
3. Format variable names to your liking.

# Combining with other data

The Orphan Drugs data may be more useful if combined with drugs@FDA data. Merging the data sets requires the following steps:

1. From the drugs@FDA products data, keep one drug for each New Drug Application (NDA). If an NDA has a reference drug, keep that one as it will have the most accurate active ingredient information. If there is no reference drug, keep a random product. This should produce a data set with unique observations identified by application number (the NDA data set).
2. Get approval type and date data from supplement applications in drugs@FDA and merge them onto the NDA data set using application numbers.
3. From the cleaned FDA orphan drugs data, keep observations that have an FDA approval status of "Approved for Orphan Indication". In order to merge with the drugs@FDA data, format active ingredient, drug name, action date, and designation date to be consistent between the two data sources.
4. Merge the orphan drugs data with the prepared drugs@FDA data on active ingredients, drug names, and approval dates.


