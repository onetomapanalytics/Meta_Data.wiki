# NY SPARCS - Statewide Planning and Research Cooperative System

## General description

 1. *Database primary purpose* - Contribute to the goal of providing high-quality medical care at a reasonable cost to the inhabitants of the State by serving as an information source for organizations and agencies seeking to promote the efficient delivery of health care services.
1. *Overall data type* - Health outcomes, economics <!-- (categories: health facilities, hospital expenditures, demographics, health outcomes, SDOH, economics, environment)-->
1. *Dataset type* - Cross-sectional   
1. *Data source* - Claims  
1. *Data level* - Patient level 
1. *Geographic location of the data collection sites* - State of New York 
1. *Sponsor, manager, or home institution* - NYS Department of Health 
1. *Date range* - 2016 - 2020
1. *Geolocation data* -  Zip codes, address line 2, city, state, county code, SPARCS region code 
1. *Dates* -  Cover period (CCYYMMDD), admission and discharge dates, hour and weekday, length of stay, leave of absence days 
1. *Hospital identifiers* - Permanent Facility Identifier (PFI), facility name, operating certificate number, and national provider ID (NPI)
1. *NPI* - Facility’s National Provider ID
1. *Longitudinal tracking* - Track patients within hospitals (Patient Control Number, assigned by the provider), patients across hospitals (Medical Record Number - MRN, assigned by the Medical Records Department), and providers (provider and physician state license number) 
1. *Financial variables* - Source of payment, insurance policy number, payer ID, covered and non-covered days, alternate care days, leave of absence days, expected reimbursement, and cover by Workers' Compensation (WC) and No-Fault Insurance (NF)
1. *Clinical areas of interest* - All 
<!--1. *Number of records* -  -->
<!--1. *Variables that are uniquely present in this dataset* -  variables that don't exist in other banks (or are super rare). E.g., the Rand financial variables, because they don't exist anywhere else; also the bond ratings -->
<!--1. *Database caveats and limitations* -  List overall limitations (e.g., unavailable or limited information, limited linkage, range of data) and any caveats or particularities of this database that should require further attention from the researchers. E.g.: when using the N3C database the researcher should be aware that the processing power inside the N3C enclave is not great, therefore the choice of concepts (more specific or broader) must be made with greater caution. When using CMS claims data, researchers must consider the influence of CMS policy on data collection and coding. -->
1. *Other* - information on Data Elements is available as (Appendices on their website)[https://www.health.ny.gov/statistics/sparcs/sysdoc/appendix.htm]


## Applicable methods 


1. Association, such as multivariable regressions ([1](https://pubmed.ncbi.nlm.nih.gov/32875420/)), multiple linear regression ([2](https://pubmed.ncbi.nlm.nih.gov/33728219/)), multivariate logistic regression ([3](https://pubmed.ncbi.nlm.nih.gov/31160151/), [4](https://pubmed.ncbi.nlm.nih.gov/33009988/))
1. Machine learning ([5](https://pubmed.ncbi.nlm.nih.gov/29698405/))
1. Propensity score ([6](https://pubmed.ncbi.nlm.nih.gov/33398566/))
1. Sensitivity analysis ([7](https://pubmed.ncbi.nlm.nih.gov/34643872/), [8](https://pubmed.ncbi.nlm.nih.gov/32309756/))
1. Subgroup analysis ([1](https://pubmed.ncbi.nlm.nih.gov/32875420/))
1. Univariate logistic regression ([9](https://pubmed.ncbi.nlm.nih.gov/30869738/))


## High-impact designs 

- Establish the association of surgical and hospital volume and patient characteristics to develop a specific risk stratification model ([9](https://pubmed.ncbi.nlm.nih.gov/30869738/))

- Investigate gender disparities in clinical productivity and case volume ([10](https://pubmed.ncbi.nlm.nih.gov/30049433/))

- Describe comorbid conditions and patterns of rehospitalizations ([7](https://pubmed.ncbi.nlm.nih.gov/34643872/))


## Data dictionary

To access the NY SPARCS Inpatient output data dictionary, click [here](https://github.com/onetomapanalytics/Meta_Data/wiki/NY-SPARCS---Inpatient-Output-data-dictionary). 

To access the NY SPARCS Outpatient output data dictionary, click [here](https://github.com/onetomapanalytics/Meta_Data/wiki/NY-SPARCS---Outpatient-Output-data-dictionary)


## Variable categories 


1. Patient demographics [e.g., age, sex, race, ethnicity, residence indicator (e.g., homeless, foreign)]
2. Hospital discharge records (i.e., inpatient discharges, ambulatory surgery visit, emergency department admission, and outpatient visits)
3. Newborn segment (e.g., discharge status, mother's MRN, birth weight)
4. Special program (i.e., entitlement to Medicaid benefits due to disability, family planning procedures, physically handicapped children's program, or the special funding project)
5. Diagnosis (e.g., admission type, principal, and "other" diagnosis code)
6. Procedure (e.g., principal and "other" procedure code, pre-op and post-op days)
7. Charges (total charges, ancillary and accommodation total charges, non-covered charges)
8. HIPAA segment (i.e., indication of AIDS/HIV and abortion in discharge records)


## Linkage to other datasets

- NY SPARCS can theoretically be linked to any dataset where the hospital name and location (i.e., city, zip code) are mentioned, although that linkage might require the use of NLP and manual checking.


<!-- ## Missing data patterns

![Missing data](add) -->
