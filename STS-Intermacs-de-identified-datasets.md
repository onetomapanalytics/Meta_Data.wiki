# STS Intermacs De-identified Datasets

## General description

1. *Database primary purpose* - Collect clinical data regarding patients who receive an FDA-approved mechanical circulatory support (MCS) device to treat advanced heart failure, aiming at helping cardiothoracic surgeons measure and improve patient care
1. *Overall data type* - Health outcomes 
1. *Dataset type* - Longitudinal   
1. *Data source* - Registry 
1. *Data level* - Patient level 
1. *Geographic location of the data collection sites* - United States
1. *Sponsor, manager, or home institution* - A joint effort among the National Heart, Lung, and Blood Institute, the Food and Drug Administration, the Centers for Medicare & Medicaid Services, and others, established at the University of Alabama at Birmingham 
1. *Date range* - 2019 - 2020 <!-- 1. *Geolocation data* - --> 
1. *Dates* - Incomplete dates of admission, transplant, adverse events, bleeding, cardiac arrhythmia, and discharge  <!-- 1. *Hospital identifiers* --> <!-- 1. *Physician identifiers* --> <!-- 1. *Longitudinal tracking* --> <!-- 1. *Financial variables* - -->
1. *Clinical areas of interest* - [Heart diseases](https://athena.ohdsi.org/search-terms/terms/321588/graph?levels=10&standardsOnly=false&zoomLevel=4) 
1. *Number of records* - 184 active sites; [38,429 patients enrolled](https://www.uab.edu/medicine/intermacs/) (November, 2022) 
1. *Variables that are uniquely present in this dataset* - Clinical outcomes of patients who receive an FDA-approved MCS device to treat advanced heart failure
1. *Database caveats and limitations* - Can not be linked to other datasets <!-- 1. *Other* - -->


## Applicable methods 

1. Association methods, such as multivariate Cox regression ([1](https://pubmed.ncbi.nlm.nih.gov/33229240), [2](https://pubmed.ncbi.nlm.nih.gov/32085955/)), multivariable regression ([3](https://pubmed.ncbi.nlm.nih.gov/34087236)), logistic regression ([4](https://pubmed.ncbi.nlm.nih.gov/30316851)), and inferential tests ([5](https://pubmed.ncbi.nlm.nih.gov/27068037))
1. Time to event ([1](https://pubmed.ncbi.nlm.nih.gov/33229240), [6](https://pubmed.ncbi.nlm.nih.gov/30691584/), [7](https://pubmed.ncbi.nlm.nih.gov/34389303))
1. Propensity scores ([8](https://pubmed.ncbi.nlm.nih.gov/32164436))
1. Time-series ([9](https://pubmed.ncbi.nlm.nih.gov/35315092))

## High-impact designs 

- Determine prevalence and severity of right heart failure (RHF) over time ([](https://pubmed.ncbi.nlm.nih.gov/34857091/))


## Data dictionary

To access the STS Intermacs data dictionary, click [here](https://github.com/onetomapanalytics/Meta_Data/wiki/STS-Intermacs---Data-dictionary)


## Variable categories 

1. Patient demographics (e.g., age, sex, race, ethnicity)
2. Hospital discharge records (e.g., incomplete dates of admission and discharge, LOS, patient discharge status)
3. Diagnosis (admitting, principal, and other diagnosis)
4. Surgery (e.g., transplant date, concomitant surgeries)
5. Test results (e.g., total bilirubin, brain natriuretic peptide, creatinine, diastolic blood pressure)
6. Device (e.g., type, strategy)

<!-- ## Linkage to other datasets -->

<!-- Linkages can be established for any dataset that might have [specify characteristic].-->
<!-- Linkages can be established with [specify databases for which the linkage is already known] [link].-->


<!-- ## Missing data patterns

![Missing data](add) -->
