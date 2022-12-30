# RAND Hospital Data

## General description

1. *Database primary purpose* - The RAND Hospital Data tool is an effort to enhance [CMS HCRIS](https://github.com/onetomapanalytics/Meta_Data/wiki/CMS-HCRIS-Hospital-Cost-Report) data to make them more accessible to a broad audience of academics, analysts, and hospital executives and their consultants who regularly work with the data to solve various problems and answer complex questions. 
1. *Overall data type* - Health facilities, hospital expenditures 
1. *Dataset type* - Longitudinal   
1. *Data source* - Claims 
1. *Data level* - Hospital level 
1. *Geographic location of the data collection sites* - United States
1. *Sponsor, manager, or home institution* - RAND corporation 
1. *Date range* - 2017 - 2022
1. *Geolocation data* -  Hospital address, city, county, state, FIPS, ZIP code
1. *Dates* - Cost reporting period beginning and end date, hospital and Federal fiscal year, calendar year
1. *Hospital identifiers* - Name, Medicare number <!-- 1. *Physician identifiers* -  -->
1. *Longitudinal tracking* - Track providers (see identifiers above)
1. *Financial variables* - Cost reports, total unreimbursed and uncompensated care cost, administrative costs, cash flow margin, cost of charity care, costs per discharge, total salaries and employee benefits, estimated charges, revenues, expenses, and income
1. *Clinical areas of interest* - all
1. *Number of records* - 4,624 hospitals (May 2022) 
1. *Variables that are uniquely present in this dataset* - Enhanced CMS HCRIS data <!-- 1. *Database caveats and limitations* - 1. *Other* - -->


## Applicable methods 

1. Association methods, such as multivariate regression ([1](https://pubmed.ncbi.nlm.nih.gov/33765137/)), generalized linear models (GLM) ([2](https://pubmed.ncbi.nlm.nih.gov/23551644), [3](https://pubmed.ncbi.nlm.nih.gov/26116220)), t-tests ([4](https://pubmed.ncbi.nlm.nih.gov/35977260/))
1. Propensity scores ([5](https://pubmed.ncbi.nlm.nih.gov/32657481/))
1. Causation, such as difference-in-differences ([6](https://pubmed.ncbi.nlm.nih.gov/32583906), [7](https://pubmed.ncbi.nlm.nih.gov/31738715))
1. Descriptive analyses ([8](https://pubmed.ncbi.nlm.nih.gov/33397751))
1. Time to event ([9](https://pubmed.ncbi.nlm.nih.gov/32684072))

<!-- ## High impact designs -->

## Data dictionary

To access the RAND data dictionary, click [here](https://github.com/onetomapanalytics/Meta_Data/wiki/RAND---Data-dictionary)


## Variable categories 

1. Hospital characteristics (i.e., name, address, category of provider/supplier, rural/urban, beds, employees on payroll, ownership)
2. Cost reports (i.e., period, status, record number, source)
3. Financial variables (i.e., occupancy, operating margin, total unreimbursed and uncompensated care cost, charity care, cost per discharge, payer mix)


## Linkage to other datasets

- Linkages can be established for any dataset that might have geolocation data (i.e., FIPS or ZIP code) or hospital identifier (i.e., name or Medicare ID)



<!-- ## Missing data patterns

![Missing data](add) -->

