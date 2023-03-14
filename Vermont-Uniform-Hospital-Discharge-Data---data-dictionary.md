## [Vermont Uniform Hospital Discharge Data](https://github.com/onetomapanalytics/Meta_Data/wiki/Vermont-Uniform-Hospital-Discharge-Data) - data dictionary

### Vermont Inpatient, Outpatient, Emergency Department and Expanded Outpatient Tables

|	**Name**	|		|	**Description**	|	**Type**	|	**Length**	|	**CODES**	|	**New Length**	|
|---------------|-------|-------------------|---------------|---------------|---------------|-------------------|
|	HOSPITAL_NUMBER	|	HNUM2	|	HOSPITAL_NUMBER	|	integer	|	4	|		|		|
|	ADMISSION_TYPE	|	ATYPE	|	ADMISSION_TYPE	|	integer	|	1	|		|		|
|	ADMISSION_SOURCE	|	ASOUR	|	ADMISSION_SOURCE	|	integer	|	2	|		|		|
|	AGE_GROUP	|	AGEGRP	|	Age Group	|	integer	|	2	|		|		|
|	SEX	|	SEX	|	SEX; 1- MALE, 2- FEMALE, 0- UNKNOWN	|	integer	|	1	|		|		|
|	DISCHARGE_STATUS	|	DSTAT	|	DISCHARGE_STATUS	|	integer	|	2	|		|		|
|	PRINCIPAL_PAYMENT_SOURCE	|	PPAY	|	PRINCIPAL_PAYMENT_SOURCE	|	integer	|	2	|		|		|
|	TOTAL_CHARGES	|	CHRGS	|	TOTAL_CHARGES (adjusted)	|	decimal	|	11	|		|		|
|	SCU_DAYS	|	SCUDA	|	NUMBER OF DAYS IN SPECIAL CARE UNIT, Includes all CCU, ICU & other SCU (INPATIENT ONLY)	|	integer	|	2	|		|		|
|	DRG 	|	DRG	|	DIAGNOSIS RELATED GROUP  (INPATIENT ONLY)	|	integer	|	3	|		|		|
|	MDC	|	MDC	|	MAJOR DIAGNOSTIC CATEGORY  (INPATIENT ONLY)	|	integer	|	2	|		|		|
|	Admit_DX	|	ADMDX	|	DIAGNOSIS AT ADMISSION	|	text	|	5	|	ICD-10-CM as of 10/1/2015	|		|
|	DX1	|	DX1	|	Principal Diagnosis	|	text	|	7	|	ICD-10-CM as of 10/1/2015	|		|
|	DX2	|	DX2	|	2nd Diagnosis	|	text	|	7	|	ICD-10-CM as of 10/1/2015	|		|
|	DX3	|	DX3	|	3rd Diagnosis	|	text	|	7	|	ICD-10-CM as of 10/1/2015	|		|
|	DX4	|	DX4	|	4th Diagnosis	|	text	|	7	|	ICD-10-CM as of 10/1/2015	|		|
|	DX5	|	DX5	|	5th Diagnosis	|	text	|	7	|	ICD-10-CM as of 10/1/2015	|		|
|	DX6	|	DX6	|	6th Diagnosis	|	text	|	7	|	ICD-10-CM as of 10/1/2015	|		|
|	DX7	|	DX7	|	7th Diagnosis	|	text	|	7	|	ICD-10-CM as of 10/1/2015	|		|
|	DX8	|	DX8	|	8th Diagnosis	|	text	|	7	|	ICD-10-CM as of 10/1/2015	|		|
|	DX9	|	DX9	|	9th Diagnosis	|	text	|	7	|	ICD-10-CM as of 10/1/2015	|		|
|	DX10	|	DX10	|	10th Diagnosis	|	text	|	7	|	ICD-10-CM as of 10/1/2015	|		|
|	DX11	|	DX11	|	11th Diagnosis	|	Text	|	7	|	ICD-10-CM as of 10/1/2015	|		|
|	DX12	|	DX12	|	12th Diagnosis	|	Text	|	7	|	ICD-10-CM as of 10/1/2015	|		|
|	DX13	|	DX13	|	13th Diagnosis	|	Text	|	7	|	ICD-10-CM as of 10/1/2015	|		|
|	DX14	|	DX14	|	14th Diagnosis	|	Text	|	7	|	ICD-10-CM as of 10/1/2015	|		|
|	DX15	|	DX15	|	15th Diagnosis	|	Text	|	7	|	ICD-10-CM as of 10/1/2015	|		|
|	DX16	|	DX16	|	16th Diagnosis	|	Text	|	7	|	ICD-10-CM as of 10/1/2015	|		|
|	DX17	|	DX17	|	17th Diagnosis	|	Text	|	7	|	ICD-10-CM as of 10/1/2015	|		|
|	DX18	|	DX18	|	18th Diagnosis	|	Text	|	7	|	ICD-10-CM as of 10/1/2015	|		|
|	DX19	|	DX19	|	19th Diagnosis	|	Text	|	7	|	ICD-10-CM as of 10/1/2015	|		|
|	DX20	|	DX20	|	20th Diagnosis	|	Text	|	7	|	ICD-10-CM as of 10/1/2015	|		|
|	PX1	|	PX1	|	Principal Procedure	|	Text	|	7	|	Inpatients only:  ICD-10-PCS as of 10/1/2015	|	Outpatients only: HCPCS/CPT codes in Revenue file as of 7/1/2014	|
|	PX2	|	PX2	|	2nd Procedure	|	Text	|	7	|	Inpatients only:  ICD-10-PCS as of 10/1/2015	|	Outpatients only: HCPCS/CPT codes in Revenue file as of 7/1/2014	|
|	PX3	|	PX3	|	3rd Procedure	|	Text	|	7	|	Inpatients only:  ICD-10-PCS as of 10/1/2015	|	Outpatients only: HCPCS/CPT codes in Revenue file as of 7/1/2014	|
|	PX4	|	PX4	|	4th Procedure	|	Text	|	7	|	Inpatients only:  ICD-10-PCS as of 10/1/2015	|	Outpatients only: HCPCS/CPT codes in Revenue file as of 7/1/2014	|
|	PX5	|	PX5	|	5th Procedure	|	Text	|	7	|	Inpatients only:  ICD-10-PCS as of 10/1/2015	|	Outpatients only: HCPCS/CPT codes in Revenue file as of 7/1/2014	|
|	PX6	|	PX6	|	6th Procedure	|	Text	|	7	|	Inpatients only:  ICD-10-PCS as of 10/1/2015	|	Outpatients only: HCPCS/CPT codes in Revenue file as of 7/1/2014	|
|	PX7	|	PX7	|	7th Procedure	|	Text	|	7	|	Inpatients only:  ICD-10-PCS as of 10/1/2015	|	Outpatients only: HCPCS/CPT codes in Revenue file as of 7/1/2014	|
|	PX8	|	PX8	|	8th Procedure	|	Text	|	7	|	Inpatients only:  ICD-10-PCS as of 10/1/2015	|	Outpatients only: HCPCS/CPT codes in Revenue file as of 7/1/2014	|
|	PX9	|	PX9	|	9th Procedure	|	Text	|	7	|	Inpatients only:  ICD-10-PCS as of 10/1/2015	|	Outpatients only: HCPCS/CPT codes in Revenue file as of 7/1/2014	|
|	PX10	|	PX10	|	10th Procedure	|	Text	|	7	|	Inpatients only:  ICD-10-PCS as of 10/1/2015	|	Outpatients only: HCPCS/CPT codes in Revenue file as of 7/1/2014	|
|	PX11	|	PX11	|	11th Procedure	|	Text	|	7	|	Inpatients only:  ICD-10-PCS as of 10/1/2015	|	Outpatients only: HCPCS/CPT codes in Revenue file as of 7/1/2014	|
|	PX12	|	PX12	|	12th Procedure	|	Text	|	7	|	Inpatients only:  ICD-10-PCS as of 10/1/2015	|	Outpatients only: HCPCS/CPT codes in Revenue file as of 7/1/2014	|
|	PX13	|	PX13	|	13th Procedure	|	Text	|	7	|	Inpatients only:  ICD-10-PCS as of 10/1/2015	|	Outpatients only: HCPCS/CPT codes in Revenue file as of 7/1/2014	|
|	PX14	|	PX14	|	14th Procedure	|	Text	|	7	|	Inpatients only:  ICD-10-PCS as of 10/1/2015	|	Outpatients only: HCPCS/CPT codes in Revenue file as of 7/1/2014	|
|	PX15	|	PX15	|	15th Procedure	|	Text	|	7	|	Inpatients only:  ICD-10-PCS as of 10/1/2015	|	Outpatients only: HCPCS/CPT codes in Revenue file as of 7/1/2014	|
|	PX16	|	PX16	|	16th Procedure	|	Text	|	7	|	Inpatients only:  ICD-10-PCS as of 10/1/2015	|	Outpatients only: HCPCS/CPT codes in Revenue file as of 7/1/2014	|
|	PX17	|	PX17	|	17th Procedure	|	Text	|	7	|	Inpatients only:  ICD-10-PCS as of 10/1/2015	|	Outpatients only: HCPCS/CPT codes in Revenue file as of 7/1/2014	|
|	PX18	|	PX18	|	18th Procedure	|	Text	|	7	|	Inpatients only:  ICD-10-PCS as of 10/1/2015	|	Outpatients only: HCPCS/CPT codes in Revenue file as of 7/1/2014	|
|	PX19	|	PX19	|	19th Procedure	|	Text	|	7	|	Inpatients only:  ICD-10-PCS as of 10/1/2015	|	Outpatients only: HCPCS/CPT codes in Revenue file as of 7/1/2014	|
|	PX20	|	PX20	|	20th Procedure	|	Text	|	7	|	Inpatients only:  ICD-10-PCS as of 10/1/2015	|	Outpatients only: HCPCS/CPT codes in Revenue file as of 7/1/2014	|
|	E-code	|	ECODE or ECODE1	|	E-code1	|	Text	|	7	|	ICD-10-CM as of 10/1/2015	|		|
|	E-code2	|	ECODE2	|	E-code2, added in 2010	|	Text	|	7	|	ICD-10-CM as of 10/1/2015	|		|
|	E-code3	|	ECODE3	|	E-code3, added in 2010	|	Text	|	7	|	ICD-10-CM as of 10/1/2015	|		|
|	HSA4	|	HSA	|	HOSPITAL_SERVICE_AREA or HSA4. Note:  Hospital Service Areas were redefined in June 2004.  HSA values in the 2003 dataset cannot be compared to HSA values in earlier public use datasets. See HSA_Definition for more information.	|	integer	|	2	|	YES	|		|
|	PATIENT DAYS	|	PDAYS	|	(DISCHARGE DATE minus ADMISSION DATE) = 1 if discharged on date of admission or on day after admission. Length of stay greater than 255 days was recoded to 255.	|	integer	|	5	|	NO	|		|
|	SAME DAY FLAG	|	SDF	|	SAME DAY FLAG (INPATIENT ONLY); 1 = IF DISCHARGE DATE EQUALS ADMISSION DATE; 0 = DISCHARGE DATE DOES NOT EQUAL ADMISSION DATE	|	integer	|	1	|	YES	|		|
|	DRG_GROUPER_VERSION	|	GROUPER	|	Version Number corresponding with discharges within a date range  (INPATIENT ONLY)	|	integer	|	2	|	YES	|		|
|	CCSDX	|	CCSDX	|	CCS DIAGNOSIS (DX) GROUP http://www.hcup-us.ahrq.gov/toolssoftware/ccs/ccs.jsp	|	integer	|	4	|	YES: based on CCS groupings consistent across coding systems; based on ICD-10-CM prior to 10/1/2015, and based on ICD-10-CM as of 10/1/2015	|		|
|	CCSDXGRP	|	CCSDXGRP	|	CCS DX HIGH LEVEL GROUP	|	integer	|	2	|	YES: based on CCS groupings consistent across coding systems; based on ICD-10-CM prior to 10/1/2015, and based on ICD-10-CM as of 10/1/2015	|		|
|	CCSPX	|	CCSPX	|	CCS PROCEDURE (FIRST-LISTED PX) GROUP  (INPATIENT ONLY)	|	integer	|	3	|	YES	|		|
|	CCSPXGRP	|	CCSPXGRP	|	CCS PX HIGH LEVEL GROUP (INPATIENT ONLY)	|	integer	|	2	|	YES	|		|
|	CCSPPX	|	CCSPPX	|	CCS PROCEDURE (PPX - FIRST PX IN ICD-10-PCS RANGE ) GROUP (INPATIENT ONLY)	|	integer	|	3	|	YES	|		|
|	CCSPPXGRP	|	CCSPPXGRP	|	CCS PPX HIGH LEVEL GROUP (INPATIENT ONLY)	|	integer	|	2	|	YES	|		|
|	CCSPROC	|	CCSPROC	|	NEW IN 2014 DUE TO CHANGES IN REPORTING OF OUTPATIENT PROCEDURES	|	integer	|	3	|	YES: based on CCS groupings consistent across coding systems	|		|
|	CCSPROCGROUP	|	CCSPROCGRP	|	NEW IN 2014 DUE TO CHANGES IN REPORTING OF OUTPATIENT PROCEDURES	|	integer	|	2	|	YES: based on CCS groupings consistent across coding systems	|		|
|	YEAR OF DISCHARGE	|	DY	|	For 2000 and later, full data year (1999 and prior was 2 digits)	|	integer	|	4	|	NO	|		|
|	RECORD NUMBER	|	RECNO	|	RECORD NUMBER	|	integer	|	6	|	NO	|	NOT IN 2009	|
|	BTYPE	|	BTYPE	|	Bill type as designated by the hospital	|	integer	|	3	|	YES	|		|
|	ERFLAG	|	ERFLAG	|	Had an associated Emergency Room revenue code (45x); 1= Had an associated Emergency Room revenue record (450-459); 
0 = Did not have an associated Emergency Room revenue record	|	integer	|	1	|	YES	|		|
|	CAH	|	CAH	|	Critical Access Hospital; 1=Critical Access Hospital; 0= Not a critical access hospital	|	integer	|	1	|	YES	|		|
|	STRES	|	STRES	|	State of Residence; 1= VT resident, 3= NH resident, 4= MA resident, 5=NY resident, 6=Other, 0 = Unknown	|	integer	|	1	|	YES	|		|
|	OBSFLAG	|	OBSFLAG	|	Had an associated Observation Room revenue code (760 or 762); 1=Has associated Observation Room Revenue Code, 0= No associated observation room revenue code	|	integer	|	1	|	YES	|		|
|	AFLAG	|	AFLAG	|	ambulatory surgery' flag	|	integer	|	1	|	YES	|		|
|	UNIQ	|	UNIQ	|	Unique Record Number, for linking to revenue file	|	integer	|	8	|	NO	|		|


#### Hospital number

| **HNUM2** | **HOSP_DESC** | **Note** |
|-----------|---------------|----------|
| 1 | Northwestern Medical Center |  |
| 2 | North Country Hospital And Health Center |  |
| 3 | Northeastern Vermont Regional Hospital |  |
| 4 | Copley Hospital |  |
| 5 | University of Vermont Medical Center (as of 2014) | Fletcher Allen Health Care (until 2014) |
| 6 | Central Vermont Hospital |  |
| 8 | Rutland Regional Medical Center |  |
| 9 | Porter Medical Center |  |
| 10 | Gifford Memorial Hospital |  |
| 11 | Mount Ascutney Hospital And Health Center |  |
| 12 | Springfield Hospital |  |
| 14 | Grace Cottage Hospital |  |
| 15 | Brattleboro Memorial Hospital |  |
| 16 | Southwestern Vermont Medical Center |  |
| 17 | Fanny Allen Hospital (Prior To 1995) |  |
| 19 | Veterans Administration (Prior To 7/1/2006) |  |


#### Admission type

| **ATYPE** | **ADMIN_TYPE_DESC** |
|-----------|---------------------|
| 1 | Emergency |
| 2 | Urgent |
| 3 | Elective |
| 4 | Newborn |
| 5 | Trauma |
| 0 | Other, Missing or Unknown |


#### Admission source

| **ASOUR** | **ADMIN_SRC_DESC** | **Note** |
|-----------|--------------------|----------|
| 1 | TRANSFER FROM A HOSPITAL |  |
| 2 | TRANSFER FROM A SKILLED NURSING FACILITY |  |
| 3 | PHYSICIAN REFERRAL | DISCONTINUED 7/1/2010 |
| 4 | CLINICAL REFERRAL | DISCONTINUED 7/1/2010 |
| 3 | NON-HEALTH CARE FACILITY POINT OF ORIGIN | New 7/1/2010 |
| 4 | CLINIC OR DOCTOR'S OFFICE REFERRAL  | New 7/1/2010 |
| 5 | HMO REFERRAL |  |
| 6 | TRANSFER FROM ANOTHER HEALTH CARE FACILITY |  |
| 7 | EMERGENCY ROOM | DISCONTINUED 7/1/2010 |
| 8 | COURT/LAW ENFORCEMENT |  |
| 9 | INFO NOT AVAILABLE |  |
| 11 | NEWBORN--NORMAL DELIVERY | Discontinued 10/1/07 |
| 12 | NEWBORN--PREMATURE DELIVERY | Discontinued 10/1/07 |
| 13 | NEWBORN--SICK BABY | Discontinued 10/1/07 |
| 14 | NEWBORN--EXTRAMURAL BIRTH | Discontinued 10/1/07 |
| 15 | NEWBORN - BORN IN THIS HOSPITAL | New 10/1/07 |
| 16 | NEWBORN - BORN OUTSIDE THIS HOSPITAL | New 10/1/07 |
| 19 | NEWBORN - INFORMATION NOT AVAILABLE |  |
| 20 | TRANSFER FROM ANOTHER UNIT WITHIN THIS FACILITY | New 10/1/07 |
| 21 | TRANSFER FROM AMBULATORY SURGERY CENTER | New 10/1/07 |
| 22 | TRANSFER FROM HOSPICE IN HOSPICE PLAN/ PROGRAM |  |
| 0 | OTHER |  |


