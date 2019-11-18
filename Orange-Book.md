Formally known as _Approved Drug Products With Therapeutic Equivalence Evaluations_, the USPTO Orange Book lists products approved for safety by the Food and Drug Administration (FDA). The full description of the Orange Book is available from the FDA on [their website](https://www.fda.gov/drugs/development-approval-process-drugs/orange-book-preface). 

# Hand Corrections
When create_final_data.do runs, it implements several sets of hand-corrections to the file provided by the data entry firm. Below find descriptions of each of these hand-correction files:
* abbreviation_rows_to_add.xls&mdash;The data entry firm missed a small number of use codes which we have entered here to append to the DDD-provided file.
* base_dataset_v1_corrections.xls&mdash;Some product groups are present in both the patent data sets, but clash on key variables such as patent number. Those are saved to base_dataset_v1.xlsx and then hand corrected to this file. 
* base_exclusivity_dataset_to_review_corrections.xls&mdash;Some product groups are present in both exclusivity data sets, but clash on key variables such as patent number. Those are saved to base_exclusivity_dataset_to_review.xlsx and revised to this file. 
* form_errors_exclusivity_corrections.xls&mdash;Corrected errors made by data entry firm in exclusivity data caught with regular expressions, EG four digit product numbers. Modifies form_errors_exclusivity.xlsx
* form_errors_patents_corrections.xls&mdash;Corrected errors made by data entry firm in patent data caught with regular expressions, EG five digit application numbers. Modifies form_errors_patents.xlsx
* maximum_exclusivity_codes.xls&mdash;Hand-coded collection of maximum codes for each year in exclusivity data; used to test for data entry errors
* maximum_use_codes.xls&mdash;Hand-coded collection of maximum codes for each year in patent data; used to test for data entry errors
* non_key_variable_mismatches_corrections.xls&mdash;Given all key variables match, some non-key information may conflict in the patent data. These observations are saved to non_key_variable_mismatches.xlsx and hand corrected to this file. 
* non_key_variable_mismatches_exclusivity_corrections.xls&mdash;Given all key variables match, some non-key information may conflict in the exclusivity data. These observations are saved to non_key_variable_mismatches_exclusivity.xlsx and hand corrected to this file. 
* paper_orange_book_to_fix_corrections.xls&mdash;Some scans were illegible to the data entry firm, marked with '?'s in paper_orange_book_to_fix.xlsx. This contains manual corrections by our team after checking original document.
* paper_orange_book_to_fix_exclusivity_corrections.xls&mdash;Some scans were illegible to the data entry firm, marked with '?'s in paper_orange_book_to_fix_exclusivity.xlsx. This contains manual corrections by our team after checking original document. 
* product_to_add_to_base_data.xls&mdash;The data entry firm failed to enter certain codes from 1985-2004 in the patent data. This is a hand coded set of those observations to be appended to DDD's dataset.
* products_to_add_exclusivity.xls&mdash;The data entry firm failed to enter certain codes from 1985-2004 in the exclusivity data. This is a hand coded set of those observations to be appended to DDD's dataset.
* products_in_only_one_source_corrections.xls&mdash;Some patents were present either only in the DDD data or only in the comparison data. products_only_in_one_source.xlsx contains a list of these, which are then manually corrected to match in this file.
* products_in_only_one_source_exclusivity_corrections.xls&mdash;Some exclusivity records were present either only in the DDD data or only in the comparison data. products_only_in_one_source_exclusivity.xlsx contains a list of these, which are then manually corrected to match in this file.

