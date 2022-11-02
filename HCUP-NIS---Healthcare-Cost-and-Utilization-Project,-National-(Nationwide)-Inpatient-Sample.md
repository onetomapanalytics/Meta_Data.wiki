# HCUP NIS - Healthcare Cost and Utilization Project, National (Nationwide) Inpatient Sample

## General description

1. *Database primary purpose* -  Guide researchers and policymakers on making national estimates of health care utilization, cost, quality, and outcomes. The NIS contains information on all hospital stays, regardless of expected payer for the hospital stay. 
1. *Overall data type* - Health outcomes 
1. *Dataset type* - Cross-sectional   
1. *Data source* - Claims 
1. *Data level* - Patient level, but includes a Hospital-level file
1. *Geographic location of the data collection sites* - United States
1. *Sponsor, manager, or home institution* - Agency for Healthcare Research and Quality's (AHRQ)
1. *Date range* - <!-- @todo later add 2011 - 2014 --> 2017 - 2019 
1. *Geolocation data* - hospital region, hospital, and patient urban-rural code
1. *Dates* -  Year; admission weekday and month; discharge quarter
1. *Hospital identifiers* - NIS hospital number; 2011: AHA hospital identifier <!-- 1. *Physicians identifiers* --> <!-- 1. *Longitudinal tracking* - --> <!-- categories: Track patients within hospitals, Track patients across hospitals, Track providers --> 
1. *Financial variables* - Contains charge information and provides supplemental files containing cost-to-charge ratios
1. *Clinical areas of interest* - all <!-- 1. *Number of records* - -->
1. *Variables that are uniquely present in this dataset* - NIS is the largest publicly available all-payer inpatient healthcare database designed to produce U.S. regional and national estimates of inpatient utilization, access, cost, quality, and outcomes. Its adjusted estimates cover more than 97 percent of the U.S. population. 
1. *Database caveats and limitations* - Not all data elements are available for every State, and not for every year. Also, not all data elements are uniformly coded across states.
1. *Other* - The NIS is sampled from the State Inpatient Databases (SID), including all inpatient data that are currently contributed to HCUP.


## Applicable methods 

1. Association methods, such as multivariable logistic regression ([1](https://pubmed.ncbi.nlm.nih.gov/32189129), [2](https://pubmed.ncbi.nlm.nih.gov/33104825)), hierarchical regression ([3](https://pubmed.ncbi.nlm.nih.gov/26722851), [4](https://pubmed.ncbi.nlm.nih.gov/23197135)), linear regression models ([5](https://pubmed.ncbi.nlm.nih.gov/33773308), [6](https://pubmed.ncbi.nlm.nih.gov/32775119))
1. Clustering ([7](https://pubmed.ncbi.nlm.nih.gov/27127895))
1. Exploratory analysis ([8](https://pubmed.ncbi.nlm.nih.gov/33422347), [9](https://pubmed.ncbi.nlm.nih.gov/30067115), [10](https://pubmed.ncbi.nlm.nih.gov/31174847))
1. Inferential test ([11](https://pubmed.ncbi.nlm.nih.gov/34386298))
1. Interrupted time series ([12](https://pubmed.ncbi.nlm.nih.gov/12785559/))
1. Machine learning techniques ([13](https://pubmed.ncbi.nlm.nih.gov/27127895), [14](https://pubmed.ncbi.nlm.nih.gov/32325370), [15](https://pubmed.ncbi.nlm.nih.gov/28966826))
1. Propensity score ([](https://pubmed.ncbi.nlm.nih.gov/29606044), [16](https://pubmed.ncbi.nlm.nih.gov/35360471), [17](https://pubmed.ncbi.nlm.nih.gov/34511813))
1. Sensitivity analysis ([18](https://pubmed.ncbi.nlm.nih.gov/27107626))
1. Time series ([19](https://pubmed.ncbi.nlm.nih.gov/30228025))


## High-impact designs 


- Compare NIS and State Inpatient Databases (SID) data to conduct state health policy research ([20](https://pubmed.ncbi.nlm.nih.gov/31415345/))

- Evaluate patient demographics and clinical characteristics of specific diagnosis-related hospitalizations ([21](https://pubmed.ncbi.nlm.nih.gov/30920595/), [22](https://pubmed.ncbi.nlm.nih.gov/18047541/))

- Compare childbirth costs for adolescents and adults ([23](https://pubmed.ncbi.nlm.nih.gov/29146155/))

- Describe published summary data on selected safety measures ([24](https://pubmed.ncbi.nlm.nih.gov/21456114/))

- Assess whether/how outcomes changed after new policy implementation ([12](https://pubmed.ncbi.nlm.nih.gov/12785559/), [25](https://pubmed.ncbi.nlm.nih.gov/12132597/))

- Racial disparities and surgical outcomes ([26](https://pubmed.ncbi.nlm.nih.gov/25812844/))

- Examine if elective surgery on diagnosis would prevent the development of complications and avoid the risk of emergency surgery ([27](https://pubmed.ncbi.nlm.nih.gov/12368678/))

- Assess the economic impact of obesity on hospital costs associated with surgical procedures ([28](https://pubmed.ncbi.nlm.nih.gov/23979269/))


## Data dictionary

To access the data dictionary, click [here](https://github.com/onetomapanalytics/Meta_Data/wiki/HCUP-NIS---Data-dictionary).


## Variable categories 

1. Patient demographics (e.g., age, sex, race, ethnicity, median household income)
1. Hospital discharge records (e.g., diagnosis-related group (DRG) in use on discharge date, number of diagnoses on discharge, LOS)
1. Charges (e.g., expected payer, total charges)
1. Diagnosis codes (including injury type)
1. Procedure codes
1. Hospital characteristics (e.g., control/ownership, bed size, STRATA, number of hospital discharges, and hospital markets file defined by geopolitical boundaries, fixed radius, variable radius, and patient flow)
1. Disposition at discharge (e.g., discharge to home, transferred to [type of facility], left against medical advice)
1. Died during hospitalization
1. Severity and comorbidity measures


<!-- ## Linkage to other datasets -->

<!-- Linkages can be established for any dataset that might have [specify characteristic].-->
<!-- Linkages can be established with AHA annual survey for 2011 -->


<!-- ## Missing data patterns

![Missing data](add) -->