#### Age group

| **AGEGRP** | **AGE_GRP_DESC** |
| 1 | Under 1 |
| 2 | 1-17 |
| 3 | 18-24 |
| 4 | 25-29 |
| 5 | 30-34 |
| 6 | 35-39 |
| 7 | 40-44 |
| 8 | 45-49 |
| 9 | 50-54 |
| 10 | 55-59 |
| 11 | 60-64 |
| 12 | 65-69 |
| 13 | 70-74 |
| 14 | 75 and over |
| 15 | Unknown |


#### Discharge status

| **DSTAT** | **DSTAT_DESC** |  |
|-----------|----------------|--|
| 1 | TO ANOTHER ACUTE HOSPITAL |  |
| 2 | TO A SKILLED NURSING FACILITY |  |
| 3 | TO AN INTERMEDIATE CARE FACILITY |  |
| 4 | TO ANOTHER FACILITY |  |
| 5 | HOME - OWN OR FAMILY CARE |  |
| 6 | HOME - HOME HEALTH |  |
| 7 | AGAINST MEDICAL ADVICE |  |
| 8 | DIED |  |
| 9 | HOME, CARE OF HOME IV PROVIDER  | new in 2001 |
| 10 | TO SWING BED  | new in 2002 |
| 11 | TO COURT OR LAW ENFORCEMENT | New effective 10/1/09 |
| 12 | ADMITTED AS AN INPATIENT TO THIS HOSPITAL  | (Outpatient only) |
| 13 | STILL A PATIENT  | (Outpatient only) |
| 0 | MISSING |  |


#### Principal payment source

| **PPAY** |  **PPAY_DESC** |
|----------|----------------|
| 1 |  MEDICARE |
| 2 |  MEDICAID |
| 3 |  TITLE V |
| 4 |  OTHER GOVERNMENT |
| 5 |  WORKER'S COMPENSATION |
| 6 |  BLUE CROSS |
| 7 |  COMMERCIAL INSURANCE |
| 8 |  SELF PAY |
| 9 |  OTHER |
| 10 |  NO CHARGE |
| 11 |  CHAMPUS |
| 12 |  HMO |
| 0 |  MISSING OR INVALID |


#### Medicare Severity Diagnosis Related Groups (MS-DRGs)

