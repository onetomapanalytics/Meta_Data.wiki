# KHN - Kaiser Health News Data

## General description

1. *Database primary purpose* - To report on how the health care system (i.e., hospitals, doctors, nurses, insurers, governments, consumers) works.
1. *Overall data type* - Health facilities 
1. *Dataset type* - Longitudinal  
1. *Data source* - Claims 
1. *Data level* - Hospital level 
1. *Geographic location of the data collection sites* - United States
1. *Sponsor, manager, or home institution* - [Kaiser Family Foundation](https://www.kff.org/about-us/) 
1. *Date range* - 2015 - 2023
1. *Geolocation data* -  City, state, county, ZIP code
1. *Dates* - Year
1. *Hospital identifiers* - Provider ID, name <!-- 1. *Physician identifiers* -->
1. *Longitudinal tracking* - Track hospitals using provider ID or name <!-- 1. *Financial variables* -->
1. *Clinical areas of interest* - all  <!-- 1. *Number of records* -->
1. *Variables that are uniquely present in this dataset* - Readmissions penalties (i.e., penalties for hospitals that readmit too many people within 30 days) and Hospital-acquired conditions (HAC) (i.e., penalties for hospitals with excess numbers of patient injuries) <!-- 1. *Database caveats and limitations*--> <!-- 1. *Other* - -->


## Applicable methods 

1. Association models, such as logistic regression ([1](https://pubmed.ncbi.nlm.nih.gov/33989249/)), and Generalized Linear Models ([2](https://pubmed.ncbi.nlm.nih.gov/34624059/))
1. Propensity scores ([3](https://pubmed.ncbi.nlm.nih.gov/34402056), [4](https://pubmed.ncbi.nlm.nih.gov/35510019/))
1. Exploratory analysis ([5](https://pubmed.ncbi.nlm.nih.gov/32928571/))

<!-- ## High-impact designs -->


## Data dictionary

To access the KHN data dictionary, click [here](https://github.com/onetomapanalytics/Meta_Data/wiki/KHN---Data-dictionary)


## Variable categories 

1. Hospital information (i.e., ID, name, geolocation)
2. Readmissions and HAC penalties


## Linkage to other datasets

- Linkages can be established for any dataset that might have Hospital identifiers (name or provider ID) or geolocation variables (city, county, ZIP code)
<!-- Linkages can be established with [specify databases for which the linkage is already known] [link].-->

