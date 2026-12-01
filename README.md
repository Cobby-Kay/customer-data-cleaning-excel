# Customer Data Cleaning Project

*Dataset: synthetic customer records created for practice. All names, emails and phone numbers are fictional and randomly generated. No real personal data is used.*

## Overview
A raw customer database export (569 rows, 11 columns) with typical real-world data quality problems. My task was to clean and standardise it so it was ready to import into a CRM.

## Problems Found
- Duplicate records (exact and near-duplicates with different IDs and formatting)
- Inconsistent name formatting (casing, extra spaces, "Surname, First" order, titles)
- Phone numbers in many different formats, including missing leading zeros and invalid numbers
- Dates in mixed formats, plus impossible and future dates
- City and region typos and inconsistent abbreviations
- Invalid emails (typos, missing @)
- Amounts stored as text with currency symbols or words
- Inconsistent gender and status values, and blank rows

## What I Did
- Kept the raw data untouched on a separate sheet
- Removed blank rows, exact duplicates and near-duplicates
- Standardised names to proper case and removed extra spaces
- Converted phone numbers to one format (XXX-XXX-XXXX) and flagged invalid numbers
- Standardized dates and flagged impossible or future dates
- Corrected city and region spelling and standardised values
- Cleaned email addresses and flagged invalid ones
- Converted amounts to numbers (GHS)
- Standardised gender and status values
- Documented every rule in a change log

## Results
- Raw rows: 569, cleaned unique customers: [500]
- Duplicates removed
- Cells corrected or standardised


## Tools Used
Microsoft Excel: TRIM, PROPER, Find & Replace, Text to Columns, Remove Duplicates, Data Validation

## Files
- Screenshots: before and after, readme
- **The full workbook (raw data, cleaned data and change log) is available upon request.**

## Screenshots

### Raw data (before)
![Raw data before cleaning](screenshot/01-raw-data-before.png)

### Cleaned data (after)
![Cleaned data after](screenshot/02-cleaned-data-after.png)


## Contact
Appiah Samuel | appiahsamuelcobby34@gmail.com | www.linkedin.com/in/samuel-appiah-
