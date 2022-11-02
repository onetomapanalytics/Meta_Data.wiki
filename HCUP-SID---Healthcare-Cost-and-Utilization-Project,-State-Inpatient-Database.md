# HCUP SID - Healthcare Cost and Utilization Project, State Inpatient Database 

## General description

 1. *Database primary purpose* - Provide inpatient discharge records from non-federal hospitals in individual participating states; since it encompasses all patients, SID provides a unique view of inpatient care in a defined market or state over time.
1. *Overall data type* - Health outcomes  
1. *Dataset type* - Cross-sectional   
1. *Data source* - Claims  
1. *Data level* - Patient level 
1. *Geographic location of the data collection sites* - California, Florida, Iowa, Maryland, Massachusets, New York, and Washington
1. *Sponsor, manager, or home institution* - Agency for Healthcare Research and Quality's (AHRQ)
1. *Date range* - California: 2003 - 2011, Florida: 2004 - 2019, Iowa: 2009 - 2014, Maryland: 2009 - 2017; Massachusets: 2012 - 2014, New York: 2009 - 2014, North Carolina: 2010 - 2015, Washington: 2009 - 2015, and Wisconsin: 2013 - 2015
1. *Geolocation data* -  Hospital's state postal code, patient's state postal code, zip code, state/county FIPS code 
1. *Dates* - Admission and discharge hour, day, month, and year; days to event  
1. *Hospital identifiers* - HCUP-specific hospital identifier (Medicare Provider ID) and AHA hospital identifier (may vary by state and date organizations)<!-- 1. *NPI* -->
1. *Physicians identifiers* - HCUP provides de-identified physician identifiers, which can be used to distinguish between physicians
1. *Longitudinal tracking* - Track patients within and accross hospitals (up to one year), track hospitals  
1. *Financial variables* - Contains charge information and provides supplemental files containing cost-to-charge ratios
1. *Clinical areas of interest* - all <!-- 1. *Number of records* - -->
1. *Variables that are uniquely present in this dataset* - Includes the universe of the inpatient discharge abstracts from participating States that are translated into a standard format to permit multistate comparisons and analyses. Also, include a core set of clinical and nonclinical information on all visits, regardless of the expected payer, including but not limited to Medicare, Medicaid, private insurance, self-pay, or those billed as 'no charge'.
1. *Database caveats and limitations* - Not all data elements are available from every state, and not in all the years. Also, patients cannot be longitudinally followed, except regarding readmission
<!-- 1. *Other* - -->


## Applicable methods 

