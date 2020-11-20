# Overview

The [United States Patent and Trademark Office](https://www.uspto.gov/) (USPTO) keeps an assignments dataset, which allows parties to record the assignments of patents and patent applications to maintain a history of claimed interests in a patent. The USPTO also permits recording of other documents that affect title (such as certificates of name change and mergers of businesses) or are relevant to patent ownership (such as licensing agreements, security interests, mortgages, and liens) ([USPTO Assignments Data website](https://www.uspto.gov/learning-and-resources/electronic-data-products/patent-assignment-dataset)). While such recordings are optional, it is thought that the transfer of patent ownership is most often recorded because assignments are not legally binding unless filed with the USPTO ([Serrano, 2010](https://onlinelibrary.wiley.com/doi/abs/10.1111/j.1756-2171.2010.00117.x)).  The data files can be downloaded from the [USPTO](https://www.uspto.gov/learning-and-resources/electronic-data-products/patent-assignment-dataset). The 2019 update to the Patent Assignment Dataset contains detailed information on 8.6 million patent assignments and other transactions recorded at the USPTO since 1970 and involving roughly 14.9 million patents and patent applications. It is derived from the recording of patent transfers by parties with the USPTO ([USPTO Assignments Data website](https://www.uspto.gov/learning-and-resources/electronic-data-products/patent-assignment-dataset)).


# Data Files

This data set contains six files intended to be used in analysis. All six of these are in the [Clean Data Files](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/USPTO-Assignments-Data#Clean-Data-Files) section of the directory. The data schema file in the [Docmentation](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/USPTO-Assignments-Data#Documentation) directory shows how these six .dta files relate using the variable `rf_id` and lists the variables in each one. More detailed information on this data and its construction can be found in [Marco et al. (2015)]( https://www.uspto.gov/sites/default/files/documents/USPTO_Patents_Assignment_Dataset_WP.pdf), which is also in the [Documentation](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/USPTO-Assignments-Data#Documentation) section of the directory.

## assignee.dta  

This file contains assignee data built by USPTO from XML files. It includes variables on assignee names and addresses.

## assignment.dta

This file contains assignment data built by USPTO from XML files, which mostly consists of administrative variables. This includes correspondent addresses, the conveyance text (which describes the type of assignment), the recorded date of the assignment, and an indicator for whether the assignment was deleted. This file is at the root of the schema diagram in the [Documentation](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/USPTO-Assignments-Data#Documentation) section of the directory.

## assignment_conveyance.dta
This data set was constructed by the USPTO from assignment.dta to standardize conveyance text and provides an indicator for employer assignments. This is helpful in identifying which assignments are transfers across firm boundaries versus which are within firms, which can be useful as the latter are often actually administrative events [(Serrano, 2010)](https://onlinelibrary.wiley.com/doi/epdf/10.1111/j.1756-2171.2010.00117.x).

## assignor.dta
This data set contains assignor data and was built by the USPTO from XML files. It contains assignor names, execution dates, and acknowledgement dates.

## documentid.dta
This data set contains property (application and patent) data built by the USPTO from XML files. It contains information on the patents themselves, such as invention titles. It also contains document numbers, dates, and countries for applications, pre-grant publications, and grants.

## documentid_admin.dta
This data set was constructed by the USPTO from documentid.dta and internal USPTO data. It provides corrections to some missing and mistaken application and patent numbers in documentid.dta. It contains document numbers for applications and granted patents and a flag to identify errors.

# Directory Structure

## Clean Data Files

The directory `/dta/` contains all the clean .dta files listed above in [Data Files](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/USPTO-Assignments-Data#Data-Files). These are the processed versions of the files by the same names in `/data/`.

## Documentation

The directory `/docs/` contains two PDFs. The first is pat_assign_dataset_schema.pdf, which contains the schema diagram for the assignment data sets. The second is USPTO_Patents_Assignment_Datset_WP.pdf, which is a working paper from the USPTO detailing the contents and construction of the Assignments data. It can also be found as [Marco et al. (2015)]( https://www.uspto.gov/sites/default/files/documents/USPTO_Patents_Assignment_Dataset_WP.pdf).

## Unprocessed Data Files

The directory `/data/` contains dta.zip, which can be downloaded from the [USPTO](https://www.uspto.gov/learning-and-resources/electronic-data-products/patent-assignment-dataset). When unzipped, dta.zip yields six .dta files by the same names as those in `/dta/` (listed and described [above](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/USPTO-Assignments-Data#Data-Files)). These .dta files are also in the `/data/` directory. These are the unprocessed versions of the files in `/dta/`.

## process_assignments.do

This .do file processes the .dta files in `/data/` to produce those in `/dta/`. The script is described in more detail in the [Data Construction](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/USPTO-Assignments-Data#Data-Construction) section below.

# Data Construction

## Original Source

This data is originally from the USPTO and the zipped data is available for download [here](https://www.uspto.gov/learning-and-resources/electronic-data-products/patent-assignment-dataset).

## Summary of Stata Code

In order to create the processed files in `/dta/`, we perform the following steps (each data set is modified one at a time, so the steps are not performed in this order):
1. **Standardize the `rf_id` variable**&mdash;We drop observations with `rf_id` variables with fewer than 8 characters in assignment.dta and in assignment_conveyance.dta.
2. **Process documentid.dta**&mdash;We make `rf_id`, `grant_doc_num`, and `appno_doc_num` the key variables. We drop observations missing publication numbers (`pgpub_doc_num`) if a non-missing value is available for another observation with the same combination of the key variables.
3. **Check merges and drop duplicates**&mdash;We confirm that all of the finished .dta files can both be perfectly merged with assignment.dta using `rf_id`. We also drop duplicate observations in each data set.

# Related Publications

* [Akcigit, Ufuk, Murat Alp Celik, and Jeremy Greenwood. "Buy, Keep, or Sell: Economic Growth and the Market for Ideas." Econometrica 84.3 (2016): 943-84.](https://onlinelibrary.wiley.com/doi/abs/10.3982/ECTA12144)

* [Figueroa, Nicolás, and Carlos J Serrano. "Patent Trading Flows of Small and Large Firms." Research Policy 48.7 (2019): 1601-616.](https://www.sciencedirect.com/science/article/abs/pii/S0048733319300630)

* [Fischer, Timo, and Joachim Henkel. "Patent Trolls on Markets for Technology - An Empirical Analysis of NPEs' Patent Acquisitions." Research Policy 41.9 (2012): 1519-1533.](https://www.sciencedirect.com/science/article/abs/pii/S0048733312001394)

* [Galasso, Alberto, Mark Schankerman, and Carlos J. Serrano. "Trading and Enforcing Patent Rights." RAND Journal of Economics 44.2 (2013): 275-312.](https://onlinelibrary.wiley.com/doi/full/10.1111/1756-2171.12020)

* [Hochberg, Yael V, Carlos J Serrano, and Rosemarie H Ziedonis. "Patent Collateral, Investor Commitment, and the Market for Venture Lending." Journal of Financial Economics 130.1 (2018): 74-94.](https://www.sciencedirect.com/science/article/abs/pii/S0304405X1830151X)

* [Mann, William. "Creditor Rights and Innovation: Evidence from Patent Collateral." Journal of Financial Economics 130.1 (2018): 25-47.](https://www.sciencedirect.com/science/article/abs/pii/S0304405X18301776)

* [Marco, Alan C, Amanda F Myers, Stuart Graham, Paul D’Agostino, and Kirsten Apple. “The USPTO Patent Assignment Dataset: Descriptions and Analysis.” Working Paper, July 2015, 53.](https://www.uspto.gov/sites/default/files/documents/USPTO_Patents_Assignment_Dataset_WP.pdf)

* [Serrano, Carlos J. "The Dynamics of the Transfer and Renewal of Patents." RAND Journal of Economics 41.4 (2010): 686-708.](https://onlinelibrary.wiley.com/doi/epdf/10.1111/j.1756-2171.2010.00117.x)

* [Serrano, Carlos J. "Estimating the Gains from Trade in the Market for Patent Rights." International Economic Review 59.4 (2018): 1877-904.](https://onlinelibrary.wiley.com/doi/abs/10.1111/iere.12338)





