# Overview

Due to the complex and disaggregated nature of the many patent data resources, there are a few idiosyncrasies in the data that can trip up new users. This page documents some of those common pit-falls, where they come up, and how to accurately handle them in analysis of the data.

# Check digits
According to the [USPTO](https://bulkdata.uspto.gov/data/patent/grant/redbook/fulltext/1976/PatentFullTextAPSDoc_GreenBook.pdf), patents in the USPTO bulk data have patent and application numbers with a check digit appended. A [check digit](https://en.wikipedia.org/wiki/Check_digit) is a form of redundancy check used to check for errors in identification numbers to prevent patent numbers being corrupted due to typos or data entry errors. These numbers are no longer necessary and are not present in USPTO bulk data from 2001 onwards, when the USPTO began storing bulk data in XML format.

The check digits are appended to the end of each patent or application number. The process for calculating the check digit for a given patent number is described on page 152 of the [USPTO's patent full-text/APS documentation](https://bulkdata.uspto.gov/data/patent/grant/redbook/fulltext/1976/PatentFullTextAPSDoc_GreenBook.pdf). Here is the process, paraphrased: for each digit in the number, starting from the right (the last digit), multiply the digit by its position relative to the end of the number plus one. So the last digit is multiplied by two, the second to last is multiplied by three, the third to last is multiplied by four, and so on. Add up these products and then divide by 11 to find the remainder. Subtract the remainder from 11. If the result is 11, the check digit is 0. If the result is 10, the check "digit" is an. ampersand (&), *not* the digits "10".

Here is an example: take patent number [3092743](https://patft.uspto.gov/netacgi/nph-Parser?Sect1=PTO2&Sect2=HITOFF&p=1&u=%2Fnetahtml%2FPTO%2Fsearch-adv.htm&r=1&f=G&l=50&d=PALL&S1=3092743.PN.&OS=PN/3092743&RS=PN/3092743). Multiplying the digits by their positions relative to the end of the number produces the following product:

> (3 x 2) + (4 x 3) + (7 x 4) + (2 x 5) + (9 x 6) + (0 x 7) + (3 x 8) = 6 + 12 + 28 + 10 + 54 + 0 + 24 = 134.

Dividing 134 by 11 produces a remainder of 2. We subtract 2 from 11 to get 9, which is the check digit. This means that patent number 3092743 will appear in the bulk data as 30927432.

The presence of check digits may cause a merge failure if you are combining different data sets. You may want to remove check digits entirely, since they do not contain meaningful information and were meant to be a redundancy check. You can remove them by dropping the last digit of patent numbers with more than 7 digits granted prior t0 2001.

# Classification systems

The USPTO has followed several different patent classification systems since its origin. The USPTO lists the two different systems it has used [here](https://www.uspto.gov/patents/search/classification-standards-and-development): the [Cooperative Patent Classification (CPC)](https://www.cooperativepatentclassification.org/index) and United States Classification (USPC). Some data on US patents also includes [International Patent Classification (IPC)](https://www.wipo.int/classifications/ipc/en/) codes. 

Depending on the data set, these classification codes may be split into different components or concatenated into a single variable. Sometimes this varies even within a data set depending on the patents' years of issue.

You can look up USPC and CPC code definitions and equivalencies with the USPTO [lookup tool](https://www.uspto.gov/web/patents/classification/).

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