| **MSDRG** |  **MDC_NO** |  **MSDRG_DESC** |  **MSDRG_M_S** |
|-----------|-------------|-----------------|----------------| 
| 1 |  Pre MDC 99 |  Heart transplant or implant of heart assist system w MCC. |  S  | 
| 2 |  Pre MDC 99 |  Heart transplant or implant of heart assist system w/o MCC. |  S  | 
| 3 |  Pre MDC 99 |  ECMO or trach w MV 96+ hrs or PDX exc face, mouth & neck w maj O.R |  S  | 
| 4 |  Pre MDC 99 |  Trach w MV 96+ hrs or PDX exc face, mouth & neck w/o maj O.R |  S  | 
| 5 |  Pre MDC 99 |  Liver transplant w MCC or intestinal transplant |  S  | 
| 6 |  Pre MDC 99 |  Liver transplant w/o MCC |  S  | 
| 7 |  Pre MDC 99 |  Lung transplant |  S  | 
| 8 |  Pre MDC 99 |  Simultaneous pancreas/kidney transplant |  S  | 
| 9 |  Pre MDC 99 |  Bone marrow transplant |  S  | 
| 10 |  Pre MDC 99 |  Pancreas transplant |  S  | 
| 11 |  Pre MDC 99 |  Tracheostomy for face,mouth & neck diagnoses w MCC  |  S  | 
| 12 |  Pre MDC 99 |  Tracheostomy for face,mouth & neck diagnoses w CC |  S  | 
| 13 |  Pre MDC 99 |  Tracheostomy for face,mouth & neck diagnoses w/o CC/MCC |  S  | 
| 14 |  Pre MDC 99 |  Allogeneic Bone Marrow Transplant |  S | 
| 15 |  Pre MDC 99 |  Autologous Bone Marrow Transplant |  S | 
| 20 |  1 |  Intracranial vascular procedures w PDX hemorrhage w MCC |  S  | 
| 21 |  1 |  Intracranial vascular procedures w PDX hemorrhage w CC |  S  | 
| 22 |  1 |  Intracranial vascular procedures w PDX hemorrhage w/o CC/MCC |  S  | 
| 23 |  1 |  Cranio w major dev impl/acute complex CNS PDX w MCC or chemo implant |  S  | 
| 24 |  1 |  Cranio w major dev impl/acute complex CNS PDX w/o MCC |  S  | 
| 25 |  1 |  Craniotomy & endovascular intracranial procedures w MCC |  S  | 
| 26 |  1 |  Craniotomy & endovascular intracranial procedures w CC |  S  | 
| 27 |  1 |  Craniotomy & endovascular intracranial procedures w/o CC/ MCC |  S  | 
| 28 |  1 |  Spinal procedures w MCC ..................  |  S  | 
| 29 |  1 |  Spinal procedures w CC or spinal neurostimulators |  S  | 
| 30 |  1 |  Spinal procedures w/o CC/MCC .........  |  S  | 
| 31 |  1 |  Ventricular shunt procedures w MCC  |  S  | 
| 32 |  1 |  Ventricular shunt procedures w CC ....  |  S  | 
| 33 |  1 |  Ventricular shunt procedures w/o CC/ MCC |  S  | 
| 34 |  1 |  Carotid artery stent procedure w MCC  |  S  | 
| 35 |  1 |  Carotid artery stent procedure w CC ..  |  S  | 
| 36 |  1 |  Carotid artery stent procedure w/o CC/MCC |  S  | 
| 37 |  1 |  Extracranial procedures w MCC .........  |  S  | 
| 38 |  1 |  Extracranial procedures w CC ............  |  S  | 
| 39 |  1 |  Extracranial procedures w/o CC/MCC  |  S  | 
| 40 |  1 |  Periph/cranial nerve & other nerv syst proc w MCC |  S  | 
| 41 |  1 |  Periph/cranial nerve & other nerv syst proc w CC or periph neurostim |  S  | 
| 42 |  1 |  Periph/cranial nerve & other nerv syst proc w/o CC/MCC |  S  | 
| 52 |  1 |  Spinal disorders & injuries w CC/MCC  |  M | 
| 53 |  1 |  Spinal disorders & injuries w/o CC/ MCC |  M | 
| 54 |  1 |  Nervous system neoplasms w MCC ...  |  M | 
| 55 |  1 |  Nervous system neoplasms w/o MCC  |  M | 
| 56 |  1 |  Degenerative nervous system disorders w MCC |  M | 
| 57 |  1 |  Degenerative nervous system disorders w/o MCC |  M | 
| 58 |  1 |  Multiple sclerosis & cerebellar ataxia w MCC |  M | 
| 59 |  1 |  Multiple sclerosis & cerebellar ataxia w CC |  M | 
| 60 |  1 |  Multiple sclerosis & cerebellar ataxia w/o CC/MCC |  M | 
| 61 |  1 |  Acute ischemic stroke w use of thrombolytic agent w MCC |  M | 
| 62 |  1 |  Acute ischemic stroke w use of thrombolytic agent w CC |  M | 
| 63 |  1 |  Acute ischemic stroke w use of thrombolytic agent w/o CC/MCC |  M | 
| 64 |  1 |  Intracranial hemorrhage or cerebral infarction w MCC |  M | 
| 65 |  1 |  Intracranial hemorrhage or cerebral infarction w CC |  M | 
| 66 |  1 |  Intracranial hemorrhage or cerebral infarction w/o CC/MCC |  M | 
| 67 |  1 |  Nonspecific cva & precerebral occlusion w/o infarct w MCC |  M | 
| 68 |  1 |  Nonspecific cva & precerebral occlusion w/o infarct w/o MCC |  M | 
| 69 |  1 |  Transient ischemia |  M | 
| 70 |  1 |  Nonspecific cerebrovascular disorders w MCC |  M | 
| 71 |  1 |  Nonspecific cerebrovascular disorders w CC |  M | 
| 72 |  1 |  Nonspecific cerebrovascular disorders w/o CC/MCC |  M | 
| 73 |  1 |  Cranial & peripheral nerve disorders w MCC |  M | 
| 74 |  1 |  Cranial & peripheral nerve disorders w/o MCC |  M | 
| 75 |  1 |  Viral meningitis w CC/MCC |  M | 
| 76 |  1 |  Viral meningitis w/o CC/MCC |  M | 
| 77 |  1 |  Hypertensive encephalopathy w MCC  |  M | 
| 78 |  1 |  Hypertensive encephalopathy w CC |  M | 
| 79 |  1 |  Hypertensive encephalopathy w/o CC/ MCC |  M | 
| 80 |  1 |  Nontraumatic stupor & coma w MCC  |  M | 
| 81 |  1 |  Nontraumatic stupor & coma w/o MCC |  M | 
| 82 |  1 |  Traumatic stupor & coma, coma >= 1 hr w MCC |  M | 
| 83 |  1 |  Traumatic stupor & coma, coma >= 1 hr w CC |  M | 
| 84 |  1 |  Traumatic stupor & coma, coma >= 1 hr w/o CC/MCC |  M | 
| 85 |  1 |  Traumatic stupor & coma, coma <1 hr w MCC |  M | 
| 86 |  1 |  Traumatic stupor & coma, coma <1 hr w CC |  M | 
| 87 |  1 |  Traumatic stupor & coma, coma <1 hr w/o CC/MCC  |  M | 
| 88 |  1 |  Concussion w MCC |  M | 
| 89 |  1 |  Concussion w CC |  M | 
| 90 |  1 |  Concussion w/o CC/MCC |  M | 
| 91 |  1 |  Other disorders of nervous system w MCC |  M | 
| 92 |  1 |  Other disorders of nervous system w CC |  M | 
| 93 |  1 |  Other disorders of nervous system w/o CC/MCC |  M | 
| 94 |  1 |  Bacterial & tuberculous infections of nervous system w MCC |  M | 
| 95 |  1 |  Bacterial & tuberculous infections of nervous system w CC |  M | 
| 96 |  1 |  Bacterial & tuberculous infections of nervous system w/o CC/MCC |  M | 
| 97 |  1 |  Non-bacterial infect of nervous sys exc viral meningitis w MCC |  M | 
| 98 |  1 |  Non-bacterial infect of nervous sys exc viral meningitis w CC  |  M | 
| 99 |  1 |  Non-bacterial infect of nervous sys exc viral meningitis w/o CC/MCC  |  M | 
| 100 |  1 |  Seizures w MCC |  M | 
| 101 |  1 |  Seizures w/o MCC |  M | 
| 102 |  1 |  Headaches w MCC |  M | 
| 103 |  1 |  Headaches w/o MCC |  M | 
| 113 |  2 |  Orbital procedures w CC/MCC  |  S | 
| 114 |  2 |  Orbital procedures w/o CC/MCC |  S | 
| 115 |  2 |  Extraocular procedures except orbit |  S | 
| 116 |  2 |  Intraocular procedures w CC/MCC |  S | 
| 117 |  2 |  Intraocular procedures w/o CC/MCC |  S | 
| 121 |  2 |  Acute major eye infections w CC/MCC  |  M | 
| 122 |  2 |  Acute major eye infections w/o CC/ MCC |  M | 
| 123 |  2 |  Neurological eye disorders |  M | 
| 124 |  2 |  Other disorders of the eye w MCC |  M | 
| 125 |  2 |  Other disorders of the eye w/o MCC |  M | 
| 129 |  3 |  Major head & neck procedures w CC/ MCC or major device |  S | 
| 130 |  3 |  Major head & neck procedures w/o CC/MCC |  S | 
| 131 |  3 |  Cranial/facial procedures w CC/MCC  |  S | 
| 132 |  3 |  Cranial/facial procedures w/o CC/ MCC |  S | 
| 133 |  3 |  Other ear, nose, mouth & throat O.R. procedures w CC/MCC |  S | 
| 134 |  3 |  Other ear, nose, mouth & throat O.R. procedures w/o CC/MCC |  S | 
| 135 |  3 |  Sinus & mastoid procedures w CC/ MCC |  S | 
| 136 |  3 |  Sinus & mastoid procedures w/o CC/ MCC |  S | 
| 137 |  3 |  Mouth procedures w CC/MCC |  S | 
| 138 |  3 |  Mouth procedures w/o CC/MCC |  S | 
| 139 |  3 |  Salivary gland procedures |  S | 
| 146 |  3 |  Ear, nose, mouth & throat malignancy w MCC |  M  | 
| 147 |  3 |  Ear, nose, mouth & throat malignancy w CC |  M  | 
| 148 |  3 |  Ear, nose, mouth & throat malignancy w/o CC/MCC |  M  | 
| 149 |  3 |  Dysequilibrium  |  M  | 
| 150 |  3 |  Epistaxis w MCC |  M  | 
| 151 |  3 |  Epistaxis w/o MCC  |  M  | 
| 152 |  3 |  Otitis media & URI w MCC |  M  | 
| 153 |  3 |  Otitis media & URI w/o MCC  |  M  | 
| 154 |  3 |  Nasal trauma & deformity w MCC  |  M  | 
| 155 |  3 |  Nasal trauma & deformity w CC |  M  | 
| 156 |  3 |  Nasal trauma & deformity w/o CC/ MCC |  M  | 
| 157 |  3 |  Dental & Oral Diseases w MCC |  M  | 
| 158 |  3 |  Dental & Oral Diseases w CC  |  M  | 
| 159 |  3 |  Dental & Oral Diseases w/o CC/MCC  |  M  | 
| 163 |  4 |  Major chest procedures w MCC |  S | 
| 164 |  4 |  Major chest procedures w CC |  S | 
| 165 |  4 |  Major chest procedures w/o CC/MCC  |  S | 
| 166 |  4 |  Other resp system O.R. procedures w MCC |  S | 
| 167 |  4 |  Other resp system O.R. procedures w CC |  S | 
| 168 |  4 |  Other resp system O.R. procedures w/o CC/MCC |  S | 
| 175 |  4 |  Pulmonary embolism w MCC |  M  | 
| 176 |  4 |  Pulmonary embolism w/o MCC |  M  | 
| 177 |  4 |  Respiratory infections & inflammations w MCC |  M  | 
| 178 |  4 |  Respiratory infections & inflammations w CC |  M  | 
| 179 |  4 |  Respiratory infections & inflammations w/o CC/MCC |  M  | 
| 180 |  4 |  Respiratory neoplasms w MCC |  M  | 
| 181 |  4 |  Respiratory neoplasms w CC  |  M  | 
| 182 |  4 |  Respiratory neoplasms w/o CC/MCC  |  M  | 
| 183 |  4 |  Major chest trauma w MCC |  M  | 
| 184 |  4 |  Major chest trauma w CC |  M  | 
| 185 |  4 |  Major chest trauma w/o CC/MCC |  M  | 
| 186 |  4 |  Pleural effusion w MCC  |  M  | 
| 187 |  4 |  Pleural effusion w CC |  M  | 
| 188 |  4 |  Pleural effusion w/o CC/MCC  |  M  | 
| 189 |  4 |  Pulmonary edema & respiratory failure  |  M  | 
| 190 |  4 |  Chronic obstructive pulmonary disease w MCC |  M  | 
| 191 |  4 |  Chronic obstructive pulmonary disease w CC |  M  | 
| 192 |  4 |  Chronic obstructive pulmonary disease w/o CC/MCC |  M  | 
| 193 |  4 |  Simple pneumonia & pleurisy w MCC  |  M  | 
| 194 |  4 |  Simple pneumonia & pleurisy w CC |  M  | 
| 195 |  4 |  Simple pneumonia & pleurisy w/o CC/ MCC |  M  | 
| 196 |  4 |  Interstitial lung disease w MCC |  M  | 
| 197 |  4 |  Interstitial lung disease w CC |  M  | 
| 198 |  4 |  Interstitial lung disease w/o CC/MCC  |  M  | 
| 199 |  4 |  Pneumothorax w MCC |  M  | 
| 200 |  4 |  Pneumothorax w CC |  M  | 
| 201 |  4 |  Pneumothorax w/o CC/MCC |  M  | 
| 202 |  4 |  Bronchitis & asthma w CC/MCC  |  M  | 
| 203 |  4 |  Bronchitis & asthma w/o CC/MCC  |  M  | 
| 204 |  4 |  Respiratory signs & symptoms  |  M  | 
| 205 |  4 |  Other respiratory system diagnoses w MCC |  M  | 
| 206 |  4 |  Other respiratory system diagnoses w/o MCC  |  M  | 
| 207 |  4 |  Respiratory system diagnosis w ventilator support 96+ hours |  M  | 
| 208 |  4 |  Respiratory system diagnosis w ventilator support 96 hours |  M  | 
| 215 |  5 |  Other heart assist system implant ......  |  S | 
| 216 |  5 |  Cardiac valve & oth maj cardiothoracic proc w card cath w MCC |  S | 
| 217 |  5 |  Cardiac valve & oth maj cardiothoracic proc w card cath w CC |  S | 
| 218 |  5 |  Cardiac valve & oth maj cardiothoracic proc w card cath w/o CC/MCC |  S | 
| 219 |  5 |  Cardiac valve & oth maj cardiothoracic proc w/o card cath w MCC |  S | 
| 220 |  5 |  Cardiac valve & oth maj cardiothoracic proc w/o card cath w CC |  S | 
| 221 |  5 |  Cardiac valve & oth maj cardiothoracic proc w/o card cath w/o CC/MCC |  S | 
| 222 |  5 |  Cardiac defib implant w cardiac cath w AMI/HF/shock w MCC |  S | 
| 223 |  5 |  Cardiac defib implant w cardiac cath w AMI/HF/shock w/o MCC  |  S | 
| 224 |  5 |  Cardiac defib implant w cardiac cath w/o AMI/HF/shock w MCC  |  S | 
| 225 |  5 |  Cardiac defib implant w cardiac cath w/o AMI/HF/shock w/o MCC |  S | 
| 226 |  5 |  Cardiac defibrillator implant w/o cardiac cath w MCC |  S | 
| 227 |  5 |  Cardiac defibrillator implant w/o cardiac cath w/o MCC |  S | 
| 228 |  5 |  Other cardiothoracic procedures w MCC |  S | 
| 229 |  5 |  Other cardiothoracic procedures w CC  |  S | 
| 230 |  5 |  Other cardiothoracic procedures w/o CC/MCC |  S | 
| 231 |  5 |  Coronary bypass w PTCA w MCC |  S | 
| 232 |  5 |  Coronary bypass w PTCA w/o MCC |  S | 
| 233 |  5 |  Coronary bypass w cardiac cath w MCC |  S | 
| 234 |  5 |  Coronary bypass w cardiac cath w/o MCC |  S | 
| 235 |  5 |  Coronary bypass w/o cardiac cath w MCC |  S | 
| 236 |  5 |  Coronary bypass w/o cardiac cath w/o MCC |  S | 
| 237 |  5 |  Major cardiovasc procedures w MCC or thoracic aortic anuerysm repair |  S | 
| 238 |  5 |  Major cardiovasc procedures w/o MCC |  S | 
| 239 |  5 |  Amputation for circ sys disorders exc upper limb & toe w MCC |  S | 
| 240 |  5 |  Amputation for circ sys disorders exc upper limb & toe w CC |  S | 
| 241 |  5 |  Amputation for circ sys disorders exc upper limb & toe w/o CC/MCC |  S | 
| 242 |  5 |  Permanent cardiac pacemaker implant w MCC |  S | 
| 243 |  5 |  Permanent cardiac pacemaker implant w CC |  S | 
| 244 |  5 |  Permanent cardiac pacemaker implant w/o CC/MCC |  S | 
| 245 |  5 |  AICD lead & generator procedures .....  |  S | 
| 246 |  5 |  Perc cardiovasc proc w drug-eluting stent w MCC or 4+ vessels/stents |  S | 
| 247 |  5 |  Perc cardiovasc proc w drug-eluting stent w/o MCC |  S | 
| 248 |  5 |  Perc cardiovasc proc w non-drug-eluting stent w MCC or 4+ ves/stents |  S | 
| 249 |  5 |  Perc cardiovasc proc w non-drug-eluting stent w/o MCC |  S | 
| 250 |  5 |  Perc cardiovasc proc w/o coronary artery stent or AMI w MCC |  S | 
| 251 |  5 |  Perc cardiovasc proc w/o coronary artery stent or AMI w/o MCC |  S | 
| 252 |  5 |  Other vascular procedures w MCC .....  |  S | 
| 253 |  5 |  Other vascular procedures w CC ........  |  S | 
| 254 |  5 |  Other vascular procedures w/o CC/ MCC |  S | 
| 255 |  5 |  Upper limb & toe amputation for circ system disorders w MCC |  S | 
| 256 |  5 |  Upper limb & toe amputation for circ system disorders w CC |  S | 
| 257 |  5 |  Upper limb & toe amputation for circ system disorders w/o CC/MCC |  S | 
| 258 |  5 |  Cardiac pacemaker device replacement w MCC |  S | 
| 259 |  5 |  Cardiac pacemaker device replacement w/o MCC |  S | 
| 260 |  5 |  Cardiac pacemaker revision except device replacement w MCC |  S | 
| 261 |  5 |  Cardiac pacemaker revision except device replacement w CC |  S | 
| 262 |  5 |  Cardiac pacemaker revision except device replacement w/o CC/MCC |  S | 
| 263 |  5 |  Vein ligation & stripping |  S | 
| 264 |  5 |  Other circulatory system O.R. procedures |  S | 
| 265 |  5 |  AICD Lead Procedures |  S | 
| 280 |  5 |  Acute myocardial infarction, discharged alive w MCC |  M | 
| 281 |  5 |  Acute myocardial infarction, discharged alive w CC |  M | 
| 282 |  5 |  Acute myocardia infarction, discharged alive w/o CC/MCC |  M | 
| 283 |  5 |  Acute myocardial infarction, expired w MCC |  M | 
| 284 |  5 |  Acute myocardial infarction, expired w CC |  M | 
| 285 |  5 |  Acute myocardial infarction, expired w/o CC/MCC |  M | 
| 286 |  5 |  Circulatory disorders except AMI, w card cath w MCC |  M | 
| 287 |  5 |  Circulatory disorders except AMI, w card cath w/o MCC |  M | 
| 288 |  5 |  Acute & subacute endocarditis w MCC |  M | 
| 289 |  5 |  Acute & subacute endocarditis w CC  |  M | 
| 290 |  5 |  Acute & subacute endocarditis w/o CC/MCC |  M | 
| 291 |  5 |  Heart failure & shock w MCC |  M | 
| 292 |  5 |  Heart failure & shock w CC |  M | 
| 293 |  5 |  Heart failure & shock w/o CC/MCC |  M | 
| 294 |  5 |  Deep vein thrombophlebitis w CC/ MCC |  M | 
| 295 |  5 |  Deep vein thrombophlebitis w/o CC/ MCC |  M | 
| 296 |  5 |  Cardiac arrest, unexplained w MCC  |  M | 
| 297 |  5 |  Cardiac arrest, unexplained w CC |  M | 
| 298 |  5 |  Cardiac arrest, unexplained w/o CC/ MCC |  M | 
| 299 |  5 |  Peripheral vascular disorders w MCC  |  M | 
| 300 |  5 |  Peripheral vascular disorders w CC |  M | 
| 301 |  5 |  Peripheral vascular disorders w/o CC/ MCC |  M | 
| 302 |  5 |  Atherosclerosis w MCC |  M | 
| 303 |  5 |  Atherosclerosis w/o MCC  |  M | 
| 304 |  5 |  Hypertension w MCC |  M | 
| 305 |  5 |  Hypertension w/o MCC  |  M | 
| 306 |  5 |  Cardiac congenital & valvular disorders w MCC |  M | 
| 307 |  5 |  Cardiac congenital & valvular disorders w/o MCC |  M | 
| 308 |  5 |  Cardiac arrhythmia & conduction disorders w MCC |  M | 
| 309 |  5 |  Cardiac arrhythmia & conduction disorders w CC |  M | 
| 310 |  5 |  Cardiac arrhythmia & conduction disorders w/o CC/MCC |  M | 
| 311 |  5 |  Angina pectoris  |  M | 
| 312 |  5 |  Syncope & collapse  |  M | 
| 313 |  5 |  Chest pain  |  M | 
| 314 |  5 |  Other circulatory system diagnoses w MCC |  M | 
| 315 |  5 |  Other circulatory system diagnoses w CC |  M | 
| 316 |  5 |  Other circulatory system diagnoses w/o CC/MCC |  M | 
| 326 |  6 |  Stomach, esophageal & duodenal proc w MCC |  S | 
| 327 |  6 |  Stomach, esophageal & duodenal proc w CC |  S | 
| 328 |  6 |  Stomach, esophageal & duodenal proc w/o CC/MCC |  S | 
| 329 |  6 |  Major small & large bowel procedures w MCC |  S | 
| 330 |  6 |  Major small & large bowel procedures w CC |  S | 
| 331 |  6 |  Major small & large bowel procedures w/o CC/MCC |  S | 
| 332 |  6 |  Rectal resection w MCC  |  S | 
| 333 |  6 |  Rectal resection w CC  |  S | 
| 334 |  6 |  Rectal resection w/o CC/MCC |  S | 
| 335 |  6 |  Peritoneal adhesiolysis w MCC |  S | 
| 336 |  6 |  Peritoneal adhesiolysis w CC  |  S | 
| 337 |  6 |  Peritoneal adhesiolysis w/o CC/MCC  |  S | 
| 338 |  6 |  Appendectomy w complicated principal diag w MCC |  S | 
| 339 |  6 |  Appendectomy w complicated principal diag w CC |  S | 
| 340 |  6 |  Appendectomy w complicated principal diag w/o CC/MCC |  S | 
| 341 |  6 |  Appendectomy w/o complicated principal diag w MCC |  S | 
| 342 |  6 |  Appendectomy w/o complicated principal diag w CC |  S | 
| 343 |  6 |  Appendectomy w/o complicated principal diag w/o CC/MCC |  S | 
| 344 |  6 |  Minor small & large bowel procedures w MCC |  S | 
| 345 |  6 |  Minor small & large bowel proceduresw CC  |  S | 
| 346 |  6 |  Minor small & large bowel procedures w/o CC/MCC |  S | 
| 347 |  6 |  Anal & stomal procedures w MCC |  S | 
| 348 |  6 |  Anal & stomal procedures w CC |  S | 
| 349 |  6 |  Anal & stomal procedures w/o CC/ MCC |  S | 
| 350 |  6 |  Inguinal & femoral hernia procedures w MCC |  S | 
| 351 |  6 |  Inguinal & femoral hernia procedures w CC |  S | 
| 352 |  6 |  Inguinal & femoral hernia procedures w/o CC/MCC |  S | 
| 353 |  6 |  Hernia procedures except inguinal & femoral w MCC |  S | 
| 354 |  6 |  Hernia procedures except inguinal & femoral w CC |  S | 
| 355 |  6 |  Hernia procedures except inguinal & femoral w/o CC/MCC |  S | 
| 356 |  6 |  Other digestive system O.R. procedures w MCC |  S | 
| 357 |  6 |  Other digestive system O.R. procedures w CC |  S | 
| 358 |  6 |  Other digestive system O.R. procedures w/o CC/MCC |  S | 
| 368 |  6 |  Major esophageal disorders w MCC  |  M | 
| 369 |  6 |  Major esophageal disorders w CC |  M | 
| 370 |  6 |  Major esophageal disorders w/o CC/ MCC |  M | 
| 371 |  6 |  Major gastrointestinal disorders & peritoneal infections w MCC |  M | 
| 372 |  6 |  Major gastrointestinal disorders & peritoneal infections w CC |  M | 
| 373 |  6 |  Major gastrointestinal disorders & peritoneal infections w/o CC/MCC |  M | 
| 374 |  6 |  Digestive malignancy w MCC  |  M | 
| 375 |  6 |  Digestive malignancy w CC  |  M | 
| 376 |  6 |  Digestive malignancy w/o CC/MCC |  M | 
| 377 |  6 |  G.I. hemorrhage w MCC |  M | 
| 378 |  6 |  G.I. hemorrhage w CC  |  M | 
| 379 |  6 |  G.I. hemorrhage w/o CC/MCC |  M | 
| 380 |  6 |  Complicated peptic ulcer w MCC  |  M | 
| 381 |  6 |  Complicated peptic ulcer w CC  |  M | 
| 382 |  6 |  Complicated peptic ulcer w/o CC/MCC  |  M | 
| 383 |  6 |  Uncomplicated peptic ulcer w MCC  |  M | 
| 384 |  6 |  Uncomplicated peptic ulcer w/o MCC  |  M | 
| 385 |  6 |  Inflammatory bowel disease w MCC |  M | 
| 386 |  6 |  Inflammatory bowel disease w CC  |  M | 
| 387 |  6 |  Inflammatory bowel disease w/o CC/ MCC |  M | 
| 388 |  6 |  G.I. obstruction w MCC |  M | 
| 389 |  6 |  G.I. obstruction w CC  |  M | 
| 390 |  6 |  G.I. obstruction w/o CC/MCC |  M | 
| 391 |  6 |  Esophagitis, gastroent & misc digest disorders w MCC |  M | 
| 392 |  6 |  Esophagitis, gastroent & misc digest disorders w/o MCC |  M | 
| 393 |  6 |  Other digestive system diagnoses w MCC |  M | 
| 394 |  6 |  Other digestive system diagnoses w CC |  M | 
| 395 |  6 |  Other digestive system diagnoses w/o CC/MCC |  M | 
| 405 |  7 |  Pancreas, liver & shunt procedures w MCC |  S | 
| 406 |  7 |  Pancreas, liver & shunt procedures w CC |  S | 
| 407 |  7 |  Pancreas, liver & shunt procedures w/o CC/MCC  |  S | 
| 408 |  7 |  Biliary tract proc except only cholecyst w or w/o c.d.e. w MCC |  S | 
| 409 |  7 |  Biliary tract proc except only cholecyst w or w/o c.d.e. w CC |  S | 
| 410 |  7 |  Biliary tract proc except only cholecyst w or w/o c.d.e. w/o CC/MCC |  S | 
| 411 |  7 |  Cholecystectomy w c.d.e. w MCC |  S | 
| 412 |  7 |  Cholecystectomy w c.d.e. w CC  |  S | 
| 413 |  7 |  Cholecystectomy w c.d.e. w/o CC/MCC  |  S | 
| 414 |  7 |  Cholecystectomy except by laparoscope w/o c.d.e. w MCC |  S | 
| 415 |  7 |  Cholecystectomy except by laparoscope w/o c.d.e. w CC |  S | 
| 416 |  7 |  Cholecystectomy except by laparoscope w/o c.d.e. w/o CC/MCC |  S | 
| 417 |  7 |  Laparoscopic cholecystectomy w/o c.d.e. w MCC |  S | 
| 418 |  7 |  Laparoscopic cholecystectomy w/o c.d.e. w CC |  S | 
| 419 |  7 |  Laparoscopic cholecystectomy w/o c.d.e. w/o CC/MCC |  S | 
| 420 |  7 |  Hepatobiliary diagnostic procedures w MCC |  S | 
| 421 |  7 |  Hepatobiliary diagnostic procedures w CC |  S | 
| 422 |  7 |  Hepatobiliary diagnostic procedures w/o CC/MCC |  S | 
| 423 |  7 |  Other hepatobiliary or pancreas O.R. procedures w MCC |  S | 
| 424 |  7 |  Other hepatobiliary or pancreas O.R. procedures w CC |  S | 
| 425 |  7 |  Other hepatobiliary or pancreas O.R. procedures w/o CC/MCC |  S | 
| 432 |  7 |  Cirrhosis & alcoholic hepatitis w MCC  |  M  | 
| 433 |  7 |  Cirrhosis & alcoholic hepatitis w CC  |  M  | 
| 434 |  7 |  Cirrhosis & alcoholic hepatitis w/o CC/ MCC |  M  | 
| 435 |  7 |  Malignancy of hepatobiliary system or pancreas w MCC |  M  | 
| 436 |  7 |  Malignancy of hepatobiliary system or pancreas w CC |  M  | 
| 437 |  7 |  Malignancy of hepatobiliary system or pancreas w/o CC/MCC |  M  | 
| 438 |  7 |  Disorders of pancreas except malignancy w MCC |  M  | 
| 439 |  7 |  Disorders of pancreas except malignancy w CC |  M  | 
| 440 |  7 |  Disorders of pancreas except malignancy w/o CC/MCC |  M  | 
| 441 |  7 |  Disorders of liver except malig,cirr,alchepa w MCC  |  M  | 
| 442 |  7 |  Disorders of liver except malig,cirr,alchepa w CC  |  M  | 
| 443 |  7 |  Disorders of liver except malig,cirr,alchepa w/o CC/MCC  |  M  | 
| 444 |  7 |  Disorders of the biliary tract w MCC |  M  | 
| 445 |  7 |  Disorders of the biliary tract w CC |  M  | 
| 446 |  7 |  Disorders of the biliary tract w/o CC/ MCC |  M  | 
| 453 |  8 |  Combined anterior/posterior spinal fusion w MCC |  S | 
| 454 |  8 |  Combined anterior/posterior spinal fusion w CC |  S | 
| 455 |  8 |  Combined anterior/posterior spinal fusion w/o CC/MCC |  S | 
| 456 |  8 |  Spinal fus exc cerv w spinal curv/ malig/infec or 9+ fus w MCC |  S | 
| 457 |  8 |  Spinal fus exc cerv w spinal curv/ malig/infec or 9+ fus w CC |  S | 
| 458 |  8 |  Spinal fus exc cerv w spinal curv/ malig/infec or 9+ fus w/o CC/MCC |  S | 
| 459 |  8 |  Spinal fusion except cervical w MCC  |  S | 
| 460 |  8 |  Spinal fusion except cervical w/o MCC  |  S | 
| 461 |  8 |  Bilateral or multiple major joint procs of lower extremity w MCC  |  S | 
| 462 |  8 |  Bilateral or multiple major joint procs of lower extremity w/o MCC |  S | 
| 463 |  8 |  Wnd debrid & skn grft exc hand, for musculo-conn tiss dis w MCC |  S | 
| 464 |  8 |  Wnd debrid & skn grft exc hand, for musculo-conn tiss dis w CC |  S | 
| 465 |  8 |  Wnd debrid & skn grft exc hand, for musculo-conn tiss dis w/o CC/MCC |  S | 
| 466 |  8 |  Revision of hip or knee replacement w MCC |  S | 
| 467 |  8 |  Revision of hip or knee replacement w CC |  S | 
| 468 |  8 |  Revision of hip or knee replacement w/o CC/MCC |  S | 
| 469 |  8 |  Major joint replacement or reattachment of lower extremity w MCC |  S | 
| 470 |  8 |  Major joint replacement or reattachment of lower extremity w/o MCC |  S | 
| 471 |  8 |  Cervical spinal fusion w MCC  |  S | 
| 472 |  8 |  Cervical spinal fusion w CC  |  S | 
| 473 |  8 |  Cervical spinal fusion w/o CC/MCC  |  S | 
| 474 |  8 |  Amputation for musculoskeletal sys & conn tissue dis w MCC |  S | 
| 475 |  8 |  Amputation for musculoskeletal sys & conn tissue dis w CC |  S | 
| 476 |  8 |  Amputation for musculoskeletal sys & conn tissue dis w/o CC/MCC |  S | 
| 477 |  8 |  Biopsies of musculoskeletal system & connective tissue w MCC |  S | 
| 478 |  8 |  Biopsies of musculoskeletal system & connective tissue w CC |  S | 
| 479 |  8 |  Biopsies of musculoskeletal system & connective tissue w/o CC/MCC |  S | 
| 480 |  8 |  Hip & femur procedures except major joint w MCC |  S | 
| 481 |  8 |  Hip & femur procedures except major joint w CC |  S | 
| 482 |  8 |  Hip & femur procedures except major joint w/o CC/MCC |  S | 
| 483 |  8 |  Major joint & limb reattachment proc of upper extremity w CC/MCC |  S | 
| 484 |  8 |  Major joint & limb reattachment proc of upper extremity w/o CC/MCC |  S | 
| 485 |  8 |  Knee procedures w pdx of infection w MCC |  S | 
| 486 |  8 |  Knee procedures w pdx of infection w CC |  S | 
| 487 |  8 |  Knee procedures w pdx of infection w/o CC/MCC |  S | 
| 488 |  8 |  Knee procedures w/o pdx of infection w CC/MCC |  S | 
| 489 |  8 |  Knee procedures w/o pdx of infection w/o CC/MCC |  S | 
| 490 |  8 |  Back & neck proc exc spinal fusion w CC/MCC or disc device/neurostim |  S | 
| 491 |  8 |  Back & neck proc exc spinal fusion w/ o CC/MCC |  S | 
| 492 |  8 |  Lower extrem & humer proc except hip,foot,femur w MCC |  S | 
| 493 |  8 |  Lower extrem & humer proc except hip,foot,femur w CC |  S | 
| 494 |  8 |  Lower extrem & humer proc except hip,foot,femur w/o CC/MCC |  S | 
| 495 |  8 |  Local excision & removal int fix devices exc hip & femur w MCC |  S | 
| 496 |  8 |  Local excision & removal int fix devices exc hip & femur w CC |  S | 
| 497 |  8 |  Local excision & removal int fix devices exc hip & femur w/o CC/MCC |  S | 
| 498 |  8 |  Local excision & removal int fix devices of hip & femur w CC/MCC |  S | 
| 499 |  8 |  Local excision & removal int fix devices of hip & femur w/o CC/MCC |  S | 
| 500 |  8 |  Soft tissue procedures w MCC |  S | 
| 501 |  8 |  Soft tissue procedures w CC |  S | 
| 502 |  8 |  Soft tissue procedures w/o CC/MCC |  S | 
| 503 |  8 |  Foot procedures w MCC |  S | 
| 504 |  8 |  Foot procedures w CC  |  S | 
| 505 |  8 |  Foot procedures w/o CC/MCC |  S | 
| 506 |  8 |  Major thumb or joint procedures |  S | 
| 507 |  8 |  Major shoulder or elbow joint procedures w CC/MCC |  S | 
| 508 |  8 |  Major shoulder or elbow joint procedures w/o CC/MCC |  S | 
| 509 |  8 |  Arthroscopy |  S | 
| 510 |  8 |  Shoulder,elbow or forearm proc,exc major joint proc w MCC |  S | 
| 511 |  8 |  Shoulder,elbow or forearm proc,exc major joint proc w CC  |  S | 
| 512 |  8 |  Shoulder,elbow or forearm proc,exc major joint proc w/o CC/MCC |  S | 
| 513 |  8 |  Hand or wrist proc, except major thumb or joint proc w CC/MCC |  S | 
| 514 |  8 |  Hand or wrist proc, except major thumb or joint proc w/o CC/MCC |  S | 
| 515 |  8 |  Other musculoskelet sys & conn tiss O.R. proc w MCC |  S | 
| 516 |  8 |  Other musculoskelet sys & conn tiss O.R. proc w CC |  S | 
| 517 |  8 |  Other musculoskelet sys & conn tiss O.R. proc w/o CC/MCC |  S | 
| 533 |  8 |  Fractures of femur w MCC |  M | 
| 534 |  8 |  Fractures of femur w/o MCC |  M | 
| 535 |  8 |  Fractures of hip & pelvis w MCC  |  M | 
| 536 |  8 |  Fractures of hip & pelvis w/o MCC |  M | 
| 537 |  8 |  Sprains, strains, & dislocations of hip, pelvis & thigh w CC/MCC |  M | 
| 538 |  8 |  Sprains, strains, & dislocations of hip, pelvis & thigh w/o CC/MCC |  M | 
| 539 |  8 |  Osteomyelitis w MCC  |  M | 
| 540 |  8 |  Osteomyelitis w CC |  M | 
| 541 |  8 |  Osteomyelitis w/o CC/MCC |  M | 
| 542 |  8 |  Pathological fractures & musculoskelet & conn tiss malig w MCC |  M | 
| 543 |  8 |  Pathological fractures & musculoskelet & conn tiss malig w CC |  M | 
| 544 |  8 |  Pathological fractures & musculoskelet & conn tiss malig w/o CC/MCC |  M | 
| 545 |  8 |  Connective tissue disorders w MCC |  M | 
| 546 |  8 |  Connective tissue disorders w CC |  M | 
| 547 |  8 |  Connective tissue disorders w/o CC/ MCC |  M | 
| 548 |  8 |  Septic arthritis w MCC .  |  M | 
| 549 |  8 |  Septic arthritis w CC  |  M | 
| 550 |  8 |  Septic arthritis w/o CC/MCC |  M | 
| 551 |  8 |  Medical back problems w MCC |  M | 
| 552 |  8 |  Medical back problems w/o MCC  |  M | 
| 553 |  8 |  Bone diseases & arthropathies w MCC |  M | 
| 554 |  8 |  Bone diseases & arthropathies w/o MCC |  M | 
| 555 |  8 |  Signs & symptoms of musculoskeletal system & conn tissue w MCC |  M | 
| 556 |  8 |  Signs & symptoms of musculoskeletal system & conn tissue w/o MCC |  M | 
| 557 |  8 |  Tendonitis, myositis & bursitis w MCC  |  M | 
| 558 |  8 |  Tendonitis, myositis & bursitis w/o MCC |  M | 
| 559 |  8 |  Aftercare, musculoskeletal system & connective tissue w MCC |  M | 
| 560 |  8 |  Aftercare, musculoskeletal system & connective tissue w CC |  M | 
| 561 |  8 |  Aftercare, musculoskeletal system & connective tissue w/o CC/MCC |  M | 
| 562 |  8 |  Fx, sprn, strn & disl except femur, hip, pelvis & thigh w MCC |  M | 
| 563 |  8 |  Fx, sprn, strn & disl except femur, hip, pelvis & thigh w/o MCC |  M | 
| 564 |  8 |  Other musculoskeletal sys & connective tissue diagnoses w MCC |  M | 
| 565 |  8 |  Other musculoskeletal sys & connective tissue diagnoses w CC |  M | 
| 566 |  8 |  Other musculoskeletal sys & connective tissue diagnoses w/o CC/MCC |  M | 
| 573 |  9 |  Skin graft &/or debrid for skn ulcer or cellulitis w MCC |  S | 
| 574 |  9 |  Skin graft &/or debrid for skn ulcer or cellulitis w CC |  S | 
| 575 |  9 |  Skin graft &/or debrid for skn ulcer or cellulitis w/o CC/MCC |  S | 
| 576 |  9 |  Skin graft &/or debrid exc for skin ulcer or cellulitis w MCC |  S | 
| 577 |  9 |  Skin graft &/or debrid exc for skin ulcer or cellulitis w CC |  S | 
| 578 |  9 |  Skin graft &/or debrid exc for skin ulcer or cellulitis w/o CC/MCC |  S | 
| 579 |  9 |  Other skin, subcut tiss & breast proc w MCC |  S | 
| 580 |  9 |  Other skin, subcut tiss & breast proc w CC |  S | 
| 581 |  9 |  Other skin, subcut tiss & breast proc w/o CC/MCC |  S | 
| 582 |  9 |  Mastectomy for malignancy w CC/ MCC |  S | 
| 583 |  9 |  Mastectomy for malignancy w/o CC/ MCC |  S | 
| 584 |  9 |  Breast biopsy, local excision & other breast procedures w CC/MCC |  S | 
| 585 |  9 |  Breast biopsy, local excision & other breast procedures w/o CC/MCC |  S | 
| 592 |  9 |  Skin ulcers w MCC |  M | 
| 593 |  9 |  Skin ulcers w CC  |  M | 
| 594 |  9 |  Skin ulcers w/o CC/MCC  |  M | 
| 595 |  9 |  Major skin disorders w MCC  |  M | 
| 596 |  9 |  Major skin disorders w/o MCC  |  M | 
| 597 |  9 |  Malignant breast disorders w MCC  |  M | 
| 598 |  9 |  Malignant breast disorders w CC |  M | 
| 599 |  9 |  Malignant breast disorders w/o CC/ MCC |  M | 
| 600 |  9 |  Non-malignant breast disorders w CC/ MCC |  M | 
| 601 |  9 |  Non-malignant breast disorders w/o CC/MCC |  M | 
| 602 |  9 |  Cellulitis w MCC  |  M | 
| 603 |  9 |  Cellulitis w/o MCC.  |  M | 
| 604 |  9 |  Trauma to the skin, subcut tiss & breast w MCC |  M | 
| 605 |  9 |  Trauma to the skin, subcut tiss & breast w/o MCC |  M | 
| 606 |  9 |  Minor skin disorders w MCC  |  M | 
| 607 |  9 |  Minor skin disorders w/o MCC |  M | 
| 614 |  10 |  Adrenal & pituitary procedures w CC/ MCC |  S | 
| 615 |  10 |  Adrenal & pituitary procedures w/o CC/MCC |  S | 
| 616 |  10 |  Amputat of lower limb for endocrine,nutrit,& metabol dis w MCC |  S | 
| 617 |  10 |  Amputat of lower limb for endocrine,nutrit,& metabol dis w CC |  S | 
| 618 |  10 |  Amputat of lower limb for endocrine,nutrit,& metabol dis w/o CC/MCC |  S | 
| 619 |  10 |  O.R. procedures for obesity w MCC  |  S | 
| 620 |  10 |  O.R. procedures for obesity w CC  |  S | 
| 621 |  10 |  O.R. procedures for obesity w/o CC/ MCC |  S | 
| 622 |  10 |  Skin grafts & wound debrid for endoc, nutrit & metab dis w MCC |  S | 
| 623 |  10 |  Skin grafts & wound debrid for endoc, nutrit & metab dis w CC |  S | 
| 624 |  10 |  Skin grafts & wound debrid for endoc, nutrit & metab dis w/o CC/MCC |  S | 
| 625 |  10 |  Thyroid, parathyroid & thyroglossal procedures w MCC |  S | 
| 626 |  10 |  Thyroid, parathyroid & thyroglossal procedures w CC |  S | 
| 627 |  10 |  Thyroid, parathyroid & thyroglossal procedures w/o CC/MCC |  S | 
| 628 |  10 |  Other endocrine, nutrit & metab O.R. proc w MCC |  S | 
| 629 |  10 |  Other endocrine, nutrit & metab O.R. proc w CC |  S | 
| 630 |  10 |  Other endocrine, nutrit & metab O.R. proc w/o CC/MCC |  S | 
| 637 |  10 |  Diabetes w MCC |  M | 
| 638 |  10 |  Diabetes w CC |  M | 
| 639 |  10 |  Diabetes w/o CC/MCC  |  M | 
| 640 |  10 |  Nutritional & misc metabolic disorders w MCC |  M | 
| 641 |  10 |  Nutritional & misc metabolic disorders w/o MCC |  M | 
| 642 |  10 |  Inborn errors of metabolism |  M | 
| 643 |  10 |  Endocrine disorders w MCC  |  M | 
| 644 |  10 |  Endocrine disorders w CC |  M | 
| 645 |  10 |  Endocrine disorders w/o CC/MCC |  M | 
| 652 |  11 |  Kidney transplant |  S | 
| 653 |  11 |  Major bladder procedures w MCC  |  S | 
| 654 |  11 |  Major bladder procedures w CC |  S | 
| 655 |  11 |  Major bladder procedures w/o CC/ MCC |  S | 
| 656 |  11 |  Kidney & ureter procedures for neoplasm w MCC |  S | 
| 657 |  11 |  Kidney & ureter procedures for neoplasm w CC |  S | 
| 658 |  11 |  Kidney & ureter procedures for neoplasm w/o CC/MCC |  S | 
| 659 |  11 |  Kidney & ureter procedures for nonneoplasm w MCC |  S | 
| 660 |  11 |  Kidney & ureter procedures for non-neoplasm w CC |  S | 
| 661 |  11 |  Kidney & ureter procedures for non-neoplasm w/o CC/MCC |  S | 
| 662 |  11 |  Minor bladder procedures w MCC |  S | 
| 663 |  11 |  Minor bladder procedures w CC  |  S | 
| 664 |  11 |  Minor bladder procedures w/o CC/ MCC |  S | 
| 665 |  11 |  Prostatectomy w MCC  |  S | 
| 666 |  11 |  Prostatectomy w CC  |  S | 
| 667 |  11 |  Prostatectomy w/o CC/MCC |  S | 
| 668 |  11 |  Transurethral procedures w MCC  |  S | 
| 669 |  11 |  Transurethral procedures w CC  |  S | 
| 670 |  11 |  Transurethral procedures w/o CC/ MCC |  S | 
| 671 |  11 |  Urethral procedures w CC/MCC  |  S | 
| 672 |  11 |  Urethral procedures w/o CC/MCC  |  S | 
| 673 |  11 |  Other kidney & urinary tract procedures w MCC |  S | 
| 674 |  11 |  Other kidney & urinary tract procedures w CC |  S | 
| 675 |  11 |  Other kidney & urinary tract procedures w/o CC/MCC |  S | 
| 682 |  11 |  Renal failure w MCC |  M  | 
| 683 |  11 |  Renal failure w CC |  M  | 
| 684 |  11 |  Renal failure w/o CC/MCC  |  M  | 
| 685 |  11 |  Admit for renal dialysis |  M  | 
| 686 |  11 |  Kidney & urinary tract neoplasms w MCC |  M  | 
| 687 |  11 |  Kidney & urinary tract neoplasms w CC |  M  | 
| 688 |  11 |  Kidney & urinary tract neoplasms w/o CC/MCC |  M  | 
| 689 |  11 |  Kidney & urinary tract infections w MCC |  M  | 
| 690 |  11 |  Kidney & urinary tract infections w/o MCC |  M  | 
| 691 |  11 |  Urinary stones w esw lithotripsy w CC/MCC |  M  | 
| 692 |  11 |  Urinary stones w esw lithotripsy w/o CC/MCC |  M  | 
| 693 |  11 |  Urinary stones w/o esw lithotripsy w MCC |  M  | 
| 694 |  11 |  Urinary stones w/o esw lithotripsy w/o MCC |  M  | 
| 695 |  11 |  Kidney & urinary tract signs & symptoms w MCC |  M  | 
| 696 |  11 |  Kidney & urinary tract signs & symptoms w/o MCC |  M  | 
| 697 |  11 |  Urethral stricture ..................................  |  M  | 
| 698 |  11 |  Other kidney & urinary tract diagnoses w MCC |  M  | 
| 699 |  11 |  Other kidney & urinary tract diagnoses w CC |  M  | 
| 700 |  11 |  Other kidney & urinary tract diagnoses w/o CC/MCC |  M  | 
| 707 |  12 |  Major male pelvic procedures w CC/ MCC |  S | 
| 708 |  12 |  Major male pelvic procedures w/o CC/ MCC |  S | 
| 709 |  12 |  Penis procedures w CC/MCC |  S | 
| 710 |  12 |  Penis procedures w/o CC/MCC  |  S | 
| 711 |  12 |  Testes procedures w CC/MCC  |  S | 
| 712 |  12 |  Testes procedures w/o CC/MCC  |  S | 
| 713 |  12 |  Transurethral prostatectomy w CC/ MCC |  S | 
| 714 |  12 |  Transurethral prostatectomy w/o CC/ MCC |  S | 
| 715 |  12 |  Other male reproductive system O.R. proc for malignancy w CC/MCC |  S | 
| 716 |  12 |  Other male reproductive system O.R. proc for malignancy w/o CC/MCC |  S | 
| 717 |  12 |  Other male reproductive system O.R. proc exc malignancy w CC/MCC |  S | 
| 718 |  12 |  Other male reproductive system O.R. proc exc malignancy w/o CC/MCC |  S | 
| 722 |  12 |  Malignancy, male reproductive system w MCC |  M | 
| 723 |  12 |  Malignancy, male reproductive system w CC |  M | 
| 724 |  12 |  Malignancy, male reproductive system w/o CC/MCC |  M | 
| 725 |  12 |  Benign prostatic hypertrophy w MCC  |  M | 
| 726 |  12 |  Benign prostatic hypertrophy w/o MCC |  M | 
| 727 |  12 |  Inflammation of the male reproductive system w MCC |  M | 
| 728 |  12 |  Inflammation of the male reproductive system w/o MCC |  M | 
| 729 |  12 |  Other male reproductive system diagnoses w CC/MCC |  M | 
| 730 |  12 |  Other male reproductive system diagnoses w/o CC/MCC |  M | 
| 734 |  13 |  Pelvic evisceration, rad hysterectomy & rad vulvectomy w CC/MCC  |  S | 
| 735 |  13 |  Pelvic evisceration, rad hysterectomy & rad vulvectomy w/o CC/MCC |  S | 
| 736 |  13 |  Uterine & adnexa proc for ovarian or adnexal malignancy w MCC |  S | 
| 737 |  13 |  Uterine & adnexa proc for ovarian or adnexal malignancy w CC |  S | 
| 738 |  13 |  Uterine & adnexa proc for ovarian or adnexal malignancy w/o CC/MCC |  S | 
| 739 |  13 |  Uterine,adnexa proc for non-ovarian/ adnexal malig w MCC |  S | 
| 740 |  13 |  Uterine,adnexa proc for non-ovarian/ adnexal malig w CC |  S | 
| 741 |  13 |  Uterine,adnexa proc for non-ovarian/ adnexal malig w/o CC/MCC |  S | 
| 742 |  13 |  Uterine & adnexa proc for non-malignancy w CC/MCC |  S | 
| 743 |  13 |  Uterine & adnexa proc for non-malignancy w/o CC/MCC |  S | 
| 744 |  13 |  D&C, conization, laparascopy & tubal interruption w CC/MCC |  S | 
| 745 |  13 |  D&C, conization, laparascopy & tubal interruption w/o CC/MCC |  S | 
| 746 |  13 |  Vagina, cervix & vulva procedures w CC/MCC |  S | 
| 747 |  13 |  Vagina, cervix & vulva procedures w/o CC/MCC |  S | 
| 748 |  13 |  Female reproductive system reconstructive procedures |  S | 
| 749 |  13 |  Other female reproductive system O.R. procedures w CC/MCC |  S | 
| 750 |  13 |  Other female reproductive system O.R. procedures w/o CC/MCC |  S | 
| 754 |  13 |  Malignancy, female reproductive system w MCC |  M | 
| 755 |  13 |  Malignancy, female reproductive system w CC |  M | 
| 756 |  13 |  Malignancy, female reproductive system w/o CC/MCC |  M | 
| 757 |  13 |  Infections, female reproductive system w MCC |  M | 
| 758 |  13 |  Infections, female reproductive system w CC |  M | 
| 759 |  13 |  Infections, female reproductive system w/o CC/MCC |  M | 
| 760 |  13 |  Menstrual & other female reproductive system disorders w CC/MCC |  M | 
| 761 |  13 |  Menstrual & other female reproductive system disorders w/o CC/MCC |  M | 
| 765 |  14 |  Cesarean section w CC/MCC .............  |  S | 
| 766 |  14 |  Cesarean section w/o CC/MCC ..........  |  S | 
| 767 |  14 |  Vaginal delivery w sterilization &/or D&C |  S | 
| 768 |  14 |  Vaginal delivery w O.R. proc except steril &/or D&C |  S | 
| 769 |  14 |  Postpartum & post abortion diagnoses w O.R. procedure |  S | 
| 770 |  14 |  Abortion w D&C, aspiration curettage or hysterotomy |  S | 
| 774 |  14 |  Vaginal delivery w complicating diagnoses |  M | 
| 775 |  14 |  Vaginal delivery w/o complicating diagnoses |  M | 
| 776 |  14 |  Postpartum & post abortion diagnoses w/o O.R. procedure |  M | 
| 777 |  14 |  Ectopic pregnancy  |  M | 
| 778 |  14 |  Threatened abortion  |  M | 
| 779 |  14 |  Abortion w/o D&C  |  M | 
| 780 |  14 |  False labor |  M | 
| 781 |  14 |  Other antepartum diagnoses w medical complications |  M | 
| 782 |  14 |  Other antepartum diagnoses w/o medical complications |  M | 
| 789 |  15 |  Neonates, died or transferred to another acute care facility |  M | 
| 790 |  15 |  Extreme immaturity or respiratory distress syndrome, neonate |  M | 
| 791 |  15 |  Prematurity w major problems ............  |  M | 
| 792 |  15 |  Prematurity w/o major problems .........  |  M | 
| 793 |  15 |  Full term neonate w major problems ..  |  M | 
| 794 |  15 |  Neonate w other significant problems  |  M | 
| 795 |  15 |  Normal newborn  |  M | 
| 799 |  16 |  Splenectomy w MCC  |  S | 
| 800 |  16 |  Splenectomy w CC  |  S | 
| 801 |  16 |  Splenectomy w/o CC/MCC |  S | 
| 802 |  16 |  Other O.R. proc of the blood & blood forming organs w MCC |  S | 
| 803 |  16 |  Other O.R. proc of the blood & blood forming organs w CC |  S | 
| 804 |  16 |  Other O.R. proc of the blood & blood forming organs w/o CC/MCC |  S | 
| 808 |  16 |  Major hematol/immun diag exc sickle cell crisis & coagul w MCC |  M | 
| 809 |  16 |  Major hematol/immun diag exc sickle cell crisis & coagul w CC |  M | 
| 810 |  16 |  Major hematol/immun diag exc sickle cell crisis & coagul w/o CC/MCC |  M | 
| 811 |  16 |  Red blood cell disorders w MCC |  M | 
| 812 |  16 |  Red blood cell disorders w/o MCC |  M | 
| 813 |  16 |  Coagulation disorders  |  M | 
| 814 |  16 |  Reticuloendothelial & immunity disorders w MCC |  M | 
| 815 |  16 |  Reticuloendothelial & immunity disorders w CC |  M | 
| 816 |  16 |  Reticuloendothelial & immunity disorders w/o CC/MCC |  M | 
| 820 |  17 |  Lymphoma & leukemia w major O.R. procedure w MCC |  S | 
| 821 |  17 |  Lymphoma & leukemia w major O.R. procedure w CC |  S | 
| 822 |  17 |  Lymphoma & leukemia w major O.R. procedure w/o CC/MCC |  S | 
| 823 |  17 |  Lymphoma & non-acute leukemia w other O.R. proc w MCC |  S | 
| 824 |  17 |  Lymphoma & non-acute leukemia w other O.R. proc w CC |  S | 
| 825 |  17 |  Lymphoma & non-acute leukemia w other O.R. proc w/o CC/MCC |  S | 
| 826 |  17 |  Myeloprolif disord or poorly diff neopl w maj O.R. proc w MCC  |  S | 
| 827 |  17 |  Myeloprolif disord or poorly diff neopl w maj O.R. proc w CC |  S | 
| 828 |  17 |  Myeloprolif disord or poorly diff neopl w maj O.R. proc w/o CC/MCC |  S | 
| 829 |  17 |  Myeloprolif disord or poorly diff neopl w other O.R. proc w CC/MCC |  S | 
| 830 |  17 |  Myeloprolif disord or poorly diff neopl w other O.R. proc w/o CC/MCC |  S | 
| 834 |  17 |  Acute leukemia w/o major O.R. procedure w MCC |  M | 
| 835 |  17 |  Acute leukemia w/o major O.R. procedure w CC |  M | 
| 836 |  17 |  Acute leukemia w/o major O.R. procedure w/o CC/MCC |  M | 
| 837 |  17 |  Chemo w acute leukemia as sdx or w high dose chemo agent w MCC |  M | 
| 838 |  17 |  Chemo w acute leukemia as sdx w CC or high dose chemo agent |  M | 
| 839 |  17 |  Chemo w acute leukemia as sdx w/o CC/MCC |  M | 
| 840 |  17 |  Lymphoma & non-acute leukemia w MCC |  M | 
| 841 |  17 |  Lymphoma & non-acute leukemia w CC |  M | 
| 842 |  17 |  Lymphoma & non-acute leukemia w/o CC/MCC |  M | 
| 843 |  17 |  Other myeloprolif dis or poorly diff neopl diag w MCC |  M | 
| 844 |  17 |  Other myeloprolif dis or poorly diff neopl diag w CC |  M | 
| 845 |  17 |  Other myeloprolif dis or poorly diff neopl diag w/o CC/MCC |  M | 
| 846 |  17 |  Chemotherapy w/o acute leukemia as secondary diagnosis w MCC |  M | 
| 847 |  17 |  Chemotherapy w/o acute leukemia as secondary diagnosis w CC |  M | 
| 848 |  17 |  Chemotherapy w/o acute leukemia as secondary diagnosis w/o CC/MCC |  M | 
| 849 |  17 |  Radiotherapy .......................................  |  M | 
| 853 |  18 |  Infectious & parasitic diseases w O.R. procedure w MCC |  S | 
| 854 |  18 |  Infectious & parasitic diseases w O.R. procedure w CC |  S | 
| 855 |  18 |  Infectious & parasitic diseases w O.R. procedure w/o CC/MCC |  S | 
| 856 |  18 |  Postoperative or post-traumatic infections w O.R. proc w MCC |  S | 
| 857 |  18 |  Postoperative or post-traumatic infections w O.R. proc w CC |  S | 
| 858 |  18 |  Postoperative or post-traumatic infections w O.R. proc w/o CC/MCC |  S | 
| 862 |  18 |  Postoperative & post-traumatic infections w MCC |  M | 
| 863 |  18 |  Postoperative & post-traumatic infections w/o MCC |  M | 
| 864 |  18 |  Fever of unknown origin  |  M | 
| 865 |  18 |  Viral illness w MCC |  M | 
| 866 |  18 |  Viral illness w/o MCC  |  M | 
| 867 |  18 |  Other infectious & parasitic diseases diagnoses w MCC |  M | 
| 868 |  18 |  Other infectious & parasitic diseases diagnoses w CC |  M | 
| 869 |  18 |  Other infectious & parasitic diseases diagnoses w/o CC/MCC |  M | 
| 870 |  18 |  Septicemia w MV 96+ hours ...............  |  M | 
| 871 |  18 |  Septicemia w/o MV 96+ hours w MCC  |  M | 
| 872 |  18 |  Septicemia w/o MV 96+ hours w/o MCC |  M | 
| 876 |  19 |  O.R. procedure w principal diagnoses of mental illness |  S | 
| 880 |  19 |  Acute adjustment reaction & psychosocial dysfunction |  M | 
| 881 |  19 |  Depressive neuroses |  M | 
| 882 |  19 |  Neuroses except depressive  |  M | 
| 883 |  19 |  Disorders of personality & impulse control |  M | 
| 884 |  19 |  Organic disturbances & mental retardation |  M | 
| 885 |  19 |  Psychoses  |  M | 
| 886 |  19 |  Behavioral & developmental disorders  |  M | 
| 887 |  19 |  Other mental disorder diagnoses  |  M | 
| 894 |  20 |  Alcohol/drug abuse or dependence, left ama |  M | 
| 895 |  20 |  Alcohol/drug abuse or dependence w rehabilitation therapy |  M | 
| 896 |  20 |  Alcohol/drug abuse or dependence w/o rehabilitation therapy w MCC  |  M | 
| 897 |  20 |  Alcohol/drug abuse or dependence w/o rehabilitation therapy w/o MCC  |  M | 
| 901 |  21 |  Wound debridements for injuries w MCC |  S  | 
| 902 |  21 |  Wound debridements for injuries w CC |  S  | 
| 903 |  21 |  Wound debridements for injuries w/o CC/MCC |  S  | 
| 904 |  21 |  Skin grafts for injuries w CC/MCC ......  |  S  | 
| 905 |  21 |  Skin grafts for injuries w/o CC/MCC ...  |  S  | 
| 906 |  21 |  Hand procedures for injuries ...............  |  S  | 
| 907 |  21 |  Other O.R. procedures for injuries w MCC |  S  | 
| 908 |  21 |  Other O.R. procedures for injuries w CC |  S  | 
| 909 |  21 |  Other O.R. procedures for injuries w/o CC/MCC |  S  | 
| 913 |  21 |  Traumatic injury w MCC ......................  |  M  | 
| 914 |  21 |  Traumatic injury w/o MCC ...................  |  M  | 
| 915 |  21 |  Allergic reactions w MCC ....................  |  M  | 
| 916 |  21 |  Allergic reactions w/o MCC .................  |  M  | 
| 917 |  21 |  Poisoning & toxic effects of drugs w MCC |  M  | 
| 918 |  21 |  Poisoning & toxic effects of drugs w/o MCC |  M  | 
| 919 |  21 |  Complications of treatment w MCC ....  |  M  | 
| 920 |  21 |  Complications of treatment w CC .......  |  M  | 
| 921 |  21 |  Complications of treatment w/o CC/ MCC |  M  | 
| 922 |  21 |  Other injury, poisoning & toxic effect diag w MCC |  M  | 
| 923 |  21 |  Other injury, poisoning & toxic effect diag w/o MCC |  M  | 
| 927 |  22 |  Extensive burns or full thickness burns w MV 96+ hrs w skin graft |  S | 
| 928 |  22 |  Full thickness burn w skin graft or inhal inj w CC/MCC |  S | 
| 929 |  22 |  Full thickness burn w skin graft or inhal inj w/o CC/MCC |  S | 
| 933 |  22 |  Extensive burns or full thickness burns w MV 96+ hrs w/o skin graft |  M | 
| 934 |  22 |  Full thickness burn w/o skin grft or inhal inj |  M | 
| 935 |  22 |  Non-extensive burns  |  M | 
| 939 |  23 |  O.R. proc w diagnoses of other contact w health services w MCC |  S | 
| 940 |  23 |  O.R. proc w diagnoses of other contact w health services w CC |  S | 
| 941 |  23 |  O.R. proc w diagnoses of other contact w health services w/o CC/MCC |  S | 
| 945 |  23 |  Rehabilitation w CC/MCC  |  M | 
| 946 |  23 |  Rehabilitation w/o CC/MCC  |  M | 
| 947 |  23 |  Signs & symptoms w MCC  |  M | 
| 948 |  23 |  Signs & symptoms w/o MCC  |  M | 
| 949 |  23 |  Aftercare w CC/MCC  |  M | 
| 950 |  23 |  Aftercare w/o CC/MCC |  M | 
| 951 |  23 |  Other factors influencing health status  |  M | 
| 955 |  24 |  Craniotomy for multiple significant trauma |  S | 
| 956 |  24 |  Limb reattachment, hip & femur proc for multiple significant trauma |  S | 
| 957 |  24 |  Other O.R. procedures for multiple significant trauma w MCC |  S | 
| 958 |  24 |  Other O.R. procedures for multiple significant trauma w CC |  S | 
| 959 |  24 |  Other O.R. procedures for multiple significant trauma w/o CC/MCC |  S | 
| 963 |  24 |  Other multiple significant trauma w MCC |  M | 
| 964 |  24 |  Other multiple significant trauma w CC |  M | 
| 965 |  24 |  Other multiple significant trauma w/o CC/MCC |  M | 
| 969 |  25 |  HIV w extensive O.R. procedure w MCC |  S | 
| 970 |  25 |  HIV w extensive O.R. procedure w/o MCC |  S | 
| 974 |  25 |  HIV w major related condition w MCC  |  M | 
| 975 |  25 |  HIV w major related condition w CC |  M | 
| 976 |  25 |  HIV w major related condition w/o CC/MCC  |  M | 
| 977 |  25 |  HIV w or w/o other related condition  |  M | 
| 981 |   |  Extensive O.R. procedure unrelated to principal diagnosis w MCC |  S | 
| 982 |   |  Extensive O.R. procedure unrelated to principal diagnosis w CC |  S | 
| 983 |   |  Extensive O.R. procedure unrelated to principal diagnosis w/o CC/MCC |  S | 
| 984 |   |  Prostatic O.R. procedure unrelated to principal diagnosis w MCC |  S | 
| 985 |   |  Prostatic O.R. procedure unrelated to principal diagnosis w CC |  S | 
| 986 |   |  Prostatic O.R. procedure unrelated to principal diagnosis w/o CC/MCC |  S | 
| 987 |   |  Non-extensive O.R. proc unrelated to principal diagnosis w MCC |  S | 
| 988 |   |  Non-extensive O.R. proc unrelated to principal diagnosis w CC |  S | 
| 989 |   |  Non-extensive O.R. proc unrelated to principal diagnosis w/o CC/MCC |  S | 
| 998 |   |  Principal diagnosis invalid as discharge diagnosis |  **  | 
| 999 |   |  Ungroupable  |  ** | 


