# MIMIC-IV - Medical Information Mart for Intensive Care

## General description

1. *Database primary purpose* - Retrospectively collect medical data to improve patient care through knowledge discovery and algorithm development
1. *Overall data type* - Health outcomes 
1. *Dataset type* - Longitudinal   
1. *Data source* - A custom hospital-wide EHR and an ICU-specific clinical information system
1. *Data level* - Patient level 
1. *Geographic location of the data collection sites* - [Beth Israel Deaconess Medical Center (BIDMC)](https://www.bidmc.org/) at Boston, MA, USA
1. *Sponsor, manager, or home institution* - BIDMC
1. *Date range* - 2008 - 2019 <!-- 1. *Geolocation data* -->  <!-- categories: Zip codes, ZCTA, county --> <!-- 1. *Dates* -->  <!-- 1. *Hospital identifiers* -->  
1. *Physician identifiers* -  Deidentified integer identifiers
1. *Longitudinal tracking* - Track patients among years and providers among modules, both using deidentified integer identifiers  <!-- 1. *Financial variables* --> 
1. *Clinical areas of interest* - all <!-- 1. *Number of records* - -->
1. *Variables that are uniquely present in this dataset* - MIMIC-IV is a relational database containing real hospital stays for patients admitted to the BIDMC, a teaching hospital of Harvard Medical School. The dataset is separated into “modules” to reflect the provenance of the data; they are hospital (labs, micro, and electronic medication administration), ICU data, emergency department, lookup tables and meta-data from MIMIC-CXR, and deidentified free-text clinical notes
1. *Database caveats and limitations* - (1) all patients over 89 have been grouped together into a single group with a value of 91; (2) the maximum time of follow-up for each patient is exactly one year after their last hospital discharge; (3) data are collected during routine clinical practice and reflect the idiosyncrasies of that practice, meaning implausible values may be present in the database as an artifact of the archival process; (4) MIMIC-Note is currently not publicly available, and the structure is subject to change; (5) all patients across all datasets are in the hosp module; however, not all ICU patients have ED data, not all ICU patients have CXRs, not all ED patients have hospital data, and so on; (6) within an individual module, there are also incomplete tables as certain electronic systems did not exist in the past, particularly the eMAR system.
1. *Other* - Date and times were shifted randomly into the future using an offset measured in days. A single date shift was assigned to each subject_id. As a result, the data for a single patient is internally consistent. For example, if the time between two measures in the database was 4 hours in the raw data, then the calculated time difference in MIMIC-IV will also be 4 hours. Conversely, distinct patients are not temporally comparable. That is, two patients admitted in 2130 were not necessarily admitted in the same year.


## Applicable methods 

1. Exploratory analysis ([1](https://pubmed.ncbi.nlm.nih.gov/35842332))
1. Association methods, such as logistic regression ([2](https://pubmed.ncbi.nlm.nih.gov/33553224), [3](https://pubmed.ncbi.nlm.nih.gov/34708050), [4](https://pubmed.ncbi.nlm.nih.gov/35967847)), generalized linear model ([5](https://pubmed.ncbi.nlm.nih.gov/35350581), [6](https://pubmed.ncbi.nlm.nih.gov/36272399), [7](https://pubmed.ncbi.nlm.nih.gov/35356476)), Cox proportional hazard models ([8](https://pubmed.ncbi.nlm.nih.gov/36072946), [9](https://pubmed.ncbi.nlm.nih.gov/35601742), [10](https://pubmed.ncbi.nlm.nih.gov/36112320))
1. Dose-response analysis ([11](https://pubmed.ncbi.nlm.nih.gov/36016902), [12](https://pubmed.ncbi.nlm.nih.gov/35463034))
1. Sensitivity Analysis ([13](https://pubmed.ncbi.nlm.nih.gov/35280402), [14](https://pubmed.ncbi.nlm.nih.gov/35820067))
1. Propensity scores ([15](https://pubmed.ncbi.nlm.nih.gov/33689042), [16](https://pubmed.ncbi.nlm.nih.gov/33985472), [17](https://pubmed.ncbi.nlm.nih.gov/34509800))
1. Machine learning ([18](https://pubmed.ncbi.nlm.nih.gov/35148680), [19](https://pubmed.ncbi.nlm.nih.gov/35846312), [20](https://pubmed.ncbi.nlm.nih.gov/35118099))
1. Time series ([21](https://pubmed.ncbi.nlm.nih.gov/36163063), [22](https://pubmed.ncbi.nlm.nih.gov/36567811))


## High-impact designs 

1. Evaluate racial and ethnic disparities in care ([23](https://pubmed.ncbi.nlm.nih.gov/35816344))

2. Construct and validate a predictive nomogram ([24](https://pubmed.ncbi.nlm.nih.gov/35431570))

3. Identify the affecting features of persistent acute kidney injury (pAKI) for patients in intensive care units ([25](https://pubmed.ncbi.nlm.nih.gov/34511984))

4. Evaluate the predictive value of a biomarker on diseases prognosis and in-hospital mortality ([26](https://pubmed.ncbi.nlm.nih.gov/36451801), [27](https://pubmed.ncbi.nlm.nih.gov/35125886), [28](https://pubmed.ncbi.nlm.nih.gov/34408483), [29](https://pubmed.ncbi.nlm.nih.gov/34526812), [30](https://pubmed.ncbi.nlm.nih.gov/34737629), [31](https://pubmed.ncbi.nlm.nih.gov/34675620))

5. Measure the probability of invasive ventilation after meeting physiologic thresholds ([32](https://pubmed.ncbi.nlm.nih.gov/36150166))


## Data dictionary

To access the MIMIC-IV data dictionary, click [here](https://github.com/onetomapanalytics/Meta_Data/wiki/MIMIC-IV-Data-dictionary)


## Variable categories 

1. Patients demographics (e.g., age group, sex, race, marital status, insurance type)
2. Diagnosis (ICD codes)
3. Prescription (e.g., drug type and dose)
4. Hospital and ICU information (e.g., admission, discharge, and death time)



<!-- ## Linkage to other datasets -->

<!-- Linkages can be established for any dataset that might have [specify characteristic].-->
<!-- Linkages can be established with [specify databases for which the linkage is already known] [link].-->


