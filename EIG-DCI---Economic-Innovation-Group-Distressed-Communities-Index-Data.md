# EIG DCI - Economic Innovation Group Distressed Communities Index Data 

## General description

1. *Database primary purpose* - Provide a single, holistic, and comparative measure of economic well-being across communities throughout the United States.
1. *Overall data type* - Demographics, socioeconomic 
1. *Dataset type* - Longitudinal   
1. *Data source* - US Census 
1. *Data level* - Person level
1. *Geographic location of the data collection sites* - United States
1. *Sponsor, manager, or home institution* - [Economic Innovation Group](https://eig.org/) 
1. *Date range* - 2007 - 2019
1. *Geolocation data* -  Zip codes (or Place ID/FIPS), city, county, state, census region <!--1.  *Dates* -  1. *Hospital identifiers* - 1. *NPI* --> <!-- 1. *Longitudinal tracking* --> <!-- categories: Track patients within hospitals, Track patients across hospitals, Track providers -->  <!-- 1.*Financial variables* - -->
1. *Clinical areas of interest* - all 
1. *Number of records* - In all, the zip code-level DCI captures 99 percent of the U.S. population and all 25,400- plus zip codes with at least 500 residents not in dormitories, group quarters, the armed forces, or other similar arrangements. At higher levels of geography, it captures 3,133 counties with at least 500 residents, 828 cities with at least 50,000 people, and 383 metro areas.
1. *Variables that are uniquely present in this dataset* - DCI combines seven complementary economic indicators into a single summary statistic that conveys each community’s standing relative to its peers. The index sorts the communities into five even quintiles, or tiers, of economic well-being: prosperous, comfortable, mid-tier, at risk, and distressed.

## Applicable methods 

1. Exploratory analysis ([1](https://pubmed.ncbi.nlm.nih.gov/32928571/), [2](https://pubmed.ncbi.nlm.nih.gov/33227595/), [3](https://pubmed.ncbi.nlm.nih.gov/31543309/))
1. Inferential test ([4](https://pubmed.ncbi.nlm.nih.gov/31621025/))
1. Association, such as multivariable regressions ([5](https://pubmed.ncbi.nlm.nih.gov/30741732/), [6](https://pubmed.ncbi.nlm.nih.gov/34787635/)), ANOVA ([7](https://pubmed.ncbi.nlm.nih.gov/34497479/)), ANCOVA ([8](https://pubmed.ncbi.nlm.nih.gov/33678602/)), hierarchical linear regression ([9](https://pubmed.ncbi.nlm.nih.gov/30682354/)), ([10](https://pubmed.ncbi.nlm.nih.gov/31761106/)), Generalized Linear Models ([11](https://pubmed.ncbi.nlm.nih.gov/34624059/))
1. Propensity score ([12](https://pubmed.ncbi.nlm.nih.gov/35510019/))
1. Machine learning, such as logistic regression, random forest, decision tree, gradient
boosting, k-nearest-neighbor classification, and XGBoost tree models ([13](https://pubmed.ncbi.nlm.nih.gov/32928571/), [14](https://pubmed.ncbi.nlm.nih.gov/32757067/))
6. Time to event ([15](https://pubmed.ncbi.nlm.nih.gov/31204218/), [16](https://pubmed.ncbi.nlm.nih.gov/31146087/))


## High-impact designs 

- Enrichment of the DCI dataset through linkage to other datasets, such as ACS NSQIP1 ([5](https://pubmed.ncbi.nlm.nih.gov/30741732/)) and Medicare claims ([6](https://pubmed.ncbi.nlm.nih.gov/34787635/))
  

## Data dictionary

To access the data dictionary, click [here](https://github.com/onetomapanalytics/Meta_Data/wiki/EIG-DCI---Data-dictionary)


## Variable categories 

1. Patient demographics (e.g., race/ethnicity, level of education)
2. Geographic information (e.g., metropolitan statistical area, total population, town size)
3. DCI indicators (i.e., % of adults w/o a High School diploma, poverty rate, % of prime-age adults not in work, housing vacancy rate, median income ratio, % change in employment, % change in establishments, and employment suppression flag)
4. DCI Results (i.e., Distress Score, quintile, total and percentage of population in distressed zip codes, total and percentage of population in prosperous zip codes)


## Linkage to other datasets

- EIG DCI can theoretically be linked to any dataset where the location (i.e., zip code, county) is mentioned, although that linkage might require the use of NLP and manual checking.


<!-- ## Missing data patterns

![Missing data](add_figure)-->