#### MDC

| **MDC** | **MDC_CAT_NAME** |
|---------|------------------| 
| 1 | BRAIN AND CNS | 
| 2 | EYE | 
| 3 | EAR, NOSE & THROAT | 
| 4 | RESPIRATORY | 
| 5 | HEART & CIRCULATORY | 
| 6 | DIGESTIVE | 
| 7 | LIVER & PANCREAS | 
| 8 | MUSCULOSKELETAL | 
| 9 | SKIN AND BREAST | 
| 10 | ENDOCRINE | 
| 11 | KIDNEY & URINARY | 
| 12 | MALE REPRODUCTIVE | 
| 13 | FEMALE REPRODUCTIVE | 
| 14 | PREGNANCY, CHILDBIRTH AND THE PUERPERIUM | 
| 15 | NEONATAL | 
| 16 | SPLEEN & BLOOD | 
| 17 | LYMPHATIC | 
| 18 | INFECTION | 
| 19 | MENTAL ILLNESS | 
| 20 | SUBSTANCE ABUSE | 
| 21 | INJURY, TOXIC EFFECTS | 
| 22 | BURNS | 
| 23 | ALL OTHER | 
| 24 | TRAUMA | 
| 25 | HIV | 
| 0 | NO LONGER VALID | 


#### HOSPITAL SERVICE AREA

