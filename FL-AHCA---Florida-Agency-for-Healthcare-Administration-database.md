# FL AHCA - Florida Agency for Healthcare Administration database

## General description

1. *Database primary purpose* - Hospital reimbursement information
1. *Overall data type* - Hospital inpatient discharge, Emergency Department (ED), and ambulatory patient data. Includes short-term and long-term psychiatric and comprehensive rehabilitation hospitals.
1. *Dataset type* - Cross-sectional dataset  
1. *Data source* - Claims
1. *Data level* - Patient level
1. *Geographic location of the data collection sites* - Florida hospitals
1. *Sponsor, manager, or home institution* - Florida Agency for Healthcare Administration
1. *Date range* - 2009 - 2021 
1. *Geolocation data* -  Zip codes <!-- 1. *Dates* - No --> 
1. *Hospital identifiers* - AHCA Facility Number, Facility Medicare Number
1. *NPI* - Present for Attending Practitioner and Operating or Performing Practitioner
1. *Longitudinal tracking* - Track providers and hospitals
1. *Financial variables* - Charges with cost-to-charge ratios
1. *Clinical areas of interest* - [Disease](https://athena.ohdsi.org/search-terms/terms/4274025/graph?fullscreen=false&levels=10&standardsOnly=false&zoomLevel=4)
<!-- 1. *Number of records* - -->
<!-- 1. *Variables that are uniquely present in this dataset* - -->
<!-- 1. *Database caveats and limitations* - <!-- List overall limitations (e.g., unavailable or limited information, limited linkage, range of data) and any caveats or particularities of this database that should require further attention from the researchers. E.g.: when using the N3C database the researcher should be aware that the processing power inside the N3C enclave is not great, therefore the choice of concepts (more specific or broader) must be made with greater caution. When using CMS claims data, researchers must consider the influence of CMS policy on data collection and coding. -->
<!-- 1. *Other* - -->


## Applicable methods 

1. Geographic spatial analyses ([1](https://pubmed.ncbi.nlm.nih.gov/28692385/))
2. Predictive models ([2](https://pubmed.ncbi.nlm.nih.gov/34895894/))
3. Causal models ([3](https://pubmed.ncbi.nlm.nih.gov/34691415/), [4](https://pubmed.ncbi.nlm.nih.gov/32197897/), [5](https://pubmed.ncbi.nlm.nih.gov/28834883/))


## High-impact designs and novel variables 
 
- Enrichment of this bank through linkage to other datasets ([6](https://pubmed.ncbi.nlm.nih.gov/34895894/))

## Data dictionary

To access the data dictionary, click [here](https://github.com/onetomapanalytics/Meta_Data/wiki/FL-AHCA---Data-dictionary)


## Variable categories 

1. Patient demographics (e.g., age, sex, race, ethnicity)
2. Hospital discharge records (e.g., LOS, patient discharge status, etc)
3. Charges [overall charges (nursery, ICU, anesthesia etc), total gross charges]
4. Diagnosis (e.g., admitting, principal, and "other" diagnosis code)


## Linkage to other datasets

- Linkages can be established for datasets related to [environmental health] and [social determinants of health](https://docs.google.com/spreadsheets/d/1euz8rTWkCmwzfGtr0rSwOG8SvADxEeunJWomWx-djlc/edit#gid=0) (SDoH) that contain geolocation data.


<!-- ## Missing data patterns

![Missing data](add)-->

