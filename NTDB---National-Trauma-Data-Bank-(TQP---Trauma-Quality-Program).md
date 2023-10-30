# NTDB - National Trauma Data Bank (TQP - Trauma Quality Program)

## General description

 1. *Database primary purpose* - To be a repository of trauma-related data voluntarily reported by participating trauma centers. 
1. *Overall data type* - Health outcomes 
1. *Dataset type* - Cross-sectional   
1. *Data source* - Registry 
1. *Data level* - Patient level 
1. *Geographic location of the data collection sites* - United States
1. *Sponsor, manager, or home institution* - American College of Surgeons
1. *Date range* - 2011 - 2019
1. *Geolocation data* -  Geographic region for the hospital (midwest, northeast, south, west)
1. *Dates* - Year <!-- 1. *Hospital identifiers* - Facility Key (unique identifier for each facility) --> <!-- 1. *NPI* --> <!-- 1. *Longitudinal tracking* - categories: Track patients within hospitals, Track patients across hospitals, Track providers --> 
1. *Financial variables* - Patient’s primary method of payment
1. *Clinical areas of interest* - [Trauma](https://athena.ohdsi.org/search-terms/terms/440921/graph?fullscreen=false&levels=10&standardsOnly=false&zoomLevel=4). Specifically, ICD-9-CM discharge diagnosis 800.00–959.9. <!-- 1. *Number of records* - -->
1. *Variables that are uniquely present in this dataset* - NTDB is one of the primary datasets in the United States pertaining exclusively to Trauma.
1. *Database caveats and limitations* - (1) The data quality of NTDB is dependent on how well the National Trauma Data Standard (NTDS) is implemented by the individual hospital. (2) NTDB is not a population-based dataset, so it is subject to the limitations of all “convenience samples.” (3) Since hospitals may have differing criteria for inclusions, NTDB is subject of selection bias (i.e., an apparent difference between two groups that is actually caused by different inclusion criteria) and information bias (i.e., an apparent difference between two groups that is actually caused by a difference in the data available to compare them). (4) The proportion of missing data varies across data elements. (5) NTDB is not nationally representative since its data are voluntarily submitted. However, all level I/II trauma centers now provide data to the NTDB, so the data can be considered nationally representative of those facilities. (6) The NTDB is an incident-based record; each incident is recorded independently of repeated injuries. (7) NTDB does not include data on costs, laboratory values, and long-term outcomes, including readmissions and functional outcomes. 
<!-- 1. *Other* - -->


## Applicable methods 

1. Association analysis such as multivariable logistic regression ([1](https://pubmed.ncbi.nlm.nih.gov/32653089/), [2](https://pubmed.ncbi.nlm.nih.gov/30241769/), [3](https://pubmed.ncbi.nlm.nih.gov/32061398/)), linear regression ([4](https://pubmed.ncbi.nlm.nih.gov/34315104/))
1. Cochran-Armitage trend analysis ([5](https://pubmed.ncbi.nlm.nih.gov/31607386/))
1. Machine learning ([6](https://pubmed.ncbi.nlm.nih.gov/34957169/), [7](https://pubmed.ncbi.nlm.nih.gov/33201935/))
1. Propensity score ([8](https://pubmed.ncbi.nlm.nih.gov/31623903/), [9](https://pubmed.ncbi.nlm.nih.gov/30539155/))
1. Univariate analysis ([2](https://pubmed.ncbi.nlm.nih.gov/30241769/))


## High-impact designs 

- Evaluate blunt mechanism of injury ([10](https://pubmed.ncbi.nlm.nih.gov/30060913/))

- Investigate predictors of mortality ([1](https://pubmed.ncbi.nlm.nih.gov/32653089/))

- Assess undertriage (UT) rate and characteristics of UT patients ([2](https://pubmed.ncbi.nlm.nih.gov/30241769/))

- Determine incidence, risk factors, and outcomes ([11](https://pubmed.ncbi.nlm.nih.gov/30665737/))

- Association of trauma center volume and outcomes in emergency surgery ([3](https://pubmed.ncbi.nlm.nih.gov/32061398/))

- Recent trends in the management of injuries ([5](https://pubmed.ncbi.nlm.nih.gov/31607386/))

- Assess facility disparities ([12](https://pubmed.ncbi.nlm.nih.gov/29395020/))

- Practical guide to surgical datasets ([13](https://pubmed.ncbi.nlm.nih.gov/29617536/))


## Data dictionary

To access the data dictionary, click [here](https://github.com/onetomapanalytics/Meta_Data/wiki/NTDB----Data-dictionary)


## Variable categories 

1. Patient demographics (e.g., age, sex, race, ethnicity)
1. Pre-hospital information (e.g., EMS response, EMS vital sign)
1. Emergency department (e.g., ED vital sign, elapsed time in ED, death) 
1. Hospital procedure information (e.g., procedure codes, time to procedure)
1. Diagnosis (see "injury" below, includes complications during patient treatment)
1. Injury severity information  (e.g., Injury Severity Score, diagnosis code, nature of injury, external cause, body region,  protective devices)
1. Hospital discharge records (e.g., year, total length of stay, ICU days, ventilator days)
1. Financial information (primary payment method)
1. Pre-existing conditions (e.g., comorbidities)
1. Facility data (e.g., tax status, teaching hospital, ACS verification, number/type of beds, number of surgeons)


## Linkage to other datasets

- Linkages of NTBD data to any other data are not allowed.


<!-- ## Missing data patterns

![Missing data](add) -->