| **HSA4** | **HSA4_DESC** |
|----------|---------------|
| 1 | Barre |
| 2 | Burlington |
| 3 | Morrisville |
| 4 | Randolph |
| 5 | Newport |
| 6 | St. Johnsbury |
| 7 | St. Albans |
| 8 | Middlebury |
| 9 | Rutland |
| 10 | Bennington |
| 11 | Springfield |
| 12 | White River Jct. |
| 13 | Brattleboro |
| 98 | Out of state |
| 99 | Missing |


#### CCS DIAGNOSIS (DX)

| **CCSDX** | **CCSDX_SING_LVL_LBL** |
|-----------|------------------------|
| 1 | Tuberculosis |
| 2 | Septicemia (except in labor) |
| 3 | Bacterial infection; unspecified site |
| 4 | Mycoses |
| 5 | HIV infection |
| 6 | Hepatitis |
| 7 | Viral infection |
| 8 | Other infections; including parasitic |
| 9 | Sexually transmitted infections (not HIV or hepatitis) |
| 10 | Immunizations and screening for infectious disease |
| 11 | Cancer of head and neck |
| 12 | Cancer of esophagus |
| 13 | Cancer of stomach |
| 14 | Cancer of colon |
| 15 | Cancer of rectum and anus |
| 16 | Cancer of liver and intrahepatic bile duct |
| 17 | Cancer of pancreas |
| 18 | Cancer of other GI organs; peritoneum |
| 19 | Cancer of bronchus; lung |
| 20 | Cancer; other respiratory and intrathoracic |
| 21 | Cancer of bone and connective tissue |
| 22 | Melanomas of skin |
| 23 | Other non-epithelial cancer of skin |
| 24 | Cancer of breast |
| 25 | Cancer of uterus |
| 26 | Cancer of cervix |
| 27 | Cancer of ovary |
| 28 | Cancer of other female genital organs |
| 29 | Cancer of prostate |
| 30 | Cancer of testis |
| 31 | Cancer of other male genital organs |
| 32 | Cancer of bladder |
| 33 | Cancer of kidney and renal pelvis |
| 34 | Cancer of other urinary organs |
| 35 | Cancer of brain and nervous system |
| 36 | Cancer of thyroid |
| 37 | Hodgkin`s disease |
| 38 | Non-Hodgkin`s lymphoma |
| 39 | Leukemias |
| 40 | Multiple myeloma |
| 41 | Cancer; other and unspecified primary |
| 42 | Secondary malignancies |
| 43 | Malignant neoplasm without specification of site |
| 44 | Neoplasms of unspecified nature or uncertain behavior |
| 45 | Maintenance chemotherapy; radiotherapy |
| 46 | Benign neoplasm of uterus |
| 47 | Other and unspecified benign neoplasm |
| 48 | Thyroid disorders |
| 49 | Diabetes mellitus without complication |
| 50 | Diabetes mellitus with complications |
| 51 | Other endocrine disorders |
| 52 | Nutritional deficiencies |
| 53 | Disorders of lipid metabolism |
| 54 | Gout and other crystal arthropathies |
| 55 | Fluid and electrolyte disorders |
| 56 | Cystic fibrosis |
| 57 | Immunity disorders |
| 58 | Other nutritional; endocrine; and metabolic disorders |
| 59 | Deficiency and other anemia |
| 60 | Acute posthemorrhagic anemia |
| 61 | Sickle cell anemia |
| 62 | Coagulation and hemorrhagic disorders |
| 63 | Diseases of white blood cells |
| 64 | Other hematologic conditions |
| 65 | Mental retardation |
| 66 | Alcohol-related mental disorders |
| 67 | Substance-related mental disorders |
| 68 | Senility and organic mental disorders |
| 69 | Affective disorders |
| 70 | Schizophrenia and related disorders |
| 71 | Other psychoses |
| 72 | Anxiety; somatoform; dissociative; and personality disorders |
| 73 | Preadult disorders |
| 74 | Other mental conditions |
| 75 | Personal history of mental disorder; mental and behavioral problems; observation and screening for mental condition |
| 76 | Meningitis (except that caused by tuberculosis or sexually transmitted disease) |
| 77 | Encephalitis (except that caused by tuberculosis or sexually transmitted disease) |
| 78 | Other CNS infection and poliomyelitis |
| 79 | Parkinson`s disease |
| 80 | Multiple sclerosis |
| 81 | Other hereditary and degenerative nervous system conditions |
| 82 | Paralysis |
| 83 | Epilepsy; convulsions |
| 84 | Headache; including migraine |
| 85 | Coma; stupor; and brain damage |
| 86 | Cataract |
| 87 | Retinal detachments; defects; vascular occlusion; and retinopathy |
| 88 | Glaucoma |
| 89 | Blindness and vision defects |
| 90 | Inflammation; infection of eye (except that caused by tuberculosis or sexually transmitteddisease) |
| 91 | Other eye disorders |
| 92 | Otitis media and related conditions |
| 93 | Conditions associated with dizziness or vertigo |
| 94 | Other ear and sense organ disorders |
| 95 | Other nervous system disorders |
| 96 | Heart valve disorders |
| 97 | Peri-; endo-; and myocarditis; cardiomyopathy (except that caused by tuberculosis or sexually transmitted disease) |
| 98 | Essential hypertension |
| 99 | Hypertension with complications and secondary hypertension |
| 100 | Acute myocardial infarction |
| 101 | Coronary atherosclerosis and other heart disease |
| 102 | Nonspecific chest pain |
| 103 | Pulmonary heart disease |
| 104 | Other and ill-defined heart disease |
| 105 | Conduction disorders |
| 106 | Cardiac dysrhythmias |
| 107 | Cardiac arrest and ventricular fibrillation |
| 108 | Congestive heart failure; nonhypertensive |
| 109 | Acute cerebrovascular disease |
| 110 | Occlusion or stenosis of precerebral arteries |
| 111 | Other and ill-defined cerebrovascular disease |
| 112 | Transient cerebral ischemia |
| 113 | Late effects of cerebrovascular disease |
| 114 | Peripheral and visceral atherosclerosis |
| 115 | Aortic; peripheral; and visceral artery aneurysms |
| 116 | Aortic and peripheral arterial embolism or thrombosis |
| 117 | Other circulatory disease |
| 118 | Phlebitis; thrombophlebitis and thromboembolism |
| 119 | Varicose veins of lower extremity |
| 120 | Hemorrhoids |
| 121 | ther diseases of veins and lymphatics |
| 122 | Pneumonia (except that caused by tuberculosis or sexually transmitted disease) |
| 123 | Influenza |
| 124 | Acute and chronic tonsillitis |
| 125 | Acute bronchitis |
| 126 | Other upper respiratory infections |
| 127 | Chronic obstructive pulmonary disease and bronchiectasis |
| 128 | Asthma |
| 129 | Aspiration pneumonitis; food/vomitus |
| 130 | Pleurisy; pneumothorax; pulmonary collapse |
| 131 | Respiratory failure; insufficiency; arrest (adult) |
| 132 | Lung disease due to external agents |
| 133 | Other lower respiratory disease |
| 134 | Other upper respiratory disease |
| 135 | Intestinal infection |
| 136 | Disorders of teeth and jaw |
| 137 | Diseases of mouth; excluding dental |
| 138 | Esophageal disorders |
| 139 | Gastroduodenal ulcer (except hemorrhage) |
| 140 | Gastritis and duodenitis |
| 141 | Other disorders of stomach and duodenum |
| 142 | Appendicitis and other appendiceal conditions |
| 143 | Abdominal hernia |
| 144 | Regional enteritis and ulcerative colitis |
| 145 | Intestinal obstruction without hernia |
| 146 | Diverticulosis and diverticulitis |
| 147 | Anal and rectal conditions |
| 148 | Peritonitis and intestinal abscess |
| 149 | Biliary tract disease |
| 150 | Liver disease; alcohol-related |
| 151 | Other liver diseases |
| 152 | Pancreatic disorders (not diabetes) |
| 153 | Gastrointestinal hemorrhage |
| 154 | Noninfectious gastroenteritis |
| 155 | Other gastrointestinal disorders |
| 156 | Nephritis; nephrosis; renal sclerosis |
| 157 | Acute and unspecified renal failure |
| 158 | Chronic renal failure |
| 159 | Urinary tract infections |
| 160 | Calculus of urinary tract |
| 161 | Other diseases of kidney and ureters |
| 162 | Other diseases of bladder and urethra |
| 163 | Genitourinary symptoms and ill-defined conditions |
| 164 | Hyperplasia of prostate |
| 165 | Inflammatory conditions of male genital organs |
| 166 | Other male genital disorders |
| 167 | Nonmalignant breast conditions |
| 168 | Inflammatory diseases of female pelvic organs |
| 169 | Endometriosis |
| 170 | Prolapse of female genital organs |
| 171 | Menstrual disorders |
| 172 | Ovarian cyst |
| 173 | Menopausal disorders |
| 174 | Female infertility |
| 175 | Other female genital disorders |
| 176 | Contraceptive and procreative management |
| 177 | Spontaneous abortion |
| 178 | Induced abortion |
| 179 | Postabortion complications |
| 180 | Ectopic pregnancy |
| 181 | Other complications of pregnancy |
| 182 | Hemorrhage during pregnancy; abruptio placenta; placenta previa |
| 183 | Hypertension complicating pregnancy; childbirth and the puerperium |
| 184 | Early or threatened labor |
| 185 | Prolonged pregnancy |
| 186 | Diabetes or abnormal glucose tolerance complicating pregnancy; childbirth; or the puerperium |
| 187 | Malposition; malpresentation |
| 188 | Fetopelvic disproportion; obstruction |
| 189 | Previous C-section |
| 190 | Fetal distress and abnormal forces of labor |
| 191 | Polyhydramnios and other problems of amniotic cavity |
| 192 | Umbilical cord complication |
| 193 | OB-related trauma to perineum and vulva |
| 194 | Forceps delivery |
| 195 | Other complications of birth; puerperium affecting management of mother |
| 196 | Normal pregnancy and/or delivery |
| 197 | Skin and subcutaneous tissue infections |
| 198 | Other inflammatory condition of skin |
| 199 | Chronic ulcer of skin |
| 200 | Other skin disorders |
| 201 | Infective arthritis and osteomyelitis (except that caused by tuberculosis or sexually transmitted disease) |
| 202 | Rheumatoid arthritis and related disease |
| 203 | Osteoarthritis |
| 204 | Other non-traumatic joint disorders |
| 205 | Spondylosis; intervertebral disc disorders; other back problems |
| 206 | Osteoporosis |
| 207 | Pathological fracture |
| 208 | Acquired foot deformities |
| 209 | Other acquired deformities |
| 210 | Systemic lupus erythematosus and connective tissue disorders |
| 211 | Other connective tissue disease |
| 212 | Other bone disease and musculoskeletal deformities |
| 213 | Cardiac and circulatory congenital anomalies |
| 214 | Digestive congenital anomalies |
| 215 | Genitourinary congenital anomalies |
| 216 | Nervous system congenital anomalies |
| 217 | Other congenital anomalies |
| 218 | Liveborn |
| 219 | Short gestation; low birth weight; and fetal growth retardation |
| 220 | Intrauterine hypoxia and birth asphyxia |
| 221 | Respiratory distress syndrome |
| 222 | Hemolytic jaundice and perinatal jaundice |
| 223 | Birth trauma |
| 224 | Other perinatal conditions |
| 225 | Joint disorders and dislocations; trauma-related |
| 226 | Fracture of neck of femur (hip) |
| 227 | Spinal cord injury |
| 228 | Skull and face fractures |
| 229 | Fracture of upper limb |
| 230 | Fracture of lower limb |
| 231 | Other fractures |
| 232 | Sprains and strains |
| 233 | Intracranial injury |
| 234 | Crushing injury or internal injury |
| 235 | Open wounds of head; neck; and trunk |
| 236 | Open wounds of extremities |
| 237 | Complication of device; implant or graft |
| 238 | Complications of surgical procedures or medical care |
| 239 | Superficial injury; contusion |
| 240 | Burns |
| 241 | Poisoning by psychotropic agents |
| 242 | Poisoning by other medications and drugs |
| 243 | Poisoning by nonmedicinal substances |
| 244 | Other injuries and conditions due to external causes |
| 245 | Syncope |
| 246 | Fever of unknown origin |
| 247 | Lymphadenitis |
| 248 | Gangrene |
| 249 | Shock |
| 250 | Nausea and vomiting |
| 251 | Abdominal pain |
| 252 | Malaise and fatigue |
| 253 | Allergic reactions |
| 254 | Rehabilitation care; fitting of prostheses; and adjustment of devices |
| 255 | Administrative/social admission |
| 256 | Medical examination/evaluation |
| 257 | Other aftercare |
| 258 | Other screening for suspected conditions (not mental disorders or infectious disease) |
| 259 | Residual codes; unclassified |
| 260 | E Codes: All (external causes of injury and poisoning) |
| 650 | MHSA: Adjustment disorders  |
| 651 | MHSA: Anxiety disorders  |
| 652 | MHSA: Attention-deficit, conduct, and disruptive behavior disorders  |
| 653 | MHSA: Delirium, dementia, and amnestic and other cognitive disorders  |
| 654 | MHSA: Developmental disorders  |
| 655 | MHSA: Disorders usually diagnosed in infancy, childhood, or adolescence  |
| 656 | MHSA: Impulse control disorders, NEC  |
| 657 | MHSA: Mood disorders  |
| 658 | MHSA: Personality disorders  |
| 659 | MHSA: Schizophrenia and other psychotic disorders  |
| 660 | MHSA: Alcohol-related disorders  |
| 661 | MHSA: Substance-related disorders  |
| 662 | MHSA:Suicide and intentional self-inflicted injury  |
| 663 | MHSA: Screening and history of mental health and substance abuse codes  |
| 670 | MHSA: Miscellaneous mental disorders  |
| 2601 | E Codes: Cut/pierceb |
| 2602 | E Codes: Drowning/submersion |
| 2603 | E Codes: Fall |
| 2604 | E Codes: Fire/burn |
| 2605 | E Codes: Firearm |
| 2606 | E Codes: Machinery |
| 2607 | E Codes: Motor vehicle traffic (MVT) |
| 2608 | E Codes: Pedal cyclist; not MVT |
| 2609 | E Codes: Pedestrian; not MVT |
| 2610 | E Codes: Transport; not MVT |
| 2611 | E Codes: Natural/environment |
| 2612 | E Codes: Overexertion |
| 2613 | E Codes: Poisoning |
| 2614 | E Codes: Struck by; against |
| 2615 | E Codes: Suffocation |
| 2616 | E Codes: Adverse effects of medical care |
| 2617 | E Codes: Adverse effects of medical drugs |
| 2618 | E Codes: Other specified and classifiable |
| 2619 | E Codes: Other specified; NEC |
| 2620 | E Codes: Unspecified |
| 2621 | E Codes: Place of occurrence |


#### CCS DX HIGH LEVEL GROUP

| **CCSDX** | **CCSDXGRP** | **CCSGRPLBL** |
|-----------|--------------|---------------|
| 1 | 1 | Infectious and parasitic diseases |
| 2 | 1 | Infectious and parasitic diseases |
| 3 | 1 | Infectious and parasitic diseases |
| 4 | 1 | Infectious and parasitic diseases |
| 5 | 1 | Infectious and parasitic diseases |
| 6 | 1 | Infectious and parasitic diseases |
| 7 | 1 | Infectious and parasitic diseases |
| 8 | 1 | Infectious and parasitic diseases |
| 9 | 1 | Infectious and parasitic diseases |
| 10 | 1 | Infectious and parasitic diseases |
| 11 | 2 | Neoplasms |
| 12 | 2 | Neoplasms |
| 13 | 2 | Neoplasms |
| 14 | 2 | Neoplasms |
| 15 | 2 | Neoplasms |
| 16 | 2 | Neoplasms |
| 17 | 2 | Neoplasms |
| 18 | 2 | Neoplasms |
| 19 | 2 | Neoplasms |
| 20 | 2 | Neoplasms |
| 21 | 2 | Neoplasms |
| 22 | 2 | Neoplasms |
| 23 | 2 | Neoplasms |
| 24 | 2 | Neoplasms |
| 25 | 2 | Neoplasms |
| 26 | 2 | Neoplasms |
| 27 | 2 | Neoplasms |
| 28 | 2 | Neoplasms |
| 29 | 2 | Neoplasms |
| 30 | 2 | Neoplasms |
| 31 | 2 | Neoplasms |
| 32 | 2 | Neoplasms |
| 33 | 2 | Neoplasms |
| 34 | 2 | Neoplasms |
| 35 | 2 | Neoplasms |
| 36 | 2 | Neoplasms |
| 37 | 2 | Neoplasms |
| 38 | 2 | Neoplasms |
| 39 | 2 | Neoplasms |
| 40 | 2 | Neoplasms |
| 41 | 2 | Neoplasms |
| 42 | 2 | Neoplasms |
| 43 | 2 | Neoplasms |
| 44 | 2 | Neoplasms |
| 45 | 2 | Neoplasms |
| 46 | 2 | Neoplasms |
| 47 | 2 | Neoplasms |
| 48 | 3 | Endocrine, nutritional, metabolic, immunity |
| 49 | 3 | Endocrine, nutritional, metabolic, immunity |
| 50 | 3 | Endocrine, nutritional, metabolic, immunity |
| 51 | 3 | Endocrine, nutritional, metabolic, immunity |
| 52 | 3 | Endocrine, nutritional, metabolic, immunity |
| 53 | 3 | Endocrine, nutritional, metabolic, immunity |
| 54 | 3 | Endocrine, nutritional, metabolic, immunity |
| 55 | 3 | Endocrine, nutritional, metabolic, immunity |
| 56 | 3 | Endocrine, nutritional, metabolic, immunity |
| 57 | 3 | Endocrine, nutritional, metabolic, immunity |
| 58 | 3 | Endocrine, nutritional, metabolic, immunity |
| 59 | 4 | Diseases of the blood and blood-forming organs |
| 60 | 4 | Diseases of the blood and blood-forming organs |
| 61 | 4 | Diseases of the blood and blood-forming organs |
| 62 | 4 | Diseases of the blood and blood-forming organs |
| 63 | 4 | Diseases of the blood and blood-forming organs |
| 64 | 4 | Diseases of the blood and blood-forming organs |
| 65 | 5 | Mental disorders |
| 66 | 5 | Mental disorders |
| 67 | 5 | Mental disorders |
| 68 | 5 | Mental disorders |
| 69 | 5 | Mental disorders |
| 70 | 5 | Mental disorders |
| 71 | 5 | Mental disorders |
| 72 | 5 | Mental disorders |
| 73 | 5 | Mental disorders |
| 74 | 5 | Mental disorders |
| 75 | 5 | Mental disorders |
| 76 | 6 | Diseases of the nervous system and sense organs |
| 77 | 6 | Diseases of the nervous system and sense organs |
| 78 | 6 | Diseases of the nervous system and sense organs |
| 79 | 6 | Diseases of the nervous system and sense organs |
| 80 | 6 | Diseases of the nervous system and sense organs |
| 81 | 6 | Diseases of the nervous system and sense organs |
| 82 | 6 | Diseases of the nervous system and sense organs |
| 83 | 6 | Diseases of the nervous system and sense organs |
| 84 | 6 | Diseases of the nervous system and sense organs |
| 85 | 6 | Diseases of the nervous system and sense organs |
| 86 | 6 | Diseases of the nervous system and sense organs |
| 87 | 6 | Diseases of the nervous system and sense organs |
| 88 | 6 | Diseases of the nervous system and sense organs |
| 89 | 6 | Diseases of the nervous system and sense organs |
| 90 | 6 | Diseases of the nervous system and sense organs |
| 91 | 6 | Diseases of the nervous system and sense organs |
| 92 | 6 | Diseases of the nervous system and sense organs |
| 93 | 6 | Diseases of the nervous system and sense organs |
| 94 | 6 | Diseases of the nervous system and sense organs |
| 95 | 6 | Diseases of the nervous system and sense organs |
| 96 | 7 | Diseases of the circulatory system |
| 97 | 7 | Diseases of the circulatory system |
| 98 | 7 | Diseases of the circulatory system |
| 99 | 7 | Diseases of the circulatory system |
| 100 | 7 | Diseases of the circulatory system |
| 101 | 7 | Diseases of the circulatory system |
| 102 | 7 | Diseases of the circulatory system |
| 103 | 7 | Diseases of the circulatory system |
| 104 | 7 | Diseases of the circulatory system |
| 105 | 7 | Diseases of the circulatory system |
| 106 | 7 | Diseases of the circulatory system |
| 107 | 7 | Diseases of the circulatory system |
| 108 | 7 | Diseases of the circulatory system |
| 109 | 7 | Diseases of the circulatory system |
| 110 | 7 | Diseases of the circulatory system |
| 111 | 7 | Diseases of the circulatory system |
| 112 | 7 | Diseases of the circulatory system |
| 113 | 7 | Diseases of the circulatory system |
| 114 | 7 | Diseases of the circulatory system |
| 115 | 7 | Diseases of the circulatory system |
| 116 | 7 | Diseases of the circulatory system |
| 117 | 7 | Diseases of the circulatory system |
| 118 | 7 | Diseases of the circulatory system |
| 119 | 7 | Diseases of the circulatory system |
| 120 | 7 | Diseases of the circulatory system |
| 121 | 7 | Diseases of the circulatory system |
| 122 | 8 | Diseases of the respiratory system |
| 123 | 8 | Diseases of the respiratory system |
| 124 | 8 | Diseases of the respiratory system |
| 125 | 8 | Diseases of the respiratory system |
| 126 | 8 | Diseases of the respiratory system |
| 127 | 8 | Diseases of the respiratory system |
| 128 | 8 | Diseases of the respiratory system |
| 129 | 8 | Diseases of the respiratory system |
| 130 | 8 | Diseases of the respiratory system |
| 131 | 8 | Diseases of the respiratory system |
| 132 | 8 | Diseases of the respiratory system |
| 133 | 8 | Diseases of the respiratory system |
| 134 | 8 | Diseases of the respiratory system |
| 135 | 9 | Diseases of the digestive system |
| 136 | 9 | Diseases of the digestive system |
| 137 | 9 | Diseases of the digestive system |
| 138 | 9 | Diseases of the digestive system |
| 139 | 9 | Diseases of the digestive system |
| 140 | 9 | Diseases of the digestive system |
| 141 | 9 | Diseases of the digestive system |
| 142 | 9 | Diseases of the digestive system |
| 143 | 9 | Diseases of the digestive system |
| 144 | 9 | Diseases of the digestive system |
| 145 | 9 | Diseases of the digestive system |
| 146 | 9 | Diseases of the digestive system |
| 147 | 9 | Diseases of the digestive system |
| 148 | 9 | Diseases of the digestive system |
| 149 | 9 | Diseases of the digestive system |
| 150 | 9 | Diseases of the digestive system |
| 151 | 9 | Diseases of the digestive system |
| 152 | 9 | Diseases of the digestive system |
| 153 | 9 | Diseases of the digestive system |
| 154 | 9 | Diseases of the digestive system |
| 155 | 9 | Diseases of the digestive system |
| 156 | 10 | Diseases of the genitourinary system |
| 157 | 10 | Diseases of the genitourinary system |
| 158 | 10 | Diseases of the genitourinary system |
| 159 | 10 | Diseases of the genitourinary system |
| 160 | 10 | Diseases of the genitourinary system |
| 161 | 10 | Diseases of the genitourinary system |
| 162 | 10 | Diseases of the genitourinary system |
| 163 | 10 | Diseases of the genitourinary system |
| 164 | 10 | Diseases of the genitourinary system |
| 165 | 10 | Diseases of the genitourinary system |
| 166 | 10 | Diseases of the genitourinary system |
| 167 | 10 | Diseases of the genitourinary system |
| 168 | 10 | Diseases of the genitourinary system |
| 169 | 10 | Diseases of the genitourinary system |
| 170 | 10 | Diseases of the genitourinary system |
| 171 | 10 | Diseases of the genitourinary system |
| 172 | 10 | Diseases of the genitourinary system |
| 173 | 10 | Diseases of the genitourinary system |
| 174 | 10 | Diseases of the genitourinary system |
| 175 | 10 | Diseases of the genitourinary system |
| 176 | 11 | Complications of pregnancy, childbirth, perperium |
| 177 | 11 | Complications of pregnancy, childbirth, perperium |
| 178 | 11 | Complications of pregnancy, childbirth, perperium |
| 179 | 11 | Complications of pregnancy, childbirth, perperium |
| 180 | 11 | Complications of pregnancy, childbirth, perperium |
| 181 | 11 | Complications of pregnancy, childbirth, perperium |
| 182 | 11 | Complications of pregnancy, childbirth, perperium |
| 183 | 11 | Complications of pregnancy, childbirth, perperium |
| 184 | 11 | Complications of pregnancy, childbirth, perperium |
| 185 | 11 | Complications of pregnancy, childbirth, perperium |
| 186 | 11 | Complications of pregnancy, childbirth, perperium |
| 187 | 11 | Complications of pregnancy, childbirth, perperium |
| 188 | 11 | Complications of pregnancy, childbirth, perperium |
| 189 | 11 | Complications of pregnancy, childbirth, perperium |
| 190 | 11 | Complications of pregnancy, childbirth, perperium |
| 191 | 11 | Complications of pregnancy, childbirth, perperium |
| 192 | 11 | Complications of pregnancy, childbirth, perperium |
| 193 | 11 | Complications of pregnancy, childbirth, perperium |
| 194 | 11 | Complications of pregnancy, childbirth, perperium |
| 195 | 11 | Complications of pregnancy, childbirth, perperium |
| 196 | 11 | Complications of pregnancy, childbirth, perperium |
| 197 | 12 | Diseases of the skin and subcutaneous tissue |
| 198 | 12 | Diseases of the skin and subcutaneous tissue |
| 199 | 12 | Diseases of the skin and subcutaneous tissue |
| 200 | 12 | Diseases of the skin and subcutaneous tissue |
| 201 | 13 | Musculoskeletal system and connective tissue |
| 202 | 13 | Musculoskeletal system and connective tissue |
| 203 | 13 | Musculoskeletal system and connective tissue |
| 204 | 13 | Musculoskeletal system and connective tissue |
| 205 | 13 | Musculoskeletal system and connective tissue |
| 206 | 13 | Musculoskeletal system and connective tissue |
| 207 | 13 | Musculoskeletal system and connective tissue |
| 208 | 13 | Musculoskeletal system and connective tissue |
| 209 | 13 | Musculoskeletal system and connective tissue |
| 210 | 13 | Musculoskeletal system and connective tissue |
| 211 | 13 | Musculoskeletal system and connective tissue |
| 212 | 13 | Musculoskeletal system and connective tissue |
| 213 | 14 | Congenital anomalies |
| 214 | 14 | Congenital anomalies |
| 215 | 14 | Congenital anomalies |
| 216 | 14 | Congenital anomalies |
| 217 | 14 | Congenital anomalies |
| 218 | 15 | Liveborn |
| 219 | 15 | Liveborn |
| 220 | 15 | Liveborn |
| 221 | 15 | Liveborn |
| 222 | 15 | Liveborn |
| 223 | 15 | Liveborn |
| 224 | 15 | Liveborn |
| 225 | 16 | Injury and poisoning |
| 226 | 16 | Injury and poisoning |
| 227 | 16 | Injury and poisoning |
| 228 | 16 | Injury and poisoning |
| 229 | 16 | Injury and poisoning |
| 230 | 16 | Injury and poisoning |
| 231 | 16 | Injury and poisoning |
| 232 | 16 | Injury and poisoning |
| 233 | 16 | Injury and poisoning |
| 234 | 16 | Injury and poisoning |
| 235 | 16 | Injury and poisoning |
| 236 | 16 | Injury and poisoning |
| 237 | 16 | Injury and poisoning |
| 238 | 16 | Injury and poisoning |
| 239 | 16 | Injury and poisoning |
| 240 | 16 | Injury and poisoning |
| 241 | 16 | Injury and poisoning |
| 242 | 16 | Injury and poisoning |
| 243 | 16 | Injury and poisoning |
| 244 | 16 | Injury and poisoning |
| 245 | 17 | Symptoms, signs, and ill-defined conditions |
| 246 | 17 | Symptoms, signs, and ill-defined conditions |
| 247 | 17 | Symptoms, signs, and ill-defined conditions |
| 248 | 17 | Symptoms, signs, and ill-defined conditions |
| 249 | 17 | Symptoms, signs, and ill-defined conditions |
| 250 | 17 | Symptoms, signs, and ill-defined conditions |
| 251 | 17 | Symptoms, signs, and ill-defined conditions |
| 252 | 17 | Symptoms, signs, and ill-defined conditions |
| 253 | 17 | Symptoms, signs, and ill-defined conditions |
| 254 | 17 | Symptoms, signs, and ill-defined conditions |
| 255 | 17 | Symptoms, signs, and ill-defined conditions |
| 256 | 17 | Symptoms, signs, and ill-defined conditions |
| 257 | 17 | Symptoms, signs, and ill-defined conditions |
| 258 | 17 | Symptoms, signs, and ill-defined conditions |
| 259 | 18 | Residual codes, unclassified, all Ecodes |
| 650 | 5 | Mental disorders |
| 651 | 5 | Mental disorders |
| 652 | 5 | Mental disorders |
| 653 | 5 | Mental disorders |
| 654 | 5 | Mental disorders |
| 655 | 5 | Mental disorders |
| 656 | 5 | Mental disorders |
| 657 | 5 | Mental disorders |
| 658 | 5 | Mental disorders |
| 659 | 5 | Mental disorders |
| 660 | 5 | Mental disorders |
| 661 | 5 | Mental disorders |
| 662 | 5 | Mental disorders |
| 663 | 5 | Mental disorders |
| 670 | 5 | Mental disorders |
| 260 | 18 | Residual codes, unclassified, all Ecodes |
| 2601 | 18 | Residual codes, unclassified, all Ecodes |
| 2602 | 18 | Residual codes, unclassified, all Ecodes |
| 2603 | 18 | Residual codes, unclassified, all Ecodes |
| 2604 | 18 | Residual codes, unclassified, all Ecodes |
| 2605 | 18 | Residual codes, unclassified, all Ecodes |
| 2606 | 18 | Residual codes, unclassified, all Ecodes |
| 2607 | 18 | Residual codes, unclassified, all Ecodes |
| 2608 | 18 | Residual codes, unclassified, all Ecodes |
| 2609 | 18 | Residual codes, unclassified, all Ecodes |
| 2610 | 18 | Residual codes, unclassified, all Ecodes |
| 2611 | 18 | Residual codes, unclassified, all Ecodes |
| 2612 | 18 | Residual codes, unclassified, all Ecodes |
| 2613 | 18 | Residual codes, unclassified, all Ecodes |
| 2614 | 18 | Residual codes, unclassified, all Ecodes |
| 2615 | 18 | Residual codes, unclassified, all Ecodes |
| 2616 | 18 | Residual codes, unclassified, all Ecodes |
| 2617 | 18 | Residual codes, unclassified, all Ecodes |
| 2618 | 18 | Residual codes, unclassified, all Ecodes |
| 2619 | 18 | Residual codes, unclassified, all Ecodes |
| 2620 | 18 | Residual codes, unclassified, all Ecodes |
| 2621 | 18 | Residual codes, unclassified, all Ecodes |


#### CCS PROCEDURE (FIRST-LISTED PX)

| **CCSPX** | **CCSPX_SING_LVL_LBL** |
| 1 | Incision and excision of CNS |
| 2 | Insertion, replacement, or removal of extracranial ventricular shunt |
| 3 | Laminectomy, excision intervertebral disc |
| 4 | Diagnostic spinal tap |
| 5 | Insertion of catheter or spinal stimulator and injection into spinal canal |
| 6 | Decompression peripheral nerve |
| 7 | Other diagnostic nervous system procedures |
| 8 | Other non-OR or closed therapeutic nervous system procedures |
| 9 | Other OR therapeutic nervous system procedures |
| 10 | Thyroidectomy, partial or complete |
| 11 | Diagnostic endocrine procedures |
| 12 | Other therapeutic endocrine procedures |
| 13 | Corneal transplant |
| 14 | Glaucoma procedures |
| 15 | Lens and cataract procedures |
| 16 | Repair of retinal tear, detachment |
| 17 | Destruction of lesion of retina and choroid |
| 18 | Diagnostic procedures on eye |
| 19 | Other therapeutic procedures on eyelids, conjunctiva, cornea |
| 20 | Other intraocular therapeutic procedures |
| 21 | Other extraocular muscle and orbit therapeutic procedures |
| 22 | Tympanoplasty |
| 23 | Myringotomy |
| 24 | Mastoidectomy |
| 25 | Diagnostic procedures on ear |
| 26 | Other therapeutic ear procedures |
| 27 | Control of epistaxis |
| 28 | Plastic procedures on nose |
| 29 | Dental procedures |
| 30 | Tonsillectomy and/or adenoidectomy |
| 31 | Diagnostic procedures on nose, mouth and pharynx |
| 32 | Other non-OR therapeutic procedures on nose, mouth and pharynx |
| 33 | Other OR therapeutic procedures on nose, mouth and pharynx |
| 34 | Tracheostomy, temporary and permanent |
| 35 | Tracheoscopy and laryngoscopy with biopsy |
| 36 | Lobectomy or pneumonectomy |
| 37 | Diagnostic bronchoscopy and biopsy of bronchus |
| 38 | Other diagnostic procedures on lung and bronchus |
| 39 | Incision of pleura, thoracentesis, chest drainage |
| 40 | Other diagnostic procedures of respiratory tract and mediastinum |
| 41 | Other non-OR therapeutic procedures on respiratory system |
| 42 | Other OR therapeutic procedures on respiratory system |
| 43 | Heart valve procedures |
| 44 | Coronary artery bypass graft (CABG) |
| 45 | Percutaneous transluminal coronary angioplasty (PTCA) |
| 46 | Coronary thrombolysis |
| 47 | Diagnostic cardiac catheterization, coronary arteriography |
| 48 | Insertion, revision, replacement, removal of cardiac pacemaker or cardioverter/defibrillator |
| 49 | Other OR heart procedures |
| 50 | Extracorporeal circulation auxiliary to open heart procedures |
| 51 | Endarterectomy, vessel of head and neck |
| 52 | Aortic resection, replacement or anastomosis |
| 53 | Varicose vein stripping, lower limb |
| 54 | Other vascular catheterization, not heart |
| 55 | Peripheral vascular bypass |
| 56 | Other vascular bypass and shunt, not heart |
| 57 | Creation, revision, removal of arteriovenous fistula or cannula for dialysis |
| 58 | Hemodialysis |
| 59 | Other OR procedures on vessels of head and neck |
| 60 | Embolectomy and endarterectomy of lower limbs |
| 61 | Other OR procedures on vessels other than head and neck |
| 62 | Other diagnostic cardiovascular procedures |
| 63 | Other non-OR therapeutic cardiovascular procedures |
| 64 | Bone marrow transplant |
| 65 | Bone marrow biopsy |
| 66 | Procedures on spleen |
| 67 | Other therapeutic procedures, hemic and lymphatic system |
| 68 | Injection or ligation of esophageal varices |
| 69 | Esophageal dilatation |
| 70 | Upper gastrointestinal endoscopy, biopsy |
| 71 | Gastrostomy, temporary and permanent |
| 72 | Colostomy, temporary and permanent |
| 73 | Ileostomy and other enterostomy |
| 74 | Gastrectomy, partial and total |
| 75 | Small bowel resection |
| 76 | Colonoscopy and biopsy |
| 77 | Proctoscopy and anorectal biopsy |
| 78 | Colorectal resection |
| 79 | Local excision of large intestine lesion (not endoscopic) |
| 80 | Appendectomy |
| 81 | Hemorrhoid procedures |
| 82 | Endoscopic retrograde cannulation of pancreas (ERCP) |
| 83 | Biopsy of liver |
| 84 | Cholecystectomy and common duct exploration |
| 85 | Inguinal and femoral hernia repair |
| 86 | Other hernia repair |
| 87 | Laparoscopy |
| 88 | Abdominal paracentesis |
| 89 | Exploratory laparotomy |
| 90 | Excision, lysis peritoneal adhesions |
| 91 | Peritoneal dialysis |
| 92 | Other bowel diagnostic procedures |
| 93 | Other non-OR upper GI therapeutic procedures |
| 94 | Other OR upper GI therapeutic procedures |
| 95 | Other non-OR lower GI therapeutic procedures |
| 96 | Other OR lower GI therapeutic procedures |
| 97 | Other gastrointestinal diagnostic procedures |
| 98 | Other non-OR gastrointestinal therapeutic procedures |
| 99 | Other OR gastrointestinal therapeutic procedures |
| 100 | Endoscopy and endoscopic biopsy of the urinary tract |
| 101 | Transurethral excision, drainage, or removal urinary obstruction |
| 102 | Ureteral catheterization |
| 103 | Nephrotomy and nephrostomy |
| 104 | Nephrectomy, partial or complete |
| 105 | Kidney transplant |
| 106 | Genitourinary incontinence procedures |
| 107 | Extracorporeal lithotripsy, urinary |
| 108 | Indwelling catheter |
| 109 | Procedures on the urethra |
| 110 | Other diagnostic procedures of urinary tract |
| 111 | Other non-OR therapeutic procedures of urinary tract |
| 112 | Other OR therapeutic procedures of urinary tract |
| 113 | Transurethral resection of prostate (TURP) |
| 114 | Open prostatectomy |
| 115 | Circumcision |
| 116 | Diagnostic procedures, male genital |
| 117 | Other non-OR therapeutic procedures, male genital |
| 118 | Other OR therapeutic procedures, male genital |
| 119 | Oophorectomy, unilateral and bilateral |
| 120 | Other operations on ovary |
| 121 | Ligation of fallopian tubes |
| 122 | Removal of ectopic pregnancy |
| 123 | Other operations on fallopian tubes |
| 124 | Hysterectomy, abdominal and vaginal |
| 125 | Other excision of cervix and uterus |
| 126 | Abortion (termination of pregnancy) |
| 127 | Dilatation and curettage (D&C), aspiration after delivery or abortion |
| 128 | Diagnostic dilatation and curettage (D&C) |
| 129 | Repair of cystocele and rectocele, obliteration of vaginal vault |
| 130 | Other diagnostic procedures, female organs |
| 131 | Other non-OR therapeutic procedures, female organs |
| 132 | Other OR therapeutic procedures, female organs |
| 133 | Episiotomy |
| 134 | Cesarean section |
| 135 | Forceps, vacuum, and breech delivery |
| 136 | Artificial rupture of membranes to assist delivery |
| 137 | Other procedures to assist delivery |
| 138 | Diagnostic amniocentesis |
| 139 | Fetal monitoring |
| 140 | Repair of current obstetric laceration |
| 141 | Other therapeutic obstetrical procedures |
| 142 | Partial excision bone |
| 143 | Bunionectomy or repair of toe deformities |
| 144 | Treatment, facial fracture or dislocation |
| 145 | Treatment, fracture or dislocation of radius and ulna |
| 146 | Treatment, fracture or dislocation of hip and femur |
| 147 | Treatment, fracture or dislocation of lower extremity (other than hip or femur) |
| 148 | Other fracture and dislocation procedure |
| 149 | Arthroscopy |
| 150 | Division of joint capsule, ligament or cartilage |
| 151 | Excision of semilunar cartilage of knee |
| 152 | Arthroplasty knee |
| 153 | Hip replacement, total and partial |
| 154 | Arthroplasty other than hip or knee |
| 155 | Arthrocentesis |
| 156 | Injections and aspirations of muscles, tendons, bursa, joints and soft tissue |
| 157 | Amputation of lower extremity |
| 158 | Spinal fusion |
| 159 | Other diagnostic procedures on musculoskeletal system |
| 160 | Other therapeutic procedures on muscles and tendons |
| 161 | Other OR therapeutic procedures on bone |
| 162 | Other OR therapeutic procedures on joints |
| 163 | Other non-OR therapeutic procedures on musculoskeletal system |
| 164 | Other OR therapeutic procedures on musculoskeletal system |
| 165 | Breast biopsy and other diagnostic procedures on breast |
| 166 | Lumpectomy, quadrantectomy of breast |
| 167 | Mastectomy |
| 168 | Incision and drainage, skin and subcutaneous tissue |
| 169 | Debridement of wound, infection or burn |
| 170 | Excision of skin lesion |
| 171 | Suture of skin and subcutaneous tissue |
| 172 | Skin graft |
| 173 | Other diagnostic procedures on skin and subcutaneous tissue |
| 174 | Other non-OR therapeutic procedures on skin and breast |
| 175 | Other OR therapeutic procedures on skin and breast |
| 176 | Other organ transplantation |
| 177 | Computerized axial tomography (CT) scan head |
| 178 | CT scan chest |
| 179 | CT scan abdomen |
| 180 | Other CT scan |
| 181 | Myelogram |
| 182 | Mammography |
| 183 | Routine chest X-ray |
| 184 | Intraoperative cholangiogram |
| 185 | Upper gastrointestinal X-ray |
| 186 | Lower gastrointestinal X-ray |
| 187 | Intravenous pyelogram |
| 188 | Cerebral arteriogram |
| 189 | Contrast aortogram |
| 190 | Contrast arteriogram of femoral and lower extremity arteries |
| 191 | Arterio- or venogram (not heart and head) |
| 192 | Diagnostic ultrasound of head and neck |
| 193 | Diagnostic ultrasound of heart (echocardiogram) |
| 194 | Diagnostic ultrasound of gastrointestinal tract |
| 195 | Diagnostic ultrasound of urinary tract |
| 196 | Diagnostic ultrasound of abdomen or retroperitoneum |
| 197 | Other diagnostic ultrasound |
| 198 | Magnetic resonance imaging |
| 199 | Electroencephalogram (EEG) |
| 200 | Nonoperative urinary system measurements |
| 201 | Cardiac stress tests |
| 202 | Electrocardiogram |
| 203 | Electrographic cardiac monitoring |
| 204 | Swan-Ganz catheterization for monitoring |
| 205 | Arterial blood gases |
| 206 | Microscopic examination (bacterial smear, culture, toxicology) |
| 207 | Radioisotope bone scan |
| 208 | Radioisotope pulmonary scan |
| 209 | Radioisotope scan and function studies |
| 210 | Other radioisotope scan |
| 211 | Therapeutic radiology |
| 212 | Diagnostic physical therapy |
| 213 | Physical therapy exercises, manipulation, and other procedures |
| 214 | Traction, splints, and other wound care |
| 215 | Other physical therapy and rehabilitation |
| 216 | Respiratory intubation and mechanical ventilation |
| 217 | Other respiratory therapy |
| 218 | Psychological and psychiatric evaluation and therapy |
| 219 | Alcohol and drug rehabilitation/detoxification |
| 220 | Ophthalmologic and otologic diagnosis and treatment |
| 221 | Nasogastric tube |
| 222 | Blood transfusion |
| 223 | Enteral and parenteral nutrition |
| 224 | Cancer chemotherapy |
| 225 | Conversion of cardiac rhythm |
| 226 | Other diagnostic radiology and related techniques |
| 227 | Other diagnostic procedures (interview, evaluation, consultation) |
| 228 | Prophylactic vaccinations and inoculations |
| 229 | Nonoperative removal of foreign body |
| 230 | Extracorporeal shock wave lithotripsy, other than urinary |
| 231 | Other therapeutic procedures |


#### CCSPXGRP

| **CCSPX** | **CCSPXGRP** | **CCSPXGRPLBL** |
|-----------|--------------|-----------------|
| 1 | 1 | Operations on the nervous system |
| 2 | 1 | Operations on the nervous system |
| 3 | 1 | Operations on the nervous system |
| 4 | 1 | Operations on the nervous system |
| 5 | 1 | Operations on the nervous system |
| 6 | 1 | Operations on the nervous system |
| 7 | 1 | Operations on the nervous system |
| 8 | 1 | Operations on the nervous system |
| 9 | 1 | Operations on the nervous system |
| 10 | 2 | Operations on the endocrine system |
| 11 | 2 | Operations on the endocrine system |
| 12 | 2 | Operations on the endocrine system |
| 13 | 3 | Operations on the eye |
| 14 | 3 | Operations on the eye |
| 15 | 3 | Operations on the eye |
| 16 | 3 | Operations on the eye |
| 17 | 3 | Operations on the eye |
| 18 | 3 | Operations on the eye |
| 19 | 3 | Operations on the eye |
| 20 | 3 | Operations on the eye |
| 21 | 3 | Operations on the eye |
| 22 | 4 | Operations on the ear |
| 23 | 4 | Operations on the ear |
| 24 | 4 | Operations on the ear |
| 25 | 4 | Operations on the ear |
| 26 | 4 | Operations on the ear |
| 27 | 5 | Operations on the nose, mouth, and pharynx |
| 28 | 5 | Operations on the nose, mouth, and pharynx |
| 29 | 5 | Operations on the nose, mouth, and pharynx |
| 30 | 5 | Operations on the nose, mouth, and pharynx |
| 31 | 5 | Operations on the nose, mouth, and pharynx |
| 32 | 5 | Operations on the nose, mouth, and pharynx |
| 33 | 5 | Operations on the nose, mouth, and pharynx |
| 34 | 6 | Operations on the respiratory system |
| 35 | 6 | Operations on the respiratory system |
| 36 | 6 | Operations on the respiratory system |
| 37 | 6 | Operations on the respiratory system |
| 38 | 6 | Operations on the respiratory system |
| 39 | 6 | Operations on the respiratory system |
| 40 | 6 | Operations on the respiratory system |
| 41 | 6 | Operations on the respiratory system |
| 42 | 6 | Operations on the respiratory system |
| 43 | 7 | Operations on the cardiovascular system |
| 44 | 7 | Operations on the cardiovascular system |
| 45 | 7 | Operations on the cardiovascular system |
| 46 | 7 | Operations on the cardiovascular system |
| 47 | 7 | Operations on the cardiovascular system |
| 48 | 7 | Operations on the cardiovascular system |
| 49 | 7 | Operations on the cardiovascular system |
| 50 | 7 | Operations on the cardiovascular system |
| 51 | 7 | Operations on the cardiovascular system |
| 52 | 7 | Operations on the cardiovascular system |
| 53 | 7 | Operations on the cardiovascular system |
| 54 | 7 | Operations on the cardiovascular system |
| 55 | 7 | Operations on the cardiovascular system |
| 56 | 7 | Operations on the cardiovascular system |
| 57 | 7 | Operations on the cardiovascular system |
| 58 | 7 | Operations on the cardiovascular system |
| 59 | 7 | Operations on the cardiovascular system |
| 60 | 7 | Operations on the cardiovascular system |
| 61 | 7 | Operations on the cardiovascular system |
| 62 | 7 | Operations on the cardiovascular system |
| 63 | 7 | Operations on the cardiovascular system |
| 64 | 8 | Operations on the hemic and lymphatic system |
| 65 | 8 | Operations on the hemic and lymphatic system |
| 66 | 8 | Operations on the hemic and lymphatic system |
| 67 | 8 | Operations on the hemic and lymphatic system |
| 68 | 9 | Operations on the digestive system |
| 69 | 9 | Operations on the digestive system |
| 70 | 9 | Operations on the digestive system |
| 71 | 9 | Operations on the digestive system |
| 72 | 9 | Operations on the digestive system |
| 73 | 9 | Operations on the digestive system |
| 74 | 9 | Operations on the digestive system |
| 75 | 9 | Operations on the digestive system |
| 76 | 9 | Operations on the digestive system |
| 77 | 9 | Operations on the digestive system |
| 78 | 9 | Operations on the digestive system |
| 79 | 9 | Operations on the digestive system |
| 80 | 9 | Operations on the digestive system |
| 81 | 9 | Operations on the digestive system |
| 82 | 9 | Operations on the digestive system |
| 83 | 9 | Operations on the digestive system |
| 84 | 9 | Operations on the digestive system |
| 85 | 9 | Operations on the digestive system |
| 86 | 9 | Operations on the digestive system |
| 87 | 9 | Operations on the digestive system |
| 88 | 9 | Operations on the digestive system |
| 89 | 9 | Operations on the digestive system |
| 90 | 9 | Operations on the digestive system |
| 91 | 9 | Operations on the digestive system |
| 92 | 9 | Operations on the digestive system |
| 93 | 9 | Operations on the digestive system |
| 94 | 9 | Operations on the digestive system |
| 95 | 9 | Operations on the digestive system |
| 96 | 9 | Operations on the digestive system |
| 97 | 9 | Operations on the digestive system |
| 98 | 9 | Operations on the digestive system |
| 99 | 9 | Operations on the digestive system |
| 100 | 10 | Operations on the urinary system |
| 101 | 10 | Operations on the urinary system |
| 102 | 10 | Operations on the urinary system |
| 103 | 10 | Operations on the urinary system |
| 104 | 10 | Operations on the urinary system |
| 105 | 10 | Operations on the urinary system |
| 106 | 10 | Operations on the urinary system |
| 107 | 10 | Operations on the urinary system |
| 108 | 10 | Operations on the urinary system |
| 109 | 10 | Operations on the urinary system |
| 110 | 10 | Operations on the urinary system |
| 111 | 10 | Operations on the urinary system |
| 112 | 10 | Operations on the urinary system |
| 113 | 11 | Operations on the male genital organs |
| 114 | 11 | Operations on the male genital organs |
| 115 | 11 | Operations on the male genital organs |
| 116 | 11 | Operations on the male genital organs |
| 117 | 11 | Operations on the male genital organs |
| 118 | 11 | Operations on the male genital organs |
| 119 | 12 | Operations on the female genital organs |
| 120 | 12 | Operations on the female genital organs |
| 121 | 12 | Operations on the female genital organs |
| 122 | 13 | Obstetrical procedures |
| 123 | 12 | Operations on the female genital organs |
| 124 | 12 | Operations on the female genital organs |
| 125 | 12 | Operations on the female genital organs |
| 126 | 12 | Operations on the female genital organs |
| 127 | 12 | Operations on the female genital organs |
| 128 | 12 | Operations on the female genital organs |
| 129 | 12 | Operations on the female genital organs |
| 130 | 12 | Operations on the female genital organs |
| 131 | 12 | Operations on the female genital organs |
| 132 | 12 | Operations on the female genital organs |
| 133 | 13 | Obstetrical procedures |
| 134 | 13 | Obstetrical procedures |
| 135 | 13 | Obstetrical procedures |
| 136 | 13 | Obstetrical procedures |
| 137 | 13 | Obstetrical procedures |
| 138 | 13 | Obstetrical procedures |
| 139 | 13 | Obstetrical procedures |
| 140 | 13 | Obstetrical procedures |
| 141 | 13 | Obstetrical procedures |
| 142 | 14 | Operations on the musculoskeletal system |
| 143 | 14 | Operations on the musculoskeletal system |
| 144 | 14 | Operations on the musculoskeletal system |
| 145 | 14 | Operations on the musculoskeletal system |
| 146 | 14 | Operations on the musculoskeletal system |
| 147 | 14 | Operations on the musculoskeletal system |
| 148 | 14 | Operations on the musculoskeletal system |
| 149 | 14 | Operations on the musculoskeletal system |
| 150 | 14 | Operations on the musculoskeletal system |
| 151 | 14 | Operations on the musculoskeletal system |
| 152 | 14 | Operations on the musculoskeletal system |
| 153 | 14 | Operations on the musculoskeletal system |
| 154 | 14 | Operations on the musculoskeletal system |
| 155 | 14 | Operations on the musculoskeletal system |
| 156 | 14 | Operations on the musculoskeletal system |
| 157 | 14 | Operations on the musculoskeletal system |
| 158 | 14 | Operations on the musculoskeletal system |
| 159 | 14 | Operations on the musculoskeletal system |
| 160 | 14 | Operations on the musculoskeletal system |
| 161 | 14 | Operations on the musculoskeletal system |
| 162 | 14 | Operations on the musculoskeletal system |
| 163 | 14 | Operations on the musculoskeletal system |
| 164 | 14 | Operations on the musculoskeletal system |
| 165 | 15 | Operations on the integumentary system |
| 166 | 15 | Operations on the integumentary system |
| 167 | 15 | Operations on the integumentary system |
| 168 | 15 | Operations on the integumentary system |
| 169 | 15 | Operations on the integumentary system |
| 170 | 15 | Operations on the integumentary system |
| 171 | 15 | Operations on the integumentary system |
| 172 | 15 | Operations on the integumentary system |
| 173 | 15 | Operations on the integumentary system |
| 174 | 15 | Operations on the integumentary system |
| 175 | 15 | Operations on the integumentary system |
| 176 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 177 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 178 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 179 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 180 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 181 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 182 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 183 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 184 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 185 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 186 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 187 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 188 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 189 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 190 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 191 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 192 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 193 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 194 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 195 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 196 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 197 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 198 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 199 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 200 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 201 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 202 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 203 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 204 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 205 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 206 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 207 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 208 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 209 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 210 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 211 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 212 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 213 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 214 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 215 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 216 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 217 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 218 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 219 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 220 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 221 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 222 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 223 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 224 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 225 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 226 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 227 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 228 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 229 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 230 | 16 | Miscellaneous diagnostic and therapeutic procs |
| 231 | 16 | Miscellaneous diagnostic and therapeutic procs |


#### Bill type

| **BTYPE** | **BTYPE_DESC** |
|-----------|----------------|
| 111 | Hospital based,  Inpatient Final Bill |
| 117 | Hospital based, Inpatient Replacement Bill |
| 121 | Hospital based, Inpatient Medicare Part B only |
| 127 | Hospital based, Inpatient Medicare Part B only, Replacement Bill |
| 131 | Hospital based, Outpatient Final Bill |
| 132 | Outpatient Interim - First Claim |
| 133 | Outpatient Interim - Continuing Claims |
| 134 | Outpatient Interim - Last Claim |
| 137 | Hospital based, Outpatient Replacement |
| 141 | Hospital based, laboratory final bill |
| 147 | Hospital based, laboratory Replacement |
| 181 | Swing Bed final bill |
| 187 | Swing Bed Replacement |
| 721 | Hospital Renal Dialysis Clinic |
| 727 | Hospital Renal Dialysis Replacement |
| 831 | Ambulatory |
| 837 | Ambulatory Replacement |
| 851 | Critical Access |
| 857 | Critical Access Replacement |
