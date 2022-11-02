# HCUP KID - Healthcare Cost and Utilization Project, Kids' Inpatient Database

## General description

1. *Database primary purpose* - Provide national estimates of hospital inpatient stays for patients younger than 21 years of age.
1. *Overall data type* - Health outcomes 
1. *Dataset type* - Cross-sectional   
1. *Data source* - Claims 
1. *Data level* - Patient level, but includes a hospital-level file
1. *Geographic location of the data collection sites* - United States
1. *Sponsor, manager, or home institution* - Agency for Healthcare Research and Quality's (AHRQ)
1. *Date range* - 2006, 2009, and 2012 **Team, please confirm.** 
1. *Geolocation data* -  2006 and 2009: hospital state postal code, modified FIPS state/county code, urban/rural code, region, zip code and address from AHA Annual Survey; 2012: location (urban/rural) of both hospital and patient
1. *Dates* - Year; admission day is on a weekend and month; discharge quarter
1. *Hospital identifiers* - 2006 and 2009: AHA hospital identifier, HCUP hospital identification number, and Hospital name from AHA Annual Survey; 2012: KID hospital number 
1. *Physicians identifiers* - Provides de-identified physician identifiers, which can be used to distinguish between physicians. If the original physician identifier is based on a state license number or Universal Physician Identification Number (UPIN), then Physician number can be used to track a physician across hospitals. If the original physician identifier is based on hospital-specific identifiers, then it can only be used to track physicians within a hospital.
1. *Longitudinal tracking* - Track providers (see identifiers above)
1. *Financial variables* - Contains charge information and provides supplemental files containing cost-to-charge ratios.
1. *Clinical areas of interest* - all; [Pediatric care](https://athena.ohdsi.org/search-terms/terms/45763887/graph?fullscreen=false&levels=10&standardsOnly=false&zoomLevel=4) 
1. *Number of records* - Two to three million hospital stays each year.
1. *Variables that are uniquely present in this dataset* - The largest publicly available all-payer pediatric inpatient care database in the United States. KID's data enables analyses of rare conditions, such as congenital anomalies, as well as uncommon treatments, such as organ transplantation. 
1. *Database caveats and limitations* - Not all data elements are available from every state, and not in all the years. Also, not all data elements are uniformly coded across states.
<!-- 1. *Other* - -->


## Applicable methods 

1. Association methods, such as linear regression models ([1](https://pubmed.ncbi.nlm.nih.gov/34385042), [2](https://pubmed.ncbi.nlm.nih.gov/33667835)), logistic regression models ([3](https://pubmed.ncbi.nlm.nih.gov/33418178), [4](https://pubmed.ncbi.nlm.nih.gov/33787981)), hierarchical models ([5](https://pubmed.ncbi.nlm.nih.gov/23643599)), ANOVA ([6](https://pubmed.ncbi.nlm.nih.gov/33544538))
1. Univariate statistical analysis ([7](https://pubmed.ncbi.nlm.nih.gov/34385042), [8](https://pubmed.ncbi.nlm.nih.gov/30067115))
1. Propensity score ([9](https://pubmed.ncbi.nlm.nih.gov/33633895), [10](https://pubmed.ncbi.nlm.nih.gov/30951985))
1. Sensitivity Analysis ([11](https://pubmed.ncbi.nlm.nih.gov/33667251)) 

## High-impact designs 

- Assess temporal trends in condition-related hospitalizations ([12](https://pubmed.ncbi.nlm.nih.gov/23769497/))

- Association between regional factors and resources utilization for congenital disease ([13](https://pubmed.ncbi.nlm.nih.gov/16140709/))


## Data dictionary

To access the data dictionary, click [here](https://github.com/onetomapanalytics/Meta_Data/wiki/HCUP-KID---Data-dictionary)


## Variable categories 

1. Patient demographics (e.g., age, neonatal age, sex, race, ethnicity, median household income, and median income for patient's ZIP Code)
1. Hospital discharge records (e.g., diagnosis-related group (DRG) in use on discharge date, elective and non-elective admission, number of diagnoses on discharge, LOS)
1. Charges (e.g., expected payer, total charges)
1. Diagnosis codes (ICD-9; including injury type)
1. Procedure codes
1. Hospital characteristics (e.g., ownership, bed size, STRATA, teaching status, number of hospital discharges, and hospital markets file defined by geopolitical boundaries, fixed radius, variable radius, and patient flow)
1. Disposition at discharge (e.g., discharge to home, transferred to [type of facility], left against medical advice)
1. Died during hospitalization
1. Severity and comorbidity measures (e.g., chronic condition indicators, AHRQ comorbidity measure)


## Linkage to other datasets

- Linkages can be established with AHA for the years 2006 and 2009


<!-- ## Missing data patterns

![Missing data](add) -->
