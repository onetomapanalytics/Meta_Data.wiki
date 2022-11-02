# HCUP SEDD - Healthcare Cost and Utilization Project, State Emergency Department Databases 

## General description

1. *Database primary purpose* - The SEDD captures discharge information from all emergency visits at hospital-owned emergency departments (EDs) that do not result in hospitalization. 
1. *Overall data type* - Health outcomes 
1. *Dataset type* - Longitudinal
1. *Data source* - Claims 
1. *Data level* - Patient level 
1. *Geographic location of the data collection sites* - California and Florida
1. *Sponsor, manager, or home institution* - Agency for Healthcare Research and Quality's (AHRQ)
1. *Date range* - California: 2007 - 2011, Florida: 2005 - 2015
1. *Geolocation data* -  Hospital: state postal code; Patients: state postal code, urban/rural code, state/county FIPS code, ZIP code
1. *Dates* - Admission weekday, month, and year; discharge hour, month and quarter; days to event 
1. *Hospital identifiers* - State-specific hospital identifier and the National Provider Identifier (NPI) 
1. *Physicians identifiers* - Provides de-identified physician identifiers, which can be used to distinguish between physicians. If the original physician identifier is based on a state license number or Universal Physician Identification Number (UPIN), then Physician number can be used to track a physician across hospitals. If the original physician identifier is based on hospital-specific identifiers, then it can only be used to track physicians within a hospital. 
1. *Longitudinal tracking* - Track patients within hospitals (de-identified medical record number), track providers (de-identified physician number, cannot be linked to any other data set) 
1. *Financial variables* - Charge information and cost to charge ratios provided by HCUP as supplemental files (last one starts from year 2012)
1. *Clinical areas of interest* - [Emergency department care level](https://athena.ohdsi.org/search-terms/terms/42689520/graph?fullscreen=false&levels=10&standardsOnly=false&zoomLevel=4); [Injury care surveillance](https://athena.ohdsi.org/search-terms/terms/4251909/graph?fullscreen=false&levels=10&standardsOnly=false&zoomLevel=4) <!-- 1. *Number of records* - -->
1. *Variables that are uniquely present in this dataset* - Combined with State Inpatient Databases (SID) discharges that originate in the ED, the SEDD provides complete enumeration of hospital-owned EDs within market areas or states. The SEDD files include all patients, regardless of payer, providing a unique view of ED care in a state or in a defined market over time.
1. *Database caveats and limitations* - Not all data elements are available for every state, and not in all years. Coding of data elements may also differ from data files available from the data organizations.
1. *Other* - Information about patients initially seen in the ED and then admitted to the hospital is included in the SID.


## Applicable methods 

1. Exploratory analysis ([1](https://pubmed.ncbi.nlm.nih.gov/33739933/))
1. Association methods, such as logistic regression ([2](https://pubmed.ncbi.nlm.nih.gov/28425577/), [3](https://pubmed.ncbi.nlm.nih.gov/34258173), [4](https://pubmed.ncbi.nlm.nih.gov/28434635)), generalized linear model ([5](https://pubmed.ncbi.nlm.nih.gov/34026918), [6](https://pubmed.ncbi.nlm.nih.gov/29803048)) 
1. Machine learning ([7](https://pubmed.ncbi.nlm.nih.gov/29126594))
1. Time series ([8](https://pubmed.ncbi.nlm.nih.gov/25772510))


## High impact designs 

- Enrichment of the SEDD dataset through linkage to other datasets, such as Centers for Medicare and Medicaid Services Healthcare Cost Report Information System (HCRIS) ([9](https://pubmed.ncbi.nlm.nih.gov/34350589/)), SID ([10](https://pubmed.ncbi.nlm.nih.gov/31709539/), [11](https://pubmed.ncbi.nlm.nih.gov/34693917/)), Federally Qualified Health Centers (FQHCs) ([12](https://pubmed.ncbi.nlm.nih.gov/31709539/)), Solv ClearPrice ([13](https://pubmed.ncbi.nlm.nih.gov/33559261/))
  

## Data dictionary

To access HCUP SEDD data dictionary, click [here](https://github.com/onetomapanalytics/Meta_Data/wiki/HCUP-SEDD---Data-dictionary)

## Variable categories 

1. Patient demographics [e.g., age, sex, race, ethnicity, language, residence indicator (i.e., homeless), marital status]
2. Hospital discharge records (e.g., primary discharge diagnosis, dates of admission and discharge, LOS, patient discharge status etc)
3. Charges (expected payer, total charges)
4. Injury information (i.e., type and intent)
5. Diagnosis codes
6. Procedure codes
7. Disposition at discharge (e.g., discharge to home, transferred to [type of facility], left against medical advice)
8. Died during hospitalization


## Linkage to other datasets

- Linkages can be established through hospital identifiers to hospital inpatient databases, such as the HCUP State Inpatient Databases (SID) and to the American Hospital Association Annual Survey File (AHA)

- SEDD can also be linked to social determinants of health data using patient ZIP codes (e.g., Distressed Communities Index Data) 

<!-- ## Missing data patterns

![Missing data](add) -->
