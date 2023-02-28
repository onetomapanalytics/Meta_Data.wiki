# Dartmouth Atlas Project data

## General description

1. *Database primary purpose* - Collect and analyze data to reveal disparities in healthcare resources and usage across the United States. The project provides valuable information to policymakers, analysts, and the media to improve their understanding of the healthcare system's efficiency and effectiveness. This data serves as a foundation for ongoing efforts to improve health and healthcare systems throughout the country.
1. *Overall data type* - Health facilities, hospital expenditures, demographics
1. *Dataset type* - Longitudinal   
1. *Data source* - Claims. The main source is Medicare data provided by the Centers for Medicare and Medicaid Services (CMS), but other data sources include the U.S. Census, the American Hospital Association, the American Medical Association, and the National Center for Health Statistics.
1. *Data level* - Population level, hospital level 
1. *Geographic location of the data collection sites* - United States
1. *Sponsor, manager, or home institution* - The Dartmouth Institute for Health Policy and Clinical Practice
1. *Date range* - Care for chronically ill: 2008-2019; Medicare mortality rates: 1999-2019; Medicare reimbursements: 2010-2019; Post-discharge events: 2008-2017; Medical discharge rates: 1992-2015; Primary care access and quality: 2008-2015; Surgical discharge rates: 1992-2015
1. *Geolocation data* -  ZIP code, city, state, hospital service areas (HSAs), hospital referral regions (HRRs) 
1. *Dates* - year  
1. *Hospital identifiers* - Hospital and system name
1. *Physician identifiers* - provider ID
1. *Longitudinal tracking* - Track providers
1. *Financial variables* - Payments per visit, average co-payment, reimbursements
1. *Clinical areas of interest* - All <!-- 1. *Number of records* - -->
<!-- 1. *Variables that are uniquely present in this dataset* --> 
<!-- 1. *Database caveats and limitations* - List overall limitations (e.g., unavailable or limited information, limited linkage, range of data) and any caveats or particularities of this database that should require further attention from the researchers. E.g.: when using the N3C database the researcher should be aware that the processing power inside the N3C enclave is not great, therefore the choice of concepts (more specific or broader) must be made with greater caution. When using CMS claims data, researchers must consider the influence of CMS policy on data collection and coding. 1. *Other* - -->


## Applicable methods 

1. Exploratory analysis ([1](https://pubmed.ncbi.nlm.nih.gov/35769542), [2](https://pubmed.ncbi.nlm.nih.gov/29745284))
2. Inferential tests ([3](https://pubmed.ncbi.nlm.nih.gov/29351776))
3. Association methods, such as linear regression models ([4](https://pubmed.ncbi.nlm.nih.gov/36329451)), logistic regression models ([5](https://pubmed.ncbi.nlm.nih.gov/18831653), [6](https://pubmed.ncbi.nlm.nih.gov/32349621))
4. Difference-in-differences ([3](https://pubmed.ncbi.nlm.nih.gov/29351776))
5. Decomposition methods ([7](https://pubmed.ncbi.nlm.nih.gov/24669412))
6. Propensity scores ([8](https://pubmed.ncbi.nlm.nih.gov/27248056))
7. Structural equation modeling ([9](https://pubmed.ncbi.nlm.nih.gov/27531840))


## High-impact designs 

1. Compare the performance of distinct approaches for defining groups of hospitals ([10](https://pubmed.ncbi.nlm.nih.gov/31197825))

2. Evaluate the degree of regionalization of care in the US by characterizing the activity of hospital systems in different states ([11](https://pubmed.ncbi.nlm.nih.gov/32315068))

3. Examine the association between local healthcare intensity and drug death rates ([12](https://pubmed.ncbi.nlm.nih.gov/31862102))

4. Explore health care system factors associated with regional variation in systemic overuse of health care resources ([13](https://pubmed.ncbi.nlm.nih.gov/30229364))

5. Examine how patients' location of death relates to health care utilization and spending for surviving spouses ([14](https://pubmed.ncbi.nlm.nih.gov/29488621))

6. Assess the association between health care intensity in the region where physicians practice and their ability to practice high-value care ([15](https://pubmed.ncbi.nlm.nih.gov/32275322))

7. Evaluate hospital characteristics and economic conditions of communities surrounding hospitals with and without stroke centers ([16](https://pubmed.ncbi.nlm.nih.gov/31348507))

8. Explore potential imprinting on clinical rotations by describing high- and low-value behaviors among medical students and examining relationships with regional healthcare intensity ([17](https://pubmed.ncbi.nlm.nih.gov/30756307))

9. Describe practices that joined the Comprehensive Primary Care Plus model and compare hospital service areas with and without CPC+ practices ([18](https://pubmed.ncbi.nlm.nih.gov/30646177))

10. Determine the source of recent changes in end-of-life Medicare expenditures ([19](https://pubmed.ncbi.nlm.nih.gov/29379950))


## Data dictionary

To access Dartmouth Atlas Project data dictionary, click [here](https://github.com/onetomapanalytics/Meta_Data/wiki/Dartmouth-Project-Atlas-data-dictionary)


## Variable categories 

1. Patient demographics (i.e., sex, race)
1. Medical and surgical discharge rates (discharges per 1,000 Medicare enrollees)
1. Primary care access and quality (e.g., number of diabetics, number of mammograms, leg amputation)
1. Hospital and physician capacity (e.g., number of acute care beds, registered nurses, FTE hospital employees)
1. Post-discharge events (e.g., ambulatory visits, emergency room visits, readmission)
1. Medicare reimbursements (e.g., total per enrollee, price-adjusted reimbursements, medical equipment)
1. Mortality (e.g., total and non-HMO mortality)
1. Care for chronically ill (e.g., death, spending, co-payment)


## Linkage to other datasets

- Linkages can be established for any dataset that might have geolocation data (i.e., ZIP code) or hospital identifiers (i.e., hospital name, system, or ID)
