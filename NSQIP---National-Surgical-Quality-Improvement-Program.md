# NSQIP - National Surgical Quality Improvement Program

## General description

1. *Database primary purpose* - Provide robust, valid data to hospitals to analyze and take appropriate steps to fix problem areas.
1. *Overall data type* - Health outcomes 
1. *Dataset type* - Cross-sectional    
1. *Data source* - Patient's medical charts 
1. *Data level* - Patient level 
1. *Geographic location of the data collection sites* - United States
1. *Sponsor, manager, or home institution* - American College of Surgeons 
1. *Date range* - 2005 - 2019 <!--1. *Geolocation data* -   categories: Zip codes, ZCTA, county -->   
1. *Dates* - Year <!-- 1. *Hospital identifiers* - --> <!-- 1. *NPI* - --> <!-- 1. *Longitudinal tracking* -  --> <!-- 1. *Financial variables* - -->
1. *Clinical areas of interest* - [Surgery](https://athena.ohdsi.org/search-terms/terms/45888085) 
1. *Number of records* - More than 8.7 million cases from over 700 NSQIP-participating sites
1. *Variables that are uniquely present in this dataset* - Risk-adjusted and case-mix-adjusted dataset developed by surgeons. 
1. *Database caveats and limitations* - (1) the variables are generic in nature, which may pose difficulties for researchers attempting in-depth research on specific conditions or operations. (2) Only patients over the age of 18 are available for assessment, and patients over the age of 90 are grouped into a 90+ category, so the age distribution is somewhat truncated. (3) There are no specific dates, and this precludes evaluation of time-of-day or day-of-week effects. Outcomes in the NSQIP data are limited to a 30-day follow-up period. (4) Preventative measures are not recorded, which can lead to an underestimation of the risk of certain conditions when such measures are routinely taken before surgery. (5) Data are submitted from hospitals participating in the ACS NSQIP, therefore, do not represent a statistically valid nationally representative sample. (6) It is not possible to assess variations among specific clinicians or account for the clustering of outcomes. (7) Cases are typically selected using random sampling to provide a hospital-level quality assessment, and they may not adequately capture rare outcomes or accurately portray outcomes for rare cases. (8) A select number of variables are missing or have undergone an evolution over time, making analysis difficult or impossible.
<!-- 1. *Other* - -->


## Applicable methods 

1. Associations analysis, such as hierarchical logistic regression ([1](https://pubmed.ncbi.nlm.nih.gov/28742701)), multivariable regression ([2](https://pubmed.ncbi.nlm.nih.gov/32731957), [3](https://pubmed.ncbi.nlm.nih.gov/31983407))
1. Machine learning ([4](https://pubmed.ncbi.nlm.nih.gov/31635792), [5](https://pubmed.ncbi.nlm.nih.gov/35290285/))  
1. Propensity score ([6](https://pubmed.ncbi.nlm.nih.gov/33858626), [7](https://pubmed.ncbi.nlm.nih.gov/27890331))  
1. Interrupted time series ([8](https://pubmed.ncbi.nlm.nih.gov/29844230))
1. Univariate analysis ([9](https://pubmed.ncbi.nlm.nih.gov/31894016)) 
1. Sensitivity analyses ([10](https://pubmed.ncbi.nlm.nih.gov/29898202))
1. Dose-response analysis ([11](https://pubmed.ncbi.nlm.nih.gov/29898202))

## High-impact designs 

- Examine the association between risk factors and mortality ([12](https://pubmed.ncbi.nlm.nih.gov/33206156/), [13](https://pubmed.ncbi.nlm.nih.gov/31879020/))

- Assess the association between risk factors and complications ([14](https://pubmed.ncbi.nlm.nih.gov/31761298), [15](https://pubmed.ncbi.nlm.nih.gov/32248948), [16](https://pubmed.ncbi.nlm.nih.gov/31564407))

- Determine the accuracy of outcomes predictions ([17](https://pubmed.ncbi.nlm.nih.gov/32081410/), [18](https://pubmed.ncbi.nlm.nih.gov/29776643))

- Evaluate safety practices ([19](https://pubmed.ncbi.nlm.nih.gov/31761301))

- Evaluate the effect of protocol adherence and outcomes ([20](https://pubmed.ncbi.nlm.nih.gov/29064887))

- Compare surgical techniques and outcomes ([21](https://pubmed.ncbi.nlm.nih.gov/32087986)

- Characterize agreement between administrative and registry data in relation to patient-level comorbidities ([22](https://pubmed.ncbi.nlm.nih.gov/30817356))

- Evaluate the impact of an implemented intervention (policy, event, program, etc.) ([23](https://pubmed.ncbi.nlm.nih.gov/30808508))

- Compare variables between databases ([24](https://pubmed.ncbi.nlm.nih.gov/31880314), [25](https://pubmed.ncbi.nlm.nih.gov/30995374), [26](https://pubmed.ncbi.nlm.nih.gov/29672402))

- Analyze health care costs and savings associated with quality improvement ([27](https://pubmed.ncbi.nlm.nih.gov/29465460))

- Assess racial/ethnic disparities on surgical outcomes ([28](https://pubmed.ncbi.nlm.nih.gov/30466953), [29](https://pubmed.ncbi.nlm.nih.gov/33551117)

- Enrichment of this bank through linkage to other datasets, for example, CMS ([30](https://pubmed.ncbi.nlm.nih.gov/31604487)), DCI ([31](https://pubmed.ncbi.nlm.nih.gov30741732)) 

- Compare outcomes by gender ([32](https://pubmed.ncbi.nlm.nih.gov/31987495)


## Data dictionary

To access the NSQIP data dictionary, click [here](https://github.com/onetomapanalytics/Meta_Data/wiki/NSQIP---Data-dictionary)


## Variable categories 

1. Patient demographics (e.g., age, sex, race, ethnicity)
1. Preoperative risk factors (e.g., height/weight, diabetes, smoker, drinking, dyspnea, previous conditions, and procedures)
1. Intraoperative variables (e.g., primary procedure code, anesthesia technique, level of residency supervision, surgical specialty, emergency/elective surgery, operation time, complications, in/out-patient status)
1. 30-day postoperative mortality and morbidity outcomes (e.g., post-op diagnosis, readmission, return to OR)


<!-- ## Linkage to other datasets -->

<!-- Linkages can be established for any dataset that might have [specify characteristic].-->
<!-- Linkages can be established with [specify databases for which the linkage is already known] [link].-->

<!-- ## Missing data patterns

![Missing data](add) -->
