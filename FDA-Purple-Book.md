# Overview

The US Food and Drug Administration's ([FDA](https://www.fda.gov/)) "[Purple Book](https://www.fda.gov/drugs/therapeutic-biologics-applications-bla/purple-book-lists-licensed-biological-products-reference-product-exclusivity-and-biosimilarity-or)" lists biological products, including biosimilar and interchangeable biological products, licensed by the FDA under the [Public Health Service Act](https://www.phe.gov/Preparedness/planning/authority/Pages/default.aspx). The Purple Book is also known by its (much longer) official name: the List of Licensed Biological Products with Reference Product Exclusivity and Biosimilarity or Interchangeability Evaluations ([FDA, 2020](https://www.fda.gov/drugs/biosimilars/background-information-list-licensed-biological-products-reference-product-exclusivity-and)).

The Purple Book consists of two tables based on the two lists that originally made up the Book: one for the [Center for Drug Evaluation and Research (CDER)](https://www.fda.gov/about-fda/fda-organization/center-drug-evaluation-and-research-cder) and one for the [Center for Biologics Evaluation and Research (CBER)](https://www.fda.gov/about-fda/fda-organization/center-biologics-evaluation-and-research-cber). The separate lists kept track of each Center's licensed biological products. In February 2020, the FDA released an [online version of the database](https://purplebooksearch.fda.gov/) designed to replace both lists. The database currently contains information on all FDA-licensed biological products regulated by the CDER and all FDA-licensed allergenic, cellular and gene therapy, hematologic, and vaccine products regulated by CBER ([FDA, 2020](https://www.fda.gov/drugs/biosimilars/background-information-list-licensed-biological-products-reference-product-exclusivity-and)). The database is updated regularly and reflects approvals and updates within 10 business days of the FDA action ([FDA](https://purplebooksearch.fda.gov/faqs#7)). The FDA also publishes a [user guide](https://purplebooksearch.fda.gov/userguide) with more information about how to use the online Purple Book database.

## Terminology

The Purple Book includes information on the biosimilarity or interchangeability of FDA-license biological products. The FDA uses the following terminology to describe these relationsips ([FDA, 2020](https://www.fda.gov/drugs/biosimilars/background-information-list-licensed-biological-products-reference-product-exclusivity-and)):

* **Reference product &mdash;** the single biological product licensed by the FDA under section 351(a) of the PHS Act against which a proposed biological product is evaluated in an application.
* **Biosimilar (or biosimilarity) &mdash;** indicates that the biological product is highly similar to the reference product except for minor differences in clinically inactive components, indicates that there are no clinically meaningful differences in terms of safety, purity, and potency between the product and the reference product.
* **Interchangeable biological product &mdash;** a product that has been shown to be biosimilar to the reference product and productes the same clinical result as the reference product in any patient. Additionally, if the product is to be administered multiple times to a single patient, it must be shown that the risk and efficacy of switching between the reference product and the given product is no different that that of using only the reference product in order for the given product to be considered interchangeable.

More information on biosimilar and interchangeable products can be found [here](https://www.fda.gov/drugs/therapeutic-biologics-applications-bla/biosimilars).

# Data files

The data can be downloaded in CSV or XLSX format from the FDA's [Purple Book search page](https://purplebooksearch.fda.gov/downloads). The files are dated by month of release and each one contains the full Purple Book database as well as a section that separates out the products added or changed in that release.

The raw data includes the following variables:


| Variable name     | Description |
| ----------- | ----------- |
| N/R/U | flags products that are new or updated in the release; "N" represents newly approved products, "R" represents products added in the current release, and "U" represents updated products  |
| applicant | name of applicant |
| BLA number | Biologics License Application (BLA) number; Biologic License Application Submission Tracking Number|
| proprietary name | brand name of the product |
| proper name | generic name of the drug |
| BLA type | approval type/pathway for Biologic License Application (BLA) |
| status | approval status of the drug (e.g., Rx, OTC, Disc<sup>[[1]](#footnote-1)</sup>) |
| licensure | licensing status |
| approval date | date of approval |
| ref. product proper name | generic name of reference drug |
| ref. product proprietary name | brand name of reference drug |
| supplement number | identifying number of supplement, if the BLA submission if a supplement |
| submission type | submission type (e.g., original, supplement) |
| license number | license number |
| product number | product number |
| center | name of center responsible for the BLA (CDER or CBER) |

Although not listed above, the data also includes dates of licensure and exclusivity, dosage and administration information, and more.

<a name="footnote-1">[1]</a>:"Disc" may indicate discontinued products.

# Documentation

* [FDA user guide for the Purple Book database](https://purplebooksearch.fda.gov/userguide)

# Data construction

## Original source

The Purple Book data is available for download [here](https://purplebooksearch.fda.gov/downloads) in XLSX or CSV format.

## Summary of cleaning and preparation

In order to transform the data from CSV to DTA format for analysis, we performed the following steps:
1. For the CBER data, we read in the CSV data and simply rename the variables as desired before exporting to DTA.
2. We read in the CDER data and drop unnecessary rows (e.g., extra heading rows).
3. We rename the variables as needed and drop rows that contain variable names.
4. Next it is important to understand how the data communicates biosimilarity. In the layout of the data, biosimilar products are on adjacent rows. The raw data has a column originally titled "INTERCHANGEABLE (I)/BIOSIMILAR (B)", where if observation `n` has a value of "B" for that variable it is biosimilar to the closest previous observation that does not have a value of "B" for that variable. Table 1 below shows a subset of the variables for a few observations to illustrate this.
5. Instead of indicating biosimilarity by observations' orderings, we prefer to actually list the biosimilar product as a variable. We achieve this by taking the Biologic License Application Submission Tracking Number (BLA STN) identifier of the first occurring observation in a set of biosimilar products, and using that name to populate a variable we called "Interchangeable Biosimilar" for all other observations in the group. Table 2 below shows the result of applying this method to the observations from Table 1. To be precise, if an observation has a value of "B" for the Interchangeable/Biosimilar variable, populate that observation's "Interchangeable Biosimilar" field with the BLA STN of the closest previous observation that does **not** have a value of "B" for the Interchangeable/Biosimilar variable.This new variable allows us to define groups of biosimilar products.

### Table 1

|BLA STN | Product Name | Proprietary Name | Date of Licensure | Interchangeable/Biosimilar |
|--------|--------------|------------------|-------------------|--------------------------------------|
|125118|abatacept | Orencia | 12/23/05| |
|...|...|...|...|...|
|125057|adalimumab |	Humira |	12/31/02 | |
|761058| adalimumab-adbm	| Cyltezo	| 8/25/17 | B|
|761024| adalimumab-atto	| Amjevita	| 9/23/16 | B |
|125427| ado-trastuzumab emtansine | 	Kadcyla |	2/22/13 | |
|...|...|...|...|
|761070|benralizumab |	Fasenra	| 11/14/17	| |		
|125085| bevacizumab	| Avastin |	2/26/04	| |	
|761028| bevacizumab-awwb| Mvasi	| 9/14/17 | B |

### Table 2

|BLA STN | Product Name | Proprietary Name | Date of Licensure | Interchangeable Biosimilar |
|--------|--------------|------------------|-------------------|--------------------------------------|
|125118|abatacept | Orencia | 12/23/05| |
|...|...|...|...|...|
|125057|adalimumab |	Humira |	12/31/02 | |
|761058| adalimumab-adbm	| Cyltezo	| 8/25/17 | 125057|
|761024| adalimumab-atto	| Amjevita	| 9/23/16 | 125057 |
|125427| ado-trastuzumab emtansine | 	Kadcyla |	2/22/13 | 125057|
|...|...|...|...|
|761070|benralizumab |	Fasenra	| 11/14/17	| |		
|125085| bevacizumab	| Avastin |	2/26/04	| |	
|761028| bevacizumab-awwb| Mvasi	| 9/14/17 | 125085|

# Combining with other data sources

The key variables in the Purple Book data that may be useful when merging with other drugs data are:
* BLA number (numeric, 5--6 digits)
* proprietary and proper drug names (text)
* approval date (D/M/Y)