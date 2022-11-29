# SEER - Surveillance, Epidemiology, and End Results program

## General description

1. *Database primary purpose* - Source for cancer statistics, including incidence, prevalence, and survival data for cancer patients collected and reported over time.
1. *Overall data type* - Health outcomes 
1. *Dataset type* - Cross-sectional (mean values for patient block) 
1. *Data source* - Registry
1. *Data level* - Patient level (mean values for patient block)
1. *Geographic location of the data collection sites* - United States
1. *Sponsor, manager, or home institution* - National Cancer Institute (NCI), Division of Cancer Control and Population Sciences (DCCPS), Surveillance Research Program (SRP) 
1. *Date range* - 1975 - 2016 
1. *Geolocation data* -  County and state 
1. *Dates* - Year and month of diagnosis, year of birth <!-- 1. *Hospital identifiers* - --> <!-- 1. *Physician identifiers* -->  
1. *Longitudinal tracking* - Track patients within hospitals and across hospitals (the patient ID in conjunction with the SEER registry uniquely identifies a patient) 
1. *Clinical areas of interest* - [Cancer](https://athena.ohdsi.org/search-terms/terms/4194405/graph?fullscreen=false&levels=10&standardsOnly=false&zoomLevel=4)  <!-- 1. *Number of records* - --> 
1. *Variables that are uniquely present in this dataset* - SEER is an authoritative source for cancer statistics in the U.S. 
<!-- 1. *Database caveats and limitations* - --><!-- List overall limitations (e.g., unavailable or limited information, limited linkage, range of data) and any caveats or particularities of this database that should require further attention from the researchers. E.g., when using the N3C database, the researcher should be aware that the processing power inside the N3C enclave is not great, therefore, the choice of concepts (more specific or broader) must be made with greater caution. When using CMS claims data, researchers must consider the influence of CMS policy on data collection and coding. -->
<!-- 1. *Other* - -->


## Applicable methods 

1. Association, such as logistic regression ([1](https://pubmed.ncbi.nlm.nih.gov/32267515), [2](https://pubmed.ncbi.nlm.nih.gov/33141623)), generalized linear models ([3](https://pubmed.ncbi.nlm.nih.gov/32069191)), hierarchical linear models ([4](https://pubmed.ncbi.nlm.nih.gov/33749769))
1. Cost-Effectiveness Analysis ([5](https://pubmed.ncbi.nlm.nih.gov/31683314), [6](https://pubmed.ncbi.nlm.nih.gov/30188400))
1. Machine learning ([7](https://pubmed.ncbi.nlm.nih.gov/32492161), [8](https://pubmed.ncbi.nlm.nih.gov/31070985))
1. Sensitivity analysis ([9](https://pubmed.ncbi.nlm.nih.gov/34468697))
1. Time-series ([10](https://pubmed.ncbi.nlm.nih.gov/30379613))
1. Univariate analysis ([11](https://pubmed.ncbi.nlm.nih.gov/34916834), [12](https://pubmed.ncbi.nlm.nih.gov/34511991))


## High-impact designs 

- Overall cancer statistics, such as general ([13](https://pubmed.ncbi.nlm.nih.gov/35020204), [14](https://pubmed.ncbi.nlm.nih.gov/33433946)), by type ([15](https://pubmed.ncbi.nlm.nih.gov/32133645), [16](https://pubmed.ncbi.nlm.nih.gov/31577379), [17](https://pubmed.ncbi.nlm.nih.gov/34427324)), by treatment and survivorship ([18](https://pubmed.ncbi.nlm.nih.gov/31184787)), by demographics ([19](https://pubmed.ncbi.nlm.nih.gov/30762872))

- Evaluate the effect of advanced treatments on population mortality ([20](https://pubmed.ncbi.nlm.nih.gov/32786189))

- Trends in the incidence, prevalence, and survival outcomes in cancer patients ([21](https://pubmed.ncbi.nlm.nih.gov/28448665)) 

- Methods for predicting survival and individual treatment recommendations ([22](https://pubmed.ncbi.nlm.nih.gov/32492161))

- Characterize specific-disease mortality risk for multiple cancer sites ([23](https://pubmed.ncbi.nlm.nih.gov/31761945))

- Evaluate treatment and survival outcomes disparities related to race ([24](https://pubmed.ncbi.nlm.nih.gov/31120534), [25](https://pubmed.ncbi.nlm.nih.gov/33234793), [26](https://pubmed.ncbi.nlm.nih.gov/32232449)), ethnicity ([27](https://pubmed.ncbi.nlm.nih.gov/29951996), [28](https://pubmed.ncbi.nlm.nih.gov/29149259)), gender ([29](https://pubmed.ncbi.nlm.nih.gov/34459841)), geographic location ([30](https://pubmed.ncbi.nlm.nih.gov/33885716), [31](https://pubmed.ncbi.nlm.nih.gov/31617863)), socioeconomic status ([32](https://pubmed.ncbi.nlm.nih.gov/32614376), [33](https://pubmed.ncbi.nlm.nih.gov/34550749)), education ([31](https://pubmed.ncbi.nlm.nih.gov/31617863))

- Cancer pain management ([34](https://pubmed.ncbi.nlm.nih.gov/33734288))

- Evaluate risk factors ([35](https://pubmed.ncbi.nlm.nih.gov/29160902))

- Enriching SEER by linking it to another dataset, such as the U.S. Census Bureau ([36](https://pubmed.ncbi.nlm.nih.gov/33825840)), National Lung Screening Trial (NLST) ([5](https://pubmed.ncbi.nlm.nih.gov/31683314)), CMS ([5](https://pubmed.ncbi.nlm.nih.gov/31683314)), Medicare ([37](https://pubmed.ncbi.nlm.nih.gov/34242060), [38](https://pubmed.ncbi.nlm.nih.gov/33905136)), Medicare Health Outcomes Survey (MHOS) ([39](https://pubmed.ncbi.nlm.nih.gov/30547157)), Medicare Consumer Assessment of Healthcare Providers and Systems (CAHPS) ([40](https://pubmed.ncbi.nlm.nih.gov/33566681))


## Data dictionary

To access the SEER STAR data dictionary, click [here](https://github.com/onetomapanalytics/Meta_Data/wiki/SEER-STAT-data-dictionary)


## Variable categories 

1. Patient demographics (e.g., age, sex, race, ethnicity, year of diagnosis, marital status, and geographic areas)
2. Tumor characteristics (e.g., histologic type, size, behavior, grade, marker)
3. Treatment (e.g., surgery)
4. Follow-up
5. Cancer type records and specific variables 
6. Death (i.e., cause-specific or other cause)
7. Survival months


## Linkage to other datasets

- Linkages can be established with other U.S. datasets through SEER Stat software as follows:
  - [U.S. mortality](https://seer.cancer.gov/mortality/) (1969 - 2020): mortality data collected and maintained by the National Center for Health Statistics (NCHS) 
  - [U.S. county population](https://seer.cancer.gov/popdata/) (1969 - 2020): interagency data, including U.S. Census Bureau's Population Estimates Program, NCHS, and NCI, for county population estimates by age, sex, race, and Hispanic origin  
  - [U.S. census tract population](https://seer.cancer.gov/censustract-pops/) (2006 - 2019): produced by Woods & Poole Economics, Inc. (W&P) with support from NCI, includes data for annual residential population estimates by age group, race/ethnicity, and gender
  - [Standard populations (millions) for age-adjusted data](https://seer.cancer.gov/stdpopulations/): age distributions used as weights to create age-adjusted statistics; standard millions are available for U.S., Canada, Europe (Scandinavian and EU), and "World" (Segi 1960 and WHO)
  - [County/tract attributes](https://seer.cancer.gov/seerstat/variables/countyattribs/): links data collected at different time points to cancer cases/deaths, bith regardless or by matching the diagnosis/death year
  - [Expected survival life tables](https://seer.cancer.gov/expsurvival/): general population life tables, which can be used to calculate expected survival, representing survival, and crude probability of death statistics. Two sets are available: SES/Geography/Race Annual, available from 1992, and the U.S. annual, available from 1970 with less detail by race

- Linkages can also be established with CMS large databases at:
  - [SEER-Medicare](https://healthcaredelivery.cancer.gov/seermedicare/): provides detailed information about Medicare beneficiaries with cancer
  - [SEER-MHOS](https://healthcaredelivery.cancer.gov/seer-mhos/): provides information about the health-related quality of life (HRQOL) of Medicare Advantage Organization enrollees
  - [SEER-CAHPS](https://healthcaredelivery.cancer.gov/seer-cahps/): a resource for quality of cancer care research

<!-- ## Missing data patterns

![Missing data](add) -->
