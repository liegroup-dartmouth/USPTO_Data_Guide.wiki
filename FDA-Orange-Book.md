# Overview
The [US Patent and Trademark Office (USPTO)](https://www.uspto.gov/) Orange Book, also known as _Approved Drug Products with Therapeutic Equivalence Evaluations_, lists products approved on the basis of safety and effectiveness by the [US Food and Drug Administration (FDA)](https://www.fda.gov/home). The files below contain patent and exclusivity tables for years 1985&ndash;2016 (no Orange Book was published in 1986). PDF versions of the Orange Books were obtained via a [Freedom of Information Act (FOIA)](https://www.foia.gov/) request, and data from these PDF files was either hand-entered or parsed to create digital files. 

The USPTO maintains a [searchable version](https://www.accessdata.fda.gov/scripts/cder/ob/index.cfm) of the data in the Orange Book. This page documents a bulk data version of the Orange Book. The data was digitized by [Professor Heidi Williams](https://siepr.stanford.edu/people/heidi-williams). Digitization of this data was supported by NIH P01AG005842, Project 8 and NIH R24 AG048059. It is requested that work using this data acknowledges this support.

# Related publications
* [Evergreening, patent challenges, and effective market life in pharmaceuticals](https://www.sciencedirect.com/science/article/pii/S0167629612000057)
* [Orange Book patent and exclusivity data - 1985-2016](https://www-nber-org.stanford.idm.oclc.org/research/data/orange-book-patent-and-exclusivity-data-1985-2016)

# Data files

This data set contains four data files intended for external use. All four files are located in the [clean data files](https://github.com/gmoore016/USPTO_Data_Guide/wiki/Orange-Book#clean-data-files) section of the directory. As an example, we have reproduced a table from the Orange Book in [Table 1](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/FDA-Orange-Book#table-1) which we will reference throughout this section.

### Table 1

|APPL/PROD NO|PATENT NO|PATENT EXPIRATION DATE|PATENT CODES|PATENT DELIST REQUESTED|EXCLUSIVITY CODE(S)|EXCLUSIVITY EXPIRATION DATE|
|---|---|---|---|---|---|---|
|<u>**DUTASTERIDE - AVODART**</u>| | | | | | |
|N021319 001|5565467|Nov 20, 2015|DS DP||I-565|Jun 19, 2011|
| |5846976|Sep 17, 2013|U-476||||
| |5998427|Sep 17, 2013|DS DP U-477||||

## FDA_drug_patents.dta

The below table, found on page ADA 52 of the 2010 _Orange Book_, is an example of the information available in the Orange Book for the drug Avodart. The data includes the drug's application number (''N021319''), product number (''01''), active ingredient(s) (''Dutasteride''), and trade name (''Avodart''). Under the identifying information are listed three patents active in 2010 when the table was published, along with their expiration dates and any relevant patent codes. The meanings of these codes are available in [FDA_patent_use_codes.dta](https://github.com/gmoore016/USPTO_Data_Guide/wiki/Orange-Book#fda_patent_use_codesdta). 

The three records in [Table 1](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/FDA-Orange-Book#table-1) would be digitized as in [Table 2](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/FDA-Orange-Book#table-2). The key variables are marked with asterisks: edition, application\_number, product\_number, patent\_number, use\_code, and ped\_extension. The first four--edition, application\_number, product\_number, and patent\_number--identify a patent associated with a particular drug in a particular _Orange Book_ edition. The variable use\_code is also needed to identify an observation, as sometimes a patent may have more than one code. Similarly, ped\_extension is needed to uniquely identify an observation as a patent may be listed both with and without a pediatric extension. 

### Table 2
|edition*|active\_ingredient|trade\_name|application\_type|application\_number*|product\_number*|patent\_number*|use\_code*|ped\_extension*|patent\_expiration|DS|DP|delist\_requested|
|---|---|---|---|---|---|---|---|---|---|---|---|---|
|2010|DUTASTERIDE|AVODART|NDA|021319|001|5565467||0|20nov2015|1|1|0|
|2010|DUTASTERIDE|AVODART|NDA|021319|001|5846976|U-467|0|17sep2013|0|0|0|
|2010|DUTASTERIDE|AVODART|NDA|021319|001|5998427|U-477|0|17sep2013|1|1|0|

## FDA_patent_use_codes.dta

This file includes three variables: edition, use\_code, and use\_code\_desc. The variables edition and use\_code are the key variables that can be used to link this file to the [FDA_drug_patents.dta](https://github.com/gmoore016/USPTO_Data_Guide/wiki/Orange-Book/fda_drug_patentsdta) file in order to interpret the use\_codes.

## FDA_drug_exclusivity.dta

The exclusivity information visible in Table 1 would be recorded into this data file as shown in [Table 3](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/FDA-Orange-Book#table-3). Key variables are marked with asterisks: edition, application\_number, product\_number, exclusivity\_code, and exclusivity\_expiration. Expiration date is a key variable because it is possible for a single drug to be granted exclusivity multiple times; for example, a combination drug consisting of two New Chemical Entities (NCEs) may be entitled to two NCE exclusivities. The constructed variable observation\_count records how many times a combination of key variables appears for a drug product in the raw data. This is almost always "1", but sometimes it is higher as the same exclusivity codes with the same expiration dates are sometimes listed multiple times for a drug product.  The FDA explained to us that this is because a single drug may receive multiple grants of the same exclusivity, and those exclusivity periods may end on the same date.

### Table 3
|edition*|active\_ingredient|trade\_name|application\_type|application\_number*|product\_number*|exclusivity\_code*|exclusivity\_expiration*|observation\_count|
|---|---|---|---|---|---|---|---|---|
|2010|DUTASTERIDE|AVODART|NDA|021319|001|I-565|19jun2011|1|

## FDA_drug_exclusivity_codes.dta

This file includes three variables: edition, exclusivity\_code, and exclusivity\_code\_desc. The variables edition and exclusivity\_code can be used to link this file with FDA\_drug\_exclusivity.dta to interpret the meanings of exclusivity\_codes. There is one observation in FDA\_drug\_exclusivity.dta which does not match between the two files; it is assumed this is a type in the 1990 _Orange Book_.


# Directory structure

## Clean data files

Contains the final .dta files, as well as all code and intermediate files necessary for their creation. Contains several subfolders:
* /scripts/ contains create_final_data.do, the master .do file used to create the clean data sets, as well as its log file, create_final_data.log. Script was written for Stata 15 running on a Linux operating system.
* /corrected_discrepancies_excel/ contains hand-entered corrections made during data construction. Detailed descriptions of each file are available below in [hand corrections](https://github.com/gmoore016/USPTO_Data_Guide/wiki/Orange-Book#hand-corrections).
* /temp/, /txt/, and /exported_discrepancies_excel/ are auxiliary folders created during the program's run. They can be deleted after the process terminates, but are left here for the sake of completeness.

Available both as [individual files](https://data.nber.org/fda/orange-book/historical/1986-2016/4_clean_tables_stata/) and [a single zip archive](https://data.nber.org/fda/orange-book/historical/1986-2016/4_clean_tables_stata.zip)

## Orange book PDFs

This folder contains the full FDA Orange Books for years 1980&ndash;2016, as well as the excerpts sent to the data entry firm for hand-entry. This folder also contains the original FOIA request used to obtain the PDFs. 

Available both as [individual files](https://data.nber.org/fda/orange-book/historical/1986-2016/1_orange_book_PDFs/) and [a single zip archive](https://data.nber.org/fda/orange-book/historical/1986-2016/1_orange_book_PDFs.zip).

## Cross-checking sources

Contains the Stata files and PDFs used for cross-checking the data entry firm's output. 

Available both as [individual files](https://data.nber.org/fda/orange-book/historical/1986-2016/3_cross_check_sources/) and [a single zip archive](https://data.nber.org/fda/orange-book/historical/1986-2016/3_cross_check_sources.zip).

## Hand-entered files

These files were generated by Digital Data Divide, a data entry firm, based on the above PDFs. 

Available both as [individual files](https://data.nber.org/fda/orange-book/historical/1986-2016/2_hand_entered_by_firm_excel/) and [a single zip archive](https://data.nber.org/fda/orange-book/historical/1986-2016/2_hand_entered_by_firm_excel.zip). 

# Data construction

## Retrieval from PDF

The data files were constructed using the highest quality sources available for each given year. From 2005 on, the PDFs were of high enough quality to be effectively parsed into the final data files, with these transcriptions confirmed by random audits. 

PDFs published between 1985 and 2004 were not able to be parsed automatically, and so were sent to a data entry firm, Digital Data Divide (DDD). We confirmed these results against the data files generously provided by Bhavan Sampat and Scott Hemphill which were hand-entered from publicly-available editions of the Orange Book.

The retrieval methods as outlined above are summarized in [Table 4](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/FDA-Orange-Book#table-4).

### Table 4

|Edition|Source|Entry method|Check/cross-check source|
|---|---|---|---|
|1985&ndash;1999|FOIA request|Hand-entry by DDD|Stata files hand-entered by Bhaven Sampat and Scott Hemphill from publicly-available scans of Orange Books|
|2000&ndash;2004|FOIA request|Hand-entry by DDD|Parse computer-readable versions obtained from FDA via [Wayback Machine](http://archive.org/web)|
|2005&ndash;2016|FOIA request|Parse|Random quality checks|

## Summary of Stata code

In order to create the table files above, we performed the following steps:
1. **Parse tables for 2005&ndash;2016**&mdash;The first section of Stata code converts the most recent PDFs into .txt files, then parses the .txt files into a Stata-usable format. Other than final formatting, this completes the table creation for 2005&ndash;2016.
2. **Prepare publicly-available cross-checking sources**&mdash;The next section parses PDF files for editions 2000&ndash;2004 and cleans hand-entered Stata files for 1985&ndash;1999.
3. **Internally harmonize Digital Data Divide-entered data**&mdash;Given the data from DDD, we then use regular expressions to validate the results, E.G. ensuring all application numbers are six numeric characters. Any errors discovered are exported for manual review, corrected, and re-imported.
4. **Cross-check internally-harmonized patent data**&mdash;This step compares  the results of steps 2 and 3. First, we attempt to merge the data sets on key variables. Then, we examine any results which did not match properly. Finally, we examine discrepancies in non-key variables. All these errors are exported to Excel, manually rectified, then re-imported. 
5. **Cross check internally-harmonized exclusivity data**&mdash;Functionally repeat the error-checking process of step 4, but examining the exclusivity data rather than the patent data.

Further, the process for generating the abbreviation lists is as follows:
1. **Parse abbreviation lists for 2005-2016**&mdash;Convert the parsable PDF abbreviation lists to .txt files, then convert those into crosswalks between use/exclusivity codes and codes' meanings.
2. **Identify entries missed by Digital Data Divide for 1985&ndash;2004**&mdash;Search for codes DDD did not enter in the given date span. A small number of omissions are recorded, manually corrected, and re-imported.
3. **Clean files entered by Digital Data Divide**&mdash;Errors in exclusivity codes are identified using regular expressions and rectified. No cross-checking can occur as we are not aware of any comparable datasets.

## Hand corrections
When create_final_data.do runs, it implements several sets of hand-corrections to the file provided by the data entry firm. Below find descriptions of each of these hand-correction files:
* **abbreviation_rows_to_add.xls**&mdash;The data entry firm missed a small number of use codes which we have entered here to append to the DDD-provided file.
* **base_dataset_v1_corrections.xls**&mdash;Some product groups are present in both the patent data sets, but clash on key variables such as patent number. Those are saved to base_dataset_v1.xlsx and then hand corrected to this file. 
* **base_exclusivity_dataset_to_review_corrections.xls**&mdash;Some product groups are present in both exclusivity data sets, but clash on key variables such as patent number. Those are saved to base_exclusivity_dataset_to_review.xlsx and revised to this file. 
* **form_errors_exclusivity_corrections.xls**&mdash;Corrected errors made by data entry firm in exclusivity data caught with regular expressions, EG four digit product numbers. Modifies form_errors_exclusivity.xlsx
* **form_errors_patents_corrections.xls**&mdash;Corrected errors made by data entry firm in patent data caught with regular expressions, EG five digit application numbers. Modifies form_errors_patents.xlsx
* **maximum_exclusivity_codes.xls**&mdash;Hand-coded collection of maximum codes for each year in exclusivity data; used to test for data entry errors
* **maximum_use_codes.xls**&mdash;Hand-coded collection of maximum codes for each year in patent data; used to test for data entry errors
* **non_key_variable_mismatches_corrections.xls**&mdash;Given all key variables match, some non-key information may conflict in the patent data. These observations are saved to non_key_variable_mismatches.xlsx and hand corrected to this file. 
* **non_key_variable_mismatches_exclusivity_corrections.xls**&mdash;Given all key variables match, some non-key information may conflict in the exclusivity data. These observations are saved to non_key_variable_mismatches_exclusivity.xlsx and hand corrected to this file. 
* **paper_orange_book_to_fix_corrections.xls**&mdash;Some scans were illegible to the data entry firm, marked with '?'s in paper_orange_book_to_fix.xlsx. This contains manual corrections by our team after checking original document.
* **paper_orange_book_to_fix_exclusivity_corrections.xls**&mdash;Some scans were illegible to the data entry firm, marked with '?'s in paper_orange_book_to_fix_exclusivity.xlsx. This contains manual corrections by our team after checking original document. 
* **product_to_add_to_base_data.xls**&mdash;The data entry firm failed to enter certain codes from 1985-2004 in the patent data. This is a hand coded set of those observations to be appended to DDD's dataset.
* **products_to_add_exclusivity.xls**&mdash;The data entry firm failed to enter certain codes from 1985-2004 in the exclusivity data. This is a hand coded set of those observations to be appended to DDD's dataset.
* **products_in_only_one_source_corrections.xls**&mdash;Some patents were present either only in the DDD data or only in the comparison data. products_only_in_one_source.xlsx contains a list of these, which are then manually corrected to match in this file.
* **products_in_only_one_source_exclusivity_corrections.xls**&mdash;Some exclusivity records were present either only in the DDD data or only in the comparison data. products_only_in_one_source_exclusivity.xlsx contains a list of these, which are then manually corrected to match in this file.
