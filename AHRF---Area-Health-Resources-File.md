# AHRF - Area Health Resources File

## General description

1. *Database primary purpose* - Combines information from different sources on health care professions, health facilities, population characteristics, economics, health professions training, hospital utilization, hospital expenditures, and environment at the county, state, and national levels. The AHRF data are designed to be used by planners, policymakers, researchers, and others interested in the nation’s healthcare delivery system and factors that may impact health status and healthcare in the United States.
1. *Overall data type* - Health facilities, hospital expenditures, demographics, SDOH, economics, environment
1. *Dataset type* - Cross-sectional
1. *Data source* - Over 50 data sources, including American medical and hospital associations (e.g., American Hospital Association, American Dental Association, American Osteopathic Association, American Medical Association), census, Center for Medicare and Medicaid Services (e.g., CMS Enroll Dashboard, CMS Marketplace, CMS State County Penetration), the U.S. Dept of Veterans Affairs, Environmental Protection Agency, among others
1. *Data level* - Hospital level
1. *Geographic location of the data collection sites* - United States
1. *Sponsor, manager, or home institution* - [Bureau of Health Workforce](https://bhw.hrsa.gov/), Health Resources and Services Administration 
1. *Date range* - 2018 - 2020 for both county- and national-levels
1. *Geolocation data* -  State, county, FIPS state and county codes, census region and division, federal region 
1. *Dates* - Year of the data <!-- 1. *Hospital identifiers* --> <!-- 1. *Physician identifiers* --> <!-- 1. *Longitudinal tracking* - categories: Track patients within hospitals, Track patients across hospitals, Track providers --> 
1. *Financial variables* - facilities reporting expenses, payment rates, and fee for service
1. *Clinical areas of interest* - all 
1. *Number of records* - Approximately a 5% sample of the U.S. population.
1. *Variables that are uniquely present in this dataset* - This dataset provides current as well as historical data for more than 6,000 variables for each of the nation’s counties, as well as state and national data.
1. *Database caveats and limitations* - Data are provided from different sources using different approaches, and thus it provides slightly different values.  
<!-- 1. *Other* - -->


## Applicable methods 

1. Association analysis, such as Generalized Estimating Equation (GEE) ([1](https://pubmed.ncbi.nlm.nih.gov/33006158), [2](https://pubmed.ncbi.nlm.nih.gov/32684072))), multiple linear regression ([3](https://pubmed.ncbi.nlm.nih.gov/30234634)), multivariable logistic regression models ([4](https://pubmed.ncbi.nlm.nih.gov/34258173), [5](https://pubmed.ncbi.nlm.nih.gov/32918677)), Cox regression ([6](https://pubmed.ncbi.nlm.nih.gov/32021153)), hierarchical linear regression ([7](https://pubmed.ncbi.nlm.nih.gov/33334160)) 
1. Causal analysis, such as difference-in-difference ([8](https://pubmed.ncbi.nlm.nih.gov/32438480/), [9](https://pubmed.ncbi.nlm.nih.gov/32583906))
1. Descriptive analysis ([10](https://pubmed.ncbi.nlm.nih.gov/27957733))
1. Machine learning ([11](https://pubmed.ncbi.nlm.nih.gov/29135773))
1. Propensity scores ([12](https://pubmed.ncbi.nlm.nih.gov/29787404)) 
1. Time-to-event ([13](https://pubmed.ncbi.nlm.nih.gov/34183190))


## High-impact designs 

- Enrichment of the dataset by linking the AHRF with another dataset using FIPS codes, such as the Medicare claims ([1](https://pubmed.ncbi.nlm.nih.gov/33006158), [11](https://pubmed.ncbi.nlm.nih.gov/29135773)), Medicaid Analytic Extract ([8](https://pubmed.ncbi.nlm.nih.gov/32438480/)), VA health facility information from the Department of Veterans Affairs ([10](https://pubmed.ncbi.nlm.nih.gov/27957733)), Health and Retirement Study (HRS) ([14](https://pubmed.ncbi.nlm.nih.gov/30246337/)), US Census Bureau ([15](https://pubmed.ncbi.nlm.nih.gov/26565526)), and a combination of several datasets ([16](https://pubmed.ncbi.nlm.nih.gov/36054521))

## Data dictionary

To access the data dictionaries, click [here](https://github.com/onetomapanalytics/Meta_Data/wiki/AHRF---County-level-data-dictionary) for county level and [here](https://github.com/onetomapanalytics/Meta_Data/wiki/AHRF---State-and-national-level-data-dictionary) for state and national level.


## Variable categories 

1. Demographics (e.g., population estimate, census population, gender, race, ethnicity, age, foreign-born, urban/rural, veterans)
1. Population rates (e.g., rates by age, sex, and race/ethnicity; birth, infant mortality, infant death, AIDS death, infectious diseases, diseases rates, disability)
1. Income variables (e.g., per capita personal income, household, poverty status)
1. Area resources [e.g., low education, low employment, high poverty, population loss, Health Professional Shortage Area (HPSA) codes (e.g., primary care, dentists, mental health)]
1. Area classification (e.g., metropolitan division; rural-urban; economic-, farming-, mining-, manufacturing-dependent)
1. Health professions (physicians, dentists, nurses, psychologists, etc.) characteristics (e.g., sex, age, specialty, professional activity, office/hospital practice, residents, teaching, researchers)
1. Health facilities (e.g., total number, short or long-term, psychiatric, rehabilitation, children)
1. Utilization (e.g., inpatient days per facility type, outpatient visits, emergency department visits, number of surgeries)
1. Environment (e.g., total area, water area, land area, population density, toxic waste sites, air quality measures)


## Linkage to other datasets

- Linkages can be established for any dataset that might have geographic descriptors, such as FIPS codes.

<!-- ## Missing data patterns

![Missing data](add) -->
