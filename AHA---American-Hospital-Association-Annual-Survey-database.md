# AHA - American Hospital Association Annual Survey database

## General description

1. *Database primary purpose* - Provide a comprehensive snapshot of U.S. hospitals based on primary survey data 
1. *Overall data type* - Health facilities 
1. *Dataset type* - Longitudinal   
1. *Data source* - Survey 
1. *Data level* - Hospital, health system, and hospital network levels.
1. *Geographic location of the data collection sites* - United States
1. *Sponsor, manager, or home institution* - American Hospital Association 
1. *Date range* - 2013 - 2020
1. *Geolocation data* -  hospital zip code, address, city, county, and state code
1. *Dates* - Year
1. *Hospital identifiers* - AHA Hospital Number, AHA Health Care System Identifier, Hospital name, and Medicare Provider ID
1. *NPI* - Yes
1. *Longitudinal tracking* - Tracking hospitals 
1. *Financial variables* - Payroll, overall facility expenses, and indemnity fees 
1. *Clinical areas of interest* - all 
1. *Number of records* - nearly 6300 hospitals and 400+ health care systems
1. *Variables that are uniquely present in this dataset* - With the exception of financial data, the AHA is the primary database in the US regarding hospital-related information.<!-- and associated areas (e.g., Puerto Rico) -->
<!-- 1. *Database caveats and limitations* -  -->
<!-- 1. *Other* - -->


## Applicable methods 

1. Association methods, such as Logistic regression ([1](https://pubmed.ncbi.nlm.nih.gov/26366549/))
2. Machine learning techniques, such as Regression ([2](https://pubmed.ncbi.nlm.nih.gov/29126594/))
3. Cluster analysis ([3](https://pubmed.ncbi.nlm.nih.gov/31713244/))
4. Causal modeling


## High-impact designs  

- Enrichment of the AHA dataset through linkage to other datasets, such as Medicare Provider Analysis and the Area Resource File (ARF) ([4](https://pubmed.ncbi.nlm.nih.gov/15032954/)), State Inpatient Databases (SID) ([5](https://pubmed.ncbi.nlm.nih.gov/32334954/), [6](https://pubmed.ncbi.nlm.nih.gov/31390034/), [7](https://pubmed.ncbi.nlm.nih.gov/31569113/), [8](https://pubmed.ncbi.nlm.nih.gov/28004380/)), and Centers for Medicare & Medicaid Services Hospital Cost Reports ([6](https://pubmed.ncbi.nlm.nih.gov/31390034/))

- Using AHA database to identify hospitals of interest for a new survey regarding acute care surgery (ACS) ([6](https://pubmed.ncbi.nlm.nih.gov/30224074/))


## Data dictionary

To access the data dictionary, click [here](https://github.com/onetomapanalytics/Meta_Data/wiki/AHA---Data-dictionary)


## Variable categories 

1. Hospital variables [hospital utilization (e.g., beds number and type, hospital services such as surgical centers, imaging center, obstetric units, etc.), personnel (e.g., number of physicians, technicians, nurses, etc.) and finances (e.g., payroll, salary model, overall hospital expenses)]


## Linkage to other datasets

- Supplements the data elements in the SID, State Ambulatory Surgery and Services Databases (SASD), State Emergency Department Databases (SEDD), and CMS claims databases.

- AHA can theoretically be linked to any dataset where the hospital name and city are mentioned, although that linkage might require the use of NLP and manual checking.


<!-- ## Missing data patterns

![Missing data](add) -->
