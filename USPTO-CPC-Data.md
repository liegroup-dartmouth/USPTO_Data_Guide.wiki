# Overview

The [United States Patent and Trademark Office](https://www.uspto.gov/) (USPTO) keeps a dataset that links Utility patents and applications to their Cooperative Patent Classification (CPC) codes. These codes allow US patent documents to be organized and grouped based on common subject matter. More information on the CPC system is available from the [European Patent Office (EPO)](https://www.epo.org/searching-for-patents/helpful-resources/first-time-here/classification/cpc.html), the [USPTO](https://www.uspto.gov/patents-application-process/patent-search/classification-standards-and-development), and the [CPC website](https://www.cooperativepatentclassification.org/index). The USPTO switched from using the United States Patent Classification (USPC) system to the CPC system on January 1, 2013 ([USPTO](https://www.uspto.gov/patents-application-process/patent-search/classification-standards-and-development)). The data is available for download from the [USPTO](https://bulkdata.uspto.gov/data/patent/classification/cpc/) in XML and TXT format, but we use the XML files. The TXT versions are identical in content and differ only in their lack of XML tags.

# Data Files

The data is downloaded from the [USPTO](https://bulkdata.uspto.gov/data/patent/classification/cpc/) as zipped files. Since we use the XML version of the data, we download US_Grant_CPC_MCF_XML_yyyy-mm-dd.zip and US_PGPub_CPC_MCF_XML_yyyy-mm-dd.zip, where "yyyy-mm-dd" reflects the cut-off date for the USPTO's most recent update. These files are updated by the USPTO monthly and we re-download the data automatically each year. Documentation for these files is available for download on the same webpage and is described in the [Documentation](https://github.com/liegroup-stanford/USPTO_Data_Guide/wiki/USPTO-CPC-Data/#Documentation) section below.

Files (both ZIP and XML) beginning with "US_Grant..." relate to granted patents, while those beginning with "US_PGPub..." relate to pre-grant publications (applications). Each of the ZIP files contains several XML files, each of which contains at most 50,000 records according to the accompanying documentation. 

# Directory Structure

## Data

The `/data/` subdirectory contains two ZIP files downloaded from the [USPTO](https://bulkdata.uspto.gov/data/patent/classification/cpc/):
* **US_Grant_CPC_MCF_XML_yyyy-mm-dd.zip**&mdash;Contains XMLs with CPC data on granted patents.
* **US_PGPub_CPC_MCF_XML_yyyy-mm-dd.zip.zip**&mdash;Contains XMLs with CPC data on pre-grant publications (aka applications).

As of November 2020, this directory also contains another subdirectory: `/data/US_Grant_CPC_MCF_XML_2020-02-01/`. This subdirectory contains 
the contents from unzipping US_Grant_CPC_MCF_XML_yyyy-mm-dd.zip. There are several XML files, which contain the actual data. There are also some [XML Schema Definition (XSD) files](https://www.w3schools.com/xml/schema_intro.asp), which describe the XML schema used in the XML files. The XSD files are written in XML themselves.
## Documentation

There are two documentation files in the `/docs/` subdirectory:
* **US_Grant_CPC_MCF.docx**&mdash;Describes the data on granted patents.
* **US_PGPub_CPC_MCF.docx**&mdash;Describes the data on pre-grant publications (aka applications).

Each documentation file describes the structure of the relevant ZIP file and its contents, includes an example record, and lists variables with their definitions and XML tags.

# Related Publications

[European Patent Organization, and US Patent and Trademark Office. “Guide to the CPC.” EPO and USPTO, February 1, 2017.](https://www.cooperativepatentclassification.org/wcm/connect/cpc/212f75e9-e9d4-4446-ad7f-b8e943588d1b/Guide+to+the+CPC.pdf?MOD=AJPERES&CVID=)
