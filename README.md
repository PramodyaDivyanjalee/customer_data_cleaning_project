
# Customer Data Cleaning Project

## Project Overview
This project focuses on identifying and cleaning data quality
issues in a public customer dataset using Python and Pandas.

## Dataset
Source: https://datanemics.com/datasets/data/dirty-customers.csv

Original dataset: Customer records with 8 columns.

## Data Quality Issues Investigated
- Missing values
- Exact duplicate records
- Repeated customer IDs
- Incorrect data types
- Invalid email addresses
- Inconsistent country names
- Inconsistent customer segments
- Inconsistent active status values
- Inconsistent date and spending formats

## Cleaning Activities
1. Removed exact duplicate records.
2. Standardized customer names.
3. Standardized country names.
4. Standardized customer segments.
5. Standardized active status values.
6. Validated and cleaned email addresses.
7. Converted signup dates into datetime format.
8. Converted spending values into numeric format.
9. Identified invalid customer IDs.
10. Identified repeated customer IDs for further review.

Missing and invalid values were handled or flagged
without inventing replacement information.

## Tools Used
- Python
- Google Colab
- Pandas
- NumPy

## Project Files
- cleaned_customers.csv
- data_quality_report.csv
- duplicate_customer_ids.csv
- README.md

## Conclusion
The project demonstrates data quality assessment,
data cleaning, validation and exporting a cleaned dataset.
