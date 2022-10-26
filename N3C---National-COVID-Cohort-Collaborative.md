# N3C - National COVID Cohort Collaborative

## General description

1. *Database primary purpose* - Provide a large, centralized data resource to allow research teams to study COVID-19 and identify potential treatments as the pandemic evolves.  
1. *Overall data type* - Health outcomes 
1. *Dataset type* - Longitudinal    
1. *Data source* - Electronic Health Records (EHR) 
1. *Data level* - Patient level  
1. *Geographic location of the data collection sites* - United States (more than [75 institutions](https://ncats.nih.gov/n3c/resources/data-contribution/data-transfer-agreement-signatories) around the country)
1. *Sponsor, manager, or home institution* - National Center for Advancing Translational Sciences (NCATS), National Institutes of Health (NIH)
1. *Date range* - Jan 1, 2018 to most recent data partner extraction date
1. *Geolocation data* - Zip codes for patients available under the limited dataset
1. *Dates* - Available under the limited dataset 
1. *Hospital identifiers* - Synthetic data partner ID 
1. *Physician identifiers* - Synthetic provider ID
1. *Longitudinal tracking* - Track patients within and across participating hospitals on the inpatient, outpatient, ED, and office levels. Track providers across 45 hospitals that currently provide the provider ID and hospitals using the occurrences (e.g., visit, procedure) and the above-mentioned IDs  <!-- 1. *Financial variables* - --> 
1. *Clinical areas of interest* - all 
1. *Number of records* -  N3C contains information on approximately 15.5 million anonymized persons as of [Sep 8th, 2022](https://covid.cd2h.org/dashboard/exploration;jsessionid=81E2AEC899472FB15B7BF50F232E28EF#publications). The Enclave has 18.1 billion total rows (Sep 2022) containing more than 6 million COVID+ cases, 1.6 billion clinical observations, 8.5 billion lab results, 2.8 billion medication records, 849.4 million procedures, and 916.0 million visits 
1. *Variables that are uniquely present in this dataset* - COVID variables, inpatient medications, drugs in general, labs, zip codes and dates for patients in the limited dataset, and connection among inpatient, outpatient, ED, and office data 
1. *Database caveats and limitations* - (1) Hospitals cannot be identified, as defined by the Data Use Agreement (DUA); (2) it is restricted to patients who have undergone a COVID test; (3) all instances of a condition or procedure might be mapped to different OMOP-CDM concepts; and (4) lab results values are not necessarily consistent across hospitals.
1. *Other* - There are three levels of data available for analysis, each one with specific eligible user and access requirements: limited (patient data retain PHI such as dates and zip codes), de-identified (PHI are changed to protect patients' privacy), and synthetic (data derived from the limited dataset that statistically resemble patient information but are not real patient data) datasets. 


## Applicable methods 

1. Association, such as logistic regression models ([1](https://pubmed.ncbi.nlm.nih.gov/34655550), [2](https://pubmed.ncbi.nlm.nih.gov/33469592))
1. Machine learning ([3](https://pubmed.ncbi.nlm.nih.gov/34255046/), [2](https://pubmed.ncbi.nlm.nih.gov/33469592), [4](https://pubmed.ncbi.nlm.nih.gov/35589549))
1. Propensity score ([5](https://pubmed.ncbi.nlm.nih.gov/35992304), [6](https://pubmed.ncbi.nlm.nih.gov/36098660))
1. Sensitivity analysis ([7](https://pubmed.ncbi.nlm.nih.gov/34806036), [8](https://pubmed.ncbi.nlm.nih.gov/36032983))

## High-impact designs 

- Evaluate COVID-19 severity and risk factors ([3](https://pubmed.ncbi.nlm.nih.gov/34255046/), [9](https://pubmed.ncbi.nlm.nih.gov/34962505/))

- Examine the characteristics associated with COVID among children ([10](https://pubmed.ncbi.nlm.nih.gov/35133437/))

- Characterize the use of different drugs ([11](https://pubmed.ncbi.nlm.nih.gov/34399060/), [12](https://pubmed.ncbi.nlm.nih.gov/35323950/))

- Evaluate the association between post-recovery COVID-19 and incident heart failure ([13](https://pubmed.ncbi.nlm.nih.gov/35840623/))

## Data dictionary

To access the N3C data dictionary, click [here](https://github.com/onetomapanalytics/Meta_Data/wiki/N3C---Data-dictionary)


## Variable categories 

1. Patient demographics (e.g., year of birth, sex, race, ethnicity, location)
1. Biological samples (e.g., specimen type, date of obtention)
1. Death (e.g., date, type, cause)
1. Visit [e.g., occurrence, concept (i.e., inpatient, outpatient, ED, long-term care), start and end dates/time, type]
1. Procedure (e.g., concept, type, quantity, date, both for diagnostic and/or therapeutic purposes)
1. Drug exposure (e.g., concept, type, exposure dates, quantity, dose, reason it was stopped)
1. Device exposure (e.g., concept, exposure dates, quantity)
1. Condition occurrence (e.g., concept, type, occurrence dates)
1. Measurements (e.g.,  laboratory results, vital signs, quantitative findings from pathology reports)
1. Observation (i.e., capture of data not represented by other domains, including unstructured measurements, medical history, and family history)
1. COVID-19 test 


## Linkage to other datasets

- Linkages can be established for any dataset that might have environmental or Social Determinants of Health (SDoH) information.


<!-- ## Missing data patterns

![Missing data](add) -->
