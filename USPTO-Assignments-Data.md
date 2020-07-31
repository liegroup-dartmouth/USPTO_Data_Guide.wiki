## Overview

The [United States Patent and Trademark Office](https://www.uspto.gov/) (USPTO) keeps an assignments dataset, which allows parties to record the assignments of patents and patent applications to maintain a history of claimed interests in a patent. The USPTO also permits recording of other documents that affect title (such as certificates of name change and mergers of businesses) or are relevant to patent ownership (such as licensing agreements, security interests, mortgages, and liens) ([USPTO Assignments Data website](https://www.uspto.gov/learning-and-resources/electronic-data-products/patent-assignment-dataset)). While such recordings are optional, it is thought that the transfer of patent ownership is most often recorded because assignments are not legally binding unless filed with the USPTO ([Serrano 2010](https://onlinelibrary.wiley.com/doi/abs/10.1111/j.1756-2171.2010.00117.x)).  The data files can be downloaded from https://www.uspto.gov/learning-and-resources/electronic-data-products/patent-assignment-dataset. The 2019 update to the Patent Assignment Dataset contains detailed information on 8.6 million patent assignments and other transactions recorded at the USPTO since 1970 and involving roughly 14.9 million patents and patent applications. It is derived from the recording of patent transfers by parties with the USPTO ([USPTO Assignments Data website](https://www.uspto.gov/learning-and-resources/electronic-data-products/patent-assignment-dataset)).


## Data Files

* assignee.dta  - assignee data built by USPTO from XML files.
* assignment.dta - assignment data built by USPTO from XML files: mostly administrative variables
* assignment_conveyance.dta - data set constructed by the USPTO from assignment.dta: standardizes conveyance text
                                and provides an indicator for employer assignments.
* assignor.dta - assignor data built by USPTO from XML files.
* documentid.dta - property (application and patent) data built by USPTO from XML files.
* documentid_admin.dta - data set constructed by the USPTO from documentid.dta and internal USPTO data. It
                                provides corrections to some missing and mistaken application and patent numbers
                                in documentid.dta.

## Related Papers

* [Akcigit, Ufuk, Murat Alp Celik, and Jeremy Greenwood. "Buy, Keep, or Sell: Economic Growth and the Market for Ideas." Econometrica 84.3 (2016): 943-84.](https://onlinelibrary.wiley.com/doi/abs/10.3982/ECTA12144)

* [Figueroa, Nicolás, and Carlos J Serrano. "Patent Trading Flows of Small and Large Firms." Research Policy 48.7 (2019): 1601-616.](https://www.sciencedirect.com/science/article/abs/pii/S0048733319300630)

* [Fischer, Timo, and Joachim Henkel. "Patent Trolls on Markets for Technology - An Empirical Analysis of NPEs' Patent Acquisitions." Research Policy 41.9 (2012): 1519-1533.](https://www.sciencedirect.com/science/article/abs/pii/S0048733312001394)

* [Galasso, Alberto, Mark Schankerman, and Carlos J. Serrano. "Trading and Enforcing Patent Rights." RAND Journal of Economics 44.2 (2013): 275-312.](https://onlinelibrary.wiley.com/doi/full/10.1111/1756-2171.12020)

* [Hochberg, Yael V, Carlos J Serrano, and Rosemarie H Ziedonis. "Patent Collateral, Investor Commitment, and the Market for Venture Lending." Journal of Financial Economics 130.1 (2018): 74-94.](https://www.sciencedirect.com/science/article/abs/pii/S0304405X1830151X)

* [Mann, William. "Creditor Rights and Innovation: Evidence from Patent Collateral." Journal of Financial Economics 130.1 (2018): 25-47.](https://www.sciencedirect.com/science/article/abs/pii/S0304405X18301776)

* [Serrano, Carlos J. "The Dynamics of the Transfer and Renewal of Patents." RAND Journal of Economics 41.4 (2010): 686-708.](https://onlinelibrary.wiley.com/doi/epdf/10.1111/j.1756-2171.2010.00117.x)

* [Serrano, Carlos J. "Estimating the Gains from Trade in the Market for Patent Rights." International Economic Review 59.4 (2018): 1877-904.](https://onlinelibrary.wiley.com/doi/abs/10.1111/iere.12338)




