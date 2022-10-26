# STAR - Standard Transplant Analysis and Research Files

## General description

1. *Database primary purpose* - Provide data regarding patient waiting list, organ donation and matching, as well as transplantation occurring on the OPTN. OPTN is the nation's organ transplant network, STAR allowing requesters to perform their own analysis, or to go through static reports.
1. *Overall data type* - Health outcomes 
1. *Dataset type* - Longitudinal    
1. *Data source* - Registry 
1. *Data level* - Patient level 
1. *Geographic location of the data collection sites* - United States
1. *Sponsor, manager, or home institution* - Organ Procurement and Transplantation Network (OPTN), a unique public-private partnership administered by the United Network for Organ Sharing (UNOS)  
1. *Date range* - 1987 - 2014
1. *Geolocation data* -  Country and state of candidate/recipient residence and donor home state 
1. *Dates* -  MMDDYY date for qualifying criteria first entered, admission and discharge from TX center, placed and removed from waiting list, graft failure, transplant, and death (from social security death file) <!-- 1. *Hospital identifiers* - --> <!-- 1. *Physician identifiers* - --> 
1. *Longitudinal tracking* - STAR files do not include any patient or transplant hospital identifiers. However, there is a synthetic patient identification number, unique to each patient that allows researchers to track patients through multiple waiting lists and transplant events. Additionally, there are synthetic transplant and donor hospital/OPO identifiers for tracking purposes. <!-- 1. *Financial variables* --> 
1. *Clinical areas of interest* - [Transplant](https://athena.ohdsi.org/search-terms/terms/4300185/graph?levels=10&standardsOnly=false&zoomLevel=4); [kidney transplant](https://athena.ohdsi.org/search-terms/terms/4322471/graph?levels=10&standardsOnly=false&zoomLevel=4); [pancreas transplant](https://athena.ohdsi.org/search-terms/terms/4266668/graph?fullscreen=false&levels=10&standardsOnly=false&zoomLevel=4); [liver transplant](https://athena.ohdsi.org/search-terms/terms/4076862/graph?fullscreen=false&levels=10&standardsOnly=false&zoomLevel=4); [lung transplant](https://athena.ohdsi.org/search-terms/terms/4337138/graph?levels=10&standardsOnly=false&zoomLevel=4); [heart transplant](https://athena.ohdsi.org/search-terms/terms/4137127/graph?levels=10&standardsOnly=false&zoomLevel=4); [stomach transplant](https://athena.ohdsi.org/search-terms/terms/44810212/graph?levels=10&standardsOnly=false&zoomLevel=4); [intestine transplant](https://athena.ohdsi.org/search-terms/terms/40480467/graph?levels=10&standardsOnly=false&zoomLevel=4)   <!-- 1. *Number of records* - --> 
1. *Variables that are uniquely present in this dataset* - STAR files contain information on transplant recipients, deceased and living donors, and waiting list candidates in the U.S. reported to the OPTN since October 1, 1987. There is one record per transplant, and each record includes the most recent follow-up information.
1. *Database caveats and limitations* - Linkages are not allowed under the Data Use Agreement (DUA).
1. *Other* - Researchers can also request (1) custom STAR files, including specific variables or records; (2) Patient-Identified Dataset (PII), which includes patient identifiers or possibly identifiable information that may be linked to other data sources; and (3) aggregated data, a non-patient level data that summarize statistics, counts, routine and complex tabulations 

## Applicable methods 

1. Association, such as Cox-regression analyses ([1](https://pubmed.ncbi.nlm.nih.gov/34585128)), ANOVA ([2](https://pubmed.ncbi.nlm.nih.gov/35532183)), multivariable linear regression ([3](https://pubmed.ncbi.nlm.nih.gov/35848134)), chi-square ([2](https://pubmed.ncbi.nlm.nih.gov/35532183), [3](https://pubmed.ncbi.nlm.nih.gov/35848134)), multilevel logistic regression model ([4](https://pubmed.ncbi.nlm.nih.gov/35940315)), Fine-Gray competing risk regression ([5](https://pubmed.ncbi.nlm.nih.gov/34604726/), [6](https://pubmed.ncbi.nlm.nih.gov/35061633)), Cox proportional hazards model ([7](https://pubmed.ncbi.nlm.nih.gov/34407278), [8](https://pubmed.ncbi.nlm.nih.gov/35047662)), multilevel models ([9](https://pubmed.ncbi.nlm.nih.gov/35247344))
1. Machine learning ([10](https://pubmed.ncbi.nlm.nih.gov/30411495))
1. Propensity scores ([11](https://pubmed.ncbi.nlm.nih.gov/30444994))


## High-impact designs 

- Assess the impact of an intervention ([12](https://pubmed.ncbi.nlm.nih.gov/36094471/))

- Determine the age risk for graft loss ([13](https://pubmed.ncbi.nlm.nih.gov/23896628/))

## Data dictionary

To access STAR data dictionary, click [here](https://github.com/onetomapanalytics/Meta_Data/wiki/STAR---Data-dictionary)


## Variable categories 

1. Patient and donor demographics (e.g., age, race, ethnicity, sex, educational level, state of residence, citizenship)
1. Patient information (e.g., antigen, blood type, acute rejection episodes, BMI, test results, complications)
1. Donor information (e.g., living or deceased, blood type, test results, drug history, health history, follow-up visits)
1. Transplant information (e.g., organ, if simultaneous organs, procedure type)
1. Follow-ups (e.g., visits, death, graft failures)
1. Death (e.g., recipient and donor cause of death, data files also provide the results of linkage between the OPTN database and additional external sources of deaths)


<!-- ## Linkage to other datasets -->

<!-- Linkages can be established for any dataset that might have [specify characteristic].-->
<!-- Linkages can be established with [specify databases for which the linkage is already known] [link].-->


<!-- ## Missing data patterns

![Missing data](add) -->