1. Association methods, such as multivariable analysis ([1](https://pubmed.ncbi.nlm.nih.gov/33914015/), [2](https://pubmed.ncbi.nlm.nih.gov/29465454/), [3](https://pubmed.ncbi.nlm.nih.gov/31160061/)), logistic regression models ([4](https://pubmed.ncbi.nlm.nih.gov/34160587/), [5](https://pubmed.ncbi.nlm.nih.gov/32897358/), [6](https://pubmed.ncbi.nlm.nih.gov/29524973/), [7](https://pubmed.ncbi.nlm.nih.gov/30129773/)), generalized linear mixed-effect models ([8](https://pubmed.ncbi.nlm.nih.gov/34097050/), [9](https://pubmed.ncbi.nlm.nih.gov/29523706/), [10](https://pubmed.ncbi.nlm.nih.gov/28689940/)), Poisson regression ([11](https://pubmed.ncbi.nlm.nih.gov/33416884/))
1. Descriptive statistics ([12](https://pubmed.ncbi.nlm.nih.gov/31634604/), [13](https://pubmed.ncbi.nlm.nih.gov/32891334/))
1. Exploratory anaysis ([14](https://pubmed.ncbi.nlm.nih.gov/34778738/))
1. Interrupted time series ([15](https://pubmed.ncbi.nlm.nih.gov/28480598/)
1. Machine learning ([16](https://pubmed.ncbi.nlm.nih.gov/31312952/), [17](https://pubmed.ncbi.nlm.nih.gov/29801732/))
1. Time to event ([18](https://pubmed.ncbi.nlm.nih.gov/34287624/)
1. Propensity score ([19](https://pubmed.ncbi.nlm.nih.gov/31663972/), [12](https://pubmed.ncbi.nlm.nih.gov/31634604/), [20](https://pubmed.ncbi.nlm.nih.gov/32337565/), [21](https://pubmed.ncbi.nlm.nih.gov/35510019/))


## High impact designs 

- Enrichment of the SID dataset through linkage to other datasets, such as Medicare inpatient claims data ([22](https://pubmed.ncbi.nlm.nih.gov/28480598/)), AHA  ([23](https://pubmed.ncbi.nlm.nih.gov/30670198/), [24](https://pubmed.ncbi.nlm.nih.gov/34287631/), [25](https://pubmed.ncbi.nlm.nih.gov/31755949/)), NY SPARCS ([24](https://pubmed.ncbi.nlm.nih.gov/34287631/)), SEDD ([26](https://pubmed.ncbi.nlm.nih.gov/30646021/), CMS Hospital Compare ([27](https://pubmed.ncbi.nlm.nih.gov/31755949/)

- Evaluate quality and cost of surgery at safety-net hospitals ([28](https://pubmed.ncbi.nlm.nih.gov/28947275/), [20](https://pubmed.ncbi.nlm.nih.gov/28678997/))

- Assess the effects of different geographic measures of socioeconomic status and deprivation on surgical outcomes ([30](https://pubmed.ncbi.nlm.nih.gov/31568164/))

- Develop a systematic approach to detect surgical access disparities ([31](https://pubmed.ncbi.nlm.nih.gov/33326009/))

- Assess between-hospital variation in interventions ([32](https://pubmed.ncbi.nlm.nih.gov/28097649/))

- Develop a scale to predict readmission rates ([33](https://pubmed.ncbi.nlm.nih.gov/29670391/))

- Evaluate racial/ethnic disparities ([34](https://pubmed.ncbi.nlm.nih.gov/30711193/), [35](https://pubmed.ncbi.nlm.nih.gov/33840445/), [36](https://pubmed.ncbi.nlm.nih.gov/34981364/))

- Assess socioeconomic disparities ([37](https://pubmed.ncbi.nlm.nih.gov/30646021/)

- Compare outcomes between states that implemented or not Medicaid expansion ([38](https://pubmed.ncbi.nlm.nih.gov/34342650/))

- Develop a method to delineate hospital service areas (HSAs) and hospital referral regions (HRRs) ([39](https://pubmed.ncbi.nlm.nih.gov/27861822/))

- Compare methods between cohorts over time ([40](https://pubmed.ncbi.nlm.nih.gov/33201109/))

- Investigate clinical features, management strategies, and outcomes ([41](https://pubmed.ncbi.nlm.nih.gov/29274759/))

- Evaluate outcomes related to Medicare's Nonpayment Program  ([42](https://pubmed.ncbi.nlm.nih.gov/30022482/))

- Assess factors associated with the length of readmission following a procedure ([43](https://pubmed.ncbi.nlm.nih.gov/35970614/))

## Data dictionary

To access the HCUP SID data dictionary, click [here](https://github.com/onetomapanalytics/Meta_Data/wiki/HCUP-SID---Data-dictionary)


## Variable categories 

1. Patient demographics [e.g., age, sex, race, ethnicity, language, residence indicator (i.e., homeless), marital status]
2. Hospital discharge records (e.g., primary discharge diagnosis, dates of admission and discharge, LOS, patient discharge status etc)
3. Charges (expected payer, total charges)
4. Injury information (i.e., type and intent)
5. Diagnosis codes
6. Procedure codes


## Linkage to other datasets

- The SID can be linked to hospital-level data from the American Hospital Association's Annual Survey of Hospitals and county-level data from the Bureau of Health Professions' Area Resource File, except in those States that do not allow the release of hospital identifiers.

- SID can also be linked to social determinants of health data using patient ZIP codes (e.g., Distressed Communities Index Data)


<!-- ## Missing data patterns

![Missing data](add) -->