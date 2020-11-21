# Overview

The [United States Patent and Trademark Office](https://www.uspto.gov/) (USPTO) keeps a dataset that links Utility patents and applications to their Cooperative Patent Classification (CPC) codes. These codes allow US patent documents to be organized and grouped based on common subject matter. More information on the CPC system is available from the [European Patent Office (EPO)](https://www.epo.org/searching-for-patents/helpful-resources/first-time-here/classification/cpc.html), the [USPTO](https://www.uspto.gov/patents-application-process/patent-search/classification-standards-and-development), and the [CPC website](https://www.cooperativepatentclassification.org/index). The USPTO switched from using the United States Patent Classification (USPC) system to the CPC system on January 1, 2013 ([USPTO](https://www.uspto.gov/patents-application-process/patent-search/classification-standards-and-development)). The data is available for download from the [USPTO](https://bulkdata.uspto.gov/data/patent/classification/cpc/) in XML and TXT format, but we use the XML files. The TXT versions are identical in content and differ only in their lack of XML tags.

# Data Files

The data is downloaded from the [USPTO](https://bulkdata.uspto.gov/data/patent/classification/cpc/) as zipped files. Since we use the XML version of the data, we download US_Grant_CPC_MCF_XML_yyyy-mm-dd.zip and US_PGPub_CPC_MCF_XML_yyyy-mm-dd.zip, where "yyyy-mm-dd" reflects the date that the data was last updated by the USPTO. These files are updated by the USPTO monthly and we re-download the data automatically each year. Documentation for these files is available for download on the same webpage.

Files (both ZIP and XML) beginning with "US_Grant..." relate to granted patents, while those beginning with "US_PGPub..." relate to pre-grant publications (applications). Each of the ZIP files contains several XML files, each of which contains at most 50,000 records according to the accompanying documentation.

# Directory Structure

## Data

The `/data/` subdirectory contains two ZIP files downloaded from the [USPTO](https://bulkdata.uspto.gov/data/patent/classification/cpc/):
* **US_Grant_CPC_MCF_XML_yyyy-mm-dd.zip**&mdash;Contains XMLs with CPC data on granted patents.
* **US_PGPub_CPC_MCF_XML_yyyy-mm-dd.zip.zip**&mdash;Contains XMLs with CPC data on pre-grant publications (aka applications).

## Documentation

There are two documentation files in the `/docs/` subdirectory:
* **US_Grant_CPC_MCF.docx**&mdash;Describes the data on granted patents.
* **US_PGPub_CPC_MCF.docx**&mdash;Describes the data on pre-grant publications (aka applications).

Each documentation file describes the structure of the relevant ZIP file and its contents, includes an example record, and lists variables with their definitions and XML tags.