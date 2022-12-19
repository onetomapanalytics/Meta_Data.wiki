# NCDB - National Cancer Database Participant User Files (PUF)

## General description

1. *Database primary purpose* - Review and advance the quality of care delivered to cancer patients through analyses of cases reported to the NCDB
1. *Overall data type* - Health outcomes
1. *Dataset type* - Longitudinal  
1. *Data source* - Registry 
1. *Data level* - Patient level 
1. *Geographic location of the data collection sites* - United States
1. *Sponsor, manager, or home institution* - Commission on Cancer of the American College of Surgeons and the American Cancer Society
1. *Date range* - 2004 - 2014
1. *Geolocation data* - Facility location based on the U.S. Census division
1. *Dates* - Year of diagnosis
1. *Hospital identifiers* - Facility de-identified ID <!-- 1. *Physician identifiers* -->  
1. *Longitudinal tracking* - Track patients and facility through the de-identified case and facility PUF ID  <!-- 1. *Financial variables* --> 
1. *Clinical areas of interest* - [Cancer](https://athena.ohdsi.org/search-terms/terms/4194405/graph?fullscreen=false&levels=10&standardsOnly=false&zoomLevel=4) 
1. *Number of records* - Data is collected in more than 1,500 Commission on Cancer-accredited facilities ([1](https://www.facs.org/quality-programs/cancer-programs/national-cancer-database/)), including 31 million records for patients diagnosed between 1985-2015 ([2](https://pubmed.ncbi.nlm.nih.gov/30737668/))
1. *Variables that are uniquely present in this dataset* - Data regarding cases submitted to the Commission on Cancer’s (CoC) NCDB <!-- 1. *Database caveats and limitations* - --> <!-- 1. *Other* - -->


## Applicable methods 

1. Association methods, such as Cox proportional hazards regression models ([3](https://pubmed.ncbi.nlm.nih.gov/32729921), [4](https://pubmed.ncbi.nlm.nih.gov/31030990), [5](https://pubmed.ncbi.nlm.nih.gov/31050906)), logistic regression ([6](https://pubmed.ncbi.nlm.nih.gov/28449113), [7](https://pubmed.ncbi.nlm.nih.gov/36040026), [8](https://pubmed.ncbi.nlm.nih.gov/34415314)), multivariate analysis ([9](https://pubmed.ncbi.nlm.nih.gov/31964523))
1. Inferential tests ([10](https://pubmed.ncbi.nlm.nih.gov/35797545))
1. Time to event ([11](https://pubmed.ncbi.nlm.nih.gov/26659430/), [12](https://pubmed.ncbi.nlm.nih.gov/31850985))
1. Difference-in-difference ([13](https://pubmed.ncbi.nlm.nih.gov/36163038), [14](https://pubmed.ncbi.nlm.nih.gov/30898535))
1. Propensity scores ([15](https://pubmed.ncbi.nlm.nih.gov/30817352), [16](https://pubmed.ncbi.nlm.nih.gov/34475320))


## High-impact designs 

- Describe the use of the NCDB to study cancer care ([17](https://pubmed.ncbi.nlm.nih.gov/28241198/))

- Compare the number of incident cancer cases in the NCDB with other datasets, such as the United States Cancer Statistics data ([2](https://pubmed.ncbi.nlm.nih.gov/30737668/)), SEER-Medicare ([11](https://pubmed.ncbi.nlm.nih.gov/26659430/), [18](https://pubmed.ncbi.nlm.nih.gov/30825411)), and the Duke University registry ([19](https://pubmed.ncbi.nlm.nih.gov/34091506))

- Evaluate time to surgery and outcomes ([11](https://pubmed.ncbi.nlm.nih.gov/26659430/), [12](https://pubmed.ncbi.nlm.nih.gov/31850985))

- Propose a revised pathologic staging classification and examine its prognostic value ([10](https://pubmed.ncbi.nlm.nih.gov/35797545))

- Compare results from observational cancer registry data with those of randomized clinical trials ([3](https://pubmed.ncbi.nlm.nih.gov/32729921))

- Evaluate overall survival outcomes following a surgical treatment ([20](https://pubmed.ncbi.nlm.nih.gov/32883493), [21](https://pubmed.ncbi.nlm.nih.gov/25429594)) 

- Compare differences in surgery pre- and post-Medicaid expansion ([13](https://pubmed.ncbi.nlm.nih.gov/36163038))

- Describe patterns of metastasis and treatment ([22](https://pubmed.ncbi.nlm.nih.gov/35144812))

- Determine the effect of hospital affiliation and volume on mortality ([23](https://pubmed.ncbi.nlm.nih.gov/27893532), [24](https://pubmed.ncbi.nlm.nih.gov/33787836))

- Identify the incidence, risk factors, and impact on survival associated with refusal of treatment ([25](https://pubmed.ncbi.nlm.nih.gov/32680623))

- Evaluate disparities on surgical treatment based on sociodemographic factor ([26](https://pubmed.ncbi.nlm.nih.gov/32107013), [27](https://pubmed.ncbi.nlm.nih.gov/32723488), [28](https://pubmed.ncbi.nlm.nih.gov/32758359)), geographic region ([29](https://pubmed.ncbi.nlm.nih.gov/28736057)), between Veteran and non-Veteran patients ([30](https://pubmed.ncbi.nlm.nih.gov/34550662)), race ([31](https://pubmed.ncbi.nlm.nih.gov/30583797))

- Compare distinct approaches in relation to outcomes and survival rates ([32](https://pubmed.ncbi.nlm.nih.gov/36058752), [33](https://pubmed.ncbi.nlm.nih.gov/31753317))

- Determine temporal trends in chemotherapy use ([34](https://pubmed.ncbi.nlm.nih.gov/29494739))

- Examine the impact of radiation, chemotherapy, and immunotherapy on outcomes and survival ([19](https://pubmed.ncbi.nlm.nih.gov/34091506), [35](https://pubmed.ncbi.nlm.nih.gov/34801225), [36](https://pubmed.ncbi.nlm.nih.gov/33168156))

- Quantify internally inconsistent and anomalous radiation therapy data and determine their association with overall survival [5](https://pubmed.ncbi.nlm.nih.gov/31050906)

- Determine whether circulating tumor cells status is predictive of radiotherapeutic benefit in early-stage cancer ([37](https://pubmed.ncbi.nlm.nih.gov/29800954))

- Assess the role of facility type on survival ([38](https://pubmed.ncbi.nlm.nih.gov/33131577))


## Data dictionary

To access the NCDB PUF data dictionary, click [here](https://github.com/onetomapanalytics/Meta_Data/wiki/NCDB---Data-dictionary)


## Variable categories 

1. Facility (e.g., type and location)
1. Patient demographics (e.g., age, sex, race, primary payor, income, education, Charlson score)
1. Cancer identification (e.g., primary site, laterality, histology, behavior, grade, size)
1. Stage of disease (e.g., diagnostic and staging procedure, pathologic stage group, site-specific factor)
1. Treatment (e.g., surgical procedure, approach, radiation, chemotherapy, palliative care)
1. Outcomes (e.g., discharge, readmission, mortality, vital status)


<!-- ## Linkage to other datasets -->


<!-- ## Missing data patterns

![Missing data](add) -->
