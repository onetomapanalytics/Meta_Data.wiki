## [RAND](https://github.com/onetomapanalytics/Meta_Data/wiki/RAND---Hospital-Data) Data dictionary

| **Category** | **Variable** | **Label** | **Included in free datasets for registered users? (If no, then only available to subscribers)** | **Character or numeric?** |
|---|---|---|---|---|
| 01. Hospital identifiers, and cost reporting periods |  |  |  |  |
|  | FY_BGN_DT | Cost reporting period beginning date [FY_BGN_DT] | Yes | Numeric |
|  | FY_END_DT | Cost reporting period end date [FY_END_DT] | Yes | Numeric |
|  | PRVDR_CTGRY_CD | Category of provider/supplier (code reported in Provider of Services file) [PRVDR_CTGRY_CD] | Yes | Character |
|  | PRVDR_CTGRY_CD_formatted | Category of provider/supplier (meaning of code reported in Provider of Services file) [PRVDR_CTGRY_CD_formatted] | Yes | Character |
|  | PRVDR_CTGRY_SBTYP_CD | Category - subtype of provider (code reported in Provider of Services file) [PRVDR_CTGRY_SBTYP_CD] | Yes | Character |
|  | PRVDR_CTGRY_SBTYP_CD_formatted | Category - subtype of provider (meaning of code reported in Provider of Services file) [PRVDR_CTGRY_SBTYP_CD_formatted] | Yes | Character |
|  | RPT_STUS_CD | Cost report status (1=As Submitted, 2=Settled w/o Audit, 3=Settled with Audit, 4=Reopened, 5=Amended) [RPT_STUS_CD] | Yes | Character |
|  | cbsa | Market ID (U.S. Census code for core based statistical area, CBSA) [cbsa] | Yes | Character |
|  | cbsa_cnty_status | CBSA county status: Central or Outying [cbsa_cnty_status] | Yes | Character |
|  | cbsa_ind | CBSA indicator code: 0=Not, 1=Metro, 2=Micro [cbsa_ind] | Yes | Character |
|  | cbsa_name | Market name (U.S. Census name for core based statistical area, CBSA) [cbsa_name] | Yes | Character |
|  | county_name | County name [county_name] | Yes | Character |
|  | critical_access_hosp_pos | Hospital is a Critical Access Hospital (CAH) (Y/N) (as reported in Provider of Services file) [critical_access_hosp_pos] | Yes | Character |
|  | crp_midpoint | Midpoint of cost reporting period | Yes | Numeric |
|  | crp_midpoint_ffy | Federal fiscal year of midpoint of cost reporting period | Yes | Numeric |
|  | fips_st_cnty | FIPS state-county code [fips_st_cnty] | Yes | Character |
|  | hcr_begin_ffy | Federal fiscal year of beginning date of hospital cost reporting period [hcr_begin_ffy] | Yes | Numeric |
|  | hosp_city_pos | Hospital city (as reported in Provider of Services file) [hosp_city_pos] | Yes | Character |
|  | hosp_name_pos | Hospital name (as reported in Provider of Services file) [hosp_name_pos] | Yes | Character |
|  | hosp_street_address_pos | Hospital street address (as reported in Provider of Services file) [hosp_street_address_pos] | Yes | Character |
|  | hosp_zip5_pos | Hospital 5-digit zip code (as reported in Provider of Services file) [hosp_zip5_pos] | Yes | Character |
|  | in_compendium | Hospital CCN included (1=Y,0=N) in 2018 Compendium of US Health Systems Hospital Linkage File [in_compendium] | Yes | Numeric |
|  | ipps_hosp_pos | Hospital is subject to Medicare Inpatient Prospective Payment System (Y/N) (as reported in Provider of Services file) [ipps_hosp_pos] | Yes | Character |
|  | most_recent | Most recent cost report submitted? (0/1) [most_recent] | Yes | Numeric |
|  | prvdr_ctrl_type_cd | Provider control type code [prvdr_ctrl_type_cd] | Yes | Numeric |
|  | prvdr_num | Medicare provider number [prvdr_num] | Yes | Character |
|  | rpt_rec_num | Hospital cost report record number (with leading zeros) [rpt_rec_num] | Yes | Character |
|  | rural_urban | Rural-urban continuum code [rural_urban] | Yes | Character |
|  | rural_urban_desc | Rural-urban continuum code description [rural_urban_desc] | Yes | Character |
|  | source | Source of cost report data (2552-96 or 2552-10, year) [source] | Yes | Character |
|  | source_2552_10 | Cost report data is from form 2552-10 (0/1) [source_2552_10] | Yes | Numeric |
|  | state_abbreviation | State abbreviation [state_abbreviation] | Yes | Character |
|  | state_name | State name [state_name] | Yes | Character |
|  | FY_BGN_DT_1 | Beginning date of hospital fiscal year (first cost report used) [FY_BGN_DT_1] | No | Numeric |
|  | FY_BGN_DT_2 | Beginning date of hospital fiscal year (second cost report used -- blank if not used) [FY_BGN_DT_2] | No | Numeric |
|  | FY_BGN_DT_3 | Beginning date of hospital fiscal year (third cost report used -- blank if not used) [FY_BGN_DT_3] | No | Numeric |
|  | FY_END_DT_1 | End date of hospital fiscal year (first cost report used) [FY_END_DT_1] | No | Numeric |
|  | FY_END_DT_2 | End date of hospital fiscal year (second cost report used -- blank if not used) [FY_END_DT_2] | No | Numeric |
|  | FY_END_DT_3 | End date of hospital fiscal year (third cost report used -- blank if not used) [FY_END_DT_3] | No | Numeric |
|  | RPT_STUS_CD_1 | Cost report status code (first cost report used) (1=As Submitted, 2=Settled w/o Audit, 3=Settled with Audit, 4=Reopened, 5=Amended) [RPT_STUS_CD_1] | No | Character |
|  | RPT_STUS_CD_2 | Cost report status code (second cost report used -- blank if not used) (1=As Submitted, 2=Settled w/o Audit, 3=Settled with Audit, 4=Reopened, 5=Amended) [RPT_STUS_CD_2] | No | Character |
|  | RPT_STUS_CD_3 | Cost report status code (third cost report used -- blank if not used) (1=As Submitted, 2=Settled w/o Audit, 3=Settled with Audit, 4=Reopened, 5=Amended) [RPT_STUS_CD_3] | No | Character |
|  | chow_cnt | Number of times this hospital has undergone a change of ownership [chow_cnt] | No | Numeric |
|  | chow_dt | Effective date of most recent change of ownership [chow_dt] | No | Numeric |
|  | cy | Calendar year [cy] | No | Numeric |
|  | days_in_reporting_period | Days in reporting period [days_in_reporting_period] | No | Numeric |
|  | ffy | Federal fiscal year (October-September) [ffy] | No | Numeric |
|  | health_sys_city | Compendium of US Health Systems 2018 health system city [health_sys_city] | No | Character |
|  | health_sys_id | Compendium of US Health Systems 2018 health system ID [health_sys_id] | No | Character |
|  | health_sys_name | Compendium of US Health Systems 2018 health system name [health_sys_name] | No | Character |
|  | health_sys_state | Compendium of US Health Systems 2018 health system state [health_sys_state] | No | Character |
|  | hfy | Federal fiscal year (October-September) in which hospital fiscal year begins [hfy] | No | Numeric |
|  | n_hosp_reporting | Number of hospitals reporting [n_hosp_reporting] | No | Numeric |
|  | n_hosp_years_reporting | Number of hospital-years reporting [n_hosp_years_reporting] | No | Numeric |
|  | provider_type | Type of hospital (HOSP=IPPS or CAH community hospital, SPHO=specialty hospital) (as reported in Provider of Services file) [provider_type] | No | Character |
|  | rpt_rec_num_1 | Hospital cost report record number (first cost report used) [rpt_rec_num_1] | No | Character |
|  | rpt_rec_num_2 | Hospital cost report record number (second cost report used -- blank if not used) [rpt_rec_num_2] | No | Character |
|  | rpt_rec_num_3 | Hospital cost report record number (third cost report used -- blank if not used) [rpt_rec_num_3] | No | Character |
|  | share_of_time_period_with_report | Share of the time period with cost report data [share_of_time_period_with_report] | No | Numeric |
|  | source_1 | Hospital cost report source (first cost report used) [source_1] | No | Character |
|  | source_2 | Hospital cost report source (second cost report used -- blank if not used) [source_2] | No | Character |
|  | source_3 | Hospital cost report source (third cost report used -- blank if not used) [source_3] | No | Character |
|  | specialty_hosp_subtype_pos | Subtype of specialty hospital (blank if community hospital) (as reported in Provider of Services file) [specialty_hosp_subtype_pos] | No | Character |
|  | wt_cy | Cost report data are included representing this share of the year (0.5=six months, 1.0=full year, etc.) [wt_cy] | No | Numeric |
|  | wt_cy_1 | Share of time period covered by first cost report used [wt_cy_1] | No | Numeric |
|  | wt_cy_2 | Share of time period covered by second cost report used [wt_cy_2] | No | Numeric |
|  | wt_cy_3 | Share of time period covered by third cost report used [wt_cy_3] | No | Numeric |
|  | wt_ffy | Cost report data are included representing this share of the year (0.5=six months, 1.0=full year, etc.) [wt_ffy] | No | Numeric |
|  | wt_ffy_1 | Share of time period covered by first cost report used [wt_ffy_1] | No | Numeric |
|  | wt_ffy_2 | Share of time period covered by second cost report used [wt_ffy_2] | No | Numeric |
|  | wt_ffy_3 | Share of time period covered by third cost report used [wt_ffy_3] | No | Numeric |
|  | wt_hfy | Cost report data are included representing this share of the year (0.5=six months, 1.0=full year, etc.) [wt_hfy] | No | Numeric |
|  | wt_hfy_1 | Share of time period covered by first cost report used [wt_hfy_1] | No | Numeric |
|  | wt_hfy_2 | Share of time period covered by second cost report used [wt_hfy_2] | No | Numeric |
|  | wt_hfy_3 | Share of time period covered by third cost report used [wt_hfy_3] | No | Numeric |
|  | wt_rep_cy_1 | Share of first cost report in time period [wt_rep_cy_1] | No | Numeric |
|  | wt_rep_cy_2 | Share of second cost report in time period [wt_rep_cy_2] | No | Numeric |
|  | wt_rep_cy_3 | Share of third cost report in time period [wt_rep_cy_3] | No | Numeric |
|  | wt_rep_cy_4 | Share of fourth cost report in time period [wt_rep_cy_4] | No | Numeric |
|  | wt_rep_ffy_1 | Share of first cost report in time period [wt_rep_ffy_1] | No | Numeric |
|  | wt_rep_ffy_2 | Share of second cost report in time period [wt_rep_ffy_2] | No | Numeric |
|  | wt_rep_ffy_3 | Share of third cost report in time period [wt_rep_ffy_3] | No | Numeric |
|  | wt_rep_ffy_4 | Share of fourth cost report in time period [wt_rep_ffy_4] | No | Numeric |
|  | wt_rep_hfy_1 | Share of first cost report in time period [wt_rep_hfy_1] | No | Numeric |
|  | wt_rep_hfy_2 | Share of second cost report in time period [wt_rep_hfy_2] | No | Numeric |
|  | wt_rep_hfy_3 | Share of third cost report in time period [wt_rep_hfy_3] | No | Numeric |
| 02. Hospital characteristics |  |  |  |  |
|  | any_home_office_costs | Are there any related organization or home office costs (as defined in CMS Pub. 15-1, chapter 10)? [any_home_office_costs] | Yes | Character |
|  | bed_days_available | Bed-days available (staffed) during cost reporting period [bed_days_available] | Yes | Numeric |
|  | beds | Beds [beds] | Yes | Numeric |
|  | chain_city_only10 | If this facility is part of a chain organization, the city of the home office [chain_city_only10] | Yes | Character |
|  | chain_name_only10 | If this facility is part of a chain organization, the name of the home office [chain_name_only10] | Yes | Character |
|  | chain_state_only10 | If this facility is part of a chain organization, the state of the home office [chain_state_only10] | Yes | Character |
|  | chain_street_address_only10 | If this facility is part of a chain organization, the street address of the home office [chain_street_address_only10] | Yes | Character |
|  | chain_zip_only10 | If this facility is part of a chain organization, the zip code of the home office [chain_zip_only10] | Yes | Character |
|  | critical_access_hosp_hcr | Critical access hospital? (Y/N) (as reported in the hospital cost report) [critical_access_hosp_hcr] | Yes | Character |
|  | employees_FTEs | Employees on payroll (full-time equivalents) [employees_FTEs] | Yes | Numeric |
|  | home_office_chain_number |  If any_home_office_costs=yes and home office costs are claimed, home office chain number [home_office_chain_number] | Yes | Character |
|  | hosp_city_hcr | Hospital city (as reported in the hospital cost report) [hosp_city_hcr] | Yes | Character |
|  | hosp_name_hcr | Hospital name (as reported in the hospital cost report) [hosp_name_hcr] | Yes | Character |
|  | hosp_street_address_hcr | Hospital street address (as reported in the hospital cost report) [hosp_street_address_hcr] | Yes | Character |
|  | hosp_zip5_hcr | Hospital zip code (as reported in the hospital cost report) [hosp_zip5_hcr] | Yes | Character |
|  | impact_cmi | Medicare casemix index (CMI) from CMS hospital impact files [impact_cmi] | Yes | Numeric |
|  | internres_per_bed | Interns and residents (full-time equivalents) per bed [internres_per_bed] | Yes | Numeric |
|  | ownership_forprofit | Ownership: Proprietary (for-profit) [ownership_forprofit] | Yes | Numeric |
|  | ownership_government | Ownership: Governmental [ownership_government] | Yes | Numeric |
|  | ownership_hcris_only10 | Type of ownership control (2552-10 only) [ownership_hcris_only10] | Yes | Character |
|  |  |  |  |  |
| Values: |  |  |  |  |
| 1 = Voluntary Nonprofit, Church |  |  |  |  |
| 2 = Voluntary Nonprofit, Other |  |  |  |  |
| 3 = Proprietary, Individual |  |  |  |  |
| 4 = Proprietary, Corporation |  |  |  |  |
| 5 = Proprietary, Partnership |  |  |  |  |
| 6 = Proprietary, Other |  |  |  |  |
| 7 = Governmental, Federal |  |  |  |  |
| 8 = Government, City-County |  |  |  |  |
| 9 = Governmental, County |  |  |  |  |
| 10 = Governmental, State |  |  |  |  |
| 11 = Governmental, Hospital District |  |  |  |  |
| 12 = Governmental, City |  |  |  |  |
| 13 = Governmental, Other" | Yes | Yes | Yes | Yes |
|  | ownership_nonprofit | Ownership: Voluntary (non-profit) [ownership_nonprofit] | Yes | Numeric |
|  | teach_hosp_cost_reim_hcr | If teaching hospital, did hospital elect cost reimbursement for physicians' services as defined in CMS Pub. 15-1, section 2148? [teach_hosp_cost_reim_hcr] | Yes | Character |
|  | teach_hosp_hcr | Is this a hospital involved in training residents in approved GME programs? [teach_hosp_hcr] | Yes | Character |
|  | adult_peds_beds | Adult and pediatric hospital beds [adult_peds_beds] | No | Numeric |
|  | beds_incl_subprov | Beds (including subproviders) [beds_incl_subprov] | No | Numeric |
|  | burn_ic_beds | Burn intensive care beds [burn_ic_beds] | No | Numeric |
|  | coronary_care_beds | Coronary care beds [coronary_care_beds] | No | Numeric |
|  | inpat_length_of_stay | Inpatient length of stay [inpat_length_of_stay] | No | Numeric |
|  | intensive_care_beds_only10 | Intensive care beds (2552-10 only) [intensive_care_beds_only10 | No | Numeric |
|  | intensive_care_beds_only96 | Intensive care beds (2552-96 only) [intensive_care_beds_only96 | No | Numeric |
|  | internres_FTEs | Interns and residents (full-time equivalents) [internres_FTEs] | No | Numeric |
|  | internres_FTEs_incl_subprov | Interns and residents (full-time equivalents, including subproviders) [internres_FTEs_incl_subprov] | No | Numeric |
|  | major_teaching | Major teaching hospital (interns and residents-to-bed>0.25) [major_teaching] | No | Numeric |
|  | minor_teaching | Minor teaching hospital (interns and residents-to-bed between 0 and 0.25) [minor_teaching] | No | Numeric |
|  | other_spec_care_beds | Other specialty care beds [other_spec_care_beds] | No | Numeric |
|  | ownership_hcris_only96 | Type of ownership control (2552-96 only) [ownership_hcris_only96] | No | Numeric |
|  |  |  |  |  |
| See ownership_hcris_only10 for value labels" | Yes | Yes | Yes | Yes |
|  | per_mdcr_depend_hosp | Periods in report when facility is a Medicare dependent hospital [per_mdcr_depend_hosp] | No | Numeric |
|  | per_sole_comm_hosp | Periods in report when facility is a sole community hospital [per_sole_comm_hosp] | No | Numeric |
|  | receives_low_vol_adj_only10 | Receives low volume adjustment (Y/N) (2552-10 only) [receives_low_vol_adj_only10] | No | Character |
|  | resident_FTEs_unwtd_uncapped | Resident FTE count for allopathic and osteopathic programs (unweighted, uncapped) [resident_FTEs_unwtd_uncapped] | No | Numeric |
|  | surgical_ic_beds | Surgical intensive care beds [surgical_ic_beds] | No | Numeric |
|  | teach_hosp_addl_FTEs_hcr_only10 | Did hospital receive additional FTE slots under ACA section 5503? [teach_hosp_addl_FTEs_hcr_only10] | No | Character |
|  | teach_hosp_nurs_alld_hcr_only10 | Is hospital claiming nursing school and/or allied health costs for a program that meets the provider-operated criteria under section 413.85? [teach_hosp_nurs_alld_hcr_only10] | No | Character |
|  | tot_adult_peds_beds | Total adult and pediatric peds (excluding observational beds) [tot_adult_peds_beds] | No | Numeric |
|  | type_hosp | Type of hospital (as reported in the hospital cost report) (1=general short-term, 2=general long-term, 3=cancer, 4=psych, 5=rehab, 6=religious nonmedical, 7=childrens, 8=alcohol and drug, 9=other) [type_hosp] | No | Numeric |
| 03. Medicare provider numbers |  |  |  |  |
|  | hospbased_clinic2_prvdr_num | Hospital-based clinic 2 provider number (CMS certification number [CCN]) [hospbased_clinic2_prvdr_num] | No | Character |
|  | hospbased_clinic3_prvdr_num | Hospital-based clinic 3 provider number (CMS certification number [CCN]) [hospbased_clinic3_prvdr_num] | No | Character |
|  | hospbased_clinic4_prvdr_num | Hospital-based clinic 4 provider number (CMS certification number [CCN]) [hospbased_clinic4_prvdr_num] | No | Character |
|  | hospbased_clinic5_prvdr_num | Hospital-based clinic 5 provider number (CMS certification number [CCN]) [hospbased_clinic5_prvdr_num] | No | Character |
|  | hospbased_clinic_prvdr_num | Hospital-based clinic provider number (CMS certification number [CCN]) [hospbased_clinic_prvdr_num] | No | Character |
|  | hospbased_hha2_prvdr_num | Hospital-based home health agency 2 (HHA) provider number (CMS certification number [CCN]) [hospbased_hha2_prvdr_num] | No | Character |
|  | hospbased_hha_prvdr_num | Hospital-based home health agency (HHA) provider number (CMS certification number [CCN]) [hospbased_hha_prvdr_num] | No | Character |
|  | hospbased_hospice_prvdr_num | Hospital-based hospice provider number (CMS certification number [CCN]) [hospbased_hospice_prvdr_num] | No | Character |
|  | hospbased_nf_prvdr_num | Hospital-based nursing facility (NF) provider number (CMS certification number [CCN]) [hospbased_nf_prvdr_num] | No | Character |
|  | hospbased_snf_prvdr_num | Hospital-based skilled nursing facility (SNF) provider number (CMS certification number [CCN]) [hospbased_snf_prvdr_num] | No | Character |
|  | outpat_rehab_prvdr_num_only96 | Outpatient rehabilitation provider number (CMS certification number [CCN]) [outpat_rehab_prvdr_num_only96] | No | Character |
|  | renal_dialysis2_prvdr_num | Hospital-based renal dialysis 2 provider number (CMS certification number [CCN]) [renal_dialysis2_prvdr_num] | No | Character |
|  | renal_dialysis3_prvdr_num | Hospital-based renal dialysis 3 provider number (CMS certification number [CCN]) [renal_dialysis3_prvdr_num] | No | Character |
|  | renal_dialysis4_prvdr_num | Hospital-based renal dialysis 4 provider number (CMS certification number [CCN]) [renal_dialysis4_prvdr_num] | No | Character |
|  | renal_dialysis5_prvdr_num | Hospital-based renal dialysis 5 provider number (CMS certification number [CCN]) [renal_dialysis5_prvdr_num] | No | Character |
|  | renal_dialysis_prvdr_num | Hospital-based renal dialysis provider number (CMS certification number [CCN]) [renal_dialysis_prvdr_num] | No | Character |
|  | sepcertd_asc_prvdr_num | Separately certified ambulatory surgical center (ASC) provider number (CMS certification number [CCN]) [sepcertd_asc_prvdr_num] | No | Character |
|  | subprov2_prvdr_num_only96 | Subprovider 2 provider number (CMS certification number [CCN]) (2552-96 only) [subprov2_prvdr_num_only96] | No | Character |
|  | subprov3_prvdr_num_only96 | Subprovider 3 provider number (CMS certification number [CCN]) (2552-96 only) [subprov3_prvdr_num_only96] | No | Character |
|  | subprov4_prvdr_num_only96 | Subprovider 4 provider number (CMS certification number [CCN]) (2552-96 only) [subprov4_prvdr_num_only96] | No | Character |
|  | subprov5_prvdr_num_only96 | Subprovider 5 provider number (CMS certification number [CCN]) (2552-96 only) [subprov5_prvdr_num_only96] | No | Character |
|  | subprov_ipf_prvdr_num_only10 | Subprovider inpatient psychiatric facility (IPF) provider number (CMS certification number [CCN]) (2552-10 only) [subprov_ipf_prvdr_num_only10] | No | Character |
|  | subprov_irf_prvdr_num_only10 | Subprovider inpatient rehabilitation facility (IRF) provider number (CMS certification number [CCN]) (2552-10 only) [subprov_irf_prvdr_num_only10] | No | Character |
|  | subprov_other_prvdr_num_only10 | Other subprovider provider number (CMS certification number [CCN]) (2552-10 only) [subprov_other_prvdr_num_only10] | No | Character |
|  | subprov_prvdr_num_only96 | Subprovider provider number (CMS certification number [CCN]) (2552-96 only) [subprov_prvdr_num_only96] | No | Character |
|  | swingbed_nf_prvdr_num | Swing bed nursing facility (NF) provider number (CMS certification number [CCN]) [swingbed_nf_prvdr_num] | No | Character |
|  | swingbed_snf_prvdr_num | Swing bed skilled nursing facility (SNF) provider number (CMS certification number [CCN]) [swingbed_snf_prvdr_num] | No | Character |
| 04. Financial performance |  |  |  |  |
|  | occupancy | Occupancy [occupancy] | Yes | Numeric |
|  | operating_margin | Operating margin [operating_margin] | Yes | Numeric |
|  | total_uncomp_expnsshr_only10 | Total unreimbursed and uncompensated care cost (Medicaid/CHIP plus charity care plus bad debt) as a share of operating expenses (2552-10 only) [total_uncomp_expnsshr_only10] | Yes | Numeric |
|  | admin_cost_share | Administrative costs (admin and general + nursing admin + medical records) as a share of reimbursable net expenses [admin_cost_share] | No | Numeric |
|  | admin_cost_share_inclmixed | Administrative costs (including share of mixed categories) as a share of administrative, clinical, and mixed activities [admin_cost_share_inclmixed] | No | Numeric |
|  | admin_costs | Administrative costs (admin and general + nursing admin + medical records) [admin_costs] | No | Numeric |
|  | baddebt_nonmdcr_expnsshr_only10 | Cost of non-Medicare bad debt as a share of operating expenses (2552-10 only) [baddebt_nonmdcr_expnsshr_only10] | No | Numeric |
|  | cash_flow_margin | Cash flow margin [cash_flow_margin] | No | Numeric |
|  | charity_uncomp_expnsshr_only10 | Cost of charity care as a share of operating expenses (2552-10 only) [charity_uncomp_expnsshr_only10] | No | Numeric |
|  | charityin_uncomp_expnsshr_only10 | Cost of charity care for the insured as a share of operating expenses (2552-10 only) [charityin_uncomp_expnsshr_only10] | No | Numeric |
|  | charityun_uncomp_expnsshr_only10 | Cost of charity care for the uninsured as a share of operating expenses (2552-10 only) [charityun_uncomp_expnsshr_only10] | No | Numeric |
|  | costs_per_discharge_equivalent | Costs per discharge equivalent [costs_per_discharge_equivalent] | No | Numeric |
|  | current_ratio | Current ratio [current_ratio] | No | Numeric |
|  | days_cash_on_hand | Days cash on hand [days_cash_on_hand] | No | Numeric |
|  | days_in_gross_accounts_recvable | Days in gross accounts receivable [days_in_gross_accounts_recvable] | No | Numeric |
|  | days_in_net_accounts_receivable | Days in net accounts receivable [days_in_net_accounts_receivable] | No | Numeric |
|  | discharge_equivalents_per_FTE | Discharge equivalents (annualized) per full-time equivalent employee (FTE) [discharge_equivalents_per_FTE] | No | Numeric |
|  | equity_financing | Equity financing [equity_financing] | No | Numeric |
|  | income_cont_invest_approp | Income from contributions, investments, and government appropriations [income_cont_invest_approp] | No | Numeric |
|  | mdcdchip_uncomp_expnsshr_only10 | Total Medicaid/CHIP uncompensated care cost as a share of operating expenses (2552-10 only) [mdcdchip_uncomp_expnsshr_only10] | No | Numeric |
|  | mdcr_inpat_costs_per_disc | Medicare inpatient operating costs per Medicare inpatient hospital discharge [mdcr_inpat_costs_per_disc] | No | Numeric |
|  | mdcr_inpat_costs_per_disc_CMIadj | Medicare inpatient operating costs per Medicare inpatient hospital discharge, adjusted for Medicare casemix index (CMI) [mdcr_inpat_costs_per_disc_CMIadj] | No | Numeric |
|  | return_on_equity | Return on equity [return_on_equity] | No | Numeric |
|  | salaries_bens_per_FTE | Average salary and employee benefits per employee on payroll (full-time equivalents) [salaries_bens_per_FTE] | No | Numeric |
|  | total_margin | Total margin [total_margin] | No | Numeric |
|  | total_salaries_bens | Total salaries and employee benefits [total_salaries_bens] | No | Numeric |
| 05. Balance sheet |  |  |  |  |
|  | accounts_receivable |  Accounts receivable [accounts_receivable] | No | Numeric |
|  | accumulated_depreciation | Accumulated depreciation [accumulated_depreciation] | No | Numeric |
|  | allowances_for_uncollectibles |  Allowances for uncollectible notes and accounts receivable [allowances_for_uncollectibles] | No | Numeric |
|  | auto_truck_deprec | Accumulated depreciation, automobiles and trucks [auto_truck_deprec] | No | Numeric |
|  | buildings_deprec | Accumulated depreciation, buildings [buildings_deprec] | No | Numeric |
|  | cash_on_hand_and_in_banks |  Cash on hand and in banks [cash_on_hand_and_in_banks] | No | Numeric |
|  | due_from_other_funds |  Due from other funds [due_from_other_funds] | No | Numeric |
|  | fixed_equip_deprec | Accumulated depreciation, fixed equipment [fixed_equip_deprec] | No | Numeric |
|  | hit_desig_assets_deprec_only10 | Accumulated depreciation, health IT designated assets (2552-10 only) [hit_desig_assets_deprec_only10] | No | Numeric |
|  | inventory |  Inventory [inventory] | No | Numeric |
|  | land_deprec_only96 | Accumulated depreciation, land (2552-96 only) [land_deprec_only96] | No | Numeric |
|  | land_imprv_deprec | Accumulated depreciation, land improvements [land_imprv_deprec] | No | Numeric |
|  | lease_imprv_deprec | Accumulated depreciation, leasehold improvements [lease_imprv_deprec] | No | Numeric |
|  | maj_movable_equip_deprec | Accumulated depreciation, major movable equipment [maj_movable_equip_deprec] | No | Numeric |
|  | min_equip_deprec | Accumulated depreciation, minor equipment [min_equip_deprec] | No | Numeric |
|  | notes_loans_payable_st | Notes and loans payable, short-term [notes_loans_payable_st] | No | Numeric |
|  | notes_receivable |  Notes receivable [notes_receivable] | No | Numeric |
|  | other_assets_deposits_on_leases |  Deposits on leases [other_assets_deposits_on_leases] | No | Numeric |
|  | other_assets_due_from_ownroffcr |  Due from owners/officers [other_assets_due_from_ownroffcr] | No | Numeric |
|  | other_assets_investments | Investments [other_assets_investments] | No | Numeric |
|  | other_assets_other |  Other assets [other_assets_other] | No | Numeric |
|  | other_current_assets |  Other current assets [other_current_assets] | No | Numeric |
|  | other_receivables |  Other receivables [other_receivables] | No | Numeric |
|  | prepaid_expenses |  Prepaid expenses [prepaid_expenses] | No | Numeric |
|  | temporary_investments |  Temporary investments [temporary_investments] | No | Numeric |
|  | tot_assets_endfund | Total assets, endowment fund [tot_assets_endfund] | No | Numeric |
|  | tot_assets_genfund | Total assets, general fund [tot_assets_genfund] | No | Numeric |
|  | tot_assets_plantfund | Total assets, plant fund [tot_assets_plantfund] | No | Numeric |
|  | tot_assets_specfund | Total assets, special fund [tot_assets_specfund] | No | Numeric |
|  | tot_cur_assets_endfund | Total current assets, endowment fund [tot_cur_assets_endfund] | No | Numeric |
|  | tot_cur_assets_genfund | Total current assets, general fund, Subtotal (all inpatient, ancillary, and outpatient centers) [tot_cur_assets_genfund] | No | Numeric |
|  | tot_cur_assets_plantfund | Total current assets, plant fund [tot_cur_assets_plantfund] | No | Numeric |
|  | tot_cur_assets_specfund | Total current assets, special fund [tot_cur_assets_specfund] | No | Numeric |
|  | tot_cur_liab_endfund | Total current liabilities, endowment fund [tot_cur_liab_endfund] | No | Numeric |
|  | tot_cur_liab_genfund | Total current liabilities, general fund [tot_cur_liab_genfund] | No | Numeric |
|  | tot_cur_liab_plantfund | Total current liabilities, plant fund [tot_cur_liab_plantfund] | No | Numeric |
|  | tot_cur_liab_specfund | Total current liabilities, special fund [tot_cur_liab_specfund] | No | Numeric |
|  | tot_fixed_assets_endfund | Total fixed assets, endowment fund [tot_fixed_assets_endfund] | No | Numeric |
|  | tot_fixed_assets_genfund | Total fixed assets, general fund [tot_fixed_assets_genfund] | No | Numeric |
|  | tot_fixed_assets_plantfund | Total fixed assets, plant fund [tot_fixed_assets_plantfund] | No | Numeric |
|  | tot_fixed_assets_specfund | Total fixed assets, special fund [tot_fixed_assets_specfund] | No | Numeric |
|  | tot_fundbal_endfund | Total fund balances, endowment fund [tot_fundbal_endfund] | No | Numeric |
|  | tot_fundbal_genfund | Total fund balances, general fund [tot_fundbal_genfund] | No | Numeric |
|  | tot_fundbal_plantfund | Total fund balances, plant fund [tot_fundbal_plantfund] | No | Numeric |
|  | tot_fundbal_specfund | Total fund balances, special fund [tot_fundbal_specfund] | No | Numeric |
|  | tot_liab_endfund | Total liabilities, endowment fund [tot_liab_endfund] | No | Numeric |
|  | tot_liab_fundbal_endfund | Total liabilities and fund balances, endowment fund [tot_liab_fundbal_endfund] | No | Numeric |
|  | tot_liab_fundbal_genfund | Total liabilities and fund balances, general fund [tot_liab_fundbal_genfund] | No | Numeric |
|  | tot_liab_fundbal_plantfund | Total liabilities and fund balances, plant fund [tot_liab_fundbal_plantfund] | No | Numeric |
|  | tot_liab_fundbal_specfund | Total liabilities and fund balances, special fund [tot_liab_fundbal_specfund] | No | Numeric |
|  | tot_liab_genfund | Total liabilities, general fund [tot_liab_genfund] | No | Numeric |
|  | tot_liab_plantfund | Total liabilities, plant fund [tot_liab_plantfund] | No | Numeric |
|  | tot_liab_specfund | Total liabilities, special fund [tot_liab_specfund] | No | Numeric |
|  | tot_longterm_liab_endfund | Total long-term liabilities, endowment fund [tot_longterm_liab_endfund] | No | Numeric |
|  | tot_longterm_liab_genfund | Total long-term liabilities, general fund [tot_longterm_liab_genfund] | No | Numeric |
|  | tot_longterm_liab_plantfund | Total long-term liabilities, plant fund [tot_longterm_liab_plantfund] | No | Numeric |
|  | tot_longterm_liab_specfund | Total long-term liabilities, special fund [tot_longterm_liab_specfund] | No | Numeric |
|  | tot_other_assets_endfund | Total other assets, endowment fund [tot_other_assets_endfund] | No | Numeric |
|  | tot_other_assets_genfund | Total other assets, general fund [tot_other_assets_genfund] | No | Numeric |
|  | tot_other_assets_plantfund | Total other assets, plant fund [tot_other_assets_plantfund] | No | Numeric |
|  | tot_other_assets_specfund | Total other assets, special fund [tot_other_assets_specfund] | No | Numeric |
|  | tot_reserves_endfund_only10 | Total reserves, endowment fund (2552-10 only) [tot_reserves_endfund_only10] | No | Numeric |
|  | tot_reserves_genfund_only10 | Total reserves, general fund (2552-10 only) [tot_reserves_genfund_only10] | No | Numeric |
|  | tot_reserves_plantfund_only10 | Total reserves, plant fund (2552-10 only) [tot_reserves_plantfund_only10] | No | Numeric |
|  | tot_reserves_specfund_only10 | Total reserves, specific purpose fund (2552-10 only) [tot_reserves_specfund_only10] | No | Numeric |
|  | total_assets | Total assets [total_assets] | No | Numeric |
|  | total_current_assets | Total current assets [total_current_assets] | No | Numeric |
|  | total_current_liabilities | Total current liabilities [total_current_liabilities] | No | Numeric |
|  | total_fixed_assets | Total fixed assets [total_fixed_assets] | No | Numeric |
|  | total_fund_balances | Total fund balances [total_fund_balances] | No | Numeric |
|  | total_other_assets | Total other assets [total_other_assets] | No | Numeric |
| 06. Medicare charges, costs, and revenues |  |  |  |  |
|  | allowable_dsh_pctg | Disproportionate share (DSH) adjustment, Allowable disproportionate share percentage [allowable_dsh_pctg] | Yes | Numeric |
|  | mdcr_adjstmnt_reimb_bad_debt | Medicare adjusted reimbursable bad debts, Other Outpatient Service (specify) [mdcr_adjstmnt_reimb_bad_debt] | Yes | Numeric |
|  | mdcr_dgme_pymt | Medicare direct graduate medical education payment, Clinic [mdcr_dgme_pymt] | Yes | Numeric |
|  | mdcr_dsh_adjustment | Disproportionate share (DSH) adjustment,  [mdcr_dsh_adjustment] | Yes | Numeric |
|  | mdcr_ime_pymt | Indirect medical education (IME) adjustment, Medicare IME payments [mdcr_ime_pymt] | Yes | Numeric |
|  | mdcr_inpat_cost_to_charge_ratio | Medicare inpatient cost-to-charge ratio [mdcr_inpat_cost_to_charge_ratio] | Yes | Numeric |
|  | mdcr_inpat_costreim_acute_cost | Medicare inpatient acute costs [mdcr_inpat_costreim_acute_cost] | Yes | Numeric |
|  | mdcr_inpat_costreim_costsrvcs | Medicare inpatient under cost reimbursement, costs of covered services [mdcr_inpat_costreim_costsrvcs] | Yes | Numeric |
|  | mdcr_inpat_costreim_primpayer | Medicare inpatient under cost reimbursement, primary payer payments [mdcr_inpat_costreim_primpayer] | Yes | Numeric |
|  | mdcr_inpat_costs | Total Medicare inpatient operating costs [mdcr_inpat_costs] | Yes | Numeric |
|  | mdcr_inpat_margin | Medicare inpatient margin [mdcr_inpat_margin] | Yes | Numeric |
|  | mdcr_inpat_pps_pymts | Medicare inpatient payments under prospective payment system [mdcr_inpat_pps_pymts] | Yes | Numeric |
|  | mdcr_inpat_revs | Medicare inpatient revenues [mdcr_inpat_revs] | Yes | Numeric |
|  | mdcr_margin | Medicare margin (inpatient plus outpatient) [mdcr_margin] | Yes | Numeric |
|  | mdcr_outpat_charges | Medicare outpatient charges [mdcr_outpat_charges] | Yes | Numeric |
|  | mdcr_outpat_cost_to_charge_ratio | Medicare outpatient cost-to-charge ratio [mdcr_outpat_cost_to_charge_ratio] | Yes | Numeric |
|  | mdcr_outpat_costs | Medicare outpatient costs [mdcr_outpat_costs] | Yes | Numeric |
|  | mdcr_outpat_lesser_costchg | Medicare outpatient, lesser of costs or charges [mdcr_outpat_lesser_costchg] | Yes | Numeric |
|  | mdcr_outpat_margin | Medicare outpatient margin [mdcr_outpat_margin] | Yes | Numeric |
|  | mdcr_outpat_pps_pymts | Medicare outpatient payments under prospective payment [mdcr_outpat_pps_pymts] | Yes | Numeric |
|  | mdcr_outpat_revs | Medicare outpatient revenues [mdcr_outpat_revs] | Yes | Numeric |
|  | mdcr_reimb_bad_debt | Medicare allowable bad debts, Observation Beds (see instructions) [mdcr_reimb_bad_debt] | Yes | Numeric |
|  | pctg_mdcd_days_to_inpat_days | Disproportionate share (DSH) adjustment, Percentage of Medicaid patient days to total days reported on Worksheet S-3, Part I [pctg_mdcd_days_to_inpat_days] | Yes | Numeric |
|  | pctg_ssi_days_to_mdcr_partA_days | Disproportionate share (DSH) adjustment, Percentage of SSI recipient patient days to Medicare Part A patient days [pctg_ssi_days_to_mdcr_partA_days] | Yes | Numeric |
|  | resident_to_bed_ratio_currentyr | Indirect medical education (IME) adjustment,  Current year resident to bed ratio [resident_to_bed_ratio_currentyr] | Yes | Numeric |
|  | sum_pctg_ssi_mdcd_days | Disproportionate share (DSH) adjustment, Sum of SSI days and Medicaid days percentages [sum_pctg_ssi_mdcd_days] | Yes | Numeric |
|  | HAC_adjust_only10 | Hospital-acquired conditino (HAC) program payment reduction adjustment amount (2552-10 only) [HAC_adjust_only10] | No | Numeric |
|  | HRRP_adjust_MDHonly_only10 | Hospital readmission reduction (HRR) adjustment amount relative to the HSP bonus payment (MDH use only) (2552-10 only) [HRRP_adjust_MDHonly_only10] | No | Numeric |
|  | HRRP_adjust_only10 | Adjustment amount resulting from the hospital readmission reduction (HRR) program (2552-10 only) [HRRP_adjust_only10] | No | Numeric |
|  | HVBP_adjust_MDHonly_only10 | Hospital value-based purchasing (HVBP) adjustment amount relative to the HSP bonus payment (MDH use only) (2552-10 only) [HVBP_adjust_MDHonly_only10] | No | Numeric |
|  | HVBP_adjust_only10 | Payment adjustment amount for the HVBP program (2552-10 only) [HVBP_adjust_only10] | No | Numeric |
|  | PioneerACO_adjust_only10 | Pioneer Accountable Care Organization (ACO) demonstration payment adjustment amount (2552-10 only) [PioneerACO_adjust_only10] | No | Numeric |
|  | discount_BPCI_model1_only10 | Discount amount for the bundled payments for care improvement initiative (2552-10 only) [discount_BPCI_model1_only10] | No | Numeric |
|  | low_volume_adjust_only10 | Medicare inpatient payment adjustment for low-volume hospitals (2552-10 only) [low_volume_adjust_only10] | No | Numeric |
|  | mdcr_adv_charges_est | Estimate of billed charges for services (inpatient plus outpatient) provided to enrollees in Medicare Advantage plans [mdcr_adv_charges_est] | No | Numeric |
|  | mdcr_adv_rev_est | Estimate of revenues for services (inpatient plus outpatient) provided to enrollees in Medicare Advantage plans [mdcr_adv_rev_est] | No | Numeric |
|  | mdcr_cah_coinsurance | Medicare Part A coinsurance paid by beneficiaries, critical access hospitals [mdcr_cah_coinsurance] | No | Numeric |
|  | mdcr_cah_deductibles | Medicare Part A deductibles paid by beneficiaries, critical access hospitals [mdcr_cah_deductibles] | No | Numeric |
|  | mdcr_cah_pymt | Payments received, critical access hospitals [mdcr_cah_pymt] | No | Numeric |
|  | mdcr_cah_sequest_adj_only10 | Sequestration adjustment, critical access hospitals (2552-10 only) [mdcr_cah_sequest_adj_only10] | No | Numeric |
|  | mdcr_cap_outl_pymts | Medicare capital DRG outlier payments [mdcr_cap_outl_pymts] | No | Numeric |
|  | mdcr_cap_outl_pymts_con_only10 | Capital outlier from Worksheet L, Part I, line 2 (to be completed by contractor, 2552-10 only) [mdcr_cap_outl_pymts_con_only10] | No | Numeric |
|  | mdcr_ime_pymt_mgd_care_only10 | Total indirect medical education (IME) payment, managed care (sum of lines 22.01 and 28.01) (2552-10 only) [mdcr_ime_pymt_mgd_care_only10] | No | Numeric |
|  | mdcr_inpat_charges | Medicare inpatient charges [mdcr_inpat_charges] | No | Numeric |
|  | mdcr_inpat_charges_BICU | Medicare inpatient program charges, Burn intensive care unit [mdcr_inpat_charges_BICU] | No | Numeric |
|  | mdcr_inpat_charges_CCU | Medicare inpatient program charges, Coronary care unit [mdcr_inpat_charges_CCU] | No | Numeric |
|  | mdcr_inpat_charges_ICU | Medicare inpatient program charges, Intensive care unit [mdcr_inpat_charges_ICU] | No | Numeric |
|  | mdcr_inpat_charges_OSCU | Medicare inpatient program charges, Other special care unit [mdcr_inpat_charges_OSCU] | No | Numeric |
|  | mdcr_inpat_charges_SICU | Medicare inpatient program charges, Surgical intensive care unit [mdcr_inpat_charges_SICU] | No | Numeric |
|  | mdcr_inpat_charges_adpeds | Medicare inpatient program charges, adults and pediatrics (general routine care) [mdcr_inpat_charges_adpeds] | No | Numeric |
|  | mdcr_inpat_charges_anc_outp_oth | Medicare inpatient program charges, ancillary service cost centers, outpatient service cost centers, and other reimbursable cost centers [mdcr_inpat_charges_anc_outp_oth] | No | Numeric |
|  | mdcr_inpat_costs_excl_passthru | Total Program inpatient operating cost excluding capital related, nonphysician anesthetist, and  medical education costs [mdcr_inpat_costs_excl_passthru] | No | Numeric |
|  | mdcr_inpat_costs_minus_passthru | Medicare inpatient costs minus pass-through costs [mdcr_inpat_costs_minus_passthru] | No | Numeric |
|  | mdcr_inpat_costs_per_day | Medicare inpatient costs per inpatient day [mdcr_inpat_costs_per_day] | No | Numeric |
|  | mdcr_inpat_costs_swingbed_SNF | Total Medicare inpatient swing-bed SNF routine costs [mdcr_inpat_costs_swingbed_SNF] | No | Numeric |
|  | mdcr_inpat_costs_worgan | Medicare inpatient costs, including organ acquisition [mdcr_inpat_costs_worgan] | No | Numeric |
|  | mdcr_inpat_discharges_HMO_only10 | Medicare inpatient discharges, HMO (2552-10 only) [mdcr_inpat_discharges_HMO_only10] | No | Numeric |
|  | mdcr_inpat_passthrucost_BICU | Medicare inpatient program pass-through costs, Burn intensive care unit [mdcr_inpat_passthrucost_BICU] | No | Numeric |
|  | mdcr_inpat_passthrucost_CCU | Medicare inpatient program pass-through costs, Coronary care unit [mdcr_inpat_passthrucost_CCU] | No | Numeric |
|  | mdcr_inpat_passthrucost_ICU | Medicare inpatient program pass-through costs, Intensive care unit [mdcr_inpat_passthrucost_ICU] | No | Numeric |
|  | mdcr_inpat_passthrucost_OSCU | Medicare inpatient program pass-through costs, Other special care unit [mdcr_inpat_passthrucost_OSCU] | No | Numeric |
|  | mdcr_inpat_passthrucost_SICU | Medicare inpatient program pass-through costs, Surgical intensive care unit [mdcr_inpat_passthrucost_SICU] | No | Numeric |
|  | mdcr_inpat_passthrucost_adpeds | Medicare inpatient program pass-through costs, adults and pediatrics (general routine care) [mdcr_inpat_passthrucost_adpeds] | No | Numeric |
|  | mdcr_inpat_revs_costreimb | Medicare inpatient revenues from cost reimbursement (for critical access hospitals [CAHs]) [mdcr_inpat_revs_costreimb] | No | Numeric |
|  | mdcr_inpat_revs_pps_woimeadj | Medicare inpatient revenues from prospective payment system (without managed care IME payment adjustment) [mdcr_inpat_revs_pps_woimeadj] | No | Numeric |
|  | mdcr_ipf_coinsurance_only10 | Medicare Part A coinsurance paid by beneficiaries, inpatient psych [mdcr_ipf_coinsurance_only10] | No | Numeric |
|  | mdcr_ipf_deductibles_only10 | Medicare Part A deductibles paid by beneficiaries, inpatient psych [mdcr_ipf_deductibles_only10] | No | Numeric |
|  | mdcr_ipf_sequest_adj_only10 | Sequestration adjustment, inpatient psych (2552-10 only) [mdcr_ipf_sequest_adj_only10] | No | Numeric |
|  | mdcr_ipf_total_pymt_only10 | Total payments received, inpatient psych [mdcr_ipf_total_pymt_only10] | No | Numeric |
|  | mdcr_ipps_SCHMDH_addl_pymts | Additional payments for Medicare inpatient IPPS services for Sole Community Hospitals and Medicare Dependent Hospitals [mdcr_ipps_SCHMDH_addl_pymts] | No | Numeric |
|  | mdcr_ipps_SCHMDHtotal_pymts | Total payment for inpatient operating costs SCH and MDH only  (see instructions) [mdcr_ipps_SCHMDHtotal_pymts] | No | Numeric |
|  | mdcr_ipps_ancil_passthru_cost | Ancillary service other pass through costs [mdcr_ipps_ancil_passthru_cost] | No | Numeric |
|  | mdcr_ipps_capital_except_pymts | Exception payment for inpatient program capital [mdcr_ipps_capital_except_pymts] | No | Numeric |
|  | mdcr_ipps_capital_pymts | Payment for inpatient program capital [mdcr_ipps_capital_pymts] | No | Numeric |
|  | mdcr_ipps_drg_pymts | DRG amounts other than outlier payments [mdcr_ipps_drg_pymts] | No | Numeric |
|  | mdcr_ipps_hiESRD_pymts | Additional payment for high percentage of ESRD beneficiary discharges [mdcr_ipps_hiESRD_pymts] | No | Numeric |
|  | mdcr_ipps_hosp_spec_pymts | Hospital specific payments under inpatient PPS [mdcr_ipps_hosp_spec_pymts] | No | Numeric |
|  | mdcr_ipps_mgd_care_simd_pymts | Managed care simulated payments [mdcr_ipps_mgd_care_simd_pymts] | No | Numeric |
|  | mdcr_ipps_net_organ_cost | Net organ acquisition cost [mdcr_ipps_net_organ_cost] | No | Numeric |
|  | mdcr_ipps_newtech_pymts_only10 | Special add-on payments for new technologies (2552-10 only) [mdcr_ipps_newtech_pymts_only10] | No | Numeric |
|  | mdcr_ipps_nurs_mgdcare_pymts | Nursing and allied health managed care payment [mdcr_ipps_nurs_mgdcare_pymts] | No | Numeric |
|  | mdcr_ipps_outlier_pymts | Medicare outlier payments for discharges [mdcr_ipps_outlier_pymts] | No | Numeric |
|  | mdcr_ipps_routine_passthru_cost | Routine service other pass through costs [mdcr_ipps_routine_passthru_cost] | No | Numeric |
|  | mdcr_ipps_subtotal_pymts | Payments for Medicare inpatient PPS services, subtotal [mdcr_ipps_subtotal_pymts] | No | Numeric |
|  | mdcr_ipps_teach_phys_cost | Cost of teaching physicians [mdcr_ipps_teach_phys_cost] | No | Numeric |
|  | mdcr_irf_coinsurance_only10 | Medicare Part A coinsurance paid by beneficiaries, inpatient rehab [mdcr_irf_coinsurance_only10] | No | Numeric |
|  | mdcr_irf_deductibles_only10 | Medicare Part A deductibles paid by beneficiaries, inpatient rehab [mdcr_irf_deductibles_only10] | No | Numeric |
|  | mdcr_irf_sequest_adj_only10 | Sequestration adjustment, inpatient rehab (2552-10 only) [mdcr_irf_sequest_adj_only10] | No | Numeric |
|  | mdcr_irf_total_pymt_only10 | Total payments received, inpatient rehab [mdcr_irf_total_pymt_only10] | No | Numeric |
|  | mdcr_ltc_coinsurance_only10 | Medicare Part A coinsurance paid by beneficiaries, long-term care [mdcr_ltc_coinsurance_only10] | No | Numeric |
|  | mdcr_ltc_deductibles_only10 | Medicare Part A deductibles paid by beneficiaries, long-term care [mdcr_ltc_deductibles_only10] | No | Numeric |
|  | mdcr_ltc_sequest_adj_only10 | Sequestration adjustment, long-term care (2552-10 only) [mdcr_ltc_sequest_adj_only10] | No | Numeric |
|  | mdcr_ltc_total_pymt_only10 | Total payments received, long-term care [mdcr_ltc_total_pymt_only10] | No | Numeric |
|  | mdcr_op_outl_pymts_con_only10 | Operating outlier amount from Worksheet E, Part A line 2 (to be completed by contractor, 2552-10 only) [mdcr_op_outl_pymts_con_only10] | No | Numeric |
|  | mdcr_rev_to_charges | Medicare revenue-to-charge ratio [mdcr_rev_to_charges] | No | Numeric |
|  | mdcr_snf_coinsurance_only10 | Medicare Part A coinsurance paid by beneficiaries, skilled nursing facilities [mdcr_snf_coinsurance_only10] | No | Numeric |
|  | mdcr_snf_deductibles_only10 | Medicare Part A deductibles paid by beneficiaries, skilled nursing facilities [mdcr_snf_deductibles_only10] | No | Numeric |
|  | mdcr_snf_pymt_only10 | Payments received, skilled nursing facilities [mdcr_snf_pymt_only10] | No | Numeric |
|  | mdcr_snf_sequest_adj_only10 | Sequestration adjustment, skilled nursing facilities (2552-10 only) [mdcr_snf_sequest_adj_only10] | No | Numeric |
|  | mdcr_swing_bed_add_pymts | Additional payments received, Medicare swing beds [mdcr_swing_bed_add_pymts] | No | Numeric |
|  | mdcr_swing_bed_bad_debt_only10 | Reimbursed bad debts, Medicare swing beds (2552-10 only) [mdcr_swing_bed_bad_debt_only10] | No | Numeric |
|  | mdcr_swing_bed_pymts | Payments received, Medicare swing beds [mdcr_swing_bed_pymts] | No | Numeric |
|  | mdcr_swing_bed_sequest_only10 | Sequestration adjustment, Medicare swing beds (2552-10) [mdcr_swing_bed_sequest_only10] | No | Numeric |
|  | mdcr_tefra_coinsurance | Medicare Part A coinsurance paid by beneficiaries, TEFRA [mdcr_tefra_coinsurance] | No | Numeric |
|  | mdcr_tefra_deductibles | Medicare Part A deductibles paid by beneficiaries, TEFRA [mdcr_tefra_deductibles] | No | Numeric |
|  | mdcr_tefra_sequest_adj_only10 | Sequestration adjustment, TEFRA (2552-10 only) [mdcr_tefra_sequest_adj_only10] | No | Numeric |
|  | mdcr_tefra_total_pymt | Total payments received, TEFRA [mdcr_tefra_total_pymt] | No | Numeric |
|  | organ_acquisition_costs | Medicare organ acquisition costs, Other Ancillary (specify) [organ_acquisition_costs] | No | Numeric |
|  | other_adjust_only96 | Other adjustments to reimbursement settlement (2552-96 only) [other_adjust_only96] | No | Numeric |
|  | other_demo_adjust_noseq_only10 | Demonstration payment adjustment amounts not subject to sequestration adjustment (2552-10 only) [other_demo_adjust_noseq_only10] | No | Numeric |
|  | other_demo_adjust_seq_only10 | Demonstration payment adjustment amounts subject to sequestration adjustment (2552-10 only) [other_demo_adjust_seq_only10] | No | Numeric |
|  | sec410A_rural_CDH_adjust_only10 | Section 410A rural community hospital demonstration project payment adjustment amount (2552-10 only) [sec410A_rural_CDH_adjust_only10] | No | Numeric |
|  | sequestration_adjustment | Sequestration adjustment [sequestration_adjustment] | No | Numeric |
|  | vol_decr_adjust_SCHMDH_only10 | Volume decrease adjustment for SCH or MDH hospitals (2552-10 only) [vol_decr_adjust_SCHMDH_only10] | No | Numeric |
| 07. Payer mix |  |  |  |  |
|  | mdcd_inpat_day_share | Medicaid inpatient day share [mdcd_inpat_day_share] | No | Numeric |
|  | mdcd_inpat_discharge_share | Medicaid inpatient discharge share [mdcd_inpat_discharge_share] | No | Numeric |
|  | mdcdinclHMO_inpat_day_share | Medicaid (including Medicaid HMO) inpatient day share [mdcdinclHMO_inpat_day_share] | No | Numeric |
|  | mdcdinclHMO_inpat_disch_share | Medicaid (including Medicaid HMO) inpatient discharge share [mdcdinclHMO_inpat_disch_share] | No | Numeric |
|  |  |  |  |  |
| Form 2552-96 does not require hospitals to separate Medicaid HMO discharges from all Medicaid discharges. Values for this variable will be equal to [mdcd_inpat_discharge_share] for the years in which participating facilities completed Form 2552-96." | Yes | Yes | Yes | Yes |
|  | mdcr_inpat_day_share | Medicare inpatient day share [mdcr_inpat_day_share] | No | Numeric |
|  | mdcr_inpat_discharge_share | Medicare inpatient discharge share [mdcr_inpat_discharge_share] | No | Numeric |
|  | mdcrinclHMO_inpat_day_share | Medicare (including Medicare HMO) inpatient day share [mdcrinclHMO_inpat_day_share] | No | Numeric |
|  | mdcrinclHMO_inpat_disch_share | Medicare (including Medicare HMO) inpatient discharge share [mdcrinclHMO_inpat_disch_share] | No | Numeric |
|  |  |  |  |  |
| Form 2552-96 does not require hospitals to separate Medicare HMO discharges from all Medicare discharges. Values for this variable will be equal to [mdcr_inpat_discharge_share] for the years in which participating facilities completed Form 2552-96." | Yes | Yes | Yes | Yes |
|  | nonmdcrmdcd_inpat_day_share | Non-Medicare, non-Medicaid inpatient day share [nonmdcrmdcd_inpat_day_share] | No | Numeric |
|  | nonmdcrmdcdinHMO_inpat_day_share | Share of inpatient days that are non-Medicare (including Medicare HMO) and non-Medicaid (including Medicaid HMO) [nonmdcrmdcdinHMO_inpat_day_share] | No | Numeric |
| 08. Quantity of services |  |  |  |  |
|  | all_inpat_days | Inpatient days (all) [all_inpat_days] | Yes | Numeric |
|  | all_inpat_discharges | Inpatient discharges (all) [all_inpat_discharges] | Yes | Numeric |
|  | discharge_equivalents | Discharge-equivalents [discharge_equivalents] | Yes | Numeric |
|  | mdcd_inpat_days | Inpatient days, Medicaid [mdcd_inpat_days] | Yes | Numeric |
|  | mdcd_inpat_discharges | Inpatient discharges, Medicaid [mdcd_inpat_discharges] | Yes | Numeric |
|  | mdcr_inpat_days | Inpatient days, Medicare [mdcr_inpat_days] | Yes | Numeric |
|  | mdcr_inpat_discharges | Inpatient discharges, Medicare [mdcr_inpat_discharges] | Yes | Numeric |
|  | all_burn_ic_inpat_days | Inpatient days, burn intensive care unit [all_burn_ic_inpat_days] | No | Numeric |
|  | all_coronary_care_inpat_days | Inpatient days, coronary care unit [all_coronary_care_inpat_days] | No | Numeric |
|  | all_employee_disc_days_only10 | All employee discount days (2552-10) [all_employee_disc_days_only10] | No | Numeric |
|  | all_icu_inpat_days_only10 | Inpatient days, intensive care unit (2552-10 only) [all_icu_inpat_days_only10] | No | Numeric |
|  | all_icu_inpat_days_only96 | Inpatient days, intensive care unit (2552-96 only) [all_icu_inpat_days_only96] | No | Numeric |
|  | all_inpat_discharges_ln1 | Inpatient discharges (all), line 1 [all_inpat_discharges_ln1] | No | Numeric |
|  | all_landd_days_only10 | All labor and delivery days (2552-10 only) [all_landd_days_only10] | No | Numeric |
|  | all_nf_swingbed_inpat_days | Inpatient days, nursing facility swing beds [all_nf_swingbed_inpat_days] | No | Numeric |
|  | all_nursery_inpat_days | Inpatient days, nursery [all_nursery_inpat_days] | No | Numeric |
|  | all_oth_spec_care_inpat_days | Inpatient days, other specialty care units [all_oth_spec_care_inpat_days] | No | Numeric |
|  | all_snf_swingbed_inpat_days | Inpatient days, skilled nursing facility swing beds [all_snf_swingbed_inpat_days] | No | Numeric |
|  | all_surgical_ic_inpat_days | Inpatient days, surgical intensive care unit [all_surgical_ic_inpat_days] | No | Numeric |
|  | mdcd_hmo_inpat_days | Inpatient days, Medicaid HMO (i.e. Medicaid managed care organization) [mdcd_hmo_inpat_days] | No | Numeric |
|  | mdcd_inpat_discharges_hmo_only10 | Inpatient discharges, Medicaid HMO (2552-10 only) [mdcd_inpat_discharges_HMO_only10] | No | Numeric |
|  | mdcd_inpat_discharges_ln1 | Inpatient discharges, Medicaid, line 1 [mdcd_inpat_discharges_ln1] | No | Numeric |
|  | mdcd_landd_days_only10 | Medicaid labor and delivery days (2552-10 only) [mdcd_landd_days_only10] | No | Numeric |
|  | mdcd_nf_swingbed_inpat_days | Inpatient days, Medicaid nursing facility swing beds [mdcd_nf_swingbed_inpat_days] | No | Numeric |
|  | mdcd_snf_swingbed_inpat_days | Inpatient days, Medicaid skilled nursing facility swing beds [mdcd_snf_swingbed_inpat_days] | No | Numeric |
|  | mdcr_hmo_inpat_days | Inpatient days, Medicare HMO (i.e. Medicare Advantage) [mdcr_hmo_inpat_days] | No | Numeric |
|  | mdcr_inpat_disc_CMIadj | Casemix index (CMI)-adjustd Medicare inpatient discharges [mdcr_inpat_disc_CMIadj] | No | Numeric |
|  | mdcr_inpat_discharges_ln1 | Inpatient discharges, Medicare, line 1 [mdcr_inpat_discharges_ln1] | No | Numeric |
|  | mdcr_snf_swingbed_inpat_days | Inpatient days, Medicare skilled nursing facility swing beds [mdcr_snf_swingbed_inpat_days] | No | Numeric |
|  | nonmdcr_disc | Non-Medicare inpatient hospital discharges [nonmdcr_disc] | No | Numeric |
| 09. Revenues, expenses and income |  |  |  |  |
|  | net_income | Net income (or loss) for the cost reporting period [net_income] | Yes | Numeric |
|  | net_income_srvcs_patients | Net income from services to patients [net_income_srvcs_patients] | Yes | Numeric |
|  | net_income_srvcs_patients_other | Net income from services to patients plus other income [net_income_srvcs_patients_other] | Yes | Numeric |
|  | net_patient_rev | Net patient revenue (charges minus contractual allowances and discounts) [net_patient_rev] | Yes | Numeric |
|  | operating_expenses | Operating expenses [operating_expenses] | Yes | Numeric |
|  | operating_revenues | Operating revenues [operating_revenues] | Yes | Numeric |
|  | other_expenses_all | Expenses in providing services other than to patients [other_expenses_all] | Yes | Numeric |
|  | total_salaries | Total salaries [total_salaries] | Yes | Numeric |
|  | additions_oper_expns | Additions to operating expenses [additions_oper_expns] | No | Numeric |
|  | allowances_discounts | Contractual allowances and discounts on patients accounts [allowances_discounts] | No | Numeric |
|  | cap_related_bldgs_fixtures | Capital related costs-buildings and fixtures [cap_related_bldgs_fixtures] | No | Numeric |
|  | cap_related_movable_equip | Capital related costs-movable equipment [cap_related_movable_equip] | No | Numeric |
|  | capital_related_costs | Capital-related costs [capital_related_costs] | No | Numeric |
|  | costs_HHA_cont_lbr_only10 | Cost of contract labor, hospital-based HHA (2552-10 only) [costs_HHA_cont_lbr_only10] | No | Numeric |
|  | costs_HHA_emp_benef_only10 | Cost of employee benefits, hospital-based HHA (2552-10 only) [costs_HHA_emp_benef_only10] | No | Numeric |
|  | costs_cert_ASC_emp_benef_only10 | Cost of employee benefits, hospital-based certified ASC (2552-10 only) [costs_cert_ASC_emp_benef_only10] | No | Numeric |
|  | costs_fqhc_cont_lbr_only10 | Cost of contract labor, hospital-based FQHC (2552-10 only) [costs_fqhc_cont_lbr_only10] | No | Numeric |
|  | costs_fqhc_emp_benef_only10 | Cost of employee benefits, hospital-based FQHC (2552-10 only) [costs_fqhc_emp_benef_only10] | No | Numeric |
|  | costs_hosp_cont_lbr_only10 | Cost of contract labor, hospital (2552-10 only) [costs_hosp_cont_lbr_only10] | No | Numeric |
|  | costs_hosp_emp_benef_only10 | Cost of employee benefits, hospital (2552-10 only) [costs_hosp_emp_benef_only10] | No | Numeric |
|  | costs_hosp_nf_cont_lbr_only10 | Cost of contract labor, hospital-based nursing facility (2552-10 only) [costs_hosp_nf_cont_lbr_only10] | No | Numeric |
|  | costs_hosp_nf_emp_benef_only10 | Cost of employee benefits, hospital-based nursing facility (2552-10 only) [costs_hosp_nf_emp_benef_only10] | No | Numeric |
|  | costs_hosp_snf_cont_lbr_only10 | Cost of contract labor, hospital-based skilled nursing facility (2552-10 only) [costs_hosp_snf_cont_lbr_only10] | No | Numeric |
|  | costs_hosp_snf_emp_benef_only10 | Cost of employee benefits, hospital-based skilled nursing facility (2552-10 only) [costs_hosp_snf_emp_benef_only10] | No | Numeric |
|  | costs_hospice_cont_lbr_only10 | Cost of contract labor, hospital-based hospice (2552-10 only) [costs_hospice_cont_lbr_only10] | No | Numeric |
|  | costs_hospice_emp_benef_only10 | Cost of employee benefits, hospital-based hospice (2552-10 only) [costs_hospice_emp_benef_only10] | No | Numeric |
|  | costs_nf_swing_emp_benef_only10 | Cost of contractor benefits, nursing facility swing beds (2552-10 only) [costs_nf_swing_cont_ben_only10] | No | Numeric |
|  | costs_nf_swingb_cont_lbr_only10 | Cost of contract labor, nursing facility swing beds (2552-10 only) [costs_nf_swingb_cont_lbr_only10] | No | Numeric |
|  | costs_other_cont_lbr_only10 | Cost of contract labor, other (2552-10 only) [costs_other_cont_lbr_only10] | No | Numeric |
|  | costs_other_emp_benef_only10 | Cost of employee benefits, other (2552-10 only) [costs_other_contr_benef_only10] | No | Numeric |
|  | costs_rhc_cont_lbr_only10 | Cost of contract labor, hospital-based rural health clinic (2552-10 only) [costs_rhc_cont_lbr_only10] | No | Numeric |
|  | costs_rhc_emp_benef_only10 | Cost of employee benefits, hospital-based rural health clinic (2552-10 only) [costs_rhc_emp_benef_only10] | No | Numeric |
|  | costs_rnl_dial_cont_lbr_only10 | Cost of contract labor, hospital-based renal dialysis facility (2552-10 only) [costs_rnl_dial_cont_lbr_only10] | No | Numeric |
|  | costs_rnl_dial_emp_benef_only10 | Cost of employee benefits, hospital-based renal dialysis facility (2552-10 only) [costs_rnl_dial_emp_benef_only10] | No | Numeric |
|  | costs_snf_swing_cont_lbr_only10 | Cost of contract labor, skilled nursing facility swing beds (2552-10 only) [costs_snf_swing_cont_lbr_only10] | No | Numeric |
|  | costs_snf_swing_emp_benef_only10 | Cost of contractor benefits, skilled nursing facility swing beds (2552-10 only) [costs_snf_swing_cont_ben_only10] | No | Numeric |
|  | costs_subp_ipf_cont_lbr_only10 | Cost of contract labor, Subprovider IPF (2552-10 only) [costs_subp_ipf_cont_lbr_only10] | No | Numeric |
|  | costs_subp_ipf_emp_benef_only10 | Cost of employee benefits, Subprovider IPF (2552-10 only) [costs_subp_ipf_emp_benef_only10] | No | Numeric |
|  | costs_subp_irf_cont_lbr_only10 | Cost of contract labor, Subprovider IRF (2552-10 only) [costs_subp_irf_cont_lbr_only10] | No | Numeric |
|  | costs_subp_irf_emp_benef_only10 | Cost of employee benefits, Subprovider IRF (2552-10 only) [costs_subp_irf_emp_benef_only10] | No | Numeric |
|  | costs_subp_oth_emp_benef_only10 | Cost of employee benefits, Subprovider Other (2552-10 only) [costs_subp_oth_emp_benef_only10] | No | Numeric |
|  | costs_subp_other_cont_lbr_only10 | Cost of contract labor, Subprovider Other (2552-10 only) [costs_subp_other_cont_lbr_only10] | No | Numeric |
|  | deductions_oper_expns | Deductions from operating expenses [deductions_oper_expns] | No | Numeric |
|  | expenses_administrative | Expenses for administrative activities [expenses_administrative] | No | Numeric |
|  | expenses_clinical | Expenses for clinical activities [expenses_clinical] | No | Numeric |
|  | expenses_empeebens_other | Employee benefits expenses, other  [expenses_empeebens_other] | No | Numeric |
|  | expenses_empeebens_salary | Employee benefits expenses, salaries [expenses_empeebens_salary] | No | Numeric |
|  | expenses_mixed | Expenses for mixed (clinical and administrative) activities [expenses_mixed] | No | Numeric |
|  | expenses_other | Expenses for other (nonclinical and nonadministrative) activities [expenses_other] | No | Numeric |
|  | expns_admin_and_general_other | Administrative and general expenses, other than salaries [expns_admin_and_general_other] | No | Numeric |
|  | expns_admin_and_general_salary | Administrative and general expenses, salaries [expns_admin_and_general_salary] | No | Numeric |
|  | expns_anc_ASC_other | ASC (non-distinct part) expenses, other than salaries [expns_anc_ASC_other] | No | Numeric |
|  | expns_anc_ASC_salary | Asc (non-distinct part) expenses, salaries [expns_anc_ASC_salary] | No | Numeric |
|  | expns_anc_CT_other_only10 | Computed Tomography (CT) Scan, other than salary expenses (2552-10 only) [expns_anc_CT_other_only10] | No | Numeric |
|  | expns_anc_CT_salary_only10 | Computed Tomography (CT) Scan, salaries (2552-10 only) [expns_anc_CT_salary_only10] | No | Numeric |
|  | expns_anc_MRI_salary_only10 | Magnetic Resonance Imaging (MRI), salaries (2552-10 only) [expns_anc_MRI_salary_only10] | No | Numeric |
|  | expns_anc_allogeneic_sca_other | Allogeneic Stem Cell Acquisition, other than salary expenses (2552-10 only) [expns_anc_allogeneic_sca_other_only10) | No | Numeric |
|  | expns_anc_allogeneic_sca_salary | Allogeneic Stem Cell Acquisition, salaries (2552-10 only) [expns_anc_allogeneic_sca_salary_only10) | No | Numeric |
|  | expns_anc_anesthes_other | Anesthesiology expenses, other than salaries [expns_anc_anesthes_other] | No | Numeric |
|  | expns_anc_anesthes_salary | Anesthesiology expenses, salaries [expns_anc_anesthes_salary] | No | Numeric |
|  | expns_anc_blood_cells_other | Whole blood & packed red blood cells expenses, other than salaries [expns_anc_blood_cells_other] | No | Numeric |
|  | expns_anc_blood_cells_salary | Whole blood & packed red blood cells expenses, salaries [expns_anc_blood_cells_salary] | No | Numeric |
|  | expns_anc_blood_storing_other | Blood storing, processing, & trans. expenses, other than salaries [expns_anc_blood_storing_other] | No | Numeric |
|  | expns_anc_blood_storing_salary | Blood storing, processing, & trans. expenses, salaries [expns_anc_blood_storing_salary] | No | Numeric |
|  | expns_anc_cath_salary_only10 | Cardiac Catheterization, salaries (2552-10 only) [expns_anc_cath_salary_only10] | No | Numeric |
|  | expns_anc_delivery_other | Labor room and delivery room expenses, other than salaries [expns_anc_delivery_other] | No | Numeric |
|  | expns_anc_delivery_salary | Labor room and delivery room expenses, salaries [expns_anc_delivery_salary] | No | Numeric |
|  | expns_anc_dialysis_other | Renal dialysis expenses, other than salaries [expns_anc_dialysis_other] | No | Numeric |
|  | expns_anc_dialysis_salary | Renal dialysis expenses, salaries [expns_anc_dialysis_salary] | No | Numeric |
|  | expns_anc_drgs_chgd_other | Drugs charged to patients expenses, other than salaries [expns_anc_drgs_chgd_other] | No | Numeric |
|  | expns_anc_drgs_chgd_salary | Drugs charged to patients expenses, salaries [expns_anc_drgs_chgd_salary] | No | Numeric |
|  | expns_anc_dvc_chgd_other_only10 | Implantable Devices Charged to Patients, other than salary expenses (2552-10 only) [expns_anc_dvc_chgd_other_only10] | No | Numeric |
|  | expns_anc_dvc_chgd_salary_only10 | Implantable Devices Charged to Patients, salaries (2552-10 only) [expns_anc_dvc_chgd_salary_only10] | No | Numeric |
|  | expns_anc_electrocard_other | Electrocardiology expenses, other than salaries [expns_anc_electrocard_other] | No | Numeric |
|  | expns_anc_electrocard_salary | Electrocardiology expenses, salaries [expns_anc_electrocard_salary] | No | Numeric |
|  | expns_anc_electroenceph_other | Electroencephalography expenses, other than salaries [expns_anc_electroenceph_other] | No | Numeric |
|  | expns_anc_electroenceph_salary | Electroencephalography expenses, salaries [expns_anc_electroenceph_salary] | No | Numeric |
|  | expns_anc_iv_therapy_other | Intravenous therapy expenses, other than salaries [expns_anc_iv_therapy_other] | No | Numeric |
|  | expns_anc_iv_therapy_salary | Intravenous therapy expenses, salaries [expns_anc_iv_therapy_salary] | No | Numeric |
|  | expns_anc_lab_other | Laboratory expenses, other than salaries [expns_anc_lab_other] | No | Numeric |
|  | expns_anc_lab_salary | Laboratory expenses, salaries [expns_anc_lab_salary] | No | Numeric |
|  | expns_anc_medsupps_chgd_other | Medical supplies charged to patients expenses, other than salaries [expns_anc_medsupps_chgd_other] | No | Numeric |
|  | expns_anc_medsupps_chgd_salary | Medical supplies charged to patients expenses, salaries [expns_anc_medsupps_chgd_salary] | No | Numeric |
|  | expns_anc_occup_therapy_other | Occupational therapy expenses, other than salaries [expns_anc_occup_therapy_other] | No | Numeric |
|  | expns_anc_occup_therapy_salary | Occupational therapy expenses, salaries [expns_anc_occup_therapy_salary] | No | Numeric |
|  | expns_anc_oper_room_other | Operating room expenses, other than salaries [expns_anc_oper_room_other] | No | Numeric |
|  | expns_anc_oper_room_salary | Operating room expenses, salaries [expns_anc_oper_room_salary] | No | Numeric |
|  | expns_anc_other_anc_other | Other ancillary (specify) expenses, other than salaries [expns_anc_other_anc_other] | No | Numeric |
|  | expns_anc_other_anc_salary | Other ancillary (specify) expenses, salaries [expns_anc_other_anc_salary] | No | Numeric |
|  | expns_anc_pbp_clin_lab_other | PBP Clinical Laboratory Services - Program Only, other than salary expenses (2552-10 only) [expns_anc_pbp_clin_lab_other] | No | Numeric |
|  | expns_anc_phys_therapy_other | Physical therapy expenses, other than salaries [expns_anc_phys_therapy_other] | No | Numeric |
|  | expns_anc_phys_therapy_salary | Physical therapy expenses, salaries [expns_anc_phys_therapy_salary] | No | Numeric |
|  | expns_anc_radioisotope_other | Radioisotope expenses, other than salaries [expns_anc_radioisotope_other] | No | Numeric |
|  | expns_anc_radioisotope_salary | Radioisotope expenses, salaries [expns_anc_radioisotope_salary] | No | Numeric |
|  | expns_anc_radiology_diag_other | Radiology-diagnostic expenses, other than salaries [expns_anc_radiology_diag_other] | No | Numeric |
|  | expns_anc_radiology_diag_salary | Radiology-diagnostic expenses, salaries [expns_anc_radiology_diag_salary] | No | Numeric |
|  | expns_anc_radiology_ther_other | Radiology-therapeutic expenses, other than salaries [expns_anc_radiology_ther_other] | No | Numeric |
|  | expns_anc_radiology_ther_salary | Radiology-therapeutic expenses, salaries [expns_anc_radiology_ther_salary] | No | Numeric |
|  | expns_anc_recovery_room_other | Recovery room expenses, other than salaries [expns_anc_recovery_room_other] | No | Numeric |
|  | expns_anc_recovery_room_salary | Recovery room expenses, salaries [expns_anc_recovery_room_salary] | No | Numeric |
|  | expns_anc_resp_therapy_other | Respiratory therapy expenses, other than salaries [expns_anc_resp_therapy_other] | No | Numeric |
|  | expns_anc_resp_therapy_salary | Respiratory therapy expenses, salaries [expns_anc_resp_therapy_salary] | No | Numeric |
|  | expns_anc_speech_path_other | Speech pathology expenses, other than salaries [expns_anc_speech_path_other] | No | Numeric |
|  | expns_anc_speech_path_salary | Speech pathology expenses, salaries [expns_anc_speech_path_salary] | No | Numeric |
|  | expns_cafeteria_other | Cafeteria expenses, other than salaries [expns_cafeteria_other] | No | Numeric |
|  | expns_cafeteria_salary | Cafeteria expenses, salaries [expns_cafeteria_salary] | No | Numeric |
|  | expns_central_srvcs_supps_other | Central services and supply expenses, other than salaries [expns_central_srvcs_supps_other] | No | Numeric |
|  | expns_central_srvcs_supps_salary | Central services and supply expenses, salaries [expns_central_srvcs_supps_salary] | No | Numeric |
|  | expns_dietary_other | Dietary expenses, other than salaries [expns_dietary_other] | No | Numeric |
|  | expns_dietary_salary | Dietary expenses, salaries [expns_dietary_salary] | No | Numeric |
|  | expns_housekeeping_other | Housekeeping expenses, other than salaries [expns_housekeeping_other] | No | Numeric |
|  | expns_housekeeping_salary | Housekeeping expenses, salaries [expns_housekeeping_salary] | No | Numeric |
|  | expns_inp_ICU_other | Intensive care unit expenses, other than salaries [expns_inp_ICU_other] | No | Numeric |
|  | expns_inp_ICU_salary | Intensive care unit expenses, salaries [expns_inp_ICU_salary] | No | Numeric |
|  | expns_inp_adultspeds_other | Adults and pediatrics (general routine care) expenses, other than salaries [expns_inp_adultspeds_other] | No | Numeric |
|  | expns_inp_adultspeds_salary | Adults and pediatrics (general routine care) expenses, salaries [expns_inp_adultspeds_salary] | No | Numeric |
|  | expns_inp_burn_ICU_other | Burn intensive care unit expenses, other than salaries [expns_inp_burn_ICU_other] | No | Numeric |
|  | expns_inp_burn_ICU_salary | Burn intensive care unit expenses, salaries [expns_inp_burn_ICU_salary] | No | Numeric |
|  | expns_inp_cor_care_unit_other | Coronary care unit expenses, other than salaries [expns_inp_cor_care_unit_other] | No | Numeric |
|  | expns_inp_cor_care_unit_salary | Coronary care unit expenses, salaries [expns_inp_cor_care_unit_salary] | No | Numeric |
|  | expns_inp_nursery_other | Nursery expenses, other than salaries [expns_inp_nursery_other] | No | Numeric |
|  | expns_inp_nursery_salary | Nursery expenses, salaries [expns_inp_nursery_salary] | No | Numeric |
|  | expns_inp_other_ltc_other | Other long term care expenses, other than salaries [expns_inp_other_ltc_other] | No | Numeric |
|  | expns_inp_other_ltc_salary | Other long term care expenses, salaries [expns_inp_other_ltc_salary] | No | Numeric |
|  | expns_inp_other_nurs_fac_other | Nursing facility expenses, other than salaries [expns_inp_other_nurs_fac_other] | No | Numeric |
|  | expns_inp_other_nurs_fac_salary | Nursing facility expenses, salaries [expns_inp_other_nurs_fac_salary] | No | Numeric |
|  | expns_inp_other_spec_other | Other special care (specify) expenses, other than salaries [expns_inp_other_spec_other] | No | Numeric |
|  | expns_inp_other_spec_salary | Other special care (specify) expenses, salaries [expns_inp_other_spec_salary] | No | Numeric |
|  | expns_inp_snf_other | Skilled nursing facility expenses, other than salaries [expns_inp_snf_other] | No | Numeric |
|  | expns_inp_snf_salary | Skilled nursing facility expenses, salaries [expns_inp_snf_salary] | No | Numeric |
|  | expns_inp_subp_ipf_other_only10 | Subprovider - IPF expenses, other than salary (2552-10 only) [expns_inp_subp_ipf_other_only10] | No | Numeric |
|  | expns_inp_subp_ipf_salary_only10 | Subprovider - IPF, salaries (2552-10 only) [expns_inp_subp_ipf_salary_only10] | No | Numeric |
|  | expns_inp_subp_irf_other_only10 | Subprovider - IRF expenses, other than salary (2552-10 only) [expns_inp_subp_irf_other_only10] | No | Numeric |
|  | expns_inp_subp_irf_salary_only10 | Subprovider - IRF, salaries (2552-10 only) [expns_inp_subp_irf_salary_only10] | No | Numeric |
|  | expns_inp_subp_specify_other | Subprovider (specify) expenses, other than salaries [expns_inp_subp_specify_other] | No | Numeric |
|  | expns_inp_subp_specify_salary | Subprovider (specify) expenses, salaries [expns_inp_subp_specify_salary] | No | Numeric |
|  | expns_inp_surg_ICU_other | Surgical intensive care unit expenses, other than salaries [expns_inp_surg_ICU_other] | No | Numeric |
|  | expns_inp_surg_ICU_salary | Surgical intensive care unit expenses, salaries [expns_inp_surg_ICU_salary] | No | Numeric |
|  | expns_intern_res_other_other | Intern & res. other program costs (approved) expenses, other than salaries [expns_intern_res_other_other] | No | Numeric |
|  | expns_intern_res_other_salary | Intern & res. other program costs (approved) expenses, salaries [expns_intern_res_other_salary] | No | Numeric |
|  | expns_intern_res_salary_other | Intern & res. service-salary & fringes (approved) expenses, other than salaries [expns_intern_res_salary_other] | No | Numeric |
|  | expns_intern_res_salary_salary | Intern & res. service-salary & fringes (approved) expenses, salaries [expns_intern_res_salary_salary] | No | Numeric |
|  | expns_laundry_and_linen_salary | Laundry and linen service expenses, salaries [expns_laundry_and_linen_salary] | No | Numeric |
|  | expns_laundry_linen_other | Laundry and linen service expenses, other than salaries [expns_laundry_linen_other] | No | Numeric |
|  | expns_maint_and_repairs_other | Maintenance and repairs expenses, other than salaries [expns_maint_and_repairs_other] | No | Numeric |
|  | expns_maint_and_repairs_salary | Maintenance and repairs expenses, salaries [expns_maint_and_repairs_salary] | No | Numeric |
|  | expns_maint_of_personnel_other | Maintenance of personnel expenses, other than salaries [expns_maint_of_personnel_other] | No | Numeric |
|  | expns_maint_of_personnel_salary | Maintenance of personnel expenses, salaries [expns_maint_of_personnel_salary] | No | Numeric |
|  | expns_medical_records_other | Medical records & medical records library expenses, other than salaries [expns_medical_records_other] | No | Numeric |
|  | expns_medical_records_salary | Medical records & medical records library expenses, salaries [expns_medical_records_salary] | No | Numeric |
|  | expns_nonphys_anesth_other | Nonphysician anesthetists expenses, other than salaries [expns_nonphys_anesth_other] | No | Numeric |
|  | expns_nonphys_anesth_salary | Nonphysician anesthetists expenses, salaries [expns_nonphys_anesth_salary] | No | Numeric |
|  | expns_nonreim_gifts_cafe_other | Gift, flower, coffee shop, & canteen expenses, other than salaries [expns_nonreim_gifts_cafe_other] | No | Numeric |
|  | expns_nonreim_gifts_cafe_salary | Gift, flower, coffee shop, & canteen expenses, salaries [expns_nonreim_gifts_cafe_salary] | No | Numeric |
|  | expns_nonreim_nonpd_work_other | Nonpaid workers expenses, other than salaries [expns_nonreim_nonpd_work_other] | No | Numeric |
|  | expns_nonreim_nonpd_work_salary | Nonpaid workers expenses, salaries [expns_nonreim_nonpd_work_salary] | No | Numeric |
|  | expns_nonreim_oth_other_only10 | Other Nonreimbursable (specify), other than salary expenses (2552-10 only) [expns_nonreim_oth_other_only10] | No | Numeric |
|  | expns_nonreim_oth_salary_only10 | Other Nonreimbursable (specify), salaries (2552-10 only) [expns_nonreim_oth_salary_only10] | No | Numeric |
|  | expns_nonreim_phys_offc_other | Physicians' private offices expenses, other than salaries [expns_nonreim_phys_offc_other] | No | Numeric |
|  | expns_nonreim_phys_offc_salary | Physicians' private offices expenses, salaries [expns_nonreim_phys_offc_salary] | No | Numeric |
|  | expns_nonreim_research_other | Research expenses, other than salaries [expns_nonreim_research_other] | No | Numeric |
|  | expns_nonreim_research_salary | Research expenses, salaries [expns_nonreim_research_salary] | No | Numeric |
|  | expns_nursing_admin_other | Nursing administration expenses, other than salaries [expns_nursing_admin_other] | No | Numeric |
|  | expns_nursing_admin_salary | Nursing administration expenses, salaries [expns_nursing_admin_salary] | No | Numeric |
|  | expns_nursing_school_other | Nursing school expenses, other than salaries [expns_nursing_school_other] | No | Numeric |
|  | expns_nursing_school_salary | Nursing school expenses, salaries [expns_nursing_school_salary] | No | Numeric |
|  | expns_obs_beds_other | Observation beds expenses, other than salaries [expns_obs_beds_other] | No | Numeric |
|  | expns_obs_beds_salary | Observation beds expenses, salaries [expns_obs_beds_salary] | No | Numeric |
|  | expns_operation_of_plant_other | Operation of plant expenses, other than salaries [expns_operation_of_plant_other] | No | Numeric |
|  | expns_operation_of_plant_salary | Operation of plant expenses, salaries [expns_operation_of_plant_salary] | No | Numeric |
|  | expns_oth_ambulance_other | Ambulance services expenses, other than salaries [expns_oth_ambulance_other] | No | Numeric |
|  | expns_oth_ambulance_salary | Ambulance services expenses, salaries [expns_oth_ambulance_salary] | No | Numeric |
|  | expns_oth_dme_rented_other | Durable Medical Equipment-rented expenses, other than salaries [expns_oth_dme_rented_other] | No | Numeric |
|  | expns_oth_dme_rented_salary | Durable medical equipment-rented expenses, salaries [expns_oth_dme_rented_salary] | No | Numeric |
|  | expns_oth_dme_sold_other | Durable Medical Equipment-sold expenses, other than salaries [expns_oth_dme_sold_other] | No | Numeric |
|  | expns_oth_dme_sold_salary | Durable medical equipment-sold expenses, salaries [expns_oth_dme_sold_salary] | No | Numeric |
|  | expns_oth_home_dialysis_other | Home program dialysis expenses, other than salaries [expns_oth_home_dialysis_other] | No | Numeric |
|  | expns_oth_home_dialysis_salary | Home program dialysis expenses, salaries [expns_oth_home_dialysis_salary] | No | Numeric |
|  | expns_oth_homehealth_other | Home health agency expenses, other than salaries [expns_oth_homehealth_other] | No | Numeric |
|  | expns_oth_homehealth_salary | Home health agency expenses, salaries [expns_oth_homehealth_salary] | No | Numeric |
|  | expns_oth_internres_other | Intern-resident service (not appvd. tchng. prgm.) expenses, other than salaries [expns_oth_internres_other] | No | Numeric |
|  | expns_oth_internres_salary | Intern-resident service (not appvd. tchng. prgm.) expenses, salaries [expns_oth_internres_salary] | No | Numeric |
|  | expns_oth_outp_rehab_other | Outpatient rehabilitation provider (specify) expenses, other than salaries [expns_oth_outp_rehab_other] | No | Numeric |
|  | expns_oth_outp_rehab_salary | Outpatient rehabilitation provider (specify) expenses, salaries [expns_oth_outp_rehab_salary] | No | Numeric |
|  | expns_other_gen_service_other | Other General service (specify) expenses, other than salaries [expns_other_gen_service_other] | No | Numeric |
|  | expns_other_gen_service_salary | Other general service (specify) expenses, salaries [expns_other_gen_service_salary] | No | Numeric |
|  | expns_other_reim_other_only10 | Other Reimbursable (specify), other than salary expenses (2552-10 only) [expns_other_reim_other_only10] | No | Numeric |
|  | expns_other_reim_salary_only10 | Other Reimbursable (specify), salaries (2552-10 only) [expns_other_reim_salary_only10] | No | Numeric |
|  | expns_outp_clinic_other | Clinic expenses, other than salaries [expns_outp_clinic_other] | No | Numeric |
|  | expns_outp_clinic_salary | Clinic expenses, salaries [expns_outp_clinic_salary] | No | Numeric |
|  | expns_outp_emergency_other | Emergency expenses, other than salaries [expns_outp_emergency_other] | No | Numeric |
|  | expns_outp_emergency_salary | Emergency expenses, salaries [expns_outp_emergency_salary] | No | Numeric |
|  | expns_outp_fqhc_other_only10 | Federally Qualified Health Center (FQHC), other than salary expenses  (2552-10 only) [expns_outp_fqhc_other_only10] | No | Numeric |
|  | expns_outp_fqhc_salary_only10 | Federally Qualified Health Center (FQHC), salaries (2552-10 only) [expns_outp_fqhc_salary_only10] | No | Numeric |
|  | expns_outp_oth_outpat_salary | Other outpatient service (specify) expenses, salaries [expns_outp_oth_outpat_salary] | No | Numeric |
|  | expns_outp_oth_output_other | Other outpatient service (specify) expenses, other than salaries [expns_outp_oth_outpat_other] | No | Numeric |
|  | expns_outp_rhc_other_only10 | Rural Health Clinic (RHC), other than salary expenses (2552-10 only) [expns_outp_rhc_other_only10] | No | Numeric |
|  | expns_outp_rhc_salary_only10 | Rural Health Clinic (RHC), salaries (2552-10 only) [expns_outp_rhc_salary_only10] | No | Numeric |
|  | expns_paramedical_educ_other | Paramedical ed. program (specify) expenses, other than salaries [expns_paramedical_educ_other] | No | Numeric |
|  | expns_paramedical_educ_salary | Paramedical ed. program (specify) expenses, salaries [expns_paramedical_educ_salary] | No | Numeric |
|  | expns_pharmacy_other | Pharmacy expenses, other than salaries [expns_pharmacy_other] | No | Numeric |
|  | expns_pharmacy_salary | Pharmacy expenses, salaries [expns_pharmacy_salary] | No | Numeric |
|  | expns_social_service_other | Social service expenses, other than salaries [expns_social_service_other] | No | Numeric |
|  | expns_social_service_salary | Social service expenses, salaries [expns_social_service_salary] | No | Numeric |
|  | expns_spec_ASC_distinct_other | Ambulatory surgical center (distinct part) expenses, other than salaries [expns_spec_ASC_distinct_other] | No | Numeric |
|  | expns_spec_ASC_distinct_salary | Ambulatory surgical center (distinct part) expenses, salaries [expns_spec_ASC_distinct_salary] | No | Numeric |
|  | expns_spec_heart_other | Heart acquisition expenses, other than salaries [expns_spec_heart_other] | No | Numeric |
|  | expns_spec_heart_salary | Heart acquisition expenses, salaries [expns_spec_heart_salary] | No | Numeric |
|  | expns_spec_hospice_other | Hospice expenses, other than salaries [expns_spec_hospice_other] | No | Numeric |
|  | expns_spec_hospice_salary | Hospice expenses, salaries [expns_spec_hospice_salary] | No | Numeric |
|  | expns_spec_intes_other_only10 | Intestinal Acquisition, other than salary expenses (2552-10 only) [expns_spec_intes_other_only10] | No | Numeric |
|  | expns_spec_intes_salary_only10 | Intestinal Acquisition, salaries (2552-10 only) [expns_spec_intes_salary_only10] | No | Numeric |
|  | expns_spec_islet_other_only10 | Islet Acquisition, other than salary expenses (2552-10 only) [expns_spec_islet_other_only10] | No | Numeric |
|  | expns_spec_islet_salary_only10 | Islet Acquisition, salaries (2552-10 only) [expns_spec_islet_salary_only10] | No | Numeric |
|  | expns_spec_kidney_other | Kidney acquisition expenses, other than salaries [expns_spec_kidney_other] | No | Numeric |
|  | expns_spec_kidney_salary | Kidney acquisition expenses, salaries [expns_spec_kidney_salary] | No | Numeric |
|  | expns_spec_liver_other | Liver acquisition expenses, other than salaries [expns_spec_liver_other] | No | Numeric |
|  | expns_spec_liver_salary | Liver acquisition expenses, salaries [expns_spec_liver_salary] | No | Numeric |
|  | expns_spec_lung_other | Lung acquisition expenses, other than salaries [expns_spec_lung_other] | No | Numeric |
|  | expns_spec_lung_salary | Lung acquisition expenses, salaries [expns_spec_lung_salary] | No | Numeric |
|  | expns_spec_other_organ_other | Other Organ acquisition (specify) expenses, other than salaries [expns_spec_other_organ_other] | No | Numeric |
|  | expns_spec_other_organ_salary | Other organ acquisition (specify) expenses, salaries [expns_spec_other_organ_salary] | No | Numeric |
|  | expns_spec_other_other_only10 | Other Special Purpose (specify), other than salary expenses (2552-10 only) [expns_spec_other_other_only10] | No | Numeric |
|  | expns_spec_other_salary_only10 | Other Special Purpose (specify), salaries (2552-10 only) [expns_spec_other_salary_only10] | No | Numeric |
|  | expns_spec_pancr_other_only10 | Pancreas Acquisition, other than salary expenses (2552-10 only) [expns_spec_pancr_other_only10] | No | Numeric |
|  | expns_spec_pancr_salary_only10 | Pancreas Acquisition, salaries (2552-10 only) [expns_spec_pancr_salary_only10] | No | Numeric |
|  | expns_subtotal_other | Subtotal, reimbursable expenses, other than salaries [expns_subtotal_other] | No | Numeric |
|  | expns_subtotal_salary | Subtotal, reimbursable expenses, salaries [expns_subtotal_salary] | No | Numeric |
|  | expns_utilrvwSNF_other | Utilization review-snf expenses, other than salaries [expns_utilrvwSNF_other] | No | Numeric |
|  | expns_utilrvwSNF_salary | Utilization review-snf expenses, salaries [expns_utilrvwSNF_salary] | No | Numeric |
|  | gross_pat_rev_inpat_burnicu | Patient revenues, services to inpatients, burn intensive care unit [gross_pat_rev_inpat_burnicu] | No | Numeric |
|  | gross_pat_rev_inpat_coronarycu | Patient revenues, services to inpatients, coronary care unit [gross_pat_rev_inpat_coronarycu] | No | Numeric |
|  | gross_pat_rev_inpat_icu_only10 | Patient revenues, services to inpatients, intensive care unit (2552-10 only) [gross_pat_rev_inpat_icu_only10] | No | Numeric |
|  |  |  |  |  |
| An analogous variable for form 2552-96 [gross_pat_rev_inpat_icu_only96] also exists and is usable in analysis. The information captured in both variables is the same, but the method of data collection differs." | Yes | Yes | Yes | Yes |
|  | gross_pat_rev_inpat_icu_only96 | Patient revenues, services to inpatients, intensive care unit (2552-96 only) [gross_pat_rev_inpat_icu_only96] | No | Numeric |
|  |  |  |  |  |
| An analogous variable for form 2552-10 [gross_pat_rev_inpat_icu_only10] also exists and is usable in analysis. The information captured in both variables is the same, but the method of data collection differs." | Yes | Yes | Yes | Yes |
|  | gross_pat_rev_inpat_ltc | Patient revenues, services to inpatients, long-term care facility [gross_pat_rev_inpat_ltc] | No | Numeric |
|  | gross_pat_rev_inpat_nursfac | Patient revenues, services to inpatients, nursing facility [gross_pat_rev_inpat_nursfac] | No | Numeric |
|  | gross_pat_rev_inpat_othicu | Patient revenues, services to inpatients, other intensive care unit services [gross_pat_rev_inpat_othicu] | No | Numeric |
|  | gross_pat_rev_inpat_surgicu | Patient revenues, services to inpatients, surgical intensive care unit [gross_pat_rev_inpat_surgicu] | No | Numeric |
|  | gross_patient_rev | Total patient revenues (gross, i.e. charges) [gross_patient_rev] | No | Numeric |
|  | gross_patient_rev_inpat | Total patient revenues, services to inpatients (gross, i.e. charges) [gross_patient_rev_inpat] | No | Numeric |
|  | gross_patient_rev_inpat_anc | Patient revenues, services to inpatients, ancillary services [gross_patient_rev_inpat_anc] | No | Numeric |
|  | gross_patient_rev_inpat_hosp | Patient revenues, services to inpatients, hospital [gross_patient_rev_inpat_hosp] | No | Numeric |
|  | gross_patient_rev_outpat | Total patient revenues, services to outpatients (gross, i.e. charges) [gross_patient_rev_outpat] | No | Numeric |
|  | hit_incentive_pymt_only10 | Total payments received, health information technology incentive program (2552-10 only) [hit_incentive_pymt_only10] | No | Numeric |
|  | hit_sequestration_only10 | Sequestration adjustment, health information technology incentive program (2552-10) [hit_sequestration_only10] | No | Numeric |
|  | inprev | Inpatient hospital revenues (estimated) [inprev] | No | Numeric |
|  | interest_expense | Interest expense [interest_expense] | No | Numeric |
|  | net_expenses_cap_bldgs_fixtures | Net expenses for cost allocation, Capital related costs-buildings and fixtures [net_expenses_cap_bldgs_fixtures] | No | Numeric |
|  | net_expenses_cap_movable_equip | Net expenses for cost allocation, Capital related costs-movable equipment [net_expenses_cap_movable_equip] | No | Numeric |
|  | nonmdcr_inprev | Non-Medicare inpatient hospital revenues (estimated) [nonmdcr_inprev] | No | Numeric |
|  | other_cap_related_costs_only10 | Other Capital Related Costs (2552-10 only) [other_cap_related_costs_only10] | No | Numeric |
|  | other_income_TV |  Revenue from television and radio service [other_income_TV] | No | Numeric |
|  | other_income_all | Total other income [other_income_all] | No | Numeric |
|  | other_income_contributions |  Contributions, donations, bequests, etc [other_income_contributions] | No | Numeric |
|  | other_income_drugs_nonpat |  Revenue from sale of drugs to other than patients [other_income_drugs_nonpat] | No | Numeric |
|  | other_income_gifts |  Revenue from gifts, flowers, coffee shops, and canteen [other_income_gifts] | No | Numeric |
|  | other_income_govt_approp |  Governmental appropriations [other_income_govt_approp] | No | Numeric |
|  | other_income_investments |  Income from investments [other_income_investments] | No | Numeric |
|  | other_income_laundry |  Revenue from laundry and linen service [other_income_laundry] | No | Numeric |
|  | other_income_livingrental |  Revenue from rental of living quarters [other_income_livingrental] | No | Numeric |
|  | other_income_meals |  Revenue from meals sold to employees and guests [other_income_meals] | No | Numeric |
|  | other_income_medrec |  Revenue from sale of medical records and abstracts [other_income_medrec] | No | Numeric |
|  | other_income_other | Revenue from other non-patient related services [other_income_other] | No | Numeric |
|  | other_income_parking |  Parking lot receipts [other_income_parking] | No | Numeric |
|  | other_income_purchdisc |  Purchase discounts [other_income_purchdisc] | No | Numeric |
|  | other_income_rebates |  Rebates and refunds of expenses [other_income_rebates] | No | Numeric |
|  | other_income_spacerental |  Rental of hospital space [other_income_spacerental] | No | Numeric |
|  | other_income_supplies_nonpat |  Revenue from sale of medical and surgical supplies to other than patients [other_income_supplies_nonpat] | No | Numeric |
|  | other_income_telephone |  Revenues from telephone and telegraph service [other_income_telephone] | No | Numeric |
|  | other_income_tuition |  Tuition (fees, sale of textbooks, uniforms, etc.) [other_income_tuition] | No | Numeric |
|  | other_income_vending |  Rental of vending machines [other_income_vending] | No | Numeric |
|  | tot_amt_cost_adj_phys_dps | Adjustments for cost allocation, physician direct patient services [tot_amt_cost_adj_phys_dps] | No | Numeric |
|  | tot_amt_cost_adj_phys_hosp_serv | Adjustments for cost allocation, physician hospital services [tot_amt_cost_adj_phys_hosp_serv] | No | Numeric |
|  | tot_amt_cost_adj_phys_rce | Adjustments for cost allocation, amount that exceeds physician compensation equivalent [tot_amt_cost_adj_phys_rce] | No | Numeric |
|  | tot_amt_cost_adj_relorg_homeoff | Adjustments for cost allocation, transactions with related organizations or claimed home office costs [tot_amt_cost_adj_relorg_homeoff] | No | Numeric |
|  | tot_exp_other_cap_costs_only10 | Total expenses, other capital related costs (2552-10 only) [tot_exp_other_cap_costs_only10] | No | Numeric |
|  | tot_expenses_admin_and_general | Administrative and general expenses, total (salary & non-salary) [tot_expenses_admin_and_general] | No | Numeric |
|  |  |  |  |  |
| Variable appears on Form 2552-96, but values not included in files released by CMS." | Yes | Yes | Yes | Yes |
|  | tot_expenses_cafeteria | Cafeteria expenses, total (salary & non-salary) [tot_expenses_cafeteria] | No | Numeric |
|  |  |  |  |  |
| Variable appears on Form 2552-96, but values not included in files released by CMS." | Yes | Yes | Yes | Yes |
|  | tot_expenses_cap_bldgs_fixtures | Total expenses, buildings and fixtures [tot_expenses_cap_bldgs_fixtures] | No | Numeric |
|  | tot_expenses_cap_movable_equip | Total expenses, movable equipment [tot_expenses_cap_movable_equip] | No | Numeric |
|  | tot_expenses_dietary | Dietary expenses, total (salary & non-salary) [tot_expenses_dietary] | No | Numeric |
|  |  |  |  |  |
| Variable appears on Form 2552-96, but values not included in files released by CMS." | Yes | Yes | Yes | Yes |
|  | tot_expenses_employee_benefits | Employee benefits expenses, total (salary & non-salary) [tot_expenses_employee_benefits] | No | Numeric |
|  |  |  |  |  |
| Variable appears on Form 2552-96, but values not included in files released by CMS." | Yes | Yes | Yes | Yes |
|  | tot_expenses_housekeeping | Housekeeping expenses, total (salary & non-salary) [tot_expenses_housekeeping] | No | Numeric |
|  |  |  |  |  |
| Variable appears on Form 2552-96, but values not included in files released by CMS." | Yes | Yes | Yes | Yes |
|  | tot_expenses_inp_ICU | Intensive care unit expenses, total (salary & non-salary) [tot_expenses_inp_ICU] | No | Numeric |
|  |  |  |  |  |
| Variable appears on Form 2552-96, but values not included in files released by CMS." | Yes | Yes | Yes | Yes |
|  | tot_expenses_inp_burn_ICU | Burn intensive care unit expenses, total (salary & non-salary) [tot_expenses_inp_burn_ICU] | No | Numeric |
|  |  |  |  |  |
| Variable appears on Form 2552-96, but values not included in files released by CMS." | Yes | Yes | Yes | Yes |
|  | tot_expenses_inp_cor_care_unit | Coronary care unit expenses, total (salary & non-salary) [tot_expenses_inp_cor_care_unit] | No | Numeric |
|  |  |  |  |  |
| Variable appears on Form 2552-96, but values not included in files released by CMS." | Yes | Yes | Yes | Yes |
|  | tot_expenses_inp_nursery | Nursery expenses, total (salary & non-salary) [tot_expenses_inp_nursery] | No | Numeric |
|  |  |  |  |  |
| Variable appears on Form 2552-96, but values not included in files released by CMS." | Yes | Yes | Yes | Yes |
|  | tot_expenses_inp_other_ltc | Other long-term care unit expenses, total (salary & non-salary) [tot_expenses_inp_other_ltc] | No | Numeric |
|  |  |  |  |  |
| Variable appears on Form 2552-96, but values not included in files released by CMS." | Yes | Yes | Yes | Yes |
|  | tot_expenses_inp_other_nurs_fac | Skilled nursing facility expenses, total (salary & non-salary) [tot_expenses_inp_other_nurs_fac] | No | Numeric |
|  |  |  |  |  |
| Variable appears on Form 2552-96, but values not included in files released by CMS." | Yes | Yes | Yes | Yes |
|  | tot_expenses_inp_other_spec | Other special care unit (specify) expenses, total (salary & non-salary) [tot_expenses_inp_other_spec] | No | Numeric |
|  |  |  |  |  |
| Variable appears on Form 2552-96, but values not included in files released by CMS." | Yes | Yes | Yes | Yes |
|  | tot_expenses_inp_snf | Skilled nursing facility expenses, total (salary & non-salary) [tot_expenses_inp_snf] | No | Numeric |
|  |  |  |  |  |
| Variable appears on Form 2552-96, but values not included in files released by CMS." | Yes | Yes | Yes | Yes |
|  | tot_expenses_inp_subp_ipf_only10 | Subprovider - IPF expenses, total (salary & non-salary, 2552-10 only) [tot_expenses_inp_subp_ipf_only10] | No | Numeric |
|  | tot_expenses_inp_subp_irf_only10 | Subprovider - IRF expenses, total (salary & non-salary, 2552-10 only) [tot_expenses_inp_subp_irf_only10] | No | Numeric |
|  | tot_expenses_inp_subp_specify | Subprovider - other (specify) expenses, total (salary & non-salary) [tot_expenses_inp_subp_specify] | No | Numeric |
|  |  |  |  |  |
| Variable appears on Form 2552-96, but values not included in files released by CMS." | Yes | Yes | Yes | Yes |
|  | tot_expenses_inp_surg_ICU | Surgical intensive care unit expenses, total (salary & non-salary) [tot_expenses_inp_surg_ICU] | No | Numeric |
|  |  |  |  |  |
| Variable appears on Form 2552-96, but values not included in files released by CMS." | Yes | Yes | Yes | Yes |
|  | tot_expenses_laundry_and_linen | Laundry and linen expenses, total (salary & non-salary) [tot_expenses_laundry_and_linen] | No | Numeric |
|  |  |  |  |  |
| Variable appears on Form 2552-96, but values not included in files released by CMS." | Yes | Yes | Yes | Yes |
|  | tot_gross_patient_rev_inpat_ICU | Total patient revenues, services to inpatients, ICU [tot_gross_patient_rev_inpat_ICU] | No | Numeric |
|  |  |  |  |  |
| Prior to 2020_08_01, this variable was called gross_patient_rev_inpat_ICU. Name was changed to avoid confusion with variable sourced from n10_G200000_00100_01100 [gross_pat_rev_inpat_icu_only10] and the analogous derived variable from form 2552-96 [gross_pat_rev_icu_only96]." | Yes | Yes | Yes | Yes |
|  | total_amt_cost_adjustments | Total adjustments to expenses for cost allocation [total_amt_cost_adjustments] | No | Numeric |
|  | total_cost_cont_lbr_only10 | Total cost of contract labor (2552-10 only) [total_cost_cont_lbr_only10] | No | Numeric |
|  | total_cost_emp_benef_only10 | Total cost of employee benefits (2552-10 only) [total_cost_emp_benef_only10] | No | Numeric |
|  | total_expenses | Total expenses [total_expenses] | No | Numeric |
|  | total_other_expenses | Total other expenses [total_other_expenses] | No | Numeric |
| 10. Prices |  |  |  |  |
|  | commercial_charges_est | Estimated charges from commercial payers, i.e. net patient revenues minus revenues from Medicare (fee-for-service plus estimated Medicare Advantage), Medicaid, SCHIP, state/local indigent (2552-10 only) [commercial_charges_est] | No | Numeric |
|  | commercial_rev_est | Estimated revenues from commercial payers, i.e. net patient revenues minus revenues from Medicare (fee-for-service plus estimated Medicare Advantage), Medicaid, SCHIP, state/local indigent (2552-10 only) [commercial_rev_est] | No | Numeric |
|  | commercial_rev_to_charges_est | Estimated commercial revenue-to-charge ratio (2552-10 only) [commercial_rev_to_charges_est] | No | Numeric |
|  | commercial_to_mdcr_est | Ratio of estimated commercial revenue-to-charge ratio to Medicare revenue-to-charge ratio (2552-10 only) [commercial_to_mdcr_est] | No | Numeric |
|  | nonmdcr_inprev_per_disc | Non-Medicare inpatient hospital revenues per non-Medicare discharge [nonmdcr_inprev_per_disc] | No | Numeric |
|  | nonmdcr_price_cmiadj | Non-Medicare inpatient hospital revenues per non-Medicare discharge divided by CMI [nonmdcr_price_cmiadj] | No | Numeric |
| 11. Uncompensated care, Medicaid, and SCHIP |  |  |  |  |
|  | receives_dsh_only10 | Does hospital qualify and is it currently receiving payments for disproportionate share (DSH) hospital adjustment? (Y/N) (2552-10 only) [receives_dsh_only10] | Yes | Character |
|  | addl_pymt_uncomp_care_only10 | Additional payments for uncompensated care (2552-10 only) [addl_pymt_uncomp_care_only10] | No | Numeric |
|  | baddebt_hospcmplx_only10 | Total bad debt expense for the entire hospital complex (2552-10 only) [baddebt_hospcmplx_only10] | No | Numeric |
|  | chgs_charity_patients_only10 |  Total initial obligation (charges) of patients approved for charity care (2552-10 only) [chgs_charity_patients_only10] | No | Numeric |
|  | chgs_insured_charity_only10 |  Total initial obligation (charges) of insured patients approved for charity care (2552-10 only) [chgs_insured_charity_only10] | No | Numeric |
|  | chgs_uninsured_charity_only10 |  Total initial obligation (charges) of uninsured patients approved for charity care (2552-10 only) [chgs_uninsured_charity_only10] | No | Numeric |
|  | cost_to_charge_ratio_for_uncomp | Cost to charge ratio (used in calculation of Uncompensated care, Medicaid, and SCHIP costs) [cost_to_charge_ratio_for_uncomp] | No | Numeric |
|  | costs_charity_patients_only10 | Cost of initial obligation of patients approved for charity care (charges * cost-to-charge ratio) (2552-10 only) [costs_charity_patients_only10] | No | Numeric |
|  | costs_insured_charity_only10 | Cost of initial obligation of insured patients approved for charity care (charges * cost-to-charge ratio) (2552-10 only) [costs_insured_charity_only10] | No | Numeric |
|  | costs_uninsured_charity_only10 | Cost of initial obligation of uninsured patients approved for charity care (charges * cost-to-charge ratio) (2552-10 only) [costs_uninsured_charity_only10] | No | Numeric |
|  | govt_grants_for_uncomp_only10 |  Government grants, appropriations or transfers for support of hospital operations (2552-10 only) [govt_grants_for_uncomp_only10] | No | Numeric |
|  | mdcd_DSH_incl_in_netrev_only10 | Does net revenue from Medicaid include all DSH or supplemental payments from Medicaid? (Y/N) (2552-10 only) [mdcd_DSH_incl_in_netrev_only10] | No | Character |
|  | mdcd_DSH_revenue_only10 | DSH or supplemental payments from Medicaid (2552-10 only) [mdcd_DSH_revenue_only10] | No | Numeric |
|  | mdcd_charges |  Medicaid charges [mdcd_charges] | No | Numeric |
|  | mdcd_costs |  Medicaid cost [mdcd_costs] | No | Numeric |
|  | mdcd_mch_coinsurance_only10 | Coinsurance paid by beneficiaries, Medicaid and Title V (2552-10 only) [mdcd_mch_coinsurance_only10] | No | Numeric |
|  | mdcd_mch_deductibles_only10 | Deductibles paid by beneficiaries, Medicaid and Title V (2552-10 only) [mdcd_mch_deductibles_only10] | No | Numeric |
|  | mdcd_mch_total_pymt_only10 | Total payments received, Medicaid and Title V (2552-10 only) [mdcd_mch_total_pymt_only10] | No | Numeric |
|  | mdcd_net_revenue_only10 | Net revenue from Medicaid  (2552-10 only) [mdcd_net_revenue_only10] | No | Numeric |
|  | mdcd_schip_indig_uncomp_only10 |  Total unreimbursed cost for Medicaid, SCHIP and state and local indigent care programs (2552-10 only) [mdcd_schip_indig_uncomp_only10] | No | Numeric |
|  | mdcd_uncomp_care_only10 |  Difference between net revenue and costs for Medicaid program (2552-10 only) [mdcd_uncomp_care_only10] | No | Numeric |
|  | mdcr_baddebt_hospcmplx_only10 |  Medicare bad debts for the entire hospital complex (2552-10 only) [mdcr_baddebt_hospcmplx_only10] | No | Numeric |
|  | mdcr_baddebt_ln2701_only10 | Medicare allowable bad debts for the entire hospital complex (2552-10 only) [mdcr_baddebt_ln2701_only10] | No | Numeric |
|  | nonmdcr_baddebt_costs_only10 |  Cost of non-Medicare bad debt expense (2552-10 only) [nonmdcr_baddebt_costs_only10] | No | Numeric |
|  | nonmdcr_baddebt_hospcmplx_only10 |  Non-Medicare and non-reimbursable bad debt expense (2552-10 only) [nonmdcr_baddebt_hospcmplx_only10] | No | Numeric |
|  | nonmdcr_uncomp_costs_only10 |  Cost of non-Medicare Uncompensated care, Medicaid, and SCHIP (2552-10 only) [nonmdcr_uncomp_costs_only10] | No | Numeric |
|  | other_uncomp_care_charges_only96 | Other Uncompensated care, Medicaid, and SCHIP charges (2552-96 only) [other_uncomp_care_charges_only96] | No | Numeric |
|  | other_uncomp_care_cost_only96 | Uncompensated care, Medicaid, and SCHIP cost (2552-96 only) [other_uncomp_care_cost_only96] | No | Numeric |
|  | priv_grants_for_charity_only10 |  Private grants, donations, or endowment income restricted to funding charity care (2552-10 only) [priv_grants_for_charity_only10] | No | Numeric |
|  | pymt_charity_patients_only10 |  Partial payment by patients approved for charity care (2552-10 only) [pymt_charity_patients_only10] | No | Numeric |
|  | pymt_insured_charity_only10 |  Partial payment by insured patients approved for charity care (2552-10 only) [pymt_insured_charity_only10] | No | Numeric |
|  | pymt_uninsured_charity_only10 |  Partial payment by uninsured patients approved for charity care (2552-10 only) [pymt_uninsured_charity_only10] | No | Numeric |
|  | receives_mdcd_DSH_YN_only10 | Did hospital receive DSH or supplemental payments from Medicaid? (Y/N) (2552-10 only) [receives_mdcd_DSH_YN_only10] | No | Character |
|  | revs_uncomp_gross_mdcd_only96 | Gross Medicaid Revenues (2552-96 only) [revs_uncomp_gross_mdcd_only96] | No | Numeric |
|  | revs_uncomp_nonrstrgrants_only96 | Non-restricted grants for Uncompensated care, Medicaid, and SCHIP (2552-96 only) [revs_uncomp_nonrstrgrants_only96] | No | Numeric |
|  | revs_uncomp_only96 | Revenues from Uncompensated care, Medicaid, and SCHIP (2552-96 only) [revs_uncomp_only96] | No | Numeric |
|  | revs_uncomp_rstrgrants_only96 | Restricted grants for Uncompensated care, Medicaid, and SCHIP (2552-96 only) [revs_uncomp_rstrgrants_only96] | No | Numeric |
|  | revs_uncomp_schip_only96 | Revenues related to SCHIP (2552-96 only) [revs_uncomp_schip_only96] | No | Numeric |
|  | revs_uncomp_stloc_indig_only96 | Revenues from State and local indigent care programs (2552-96 only) [revs_uncomp_stloc_indig_only96] | No | Numeric |
|  | revs_uncomp_total_only96 | Total Gross Uncompensated care, Medicaid, and SCHIP Revenues (2552-96 only) [revs_uncomp_total_only96] | No | Numeric |
|  | schip_charges |  Stand-alone SCHIP charges [schip_charges] | No | Numeric |
|  | schip_costs |  Stand-alone SCHIP cost [schip_costs] | No | Numeric |
|  | schip_net_revenue_only10 |  Net revenue from stand-alone SCHIP (2552-10 only) [schip_net_revenue_only10] | No | Numeric |
|  | schip_uncomp_care_only10 |  Difference between net revenue and costs for stand-alone SCHIP (2552-10 only) [schip_uncomp_care_only10] | No | Numeric |
|  | stloc_indigent_charges |  Charges for patients covered under state or local indigent care program [stloc_indigent_charges] | No | Numeric |
|  | stloc_indigent_costs |  State or local indigent care program cost [stloc_indigent_costs] | No | Numeric |
|  | stloc_indigent_net_rev_only10 |  Net revenue from state or local indigent care program (2552-10 only) [stloc_indigent_net_rev_only10] | No | Numeric |
|  | stloc_indigent_uncomp_only10 |  Difference between net revenue and costs for state or local indigent care program (2552-10 only) [stloc_indigent_uncomp_only10] | No | Numeric |
|  | uncomp_charity_patients_only10 |  Cost of charity care (2552-10 only) [uncomp_charity_patients_only10] | No | Numeric |
|  | uncomp_insured_charity_only10 |  Cost of charity care for insured patients (2552-10 only) [uncomp_insured_charity_only10] | No | Numeric |
|  | uncomp_uninsured_charity_only10 |  Cost of charity care for uninsured patients (2552-10 only) [uncomp_uninsured_charity_only10] | No | Numeric |
|  | unreimb_uncomp_costs_only10 |  Total unreimbursed and Uncompensated care, Medicaid, and SCHIP cost (2552-10 only) [unreimb_uncomp_costs_only10] | No | Numeric |
| 12. Costs, by cost center |  |  |  |  |
|  | costs_subtotal | Costs, Subtotal (all inpatient, ancillary, and outpatient centers) [costs_subtotal] | Yes | Numeric |
|  | costs_total | Costs,Total (all inpatient, ancillary, and outpatient centers) [costs_total] | Yes | Numeric |
|  | net_expenses_total | Net expenses for cost allocation, Total (sum of reimbursable and nonreimbursable cost centers) [net_expenses_total] | Yes | Numeric |
|  | costs_ASC | Costs, ASC (Non-Distinct Part) [costs_ASC] | No | Numeric |
|  | costs_ASC_distinct | Costs, Ambulatory Surgical Center (Distinct Part) (2552-10 only) [costs_ASC_distinct] | No | Numeric |
|  | costs_CT | Costs, Computed Tomography (CT) Scan (2552-10 only) [costs_CT] | No | Numeric |
|  | costs_ICU | Costs, Intensive Care Unit [costs_ICU] | No | Numeric |
|  | costs_MRI | Costs, Magnetic Resonance Imaging (MRI) (2552-10 only) [costs_MRI] | No | Numeric |
|  | costs_adultspeds | Costs, Adults and Pediatrics (General Routine Care) [costs_adultspeds] | No | Numeric |
|  | costs_ambulance | Costs, Ambulance Services [costs_ambulance] | No | Numeric |
|  | costs_anesthes | Costs, Anesthesiology [costs_anesthes] | No | Numeric |
|  | costs_blood_cells | Costs, Whole Blood & Packed Red Blood Cells [costs_blood_cells] | No | Numeric |
|  | costs_blood_storing | Costs, Blood Storing, Processing, & Trans. [costs_blood_storing] | No | Numeric |
|  | costs_burn_ICU | Costs, Burn Intensive Care Unit [costs_burn_ICU] | No | Numeric |
|  | costs_card_cath | Costs, Cardiac Catheterization (2552-10 only) [costs_card_cath] | No | Numeric |
|  | costs_clinic | Costs, Clinic [costs_clinic] | No | Numeric |
|  | costs_cor_care_unit | Costs, Coronary Care Unit [costs_cor_care_unit] | No | Numeric |
|  | costs_delivery | Costs, Delivery Room and Labor Room [costs_delivery] | No | Numeric |
|  | costs_devices_chgd | Costs, Implantable Devices Charged to Patients (2552-10 only) [costs_devices_chgd] | No | Numeric |
|  | costs_dialysis | Costs, Renal Dialysis [costs_dialysis] | No | Numeric |
|  | costs_dme_rented | Costs, Durable Medical Equipment-Rented [costs_dme_rented] | No | Numeric |
|  | costs_dme_sold | Costs, Durable Medical Equipment-Sold [costs_dme_sold] | No | Numeric |
|  | costs_drgs_chgd | Costs, Drugs Charged to Patients [costs_drgs_chgd] | No | Numeric |
|  | costs_electrocard | Costs, Electrocardiology [costs_electrocard] | No | Numeric |
|  | costs_electroenceph | Costs, Electroencephalography [costs_electroenceph] | No | Numeric |
|  | costs_emergency | Costs, Emergency [costs_emergency] | No | Numeric |
|  | costs_fqhc | Costs, Federally Qualified Health Center (FQHC) (2552-10 only) [costs_fqhc] | No | Numeric |
|  | costs_heart | Costs, Heart Acquisition (2552-10 only) [costs_heart] | No | Numeric |
|  | costs_home_dialysis | Costs, Home Program Dialysis [costs_home_dialysis] | No | Numeric |
|  | costs_homehealth | Costs, Home Health Agency (2552-10 only) [costs_homehealth] | No | Numeric |
|  | costs_hospice | Costs, Hospice (2552-10 only) [costs_hospice] | No | Numeric |
|  | costs_internres | Costs, Intern-Resident Service (not appvd. tchng. prgm.) (2552-10 only) [costs_internres] | No | Numeric |
|  | costs_intes | Costs, Intestinal Acquisition (2552-10 only) [costs_intes] | No | Numeric |
|  | costs_islet | Costs, Islet Acquisition (2552-10 only) [costs_islet] | No | Numeric |
|  | costs_iv_therapy | Costs, Intravenous Therapy [costs_iv_therapy] | No | Numeric |
|  | costs_kidney | Costs, Kidney Acquisition (2552-10 only) [costs_kidney] | No | Numeric |
|  | costs_lab | Costs, Laboratory [costs_lab] | No | Numeric |
|  | costs_liver | Costs, Liver Acquisition (2552-10 only) [costs_liver] | No | Numeric |
|  | costs_lung | Costs, Lung Acquisition (2552-10 only) [costs_lung] | No | Numeric |
|  | costs_medsupps_chgd | Costs, Medical Supplies Charged to Patients [costs_medsupps_chgd] | No | Numeric |
|  | costs_nursery | Costs, Nursery [costs_nursery] | No | Numeric |
|  | costs_obs_beds | Costs, Observation Beds (see instructions) [costs_obs_beds] | No | Numeric |
|  | costs_occup_therapy | Costs, Occupational Therapy [costs_occup_therapy] | No | Numeric |
|  | costs_oper_room | Costs, Operating Room [costs_oper_room] | No | Numeric |
|  | costs_oth_outpat | Costs, Other Outpatient Service (specify) [costs_oth_outpat] | No | Numeric |
|  | costs_other | Costs, Other Special Purpose (specify) (2552-10 only) [costs_other] | No | Numeric |
|  | costs_other_anc | Costs, Other Ancillary (specify) [costs_other_anc] | No | Numeric |
|  | costs_other_ltc | Costs, Other Long Term Care [costs_other_ltc] | No | Numeric |
|  | costs_other_nurs_fac | Costs, Other Nursing Facility [costs_other_nurs_fac] | No | Numeric |
|  | costs_other_organ | Costs, Other Organ Acquisition (specify) (2552-10 only) [costs_other_organ] | No | Numeric |
|  | costs_other_reim | Costs, Other Reimbursable (specify) (2552-10 only) [costs_other_reim] | No | Numeric |
|  | costs_other_spec | Costs, Other Special Care (specify) [costs_other_spec] | No | Numeric |
|  | costs_outp_rehab | Costs, Outpatient Rehabilitation Provider (2552-10 only) [costs_outp_rehab] | No | Numeric |
|  | costs_pancreas | Costs, Pancreas Acquisition (2552-10 only) [costs_pancreas] | No | Numeric |
|  | costs_pbp_clin_lab | Costs, PBP Clinical Laboratory Services-Prgm. Only [costs_pbp_clin_lab] | No | Numeric |
|  | costs_phys_therapy | Costs, Physical Therapy [costs_phys_therapy] | No | Numeric |
|  | costs_radioisotope | Costs, Radioisotope [costs_radioisotope] | No | Numeric |
|  | costs_radiology_diag | Costs, Radiology-Diagnostic [costs_radiology_diag] | No | Numeric |
|  | costs_radiology_ther | Costs, Radiology-Therapeutic [costs_radiology_ther] | No | Numeric |
|  | costs_recovery_room | Costs, Recovery Room [costs_recovery_room] | No | Numeric |
|  | costs_resp_therapy | Costs, Respiratory Therapy [costs_resp_therapy] | No | Numeric |
|  | costs_rhc | Costs, Rural Health Clinic (RHC) (2552-10 only) [costs_rhc] | No | Numeric |
|  | costs_snf | Costs, Skilled Nursing Facility [costs_snf] | No | Numeric |
|  | costs_speech_path | Costs, Speech Pathology [costs_speech_path] | No | Numeric |
|  | costs_subprov | Costs, Subprovider [costs_subprov] | No | Numeric |
|  | costs_surg_ICU | Costs, Surgical Intensive Care Unit [costs_surg_ICU] | No | Numeric |
|  | net_expenses_admin_and_general | Net expenses for cost allocation, Administrative and general [net_expenses_admin_and_general] | No | Numeric |
|  | net_expenses_anc_ASC | Net expenses for cost allocation, ASC (non-distinct part) [net_expenses_anc_ASC] | No | Numeric |
|  | net_expenses_anc_CT_only10 | Net expenses for cost allocation, Computed Tomography (CT) Scan (2552-10 only) [net_expenses_anc_CT_only10] | No | Numeric |
|  | net_expenses_anc_MRI_only10 | Net expenses for cost allocation, Magnetic Resonance Imaging (MRI) (2552-10 only) [net_expenses_anc_MRI_only10] | No | Numeric |
|  | net_expenses_anc_anesthes | Net expenses for cost allocation, Anesthesiology [net_expenses_anc_anesthes] | No | Numeric |
|  | net_expenses_anc_blood_cells | Net expenses for cost allocation, Whole blood & packed red blood cells [net_expenses_anc_blood_cells] | No | Numeric |
|  | net_expenses_anc_blood_storing | Net expenses for cost allocation, Blood storing, processing, & trans. [net_expenses_anc_blood_storing] | No | Numeric |
|  | net_expenses_anc_cath_only10 | Net expenses for cost allocation, Cardiac Catheterization (2552-10 only) [net_expenses_anc_cath_only10] | No | Numeric |
|  | net_expenses_anc_delivery | Net expenses for cost allocation, Delivery room and labor room [net_expenses_anc_delivery] | No | Numeric |
|  | net_expenses_anc_dialysis | Net expenses for cost allocation, Renal dialysis [net_expenses_anc_dialysis] | No | Numeric |
|  | net_expenses_anc_drgs_chgd | Net expenses for cost allocation, Drugs charged to patients [net_expenses_anc_drgs_chgd] | No | Numeric |
|  | net_expenses_anc_dvc_chgd_only10 | Net expenses for cost allocation, Implantable Devices Charged to Patients (2552-10 only) [net_expenses_anc_dvc_chgd_only10] | No | Numeric |
|  | net_expenses_anc_electrocard | Net expenses for cost allocation, Electrocardiology [net_expenses_anc_electrocard] | No | Numeric |
|  | net_expenses_anc_electroenceph | Net expenses for cost allocation, Electroencephalography [net_expenses_anc_electroenceph] | No | Numeric |
|  | net_expenses_anc_iv_therapy | Net expenses for cost allocation, Intravenous therapy [net_expenses_anc_iv_therapy] | No | Numeric |
|  | net_expenses_anc_lab | Net expenses for cost allocation, Laboratory [net_expenses_anc_lab] | No | Numeric |
|  | net_expenses_anc_medsupps_chgd | Net expenses for cost allocation, Medical supplies charged to patients [net_expenses_anc_medsupps_chgd] | No | Numeric |
|  | net_expenses_anc_occup_therapy | Net expenses for cost allocation, Occupational therapy [net_expenses_anc_occup_therapy] | No | Numeric |
|  | net_expenses_anc_oper_room | Net expenses for cost allocation, Operating room [net_expenses_anc_oper_room] | No | Numeric |
|  | net_expenses_anc_other_anc | Net expenses for cost allocation, Other ancillary (specify) [net_expenses_anc_other_anc] | No | Numeric |
|  | net_expenses_anc_pbp_clin_lab | Net expenses for cost allocation, PBP clinical laboratory services-program only [net_expenses_anc_pbp_clin_lab] | No | Numeric |
|  | net_expenses_anc_phys_therapy | Net expenses for cost allocation, Physical therapy [net_expenses_anc_phys_therapy] | No | Numeric |
|  | net_expenses_anc_radioisotope | Net expenses for cost allocation, Radioisotope [net_expenses_anc_radioisotope] | No | Numeric |
|  | net_expenses_anc_radiology_diag | Net expenses for cost allocation, Radiology-diagnostic [net_expenses_anc_radiology_diag] | No | Numeric |
|  | net_expenses_anc_radiology_ther | Net expenses for cost allocation, Radiology-therapeutic [net_expenses_anc_radiology_ther] | No | Numeric |
|  | net_expenses_anc_recovery_room | Net expenses for cost allocation, Recovery room [net_expenses_anc_recovery_room] | No | Numeric |
|  | net_expenses_anc_resp_therapy | Net expenses for cost allocation, Respiratory therapy [net_expenses_anc_resp_therapy] | No | Numeric |
|  | net_expenses_anc_speech_path | Net expenses for cost allocation, Speech pathology [net_expenses_anc_speech_path] | No | Numeric |
|  | net_expenses_cafeteria | Net expenses for cost allocation, Cafeteria [net_expenses_cafeteria] | No | Numeric |
|  | net_expenses_central_srvcs_supps | Net expenses for cost allocation, Central services and supply [net_expenses_central_srvcs_supps] | No | Numeric |
|  | net_expenses_dietary | Net expenses for cost allocation, Dietary [net_expenses_dietary] | No | Numeric |
|  | net_expenses_employee_benefits | Net expenses for cost allocation, Employee benefits [net_expenses_employee_benefits] | No | Numeric |
|  | net_expenses_housekeeping | Net expenses for cost allocation, Housekeeping [net_expenses_housekeeping] | No | Numeric |
|  | net_expenses_inp_ICU | Net expenses for cost allocation, Intensive care unit [net_expenses_inp_ICU] | No | Numeric |
|  | net_expenses_inp_adultspeds | Net expenses for cost allocation, Adults and pediatrics (general routine care) [net_expenses_inp_adultspeds] | No | Numeric |
|  | net_expenses_inp_burn_ICU | Net expenses for cost allocation, Burn intensive care unit [net_expenses_inp_burn_ICU] | No | Numeric |
|  | net_expenses_inp_cor_care_unit | Net expenses for cost allocation, Coronary care unit [net_expenses_inp_cor_care_unit] | No | Numeric |
|  | net_expenses_inp_nursery | Net expenses for cost allocation, Nursery [net_expenses_inp_nursery] | No | Numeric |
|  | net_expenses_inp_other_ltc | Net expenses for cost allocation, Other long term care [net_expenses_inp_other_ltc] | No | Numeric |
|  | net_expenses_inp_other_nurs_fac | Net expenses for cost allocation, Nursing facility [net_expenses_inp_other_nurs_fac] | No | Numeric |
|  | net_expenses_inp_other_spec | Net expenses for cost allocation, Other special care unit (specify) [net_expenses_inp_other_spec] | No | Numeric |
|  | net_expenses_inp_snf | Net expenses for cost allocation, Skilled nursing facility [net_expenses_inp_snf] | No | Numeric |
|  | net_expenses_inp_subp_ipf_only10 | Net expenses for cost allocation, Subprovider IPF (2552-10 only) [net_expenses_inp_subp_ipf_only10] | No | Numeric |
|  | net_expenses_inp_subp_irf_only10 | Net expenses for cost allocation, Subprovider IRF (2552-10 only) [net_expenses_inp_subp_irf_only10] | No | Numeric |
|  | net_expenses_inp_subp_specify | Net expenses for cost allocation, Subprovider (specify) [net_expenses_inp_subp_specify] | No | Numeric |
|  | net_expenses_inp_surg_ICU | Net expenses for cost allocation, Surgical intensive care unit [net_expenses_inp_surg_ICU] | No | Numeric |
|  | net_expenses_intern_res_other | Net expenses for cost allocation, Intern & res. other program costs (approved) [net_expenses_intern_res_other] | No | Numeric |
|  | net_expenses_intern_res_salary | Net expenses for cost allocation, Intern & res. service-salary & fringes (approved) [net_expenses_intern_res_salary] | No | Numeric |
|  | net_expenses_laundry_and_linen | Net expenses for cost allocation, Laundry and linen service [net_expenses_laundry_and_linen] | No | Numeric |
|  | net_expenses_maint_and_repairs | Net expenses for cost allocation, Maintenance and repairs [net_expenses_maint_and_repairs] | No | Numeric |
|  | net_expenses_maint_of_personnel | Net expenses for cost allocation, Maintenance of personnel [net_expenses_maint_of_personnel] | No | Numeric |
|  | net_expenses_medical_records | Net expenses for cost allocation, Medical records & medical records library [net_expenses_medical_records] | No | Numeric |
|  | net_expenses_nonphys_anesth | Net expenses for cost allocation, Nonphysician anesthetists [net_expenses_nonphys_anesth] | No | Numeric |
|  | net_expenses_nonreim_gifts_cafe | Net expenses for cost allocation, Gift, flower, coffee shop, & canteen [net_expenses_nonreim_gifts_cafe] | No | Numeric |
|  | net_expenses_nonreim_nonpd_work | Net expenses for cost allocation, Nonpaid workers [net_expenses_nonreim_nonpd_work] | No | Numeric |
|  | net_expenses_nonreim_other | Net expenses for cost allocation, Other nonreimbursable (specify) [net_expenses_nonreim_other] | No | Numeric |
|  | net_expenses_nonreim_phys_offc | Net expenses for cost allocation, Physicians' private offices [net_expenses_nonreim_phys_offc] | No | Numeric |
|  | net_expenses_nonreim_research | Net expenses for cost allocation, Research [net_expenses_nonreim_research] | No | Numeric |
|  | net_expenses_nursing_admin | Net expenses for cost allocation, Nursing administration [net_expenses_nursing_admin] | No | Numeric |
|  | net_expenses_nursing_school | Net expenses for cost allocation, Nursing school [net_expenses_nursing_school] | No | Numeric |
|  | net_expenses_operation_of_plant | Net expenses for cost allocation, Operation of plant [net_expenses_operation_of_plant] | No | Numeric |
|  | net_expenses_oth_ambulance | Net expenses for cost allocation, Ambulance services [net_expenses_oth_ambulance] | No | Numeric |
|  | net_expenses_oth_dme_rented | Net expenses for cost allocation, Durable medical equipment-rented [net_expenses_oth_dme_rented] | No | Numeric |
|  | net_expenses_oth_dme_sold | Net expenses for cost allocation, Durable medical equipment-sold [net_expenses_oth_dme_sold] | No | Numeric |
|  | net_expenses_oth_home_dialysis | Net expenses for cost allocation, Home program dialysis [net_expenses_oth_home_dialysis] | No | Numeric |
|  | net_expenses_oth_homehealth | Net expenses for cost allocation, Home health agency [net_expenses_oth_homehealth] | No | Numeric |
|  | net_expenses_oth_internres | Net expenses for cost allocation, Intern-resident service (not appvd. tchng. prgm.) [net_expenses_oth_internres] | No | Numeric |
|  | net_expenses_oth_other_reim | Net expenses for cost allocation, Other reimbursable (specify) [net_expenses_oth_other_reim] | No | Numeric |
|  | net_expenses_oth_outp_rehab | Net expenses for cost allocation, Outpatient rehabilitation provider (specify) [net_expenses_oth_outp_rehab] | No | Numeric |
|  | net_expenses_other_gen_service | Net expenses for cost allocation, Other general service (specify) [net_expenses_other_gen_service] | No | Numeric |
|  | net_expenses_outp_clinic | Net expenses for cost allocation, Clinic [net_expenses_outp_clinic] | No | Numeric |
|  | net_expenses_outp_emergency | Net expenses for cost allocation, Emergency [net_expenses_outp_emergency] | No | Numeric |
|  | net_expenses_outp_fqhc_only10 | Net expenses for cost allocation, Federally Qualified Health Center (FQHC) (2552-10 only) [net_expenses_outp_fqhc_only10] | No | Numeric |
|  | net_expenses_outp_oth_outpat | Net expenses for cost allocation, Other outpatient service (specify) [net_expenses_outp_oth_outpat] | No | Numeric |
|  | net_expenses_outp_rhc_only10 | Net expenses for cost allocation, Rural Health Clinic (RHC) (2552-10 only) [net_expenses_outp_rhc_only10] | No | Numeric |
|  | net_expenses_paramedical_educ | Net expenses for cost allocation, Paramedical ed. program (specify)  [net_expenses_paramedical_educ] | No | Numeric |
|  | net_expenses_pharmacy | Net expenses for cost allocation, Pharmacy [net_expenses_pharmacy] | No | Numeric |
|  | net_expenses_social_service | Net expenses for cost allocation, Social service [net_expenses_social_service] | No | Numeric |
|  | net_expenses_spec_ASC_distinct | Net expenses for cost allocation, Ambulatory surgical center (distinct part) [net_expenses_spec_ASC_distinct] | No | Numeric |
|  | net_expenses_spec_heart | Net expenses for cost allocation, Heart acquisition [net_expenses_spec_heart] | No | Numeric |
|  | net_expenses_spec_hospice | Net expenses for cost allocation, Hospice [net_expenses_spec_hospice] | No | Numeric |
|  | net_expenses_spec_intes_only10 | Net expenses for cost allocation, Intestinal Acquisition (2552-10 only) [net_expenses_spec_intes_only10] | No | Numeric |
|  | net_expenses_spec_islet_only10 | Net expenses for cost allocation, Islet Acquisition (2552-10 only) [net_expenses_spec_islet_only10] | No | Numeric |
|  | net_expenses_spec_kidney | Net expenses for cost allocation, Kidney acquisition [net_expenses_spec_kidney] | No | Numeric |
|  | net_expenses_spec_liver | Net expenses for cost allocation, Liver acquisition [net_expenses_spec_liver] | No | Numeric |
|  | net_expenses_spec_lung | Net expenses for cost allocation, Lung acquisition [net_expenses_spec_lung] | No | Numeric |
|  | net_expenses_spec_other | Net expenses for cost allocation, Other special purpose (specify) [net_expenses_spec_other] | No | Numeric |
|  | net_expenses_spec_other_organ | Net expenses for cost allocation, Other organ acquisition (specify) [net_expenses_spec_other_organ] | No | Numeric |
|  | net_expenses_spec_pancr_only10 | Net expenses for cost allocation, Pancreas Acquisition (2552-10 only) [net_expenses_spec_pancr_only10] | No | Numeric |
|  | net_expenses_subtotal | Net expenses for cost allocation, Subtotal (sum of general service, inpatient routine, ancillary, outpatient, other reimbursable, and special purpose cost centers) [net_expenses_subtotal] | No | Numeric |
|  | tot_intern_res_stepdown | Intern and resident costs and post stepdown adjustments [tot_intern_res_stepdown] | No | Numeric |
|  | totcosts_ASC | Costs (incl Medicare disallowed), ASC (Non-Distinct Part) [totcosts_ASC] | No | Numeric |
|  | totcosts_ASC_distinct | Costs (incl Medicare disallowed), Ambulatory Surgical Center (Distinct Part) [totcosts_ASC_distinct] | No | Numeric |
|  | totcosts_CT | Costs (incl Medicare disallowed), Computed Tomography (CT) Scan (2552-10 only) [totcosts_CT] | No | Numeric |
|  | totcosts_ICU | Costs (incl Medicare disallowed), Intensive Care Unit [totcosts_ICU] | No | Numeric |
|  | totcosts_MRI | Costs (incl Medicare disallowed), Magnetic Resonance Imaging (MRI) (2552-10 only) [totcosts_MRI] | No | Numeric |
|  | totcosts_adultspeds | Costs (incl Medicare disallowed), Adults and Pediatrics (General Routine Care) [totcosts_adultspeds] | No | Numeric |
|  | totcosts_ambulance | Costs (incl Medicare disallowed), Ambulance Services [totcosts_ambulance] | No | Numeric |
|  | totcosts_anesthes | Costs (incl Medicare disallowed), Anesthesiology [totcosts_anesthes] | No | Numeric |
|  | totcosts_blood_cells | Costs (incl Medicare disallowed), Whole Blood & Packed Red Blood Cells [totcosts_blood_cells] | No | Numeric |
|  | totcosts_blood_storing | Costs (incl Medicare disallowed), Blood Storing, Processing, & Trans. [totcosts_blood_storing] | No | Numeric |
|  | totcosts_burn_ICU | Costs (incl Medicare disallowed), Burn Intensive Care Unit [totcosts_burn_ICU] | No | Numeric |
|  | totcosts_card_cath | Costs (incl Medicare disallowed), Cardiac Catheterization (2552-10 only) [totcosts_card_cath] | No | Numeric |
|  | totcosts_clinic | Costs (incl Medicare disallowed), Clinic [totcosts_clinic] | No | Numeric |
|  | totcosts_cor_care_unit | Costs (incl Medicare disallowed), Coronary Care Unit [totcosts_cor_care_unit] | No | Numeric |
|  | totcosts_delivery | Costs (incl Medicare disallowed), Delivery Room and Labor Room [totcosts_delivery] | No | Numeric |
|  | totcosts_devices_chgd | Costs (incl Medicare disallowed), Implantable Devices Charged to Patients (2552-10 only) [totcosts_devices_chgd] | No | Numeric |
|  | totcosts_dialysis | Costs (incl Medicare disallowed), Renal Dialysis [totcosts_dialysis] | No | Numeric |
|  | totcosts_dme_rented | Costs (incl Medicare disallowed), Durable Medical Equipment-Rented [totcosts_dme_rented] | No | Numeric |
|  | totcosts_dme_sold | Costs (incl Medicare disallowed), Durable Medical Equipment-Sold [totcosts_dme_sold] | No | Numeric |
|  | totcosts_drgs_chgd | Costs (incl Medicare disallowed), Drugs Charged to Patients [totcosts_drgs_chgd] | No | Numeric |
|  | totcosts_electrocard | Costs (incl Medicare disallowed), Electrocardiology [totcosts_electrocard] | No | Numeric |
|  | totcosts_electroenceph | Costs (incl Medicare disallowed), Electroencephalography [totcosts_electroenceph] | No | Numeric |
|  | totcosts_emergency | Costs (incl Medicare disallowed), Emergency [totcosts_emergency] | No | Numeric |
|  | totcosts_fqhc | Costs (incl Medicare disallowed), Federally Qualified Health Center (FQHC) (2552-10 only) [totcosts_fqhc] | No | Numeric |
|  | totcosts_heart | Costs (incl Medicare disallowed), Heart Acquisition [totcosts_heart] | No | Numeric |
|  | totcosts_home_dialysis | Costs (incl Medicare disallowed), Home Program Dialysis [totcosts_home_dialysis] | No | Numeric |
|  | totcosts_homehealth | Costs (incl Medicare disallowed), Home Health Agency [totcosts_homehealth] | No | Numeric |
|  | totcosts_hospice | Costs (incl Medicare disallowed), Hospice [totcosts_hospice] | No | Numeric |
|  | totcosts_internres | Costs (incl Medicare disallowed), Intern-Resident Service (not appvd. tchng. prgm.) [totcosts_internres] | No | Numeric |
|  | totcosts_intes | Costs (incl Medicare disallowed), Intestinal Acquisition (2552-10 only) [totcosts_intes] | No | Numeric |
|  | totcosts_islet | Costs (incl Medicare disallowed), Islet Acquisition (2552-10 only) [totcosts_islet] | No | Numeric |
|  | totcosts_iv_therapy | Costs (incl Medicare disallowed), Intravenous Therapy [totcosts_iv_therapy] | No | Numeric |
|  | totcosts_kidney | Costs (incl Medicare disallowed), Kidney Acquisition [totcosts_kidney] | No | Numeric |
|  | totcosts_lab | Costs (incl Medicare disallowed), Laboratory [totcosts_lab] | No | Numeric |
|  | totcosts_liver | Costs (incl Medicare disallowed), Liver Acquisition [totcosts_liver] | No | Numeric |
|  | totcosts_lung | Costs (incl Medicare disallowed), Lung Acquisition [totcosts_lung] | No | Numeric |
|  | totcosts_medsupps_chgd | Costs (incl Medicare disallowed), Medical Supplies Charged to Patients [totcosts_medsupps_chgd] | No | Numeric |
|  | totcosts_nonreim_gifts_cafe | Costs, nonreimbursable, gift, flower, coffee shop, & canteen, [totcosts_nonreim_gifts_cafe] | No | Numeric |
|  | totcosts_nonreim_neg | Costs, nonreimbursable, other nonreimbursable (specify), [totcosts_nonreim_neg] | No | Numeric |
|  | totcosts_nonreim_nonpd_work | Costs, nonreimbursable, nonpaid workers, [totcosts_nonreim_nonpd_work] | No | Numeric |
|  | totcosts_nonreim_other | Other Nonreimbursable (specify) (2552-10 only) [totcosts_nonreim_other] | No | Numeric |
|  | totcosts_nonreim_phys_offc | Costs, nonreimbursable, physicians' private offices, [totcosts_nonreim_phys_offc] | No | Numeric |
|  | totcosts_nonreim_research | Costs, nonreimbursable, research, [totcosts_nonreim_research] | No | Numeric |
|  | totcosts_nursery | Costs (incl Medicare disallowed), Nursery [totcosts_nursery] | No | Numeric |
|  | totcosts_obs_beds | Costs (incl Medicare disallowed), Observation Beds (see instructions) [totcosts_obs_beds] | No | Numeric |
|  | totcosts_occup_therapy | Costs (incl Medicare disallowed), Occupational Therapy [totcosts_occup_therapy] | No | Numeric |
|  | totcosts_oper_room | Costs (incl Medicare disallowed), Operating Room [totcosts_oper_room] | No | Numeric |
|  | totcosts_oth_outpat | Costs (incl Medicare disallowed), Other Outpatient Service (specify) [totcosts_oth_outpat] | No | Numeric |
|  | totcosts_other | Costs (incl Medicare disallowed), Other Special Purpose (specify) (2552-10 only) [totcosts_other] | No | Numeric |
|  | totcosts_other_anc | Costs (incl Medicare disallowed), Other Ancillary (specify) [totcosts_other_anc] | No | Numeric |
|  | totcosts_other_ltc | Costs (incl Medicare disallowed), Other Long Term Care [totcosts_other_ltc] | No | Numeric |
|  | totcosts_other_nurs_fac | Costs (incl Medicare disallowed), Other Nursing Facility [totcosts_other_nurs_fac] | No | Numeric |
|  | totcosts_other_organ | Costs (incl Medicare disallowed), Other Organ Acquisition (specify) [totcosts_other_organ] | No | Numeric |
|  | totcosts_other_reim | Costs (incl Medicare disallowed), Other Reimbursable (2552-10 only) [totcosts_other_reim] | No | Numeric |
|  | totcosts_other_spec | Costs (incl Medicare disallowed), Other Special Care (specify) [totcosts_other_spec] | No | Numeric |
|  | totcosts_outp_rehab | Costs (incl Medicare disallowed), Outpatient rehabilitation [totcosts_outp_rehab] | No | Numeric |
|  | totcosts_pancreas | Costs (incl Medicare disallowed), Pancreas Acquisition (2552-10 only) [totcosts_pancreas] | No | Numeric |
|  | totcosts_pbp_clin_lab | Costs (incl Medicare disallowed), PBP Clinical Laboratory Services-Prgm. Only [totcosts_pbp_clin_lab] | No | Numeric |
|  | totcosts_phys_therapy | Costs (incl Medicare disallowed), Physical Therapy [totcosts_phys_therapy] | No | Numeric |
|  | totcosts_radioisotope | Costs (incl Medicare disallowed), Radioisotope [totcosts_radioisotope] | No | Numeric |
|  | totcosts_radiology_diag | Costs (incl Medicare disallowed), Radiology-Diagnostic [totcosts_radiology_diag] | No | Numeric |
|  | totcosts_radiology_ther | Costs (incl Medicare disallowed), Radiology-Therapeutic [totcosts_radiology_ther] | No | Numeric |
|  | totcosts_recovery_room | Costs (incl Medicare disallowed), Recovery Room [totcosts_recovery_room] | No | Numeric |
|  | totcosts_resp_therapy | Costs (incl Medicare disallowed), Respiratory Therapy [totcosts_resp_therapy] | No | Numeric |
|  | totcosts_rhc | Costs (incl Medicare disallowed), Rural Health Clinic (RHC) (2552-10 only) [totcosts_rhc] | No | Numeric |
|  | totcosts_snf | Costs (incl Medicare disallowed), Skilled Nursing Facility [totcosts_snf] | No | Numeric |
|  | totcosts_speech_path | Costs (incl Medicare disallowed), Speech Pathology [totcosts_speech_path] | No | Numeric |
|  | totcosts_subprov | Costs (incl Medicare disallowed), Subprovider [totcosts_subprov] | No | Numeric |
|  | totcosts_subtotal | Costs (incl Medicare disallowed), Subtotal [totcosts_subtotal] | No | Numeric |
|  | totcosts_surg_ICU | Costs (incl Medicare disallowed), Surgical Intensive Care Unit [totcosts_surg_ICU] | No | Numeric |
|  | totcosts_total | Total costs, nreimbursable and nonreimbursable cost centers [totcosts_total] | No | Numeric |
| 13. Costs, inpatient, by cost center |  |  |  |  |
|  | inpat_costs_ASC | Inpatient costs, ASC (Non-Distinct Part) [inpat_costs_ASC] | No | Numeric |
|  | inpat_costs_ASC_distinct | Inpatient costs, Ambulatory Surgical Center (Distinct Part) [inpat_costs_ASC_distinct] | No | Numeric |
|  | inpat_costs_CT | Inpatient costs, Computed Tomography (CT) Scan [inpat_costs_CT] | No | Numeric |
|  | inpat_costs_ICU | Inpatient costs, Intensive Care Unit [inpat_costs_ICU] | No | Numeric |
|  | inpat_costs_MRI | Inpatient costs, Magnetic Resonance Imaging (MRI) [inpat_costs_MRI] | No | Numeric |
|  | inpat_costs_adultspeds | Inpatient costs, Adults and Pediatrics (General Routine Care) [inpat_costs_adultspeds] | No | Numeric |
|  | inpat_costs_ambulance | Inpatient costs, Ambulance Services [inpat_costs_ambulance] | No | Numeric |
|  | inpat_costs_anesthes | Inpatient costs, Anesthesiology [inpat_costs_anesthes] | No | Numeric |
|  | inpat_costs_blood_cells | Inpatient costs, Whole Blood & Packed Red Blood Cells [inpat_costs_blood_cells] | No | Numeric |
|  | inpat_costs_blood_storing | Inpatient costs, Blood Storing, Processing, & Trans. [inpat_costs_blood_storing] | No | Numeric |
|  | inpat_costs_burn_ICU | Inpatient costs, Burn Intensive Care Unit [inpat_costs_burn_ICU] | No | Numeric |
|  | inpat_costs_card_cath | Inpatient costs, Cardiac Catheterization [inpat_costs_card_cath] | No | Numeric |
|  | inpat_costs_clinic | Inpatient costs, Clinic [inpat_costs_clinic] | No | Numeric |
|  | inpat_costs_cor_care_unit | Inpatient costs, Coronary Care Unit [inpat_costs_cor_care_unit] | No | Numeric |
|  | inpat_costs_delivery | Inpatient costs, Labor Room and Delivery Room  [inpat_costs_delivery] | No | Numeric |
|  | inpat_costs_devices_chgd | Inpatient costs, Implantable Devices Charged to Patients [inpat_costs_devices_chgd] | No | Numeric |
|  | inpat_costs_dialysis | Inpatient costs, Renal Dialysis [inpat_costs_dialysis] | No | Numeric |
|  | inpat_costs_dme_rented | Inpatient costs, Durable Medical Equipment-Rented [inpat_costs_dme_rented] | No | Numeric |
|  | inpat_costs_dme_sold | Inpatient costs, Durable Medical Equipment-Sold [inpat_costs_dme_sold] | No | Numeric |
|  | inpat_costs_drgs_chgd | Inpatient costs, Drugs Charged to Patients [inpat_costs_drgs_chgd] | No | Numeric |
|  | inpat_costs_electrocard | Inpatient costs, Electrocardiology [inpat_costs_electrocard] | No | Numeric |
|  | inpat_costs_electroenceph | Inpatient costs, Electroencephalography [inpat_costs_electroenceph] | No | Numeric |
|  | inpat_costs_emergency | Inpatient costs, Emergency [inpat_costs_emergency] | No | Numeric |
|  | inpat_costs_fqhc | Inpatient costs, Federally Qualified Health Center (FQHC) [inpat_costs_fqhc] | No | Numeric |
|  | inpat_costs_heart | Inpatient costs, Heart Acquisition [inpat_costs_heart] | No | Numeric |
|  | inpat_costs_home_dialysis | Inpatient costs, Home Program Dialysis [inpat_costs_home_dialysis] | No | Numeric |
|  | inpat_costs_homehealth | Inpatient costs, Home Health Agency [inpat_costs_homehealth] | No | Numeric |
|  | inpat_costs_hospice | Inpatient costs, Hospice [inpat_costs_hospice] | No | Numeric |
|  | inpat_costs_internres | Inpatient costs, Intern-Resident Service (not appvd. tchng. prgm.) [inpat_costs_internres] | No | Numeric |
|  | inpat_costs_intes | Inpatient costs, Intestinal Acquisition [inpat_costs_intes] | No | Numeric |
|  | inpat_costs_islet | Inpatient costs, Islet Acquisition [inpat_costs_islet] | No | Numeric |
|  | inpat_costs_iv_therapy | Inpatient costs, Intravenous Therapy [inpat_costs_iv_therapy] | No | Numeric |
|  | inpat_costs_kidney | Inpatient costs, Kidney Acquisition [inpat_costs_kidney] | No | Numeric |
|  | inpat_costs_lab | Inpatient costs, Laboratory [inpat_costs_lab] | No | Numeric |
|  | inpat_costs_liver | Inpatient costs, Liver Acquisition [inpat_costs_liver] | No | Numeric |
|  | inpat_costs_lung | Inpatient costs, Lung Acquisition [inpat_costs_lung] | No | Numeric |
|  | inpat_costs_medsupps_chgd | Inpatient costs, Medical Supplies Charged to Patients [inpat_costs_medsupps_chgd] | No | Numeric |
|  | inpat_costs_nursery | Inpatient costs, Nursery [inpat_costs_nursery] | No | Numeric |
|  | inpat_costs_obs_beds | Inpatient costs, Observation Beds (see instructions) [inpat_costs_obs_beds] | No | Numeric |
|  | inpat_costs_occup_therapy | Inpatient costs, Occupational Therapy [inpat_costs_occup_therapy] | No | Numeric |
|  | inpat_costs_oper_room | Inpatient costs, Operating Room [inpat_costs_oper_room] | No | Numeric |
|  | inpat_costs_oth_outpat | Inpatient costs, Other Outpatient Service (specify) [inpat_costs_oth_outpat] | No | Numeric |
|  | inpat_costs_other | Inpatient costs, Other Special Purpose (specify) [inpat_costs_other] | No | Numeric |
|  | inpat_costs_other_anc | Inpatient costs, Other Ancillary (specify) [inpat_costs_other_anc] | No | Numeric |
|  | inpat_costs_other_ltc | Inpatient costs, Other Long Term Care [inpat_costs_other_ltc] | No | Numeric |
|  | inpat_costs_other_nurs_fac | Inpatient costs, Nursing Facility [inpat_costs_other_nurs_fac] | No | Numeric |
|  | inpat_costs_other_organ | Inpatient costs, Other Organ Acquisition (specify) [inpat_costs_other_organ] | No | Numeric |
|  | inpat_costs_other_reim | Inpatient costs, Other Reimbursable (specify) [inpat_costs_other_reim] | No | Numeric |
|  | inpat_costs_other_spec | Inpatient costs, Other Special Care (specify) [inpat_costs_other_spec] | No | Numeric |
|  | inpat_costs_outp_rehab | Inpatient costs, Outpatient Rehabilitation Provider (specify) [inpat_costs_outp_rehab] | No | Numeric |
|  | inpat_costs_pancreas | Inpatient costs, Pancreas Acquisition [inpat_costs_pancreas] | No | Numeric |
|  | inpat_costs_pbp_clin_lab | Inpatient costs, PBP Clinical Laboratory Services-Prgm. Only [inpat_costs_pbp_clin_lab] | No | Numeric |
|  | inpat_costs_phys_therapy | Inpatient costs, Physical Therapy [inpat_costs_phys_therapy] | No | Numeric |
|  | inpat_costs_radioisotope | Inpatient costs, Radioisotope [inpat_costs_radioisotope] | No | Numeric |
|  | inpat_costs_radiology_diag | Inpatient costs, Radiology-Diagnostic [inpat_costs_radiology_diag] | No | Numeric |
|  | inpat_costs_radiology_ther | Inpatient costs, Radiology-Therapeutic [inpat_costs_radiology_ther] | No | Numeric |
|  | inpat_costs_recovery_room | Inpatient costs, Recovery Room [inpat_costs_recovery_room] | No | Numeric |
|  | inpat_costs_resp_therapy | Inpatient costs, Respiratory Therapy [inpat_costs_resp_therapy] | No | Numeric |
|  | inpat_costs_rhc | Inpatient costs, Rural Health Clinic (RHC) [inpat_costs_rhc] | No | Numeric |
|  | inpat_costs_snf | Inpatient costs, Skilled Nursing Facility [inpat_costs_snf] | No | Numeric |
|  | inpat_costs_speech_path | Inpatient costs, Speech Pathology [inpat_costs_speech_path] | No | Numeric |
|  | inpat_costs_subprov | Inpatient costs, Subprovider (Specify) [inpat_costs_subprov] | No | Numeric |
|  | inpat_costs_surg_ICU | Inpatient costs, Surgical Intensive Care Unit [inpat_costs_surg_ICU] | No | Numeric |
|  | inpat_totcosts_ASC | Inpatient costs (incl Medicare disallowed), ASC (Non-Distinct Part) [inpat_totcosts_ASC] | No | Numeric |
|  | inpat_totcosts_ASC_distinct | Inpatient costs (incl Medicare disallowed), Ambulatory Surgical Center (Distinct Part) [inpat_totcosts_ASC_distinct] | No | Numeric |
|  | inpat_totcosts_CT | Inpatient costs (incl Medicare disallowed), Computed Tomography (CT) Scan [inpat_totcosts_CT] | No | Numeric |
|  | inpat_totcosts_ICU | Inpatient costs (incl Medicare disallowed), Intensive Care Unit [inpat_totcosts_ICU] | No | Numeric |
|  | inpat_totcosts_MRI | Inpatient costs (incl Medicare disallowed), Magnetic Resonance Imaging (MRI) [inpat_totcosts_MRI] | No | Numeric |
|  | inpat_totcosts_adultspeds | Inpatient costs (incl Medicare disallowed), Adults and Pediatrics (General Routine Care) [inpat_totcosts_adultspeds] | No | Numeric |
|  | inpat_totcosts_ambulance | Inpatient costs (incl Medicare disallowed), Ambulance Services [inpat_totcosts_ambulance] | No | Numeric |
|  | inpat_totcosts_anesthes | Inpatient costs (incl Medicare disallowed), Anesthesiology [inpat_totcosts_anesthes] | No | Numeric |
|  | inpat_totcosts_blood_cells | Inpatient costs (incl Medicare disallowed), Whole Blood & Packed Red Blood Cells [inpat_totcosts_blood_cells] | No | Numeric |
|  | inpat_totcosts_blood_storing | Inpatient costs (incl Medicare disallowed), Blood Storing, Processing, & Trans. [inpat_totcosts_blood_storing] | No | Numeric |
|  | inpat_totcosts_burn_ICU | Inpatient costs (incl Medicare disallowed), Burn Intensive Care Unit [inpat_totcosts_burn_ICU] | No | Numeric |
|  | inpat_totcosts_card_cath | Inpatient costs (incl Medicare disallowed), Cardiac Catheterization [inpat_totcosts_card_cath] | No | Numeric |
|  | inpat_totcosts_clinic | Inpatient costs (incl Medicare disallowed), Clinic [inpat_totcosts_clinic] | No | Numeric |
|  | inpat_totcosts_cor_care_unit | Inpatient costs (incl Medicare disallowed), Coronary Care Unit [inpat_totcosts_cor_care_unit] | No | Numeric |
|  | inpat_totcosts_delivery | Inpatient costs (incl Medicare disallowed), Labor Room and Delivery Room  [inpat_totcosts_delivery] | No | Numeric |
|  | inpat_totcosts_devices_chgd | Inpatient costs (incl Medicare disallowed), Implantable Devices Charged to Patients [inpat_totcosts_devices_chgd] | No | Numeric |
|  | inpat_totcosts_dialysis | Inpatient costs (incl Medicare disallowed), Renal Dialysis [inpat_totcosts_dialysis] | No | Numeric |
|  | inpat_totcosts_dme_rented | Inpatient costs (incl Medicare disallowed), Durable Medical Equipment-Rented [inpat_totcosts_dme_rented] | No | Numeric |
|  | inpat_totcosts_dme_sold | Inpatient costs (incl Medicare disallowed), Durable Medical Equipment-Sold [inpat_totcosts_dme_sold] | No | Numeric |
|  | inpat_totcosts_drgs_chgd | Inpatient costs (incl Medicare disallowed), Drugs Charged to Patients [inpat_totcosts_drgs_chgd] | No | Numeric |
|  | inpat_totcosts_electrocard | Inpatient costs (incl Medicare disallowed), Electrocardiology [inpat_totcosts_electrocard] | No | Numeric |
|  | inpat_totcosts_electroenceph | Inpatient costs (incl Medicare disallowed), Electroencephalography [inpat_totcosts_electroenceph] | No | Numeric |
|  | inpat_totcosts_emergency | Inpatient costs (incl Medicare disallowed), Emergency [inpat_totcosts_emergency] | No | Numeric |
|  | inpat_totcosts_fqhc | Inpatient costs (incl Medicare disallowed), Federally Qualified Health Center (FQHC) [inpat_totcosts_fqhc] | No | Numeric |
|  | inpat_totcosts_heart | Inpatient costs (incl Medicare disallowed), Heart Acquisition [inpat_totcosts_heart] | No | Numeric |
|  | inpat_totcosts_home_dialysis | Inpatient costs (incl Medicare disallowed), Home Program Dialysis [inpat_totcosts_home_dialysis] | No | Numeric |
|  | inpat_totcosts_homehealth | Inpatient costs (incl Medicare disallowed), Home Health Agency [inpat_totcosts_homehealth] | No | Numeric |
|  | inpat_totcosts_hospice | Inpatient costs (incl Medicare disallowed), Hospice [inpat_totcosts_hospice] | No | Numeric |
|  | inpat_totcosts_internres | Inpatient costs (incl Medicare disallowed), Intern-Resident Service (not appvd. tchng. prgm.) [inpat_totcosts_internres] | No | Numeric |
|  | inpat_totcosts_intes | Inpatient costs (incl Medicare disallowed), Intestinal Acquisition [inpat_totcosts_intes] | No | Numeric |
|  | inpat_totcosts_islet | Inpatient costs (incl Medicare disallowed), Islet Acquisition [inpat_totcosts_islet] | No | Numeric |
|  | inpat_totcosts_iv_therapy | Inpatient costs (incl Medicare disallowed), Intravenous Therapy [inpat_totcosts_iv_therapy] | No | Numeric |
|  | inpat_totcosts_kidney | Inpatient costs (incl Medicare disallowed), Kidney Acquisition [inpat_totcosts_kidney] | No | Numeric |
|  | inpat_totcosts_lab | Inpatient costs (incl Medicare disallowed), Laboratory [inpat_totcosts_lab] | No | Numeric |
|  | inpat_totcosts_liver | Inpatient costs (incl Medicare disallowed), Liver Acquisition [inpat_totcosts_liver] | No | Numeric |
|  | inpat_totcosts_lung | Inpatient costs (incl Medicare disallowed), Lung Acquisition [inpat_totcosts_lung] | No | Numeric |
|  | inpat_totcosts_medsupps_chgd | Inpatient costs (incl Medicare disallowed), Medical Supplies Charged to Patients [inpat_totcosts_medsupps_chgd] | No | Numeric |
|  | inpat_totcosts_nursery | Inpatient costs (incl Medicare disallowed), Nursery [inpat_totcosts_nursery] | No | Numeric |
|  | inpat_totcosts_obs_beds | Inpatient costs (incl Medicare disallowed), Observation Beds (see instructions) [inpat_totcosts_obs_beds] | No | Numeric |
|  | inpat_totcosts_occup_therapy | Inpatient costs (incl Medicare disallowed), Occupational Therapy [inpat_totcosts_occup_therapy] | No | Numeric |
|  | inpat_totcosts_oper_room | Inpatient costs (incl Medicare disallowed), Operating Room [inpat_totcosts_oper_room] | No | Numeric |
|  | inpat_totcosts_oth_outpat | Inpatient costs (incl Medicare disallowed), Other Outpatient Service (specify) [inpat_totcosts_oth_outpat] | No | Numeric |
|  | inpat_totcosts_other | Inpatient costs (incl Medicare disallowed), Other Special Purpose (specify) [inpat_totcosts_other] | No | Numeric |
|  | inpat_totcosts_other_anc | Inpatient costs (incl Medicare disallowed), Other Ancillary (specify) [inpat_totcosts_other_anc] | No | Numeric |
|  | inpat_totcosts_other_ltc | Inpatient costs (incl Medicare disallowed), Other Long Term Care [inpat_totcosts_other_ltc] | No | Numeric |
|  | inpat_totcosts_other_nurs_fac | Inpatient costs (incl Medicare disallowed), Nursing Facility [inpat_totcosts_other_nurs_fac] | No | Numeric |
|  | inpat_totcosts_other_organ | Inpatient costs (incl Medicare disallowed), Other Organ Acquisition (specify) [inpat_totcosts_other_organ] | No | Numeric |
|  | inpat_totcosts_other_reim | Inpatient costs (incl Medicare disallowed), Other Reimbursable (specify) [inpat_totcosts_other_reim] | No | Numeric |
|  | inpat_totcosts_other_spec | Inpatient costs (incl Medicare disallowed), Other Special Care (specify) [inpat_totcosts_other_spec] | No | Numeric |
|  | inpat_totcosts_outp_rehab | Inpatient costs (incl Medicare disallowed), Outpatient Rehabilitation Provider (specify) [inpat_totcosts_outp_rehab] | No | Numeric |
|  | inpat_totcosts_pancreas | Inpatient costs (incl Medicare disallowed), Pancreas Acquisition [inpat_totcosts_pancreas] | No | Numeric |
|  | inpat_totcosts_pbp_clin_lab | Inpatient costs (incl Medicare disallowed), PBP Clinical Laboratory Services-Prgm. Only [inpat_totcosts_pbp_clin_lab] | No | Numeric |
|  | inpat_totcosts_phys_therapy | Inpatient costs (incl Medicare disallowed), Physical Therapy [inpat_totcosts_phys_therapy] | No | Numeric |
|  | inpat_totcosts_radioisotope | Inpatient costs (incl Medicare disallowed), Radioisotope [inpat_totcosts_radioisotope] | No | Numeric |
|  | inpat_totcosts_radiology_diag | Inpatient costs (incl Medicare disallowed), Radiology-Diagnostic [inpat_totcosts_radiology_diag] | No | Numeric |
|  | inpat_totcosts_radiology_ther | Inpatient costs (incl Medicare disallowed), Radiology-Therapeutic [inpat_totcosts_radiology_ther] | No | Numeric |
|  | inpat_totcosts_recovery_room | Inpatient costs (incl Medicare disallowed), Recovery Room [inpat_totcosts_recovery_room] | No | Numeric |
|  | inpat_totcosts_resp_therapy | Inpatient costs (incl Medicare disallowed), Respiratory Therapy [inpat_totcosts_resp_therapy] | No | Numeric |
|  | inpat_totcosts_rhc | Inpatient costs (incl Medicare disallowed), Rural Health Clinic (RHC) [inpat_totcosts_rhc] | No | Numeric |
|  | inpat_totcosts_snf | Inpatient costs (incl Medicare disallowed), Skilled Nursing Facility [inpat_totcosts_snf] | No | Numeric |
|  | inpat_totcosts_speech_path | Inpatient costs (incl Medicare disallowed), Speech Pathology [inpat_totcosts_speech_path] | No | Numeric |
|  | inpat_totcosts_subprov | Inpatient costs (incl Medicare disallowed), Subprovider (Specify) [inpat_totcosts_subprov] | No | Numeric |
|  | inpat_totcosts_surg_ICU | Inpatient costs (incl Medicare disallowed), Surgical Intensive Care Unit [inpat_totcosts_surg_ICU] | No | Numeric |
| 14. Costs, outpatient, by cost center |  |  |  |  |
|  | outpat_costs_ASC | Outpatient costs, ASC (Non-Distinct Part) [outpat_costs_ASC] | No | Numeric |
|  | outpat_costs_ASC_distinct | Outpatient costs, Ambulatory Surgical Center (Distinct Part) [outpat_costs_ASC_distinct] | No | Numeric |
|  | outpat_costs_CT | Outpatient costs, Computed Tomography (CT) Scan [outpat_costs_CT] | No | Numeric |
|  | outpat_costs_MRI | Outpatient costs, Magnetic Resonance Imaging (MRI) [outpat_costs_MRI] | No | Numeric |
|  | outpat_costs_ambulance | Outpatient costs, Ambulance Services [outpat_costs_ambulance] | No | Numeric |
|  | outpat_costs_anesthes | Outpatient costs, Anesthesiology [outpat_costs_anesthes] | No | Numeric |
|  | outpat_costs_blood_cells | Outpatient costs, Whole Blood & Packed Red Blood Cells [outpat_costs_blood_cells] | No | Numeric |
|  | outpat_costs_blood_storing | Outpatient costs, Blood Storing, Processing, & Trans. [outpat_costs_blood_storing] | No | Numeric |
|  | outpat_costs_card_cath | Outpatient costs, Cardiac Catheterization [outpat_costs_card_cath] | No | Numeric |
|  | outpat_costs_clinic | Outpatient costs, Clinic [outpat_costs_clinic] | No | Numeric |
|  | outpat_costs_delivery | Outpatient costs, Labor Room and Delivery Room  [outpat_costs_delivery] | No | Numeric |
|  | outpat_costs_devices_chgd | Outpatient costs, Implantable Devices Charged to Patients [outpat_costs_devices_chgd] | No | Numeric |
|  | outpat_costs_dialysis | Outpatient costs, Renal Dialysis [outpat_costs_dialysis] | No | Numeric |
|  | outpat_costs_dme_rented | Outpatient costs, Durable Medical Equipment-Rented [outpat_costs_dme_rented] | No | Numeric |
|  | outpat_costs_dme_sold | Outpatient costs, Durable Medical Equipment-Sold [outpat_costs_dme_sold] | No | Numeric |
|  | outpat_costs_drgs_chgd | Outpatient costs, Drugs Charged to Patients [outpat_costs_drgs_chgd] | No | Numeric |
|  | outpat_costs_electrocard | Outpatient costs, Electrocardiology [outpat_costs_electrocard] | No | Numeric |
|  | outpat_costs_electroenceph | Outpatient costs, Electroencephalography [outpat_costs_electroenceph] | No | Numeric |
|  | outpat_costs_emergency | Outpatient costs, Emergency [outpat_costs_emergency] | No | Numeric |
|  | outpat_costs_fqhc | Outpatient costs, Federally Qualified Health Center (FQHC) [outpat_costs_fqhc] | No | Numeric |
|  | outpat_costs_heart | Outpatient costs, Heart Acquisition [outpat_costs_heart] | No | Numeric |
|  | outpat_costs_home_dialysis | Outpatient costs, Home Program Dialysis [outpat_costs_home_dialysis] | No | Numeric |
|  | outpat_costs_homehealth | Outpatient costs, Home Health Agency [outpat_costs_homehealth] | No | Numeric |
|  | outpat_costs_hospice | Outpatient costs, Hospice [outpat_costs_hospice] | No | Numeric |
|  | outpat_costs_internres | Outpatient costs, Intern-Resident Service (not appvd. tchng. prgm.) [outpat_costs_internres] | No | Numeric |
|  | outpat_costs_intes | Outpatient costs, Intestinal Acquisition [outpat_costs_intes] | No | Numeric |
|  | outpat_costs_islet | Outpatient costs, Islet Acquisition [outpat_costs_islet] | No | Numeric |
|  | outpat_costs_iv_therapy | Outpatient costs, Intravenous Therapy [outpat_costs_iv_therapy] | No | Numeric |
|  | outpat_costs_kidney | Outpatient costs, Kidney Acquisition [outpat_costs_kidney] | No | Numeric |
|  | outpat_costs_lab | Outpatient costs, Laboratory [outpat_costs_lab] | No | Numeric |
|  | outpat_costs_liver | Outpatient costs, Liver Acquisition [outpat_costs_liver] | No | Numeric |
|  | outpat_costs_lung | Outpatient costs, Lung Acquisition [outpat_costs_lung] | No | Numeric |
|  | outpat_costs_medsupps_chgd | Outpatient costs, Medical Supplies Charged to Patients [outpat_costs_medsupps_chgd] | No | Numeric |
|  | outpat_costs_obs_beds | Outpatient costs, Observation Beds (see instructions) [outpat_costs_obs_beds] | No | Numeric |
|  | outpat_costs_occup_therapy | Outpatient costs, Occupational Therapy [outpat_costs_occup_therapy] | No | Numeric |
|  | outpat_costs_oper_room | Outpatient costs, Operating Room [outpat_costs_oper_room] | No | Numeric |
|  | outpat_costs_oth_outpat | Outpatient costs, Other Outpatient Service (specify) [outpat_costs_oth_outpat] | No | Numeric |
|  | outpat_costs_other | Outpatient costs, Other Special Purpose (specify) [outpat_costs_other] | No | Numeric |
|  | outpat_costs_other_anc | Outpatient costs, Other Ancillary (specify) [outpat_costs_other_anc] | No | Numeric |
|  | outpat_costs_other_organ | Outpatient costs, Other Organ Acquisition (specify) [outpat_costs_other_organ] | No | Numeric |
|  | outpat_costs_other_reim | Outpatient costs, Other Reimbursable (specify) [outpat_costs_other_reim] | No | Numeric |
|  | outpat_costs_outp_rehab | Outpatient costs, Outpatient Rehabilitation Provider (specify) [outpat_costs_outp_rehab] | No | Numeric |
|  | outpat_costs_pancreas | Outpatient costs, Pancreas Acquisition [outpat_costs_pancreas] | No | Numeric |
|  | outpat_costs_pbp_clin_lab | Outpatient costs, PBP Clinical Laboratory Services-Prgm. Only [outpat_costs_pbp_clin_lab] | No | Numeric |
|  | outpat_costs_phys_therapy | Outpatient costs, Physical Therapy [outpat_costs_phys_therapy] | No | Numeric |
|  | outpat_costs_radioisotope | Outpatient costs, Radioisotope [outpat_costs_radioisotope] | No | Numeric |
|  | outpat_costs_radiology_diag | Outpatient costs, Radiology-Diagnostic [outpat_costs_radiology_diag] | No | Numeric |
|  | outpat_costs_radiology_ther | Outpatient costs, Radiology-Therapeutic [outpat_costs_radiology_ther] | No | Numeric |
|  | outpat_costs_recovery_room | Outpatient costs, Recovery Room [outpat_costs_recovery_room] | No | Numeric |
|  | outpat_costs_resp_therapy | Outpatient costs, Respiratory Therapy [outpat_costs_resp_therapy] | No | Numeric |
|  | outpat_costs_rhc | Outpatient costs, Rural Health Clinic (RHC) [outpat_costs_rhc] | No | Numeric |
|  | outpat_costs_speech_path | Outpatient costs, Speech Pathology [outpat_costs_speech_path] | No | Numeric |
|  | outpat_totcosts_ASC | Outpatient costs (incl Medicare disallowed), ASC (Non-Distinct Part) [outpat_totcosts_ASC] | No | Numeric |
|  | outpat_totcosts_ASC_distinct | Outpatient costs (incl Medicare disallowed), Ambulatory Surgical Center (Distinct Part) [outpat_totcosts_ASC_distinct] | No | Numeric |
|  | outpat_totcosts_CT | Outpatient costs (incl Medicare disallowed), Computed Tomography (CT) Scan [outpat_totcosts_CT] | No | Numeric |
|  | outpat_totcosts_MRI | Outpatient costs (incl Medicare disallowed), Magnetic Resonance Imaging (MRI) [outpat_totcosts_MRI] | No | Numeric |
|  | outpat_totcosts_ambulance | Outpatient costs (incl Medicare disallowed), Ambulance Services [outpat_totcosts_ambulance] | No | Numeric |
|  | outpat_totcosts_anesthes | Outpatient costs (incl Medicare disallowed), Anesthesiology [outpat_totcosts_anesthes] | No | Numeric |
|  | outpat_totcosts_blood_cells | Outpatient costs (incl Medicare disallowed), Whole Blood & Packed Red Blood Cells [outpat_totcosts_blood_cells] | No | Numeric |
|  | outpat_totcosts_blood_storing | Outpatient costs (incl Medicare disallowed), Blood Storing, Processing, & Trans. [outpat_totcosts_blood_storing] | No | Numeric |
|  | outpat_totcosts_card_cath | Outpatient costs (incl Medicare disallowed), Cardiac Catheterization [outpat_totcosts_card_cath] | No | Numeric |
|  | outpat_totcosts_clinic | Outpatient costs (incl Medicare disallowed), Clinic [outpat_totcosts_clinic] | No | Numeric |
|  | outpat_totcosts_delivery | Outpatient costs (incl Medicare disallowed), Labor Room and Delivery Room  [outpat_totcosts_delivery] | No | Numeric |
|  | outpat_totcosts_devices_chgd | Outpatient costs (incl Medicare disallowed), Implantable Devices Charged to Patients [outpat_totcosts_devices_chgd] | No | Numeric |
|  | outpat_totcosts_dialysis | Outpatient costs (incl Medicare disallowed), Renal Dialysis [outpat_totcosts_dialysis] | No | Numeric |
|  | outpat_totcosts_dme_rented | Outpatient costs (incl Medicare disallowed), Durable Medical Equipment-Rented [outpat_totcosts_dme_rented] | No | Numeric |
|  | outpat_totcosts_dme_sold | Outpatient costs (incl Medicare disallowed), Durable Medical Equipment-Sold [outpat_totcosts_dme_sold] | No | Numeric |
|  | outpat_totcosts_drgs_chgd | Outpatient costs (incl Medicare disallowed), Drugs Charged to Patients [outpat_totcosts_drgs_chgd] | No | Numeric |
|  | outpat_totcosts_electrocard | Outpatient costs (incl Medicare disallowed), Electrocardiology [outpat_totcosts_electrocard] | No | Numeric |
|  | outpat_totcosts_electroenceph | Outpatient costs (incl Medicare disallowed), Electroencephalography [outpat_totcosts_electroenceph] | No | Numeric |
|  | outpat_totcosts_emergency | Outpatient costs (incl Medicare disallowed), Emergency [outpat_totcosts_emergency] | No | Numeric |
|  | outpat_totcosts_fqhc | Outpatient costs (incl Medicare disallowed), Federally Qualified Health Center (FQHC) [outpat_totcosts_fqhc] | No | Numeric |
|  | outpat_totcosts_heart | Outpatient costs (incl Medicare disallowed), Heart Acquisition [outpat_totcosts_heart] | No | Numeric |
|  | outpat_totcosts_home_dialysis | Outpatient costs (incl Medicare disallowed), Home Program Dialysis [outpat_totcosts_home_dialysis] | No | Numeric |
|  | outpat_totcosts_homehealth | Outpatient costs (incl Medicare disallowed), Home Health Agency [outpat_totcosts_homehealth] | No | Numeric |
|  | outpat_totcosts_hospice | Outpatient costs (incl Medicare disallowed), Hospice [outpat_totcosts_hospice] | No | Numeric |
|  | outpat_totcosts_internres | Outpatient costs (incl Medicare disallowed), Intern-Resident Service (not appvd. tchng. prgm.) [outpat_totcosts_internres] | No | Numeric |
|  | outpat_totcosts_intes | Outpatient costs (incl Medicare disallowed), Intestinal Acquisition [outpat_totcosts_intes] | No | Numeric |
|  | outpat_totcosts_islet | Outpatient costs (incl Medicare disallowed), Islet Acquisition [outpat_totcosts_islet] | No | Numeric |
|  | outpat_totcosts_iv_therapy | Outpatient costs (incl Medicare disallowed), Intravenous Therapy [outpat_totcosts_iv_therapy] | No | Numeric |
|  | outpat_totcosts_kidney | Outpatient costs (incl Medicare disallowed), Kidney Acquisition [outpat_totcosts_kidney] | No | Numeric |
|  | outpat_totcosts_lab | Outpatient costs (incl Medicare disallowed), Laboratory [outpat_totcosts_lab] | No | Numeric |
|  | outpat_totcosts_liver | Outpatient costs (incl Medicare disallowed), Liver Acquisition [outpat_totcosts_liver] | No | Numeric |
|  | outpat_totcosts_lung | Outpatient costs (incl Medicare disallowed), Lung Acquisition [outpat_totcosts_lung] | No | Numeric |
|  | outpat_totcosts_medsupps_chgd | Outpatient costs (incl Medicare disallowed), Medical Supplies Charged to Patients [outpat_totcosts_medsupps_chgd] | No | Numeric |
|  | outpat_totcosts_obs_beds | Outpatient costs (incl Medicare disallowed), Observation Beds (see instructions) [outpat_totcosts_obs_beds] | No | Numeric |
|  | outpat_totcosts_occup_therapy | Outpatient costs (incl Medicare disallowed), Occupational Therapy [outpat_totcosts_occup_therapy] | No | Numeric |
|  | outpat_totcosts_oper_room | Outpatient costs (incl Medicare disallowed), Operating Room [outpat_totcosts_oper_room] | No | Numeric |
|  | outpat_totcosts_oth_outpat | Outpatient costs (incl Medicare disallowed), Other Outpatient Service (specify) [outpat_totcosts_oth_outpat] | No | Numeric |
|  | outpat_totcosts_other | Outpatient costs (incl Medicare disallowed), Other Special Purpose (specify) [outpat_totcosts_other] | No | Numeric |
|  | outpat_totcosts_other_anc | Outpatient costs (incl Medicare disallowed), Other Ancillary (specify) [outpat_totcosts_other_anc] | No | Numeric |
|  | outpat_totcosts_other_organ | Outpatient costs (incl Medicare disallowed), Other Organ Acquisition (specify) [outpat_totcosts_other_organ] | No | Numeric |
|  | outpat_totcosts_other_reim | Outpatient costs (incl Medicare disallowed), Other Reimbursable (specify) [outpat_totcosts_other_reim] | No | Numeric |
|  | outpat_totcosts_outp_rehab | Outpatient costs (incl Medicare disallowed), Outpatient Rehabilitation Provider (specify) [outpat_totcosts_outp_rehab] | No | Numeric |
|  | outpat_totcosts_pancreas | Outpatient costs (incl Medicare disallowed), Pancreas Acquisition [outpat_totcosts_pancreas] | No | Numeric |
|  | outpat_totcosts_pbp_clin_lab | Outpatient costs (incl Medicare disallowed), PBP Clinical Laboratory Services-Prgm. Only [outpat_totcosts_pbp_clin_lab] | No | Numeric |
|  | outpat_totcosts_phys_therapy | Outpatient costs (incl Medicare disallowed), Physical Therapy [outpat_totcosts_phys_therapy] | No | Numeric |
|  | outpat_totcosts_radioisotope | Outpatient costs (incl Medicare disallowed), Radioisotope [outpat_totcosts_radioisotope] | No | Numeric |
|  | outpat_totcosts_radiology_diag | Outpatient costs (incl Medicare disallowed), Radiology-Diagnostic [outpat_totcosts_radiology_diag] | No | Numeric |
|  | outpat_totcosts_radiology_ther | Outpatient costs (incl Medicare disallowed), Radiology-Therapeutic [outpat_totcosts_radiology_ther] | No | Numeric |
|  | outpat_totcosts_recovery_room | Outpatient costs (incl Medicare disallowed), Recovery Room [outpat_totcosts_recovery_room] | No | Numeric |
|  | outpat_totcosts_resp_therapy | Outpatient costs (incl Medicare disallowed), Respiratory Therapy [outpat_totcosts_resp_therapy] | No | Numeric |
|  | outpat_totcosts_rhc | Outpatient costs (incl Medicare disallowed), Rural Health Clinic (RHC) [outpat_totcosts_rhc] | No | Numeric |
|  | outpat_totcosts_speech_path | Outpatient costs (incl Medicare disallowed), Speech Pathology [outpat_totcosts_speech_path] | No | Numeric |
| 15. Charges, inpatient, by cost center |  |  |  |  |
|  | inpat_charges_subtotal | Inpatient charges, Subtotal (all inpatient, ancillary, and outpatient centers) [inpat_charges_subtotal] | Yes | Numeric |
|  | inpat_charges_ASC | Inpatient charges, ASC (Non-Distinct Part) [inpat_charges_ASC] | No | Numeric |
|  | inpat_charges_ASC_distinct | Inpatient charges, Ambulatory Surgical Center (Distinct Part) (2552-10 only) [inpat_charges_ASC_distinct] | No | Numeric |
|  | inpat_charges_CT | Inpatient charges, Computed Tomography (CT) Scan (2552-10 only) [inpat_charges_CT] | No | Numeric |
|  | inpat_charges_ICU | Inpatient charges, Intensive Care Unit [inpat_charges_ICU] | No | Numeric |
|  | inpat_charges_MRI | Inpatient charges, Magnetic Resonance Imaging (MRI) (2552-10 only) [inpat_charges_MRI] | No | Numeric |
|  | inpat_charges_adultspeds | Inpatient charges, Adults and Pediatrics (General Routine Care) [inpat_charges_adultspeds] | No | Numeric |
|  | inpat_charges_ambulance | Inpatient charges, Ambulance Services [inpat_charges_ambulance] | No | Numeric |
|  | inpat_charges_anesthes | Inpatient charges, Anesthesiology [inpat_charges_anesthes] | No | Numeric |
|  | inpat_charges_blood_cells | Inpatient charges, Whole Blood & Packed Red Blood Cells [inpat_charges_blood_cells] | No | Numeric |
|  | inpat_charges_blood_storing | Inpatient charges, Blood Storing, Processing, & Trans. [inpat_charges_blood_storing] | No | Numeric |
|  | inpat_charges_burn_ICU | Inpatient charges, Burn Intensive Care Unit [inpat_charges_burn_ICU] | No | Numeric |
|  | inpat_charges_card_cath | Inpatient charges, Cardiac Catheterization (2552-10 only) [inpat_charges_card_cath] | No | Numeric |
|  | inpat_charges_clinic | Inpatient charges, Clinic [inpat_charges_clinic] | No | Numeric |
|  | inpat_charges_cor_care_unit | Inpatient charges, Coronary Care Unit [inpat_charges_cor_care_unit] | No | Numeric |
|  | inpat_charges_delivery | Inpatient charges, Delivery Room and Labor Room [inpat_charges_delivery] | No | Numeric |
|  | inpat_charges_devices_chgd | Inpatient charges, Implantable Devices Charged to Patients (2552-10 only) [inpat_charges_devices_chgd] | No | Numeric |
|  | inpat_charges_dialysis | Inpatient charges, Renal Dialysis [inpat_charges_dialysis] | No | Numeric |
|  | inpat_charges_dme_rented | Inpatient charges, Durable Medical Equipment-Rented [inpat_charges_dme_rented] | No | Numeric |
|  | inpat_charges_dme_sold | Inpatient charges, Durable Medical Equipment-Sold [inpat_charges_dme_sold] | No | Numeric |
|  | inpat_charges_drgs_chgd | Inpatient charges, Drugs Charged to Patients [inpat_charges_drgs_chgd] | No | Numeric |
|  | inpat_charges_electrocard | Inpatient charges, Electrocardiology [inpat_charges_electrocard] | No | Numeric |
|  | inpat_charges_electroenceph | Inpatient charges, Electroencephalography [inpat_charges_electroenceph] | No | Numeric |
|  | inpat_charges_emergency | Inpatient charges, Emergency [inpat_charges_emergency] | No | Numeric |
|  | inpat_charges_fqhc | Inpatient charges, Federally Qualified Health Center (FQHC) (2552-10 only) [inpat_charges_fqhc] | No | Numeric |
|  | inpat_charges_heart | Inpatient charges, Heart Acquisition (2552-10 only) [inpat_charges_heart] | No | Numeric |
|  | inpat_charges_home_dialysis | Inpatient charges, Home Program Dialysis [inpat_charges_home_dialysis] | No | Numeric |
|  | inpat_charges_homehealth | Inpatient charges, Home Health Agency (2552-10 only) [inpat_charges_homehealth] | No | Numeric |
|  | inpat_charges_hospice | Inpatient charges, Hospice (2552-10 only) [inpat_charges_hospice] | No | Numeric |
|  | inpat_charges_internres | Inpatient charges, Intern-Resident Service (not appvd. tchng. prgm.) (2552-10 only) [inpat_charges_internres] | No | Numeric |
|  | inpat_charges_intes | Inpatient charges, Intestinal Acquisition (2552-10 only) [inpat_charges_intes] | No | Numeric |
|  | inpat_charges_islet | Inpatient charges, Islet Acquisition (2552-10 only) [inpat_charges_islet] | No | Numeric |
|  | inpat_charges_iv_therapy | Inpatient charges, Intravenous Therapy [inpat_charges_iv_therapy] | No | Numeric |
|  | inpat_charges_kidney | Inpatient charges, Kidney Acquisition (2552-10 only) [inpat_charges_kidney] | No | Numeric |
|  | inpat_charges_lab | Inpatient charges, Laboratory [inpat_charges_lab] | No | Numeric |
|  | inpat_charges_liver | Inpatient charges, Liver Acquisition (2552-10 only) [inpat_charges_liver] | No | Numeric |
|  | inpat_charges_lung | Inpatient charges, Lung Acquisition (2552-10 only) [inpat_charges_lung] | No | Numeric |
|  | inpat_charges_medsupps_chgd | Inpatient charges, Medical Supplies Charged to Patients [inpat_charges_medsupps_chgd] | No | Numeric |
|  | inpat_charges_nursery | Inpatient charges, Nursery [inpat_charges_nursery] | No | Numeric |
|  | inpat_charges_obs_beds | Inpatient charges, Observation Beds (see instructions) [inpat_charges_obs_beds] | No | Numeric |
|  | inpat_charges_occup_therapy | Inpatient charges, Occupational Therapy [inpat_charges_occup_therapy] | No | Numeric |
|  | inpat_charges_oper_room | Inpatient charges, Operating Room [inpat_charges_oper_room] | No | Numeric |
|  | inpat_charges_oth_outpat | Inpatient charges, Other Outpatient Service (specify) [inpat_charges_oth_outpat] | No | Numeric |
|  | inpat_charges_other | Inpatient charges, Other Special Purpose (specify) (2552-10 only) [inpat_charges_other] | No | Numeric |
|  | inpat_charges_other_anc | Inpatient charges, Other Ancillary (specify) [inpat_charges_other_anc] | No | Numeric |
|  | inpat_charges_other_ltc | Inpatient charges, Other Long Term Care [inpat_charges_other_ltc] | No | Numeric |
|  | inpat_charges_other_nurs_fac | Inpatient charges, Other Nursing Facility [inpat_charges_other_nurs_fac] | No | Numeric |
|  | inpat_charges_other_organ | Inpatient charges, Other Organ Acquisition (specify) (2552-10 only) [inpat_charges_other_organ] | No | Numeric |
|  | inpat_charges_other_reim | Inpatient charges, Other Reimbursable (2552-10 only) [inpat_charges_other_reim] | No | Numeric |
|  | inpat_charges_other_spec | Inpatient charges, Other Special Care (specify) [inpat_charges_other_spec] | No | Numeric |
|  | inpat_charges_outp_rehab | Inpatient charges, Outpatient Rehabilitation Provider (2552-10 only) [inpat_charges_outp_rehab] | No | Numeric |
|  | inpat_charges_pancreas | Inpatient charges, Pancreas Acquisition (2552-10 only) [inpat_charges_pancreas] | No | Numeric |
|  | inpat_charges_pbp_clin_lab | Inpatient charges, PBP Clinical Laboratory Services-Prgm. Only [inpat_charges_pbp_clin_lab] | No | Numeric |
|  | inpat_charges_phys_therapy | Inpatient charges, Physical Therapy [inpat_charges_phys_therapy] | No | Numeric |
|  | inpat_charges_radioisotope | Inpatient charges, Radioisotope [inpat_charges_radioisotope] | No | Numeric |
|  | inpat_charges_radiology_diag | Inpatient charges, Radiology-Diagnostic [inpat_charges_radiology_diag] | No | Numeric |
|  | inpat_charges_radiology_ther | Inpatient charges, Radiology-Therapeutic [inpat_charges_radiology_ther] | No | Numeric |
|  | inpat_charges_recovery_room | Inpatient charges, Recovery Room [inpat_charges_recovery_room] | No | Numeric |
|  | inpat_charges_resp_therapy | Inpatient charges, Respiratory Therapy [inpat_charges_resp_therapy] | No | Numeric |
|  | inpat_charges_rhc | Inpatient charges, Rural Health Clinic (RHC) (2552-10 only) [inpat_charges_rhc] | No | Numeric |
|  | inpat_charges_snf | Inpatient charges, Skilled Nursing Facility [inpat_charges_snf] | No | Numeric |
|  | inpat_charges_speech_path | Inpatient charges, Speech Pathology [inpat_charges_speech_path] | No | Numeric |
|  | inpat_charges_subprov | Inpatient charges, Subprovider [inpat_charges_subprov] | No | Numeric |
|  | inpat_charges_surg_ICU | Inpatient charges, Surgical Intensive Care Unit [inpat_charges_surg_ICU] | No | Numeric |
|  | inpat_charges_total | Inpatient charges, Total (2552-10 only) [inpat_charges_total] | No | Numeric |
| 16. Charges, outpatient, by cost center |  |  |  |  |
|  | outpat_charges_subtotal | Outpatient charges, Subtotal (all Outpatient, ancillary, and outpatient centers) [outpat_charges_subtotal] | Yes | Numeric |
|  | outpat_charges_ASC | Outpatient charges, ASC (Non-Distinct Part) [outpat_charges_ASC] | No | Numeric |
|  | outpat_charges_ASC_distinct | Outpatient charges, Ambulatory Surgical Center (Distinct Part) (2552-10 only) [outpat_charges_ASC_distinct] | No | Numeric |
|  | outpat_charges_CT | Outpatient charges, Computed Tomography (CT) Scan (2552-10 only) [outpat_charges_CT] | No | Numeric |
|  | outpat_charges_MRI | Outpatient charges, Magnetic Resonance Imaging (MRI) (2552-10 only) [outpat_charges_MRI] | No | Numeric |
|  | outpat_charges_ambulance | Outpatient charges, Ambulance Services [outpat_charges_ambulance] | No | Numeric |
|  | outpat_charges_anesthes | Outpatient charges, Anesthesiology [outpat_charges_anesthes] | No | Numeric |
|  | outpat_charges_blood_cells | Outpatient charges, Whole Blood & Packed Red Blood Cells [outpat_charges_blood_cells] | No | Numeric |
|  | outpat_charges_blood_storing | Outpatient charges, Blood Storing, Processing, & Trans. [outpat_charges_blood_storing] | No | Numeric |
|  | outpat_charges_card_cath | Outpatient charges, Cardiac Catheterization (2552-10 only) [outpat_charges_card_cath] | No | Numeric |
|  | outpat_charges_clinic | Outpatient charges, Clinic [outpat_charges_clinic] | No | Numeric |
|  | outpat_charges_delivery | Outpatient charges, Delivery Room and Labor Room [outpat_charges_delivery] | No | Numeric |
|  | outpat_charges_devices_chgd | Outpatient charges, Implantable Devices Charged to Patients (2552-10 only) [outpat_charges_devices_chgd] | No | Numeric |
|  | outpat_charges_dialysis | Outpatient charges, Renal Dialysis [outpat_charges_dialysis] | No | Numeric |
|  | outpat_charges_dme_rented | Outpatient charges, Durable Medical Equipment-Rented [outpat_charges_dme_rented] | No | Numeric |
|  | outpat_charges_dme_sold | Outpatient charges, Durable Medical Equipment-Sold [outpat_charges_dme_sold] | No | Numeric |
|  | outpat_charges_drgs_chgd | Outpatient charges, Drugs Charged to Patients [outpat_charges_drgs_chgd] | No | Numeric |
|  | outpat_charges_electrocard | Outpatient charges, Electrocardiology [outpat_charges_electrocard] | No | Numeric |
|  | outpat_charges_electroenceph | Outpatient charges, Electroencephalography [outpat_charges_electroenceph] | No | Numeric |
|  | outpat_charges_emergency | Outpatient charges, Emergency [outpat_charges_emergency] | No | Numeric |
|  | outpat_charges_fqhc | Outpatient charges, Federally Qualified Health Center (FQHC) (2552-10 only) [outpat_charges_fqhc] | No | Numeric |
|  | outpat_charges_heart | Outpatient charges, Heart Acquisition (2552-10 only) [outpat_charges_heart] | No | Numeric |
|  | outpat_charges_home_dialysis | Outpatient charges, Home Program Dialysis [outpat_charges_home_dialysis] | No | Numeric |
|  | outpat_charges_homehealth | Outpatient charges, Home Health Agency (2552-10 only) [outpat_charges_homehealth] | No | Numeric |
|  | outpat_charges_hospice | Outpatient charges, Hospice (2552-10 only) [outpat_charges_hospice] | No | Numeric |
|  | outpat_charges_internres | Outpatient charges, Intern-Resident Service (not appvd. tchng. prgm.) (2552-10 only) [outpat_charges_internres] | No | Numeric |
|  | outpat_charges_intes | Outpatient charges, Intestinal Acquisition (2552-10 only) [outpat_charges_intes] | No | Numeric |
|  | outpat_charges_islet | Outpatient charges, Islet Acquisition (2552-10 only) [outpat_charges_islet] | No | Numeric |
|  | outpat_charges_iv_therapy | Outpatient charges, Intravenous Therapy [outpat_charges_iv_therapy] | No | Numeric |
|  | outpat_charges_kidney | Outpatient charges, Kidney Acquisition (2552-10 only) [outpat_charges_kidney] | No | Numeric |
|  | outpat_charges_lab | Outpatient charges, Laboratory [outpat_charges_lab] | No | Numeric |
|  | outpat_charges_liver | Outpatient charges, Liver Acquisition (2552-10 only) [outpat_charges_liver] | No | Numeric |
|  | outpat_charges_lung | Outpatient charges, Lung Acquisition (2552-10 only) [outpat_charges_lung] | No | Numeric |
|  | outpat_charges_medsupps_chgd | Outpatient charges, Medical Supplies Charged to Patients [outpat_charges_medsupps_chgd] | No | Numeric |
|  | outpat_charges_obs_beds | Outpatient charges, Observation Beds (see instructions) [outpat_charges_obs_beds] | No | Numeric |
|  | outpat_charges_occup_therapy | Outpatient charges, Occupational Therapy [outpat_charges_occup_therapy] | No | Numeric |
|  | outpat_charges_oper_room | Outpatient charges, Operating Room [outpat_charges_oper_room] | No | Numeric |
|  | outpat_charges_oth_outpat | Outpatient charges, Other Outpatient Service (specify) [outpat_charges_oth_outpat] | No | Numeric |
|  | outpat_charges_other | Outpatient charges, Other Special Purpose (specify) (2552-10 only) [outpat_charges_other] | No | Numeric |
|  | outpat_charges_other_anc | Outpatient charges, Other Ancillary (specify) [outpat_charges_other_anc] | No | Numeric |
|  | outpat_charges_other_organ | Outpatient charges, Other Organ Acquisition (specify) (2552-10 only) [outpat_charges_other_organ] | No | Numeric |
|  | outpat_charges_other_reim | Outpatient charges, Other Reimbursable (2552-10 only) [outpat_charges_other_reim] | No | Numeric |
|  | outpat_charges_outp_rehab | Outpatient charges, Outpatient Rehabilitation Provider (2552-10 only) [outpat_charges_outp_rehab] | No | Numeric |
|  | outpat_charges_pancreas | Outpatient charges, Pancreas Acquisition (2552-10 only) [outpat_charges_pancreas] | No | Numeric |
|  | outpat_charges_pbp_clin_lab | Outpatient charges, PBP Clinical Laboratory Services-Prgm. Only [outpat_charges_pbp_clin_lab] | No | Numeric |
|  | outpat_charges_phys_therapy | Outpatient charges, Physical Therapy [outpat_charges_phys_therapy] | No | Numeric |
|  | outpat_charges_radioisotope | Outpatient charges, Radioisotope [outpat_charges_radioisotope] | No | Numeric |
|  | outpat_charges_radiology_diag | Outpatient charges, Radiology-Diagnostic [outpat_charges_radiology_diag] | No | Numeric |
|  | outpat_charges_radiology_ther | Outpatient charges, Radiology-Therapeutic [outpat_charges_radiology_ther] | No | Numeric |
|  | outpat_charges_recovery_room | Outpatient charges, Recovery Room [outpat_charges_recovery_room] | No | Numeric |
|  | outpat_charges_resp_therapy | Outpatient charges, Respiratory Therapy [outpat_charges_resp_therapy] | No | Numeric |
|  | outpat_charges_rhc | Outpatient charges, Rural Health Clinic (RHC) (2552-10 only) [outpat_charges_rhc] | No | Numeric |
|  | outpat_charges_speech_path | Outpatient charges, Speech Pathology [outpat_charges_speech_path] | No | Numeric |
|  | outpat_charges_total | Outpatient charges, Total (2552-10 only) [outpat_charges_total] | No | Numeric |
| 17. Cost-to-charge ratios, by cost center |  |  |  |  |
|  | ccr_ASC | Cost-to-charge ratio, ASC (Non-Distinct Part) [ccr_ASC] | No | Numeric |
|  | ccr_ASC_distinct | Cost-to-charge ratio, Ambulatory Surgical Center (Distinct Part) (2552-10 only) [ccr_ASC_distinct] | No | Numeric |
|  | ccr_CT | Cost-to-charge ratio, Computed Tomography (CT) Scan (2552-10 only) [ccr_CT] | No | Numeric |
|  | ccr_ICU | Cost-to-charge ratio, Intensive Care Unit [ccr_ICU] | No | Numeric |
|  | ccr_MRI | Cost-to-charge ratio, Magnetic Resonance Imaging (MRI) (2552-10 only) [ccr_MRI] | No | Numeric |
|  | ccr_adultspeds | Cost-to-charge ratio, Adults and Pediatrics (General Routine Care) [ccr_adultspeds] | No | Numeric |
|  | ccr_ambulance | Cost-to-charge ratio, Ambulance Services [ccr_ambulance] | No | Numeric |
|  | ccr_anesthes | Cost-to-charge ratio, Anesthesiology [ccr_anesthes] | No | Numeric |
|  | ccr_blood_cells | Cost-to-charge ratio, Whole Blood & Packed Red Blood Cells [ccr_blood_cells] | No | Numeric |
|  | ccr_blood_storing | Cost-to-charge ratio, Blood Storing, Processing, & Trans. [ccr_blood_storing] | No | Numeric |
|  | ccr_burn_ICU | Cost-to-charge ratio, Burn Intensive Care Unit [ccr_burn_ICU] | No | Numeric |
|  | ccr_card_cath | Cost-to-charge ratio, Cardiac Catheterization (2552-10 only) [ccr_card_cath] | No | Numeric |
|  | ccr_clinic | Cost-to-charge ratio, Clinic [ccr_clinic] | No | Numeric |
|  | ccr_cor_care_unit | Cost-to-charge ratio, Coronary Care Unit [ccr_cor_care_unit] | No | Numeric |
|  | ccr_delivery | Cost-to-charge ratio, Delivery Room and Labor Room [ccr_delivery] | No | Numeric |
|  | ccr_devices_chgd | Cost-to-charge ratio, Implantable Devices Charged to Patients (2552-10 only) [ccr_devices_chgd] | No | Numeric |
|  | ccr_dialysis | Cost-to-charge ratio, Renal Dialysis [ccr_dialysis] | No | Numeric |
|  | ccr_dme_rented | Cost-to-charge ratio, Durable Medical Equipment-Rented [ccr_dme_rented] | No | Numeric |
|  | ccr_dme_sold | Cost-to-charge ratio, Durable Medical Equipment-Sold [ccr_dme_sold] | No | Numeric |
|  | ccr_drgs_chgd | Cost-to-charge ratio, Drugs Charged to Patients [ccr_drgs_chgd] | No | Numeric |
|  | ccr_electrocard | Cost-to-charge ratio, Electrocardiology [ccr_electrocard] | No | Numeric |
|  | ccr_electroenceph | Cost-to-charge ratio, Electroencephalography [ccr_electroenceph] | No | Numeric |
|  | ccr_emergency | Cost-to-charge ratio, Emergency [ccr_emergency] | No | Numeric |
|  | ccr_fqhc | Cost-to-charge ratio, Federally Qualified Health Center (FQHC) (2552-10 only) [ccr_fqhc] | No | Numeric |
|  | ccr_heart | Cost-to-charge ratio, Heart Acquisition (2552-10 only) [ccr_heart] | No | Numeric |
|  | ccr_home_dialysis | Cost-to-charge ratio, Home Program Dialysis [ccr_home_dialysis] | No | Numeric |
|  | ccr_homehealth | Cost-to-charge ratio, Home Health Agency (2552-10 only) [ccr_homehealth] | No | Numeric |
|  | ccr_hospice | Cost-to-charge ratio, Hospice (2552-10 only) [ccr_hospice] | No | Numeric |
|  | ccr_internres | Cost-to-charge ratio, Intern-Resident Service (not appvd. tchng. prgm.) (2552-10 only) [ccr_internres] | No | Numeric |
|  | ccr_intes | Cost-to-charge ratio, Intestinal Acquisition (2552-10 only) [ccr_intes] | No | Numeric |
|  | ccr_islet | Cost-to-charge ratio, Islet Acquisition (2552-10 only) [ccr_islet] | No | Numeric |
|  | ccr_iv_therapy | Cost-to-charge ratio, Intravenous Therapy [ccr_iv_therapy] | No | Numeric |
|  | ccr_kidney | Cost-to-charge ratio, Kidney Acquisition (2552-10 only) [ccr_kidney] | No | Numeric |
|  | ccr_lab | Cost-to-charge ratio, Laboratory [ccr_lab] | No | Numeric |
|  | ccr_liver | Cost-to-charge ratio, Liver Acquisition (2552-10 only) [ccr_liver] | No | Numeric |
|  | ccr_lung | Cost-to-charge ratio, Lung Acquisition (2552-10 only) [ccr_lung] | No | Numeric |
|  | ccr_medsupps_chgd | Cost-to-charge ratio, Medical Supplies Charged to Patients [ccr_medsupps_chgd] | No | Numeric |
|  | ccr_nursery | Cost-to-charge ratio, Nursery [ccr_nursery] | No | Numeric |
|  | ccr_obs_beds | Cost-to-charge ratio, Observation Beds (see instructions) [ccr_obs_beds] | No | Numeric |
|  | ccr_occup_therapy | Cost-to-charge ratio, Occupational Therapy [ccr_occup_therapy] | No | Numeric |
|  | ccr_oper_room | Cost-to-charge ratio, Operating Room [ccr_oper_room] | No | Numeric |
|  | ccr_oth_outpat | Cost-to-charge ratio, Other Outpatient Service (specify) [ccr_oth_outpat] | No | Numeric |
|  | ccr_other | Cost-to-charge ratio, Other Special Purpose (specify) (2552-10 only) [ccr_other] | No | Numeric |
|  | ccr_other_anc | Cost-to-charge ratio, Other Ancillary (specify) [ccr_other_anc] | No | Numeric |
|  | ccr_other_ltc | Cost-to-charge ratio, Other Long Term Care [ccr_other_ltc] | No | Numeric |
|  | ccr_other_nurs_fac | Cost-to-charge ratio, Other Nursing Facility [ccr_other_nurs_fac] | No | Numeric |
|  | ccr_other_organ | Cost-to-charge ratio, Other Organ Acquisition (specify) (2552-10 only) [ccr_other_organ] | No | Numeric |
|  | ccr_other_reim | Cost-to-charge ratio, Other Reimbursable (specify) (2552-10 only) [ccr_other_reim] | No | Numeric |
|  | ccr_other_spec | Cost-to-charge ratio, Other Special Care (specify) [ccr_other_spec] | No | Numeric |
|  | ccr_outp_rehab | Cost-to-charge ratio, Outpatient Rehabilitation Provider (2552-10 only) [ccr_outp_rehab] | No | Numeric |
|  | ccr_pancreas | Cost-to-charge ratio, Pancreas Acquisition (2552-10 only) [ccr_pancreas] | No | Numeric |
|  | ccr_pbp_clin_lab | Cost-to-charge ratio, PBP Clinical Laboratory Services-Prgm. Only [ccr_pbp_clin_lab] | No | Numeric |
|  | ccr_phys_therapy | Cost-to-charge ratio, Physical Therapy [ccr_phys_therapy] | No | Numeric |
|  | ccr_radioisotope | Cost-to-charge ratio, Radioisotope [ccr_radioisotope] | No | Numeric |
|  | ccr_radiology_diag | Cost-to-charge ratio, Radiology-Diagnostic [ccr_radiology_diag] | No | Numeric |
|  | ccr_radiology_ther | Cost-to-charge ratio, Radiology-Therapeutic [ccr_radiology_ther] | No | Numeric |
|  | ccr_recovery_room | Cost-to-charge ratio, Recovery Room [ccr_recovery_room] | No | Numeric |
|  | ccr_resp_therapy | Cost-to-charge ratio, Respiratory Therapy [ccr_resp_therapy] | No | Numeric |
|  | ccr_rhc | Cost-to-charge ratio, Rural Health Clinic (RHC) (2552-10 only) [ccr_rhc] | No | Numeric |
|  | ccr_snf | Cost-to-charge ratio, Skilled Nursing Facility [ccr_snf] | No | Numeric |
|  | ccr_speech_path | Cost-to-charge ratio, Speech Pathology [ccr_speech_path] | No | Numeric |
|  | ccr_subprov | Cost-to-charge ratio, Subprovider [ccr_subprov] | No | Numeric |
|  | ccr_subtotal | Cost-to-charge ratio, Subtotal (all inpatient, ancillary, and outpatient centers) [ccr_subtotal] | No | Numeric |
|  | ccr_surg_ICU | Cost-to-charge ratio, Surgical Intensive Care Unit [ccr_surg_ICU] | No | Numeric |
| 18. Costs, total |  |  |  |  |
|  | inpat_costs | Inpatient costs (sum of 63 cost centers) [inpat_costs] | Yes | Numeric |
|  | inpat_totcosts | Inpatient costs (incl Medicare disallowed) (sum of 63 cost centers) [inpat_totcosts] | Yes | Numeric |
|  | outpat_costs | Outpatient costs (sum of 52 cost centers) [outpat_costs] | Yes | Numeric |
|  | outpat_totcosts | Outpatient costs (incl Medicare disallowed) (sum of 52 cost centers) [outpat_totcosts] | Yes | Numeric |
| 19. Capital asset balances |  |  |  |  |
|  | capasset_bldngimprove_beginning | Capital asset balances, building improvements, beginning balance [capasset_bldngimprove_beginning] | No | Numeric |
|  | capasset_bldngimprove_deprectd | Capital asset balances, building improvements, fully depreciated [capasset_bldngimprove_deprectd] | No | Numeric |
|  | capasset_bldngimprove_disposals | Capital asset balances, building improvements, disposals [capasset_bldngimprove_disposals] | No | Numeric |
|  | capasset_bldngimprove_donation | Capital asset balances, building improvements, donation [capasset_bldngimprove_donation] | No | Numeric |
|  | capasset_bldngimprove_end10only | Capital asset balances, building improvements, ending balance (2552-10 only) [capasset_bldngimprove_end10only] | No | Numeric |
|  | capasset_bldngimprove_purchases | Capital asset balances, building improvements, purchases [capasset_bldngimprove_purchases] | No | Numeric |
|  | capasset_bldngsfixtrs_beginning | Capital asset balances, buildings and fixtures, beginning balance [capasset_bldngsfixtrs_beginning] | No | Numeric |
|  | capasset_bldngsfixtrs_deprectd | Capital asset balances, buildings and fixtures, fully depreciated [capasset_bldngsfixtrs_deprectd] | No | Numeric |
|  | capasset_bldngsfixtrs_disposals | Capital asset balances, buildings and fixtures, disposals [capasset_bldngsfixtrs_disposals] | No | Numeric |
|  | capasset_bldngsfixtrs_donation | Capital asset balances, buildings and fixtures, donation [capasset_bldngsfixtrs_donation] | No | Numeric |
|  | capasset_bldngsfixtrs_end10only | Capital asset balances, buildings and fixtures, ending balance (2552-10 only) [capasset_bldngsfixtrs_end10only] | No | Numeric |
|  | capasset_bldngsfixtrs_purchases | Capital asset balances, buildings and fixtures, purchases [capasset_bldngsfixtrs_purchases] | No | Numeric |
|  | capasset_fixedequip_beginning | Capital asset balances, fixed equipment, beginning balance [capasset_fixedequip_beginning] | No | Numeric |
|  | capasset_fixedequip_deprectd | Capital asset balances, fixed equipment, fully depreciated [capasset_fixedequip_deprectd] | No | Numeric |
|  | capasset_fixedequip_disposals | Capital asset balances, fixed equipment, disposals [capasset_fixedequip_disposals] | No | Numeric |
|  | capasset_fixedequip_donation | Capital asset balances, fixed equipment, donation [capasset_fixedequip_donation] | No | Numeric |
|  | capasset_fixedequip_end10only | Capital asset balances, fixed equipment, ending balance (2552-10 only) [capasset_fixedequip_end10only] | No | Numeric |
|  | capasset_fixedequip_purchases | Capital asset balances, fixed equipment, purchases [capasset_fixedequip_purchases] | No | Numeric |
|  | capasset_hit10only_beginning | Capital asset balances, health information technology-designated, beginning balance (2552-10 only) [capasset_hit10only_beginning] | No | Numeric |
|  | capasset_hit10only_deprectd | Capital asset balances, health information technology-designated, fully depreciated (2552-10 only) [capasset_hit10only_deprectd] | No | Numeric |
|  | capasset_hit10only_disposals | Capital asset balances, health information technology-designated, disposals (2552-10 only) [capasset_hit10only_disposals] | No | Numeric |
|  | capasset_hit10only_donation | Capital asset balances, health information technology-designated, donation (2552-10 only) [capasset_hit10only_donation] | No | Numeric |
|  | capasset_hit10only_end10only | Capital asset balances, health information technology-designated, ending balance (2552-10 only) [capasset_hit10only_end10only] | No | Numeric |
|  | capasset_hit10only_purchases | Capital asset balances, health information technology-designated, purchases (2552-10 only) [capasset_hit10only_purchases] | No | Numeric |
|  | capasset_land_beginning | Capital asset balances, land, beginning balance [capasset_land_beginning] | No | Numeric |
|  | capasset_land_deprectd | Capital asset balances, land, fully depreciated [capasset_land_deprectd] | No | Numeric |
|  | capasset_land_disposals | Capital asset balances, land, disposals [capasset_land_disposals] | No | Numeric |
|  | capasset_land_donation | Capital asset balances, land, donation [capasset_land_donation] | No | Numeric |
|  | capasset_land_end10only | Capital asset balances, land, ending balance (2552-10 only) [capasset_land_end10only] | No | Numeric |
|  | capasset_land_purchases | Capital asset balances, land, purchases [capasset_land_purchases] | No | Numeric |
|  | capasset_landimprove_beginning | Capital asset balances, land improvements, beginning balance [capasset_landimprove_beginning] | No | Numeric |
|  | capasset_landimprove_deprectd | Capital asset balances, land improvements, fully depreciated [capasset_landimprove_deprectd] | No | Numeric |
|  | capasset_landimprove_disposals | Capital asset balances, land improvements, disposals [capasset_landimprove_disposals] | No | Numeric |
|  | capasset_landimprove_donation | Capital asset balances, land improvements, donation [capasset_landimprove_donation] | No | Numeric |
|  | capasset_landimprove_end10only | Capital asset balances, land improvements, ending balance (2552-10 only) [capasset_landimprove_end10only] | No | Numeric |
|  | capasset_landimprove_purchases | Capital asset balances, land improvements, purchases [capasset_landimprove_purchases] | No | Numeric |
|  | capasset_moveequip_beginning | Capital asset balances, movable equipment, beginning balance [capasset_moveequip_beginning] | No | Numeric |
|  | capasset_moveequip_deprectd | Capital asset balances, movable equipment, fully depreciated [capasset_moveequip_deprectd] | No | Numeric |
|  | capasset_moveequip_disposals | Capital asset balances, movable equipment, disposals [capasset_moveequip_disposals] | No | Numeric |
|  | capasset_moveequip_donation | Capital asset balances, movable equipment, donation [capasset_moveequip_donation] | No | Numeric |
|  | capasset_moveequip_end10only | Capital asset balances, movable equipment, ending balance (2552-10 only) [capasset_moveequip_end10only] | No | Numeric |
|  | capasset_moveequip_purchases | Capital asset balances, movable equipment, purchases [capasset_moveequip_purchases] | No | Numeric |
|  | capasset_reconciling_beginning | Capital asset balances, reconciling items, beginning balance [capasset_reconciling_beginning] | No | Numeric |
|  | capasset_reconciling_deprectd | Capital asset balances, reconciling items, fully depreciated [capasset_reconciling_deprectd] | No | Numeric |
|  | capasset_reconciling_disposals | Capital asset balances, reconciling items, disposals [capasset_reconciling_disposals] | No | Numeric |
|  | capasset_reconciling_donation | Capital asset balances, reconciling items, donation [capasset_reconciling_donation] | No | Numeric |
|  | capasset_reconciling_end10only | Capital asset balances, reconciling items, ending balance (2552-10 only) [capasset_reconciling_end10only] | No | Numeric |
|  | capasset_reconciling_purchases | Capital asset balances, reconciling items, purchases [capasset_reconciling_purchases] | No | Numeric |
|  | capasset_subtotal_beginning | Capital asset balances, subtotal, beginning balance [capasset_subtotal_beginning] | No | Numeric |
|  | capasset_subtotal_deprectd | Capital asset balances, subtotal, fully depreciated [capasset_subtotal_deprectd] | No | Numeric |
|  | capasset_subtotal_disposals | Capital asset balances, subtotal, disposals [capasset_subtotal_disposals] | No | Numeric |
|  | capasset_subtotal_donation | Capital asset balances, subtotal, donation [capasset_subtotal_donation] | No | Numeric |
|  | capasset_subtotal_end10only | Capital asset balances, subtotal, ending balance (2552-10 only) [capasset_subtotal_end10only] | No | Numeric |
|  | capasset_subtotal_purchases | Capital asset balances, subtotal, purchases [capasset_subtotal_purchases] | No | Numeric |
|  | capasset_total_beginning | Capital asset balances, total (subtotal minus reconciling), beginning balance [capasset_total_beginning] | No | Numeric |
|  | capasset_total_deprectd | Capital asset balances, total (subtotal minus reconciling), fully depreciated [capasset_total_deprectd] | No | Numeric |
|  | capasset_total_disposals | Capital asset balances, total (subtotal minus reconciling), disposals [capasset_total_disposals] | No | Numeric |
|  | capasset_total_donation | Capital asset balances, total (subtotal minus reconciling), donation [capasset_total_donation] | No | Numeric |
|  | capasset_total_end10only | Capital asset balances, total (subtotal minus reconciling), ending balance (2552-10 only) [capasset_total_end10only] | No | Numeric |
|  | capasset_total_purchases | Capital asset balances, total (subtotal minus reconciling), purchases [capasset_total_purchases] | No | Numeric |
| 20. Interim variables (only needed to calculate other metrics) |  |  |  |  |
|  | all_icu_inpat_days_inter_only96 | Inpatient days, intermediate variable, intensive care unit (2552-96 only) [all_icu_inpat_days_inter_only96] | No | Numeric |
|  | discharge_equivalents_annualized | Discharge-equivalents, annualized (i.e. represents a full year) [discharge_equivalents_annualized] | No | Numeric |
|  | employees_FTEs_share_time_gehalf | Employees on payroll (full-time equivalents), set to 0 unless share_of_time_period_with_report>=0.5 [employees_FTEs_share_time_gehalf] | No | Numeric |
|  | gross_pat_rev_inpat_icu_ionly96 | Patient revenues, services to inpatients, intensive care unit intermediate variable (2552-96 only) [gross_pat_rev_inpat_icu_ionly96] | No | Numeric |
|  | icu_beds_inter_only96 | ICU beds intermediate variable (2552-96 only) [icu_beds_inter_only96] | No | Numeric |
|  | mdcr_inpat_costs_CMI_nonmissing | Medicare inpatient operating costs, set to 0 if impact_cmi is missing [mdcr_inpat_costs_CMI_nonmissing] | No | Numeric |
|  | total_salaries_bens_annualized | Total salaries and employee benefits, annualized (i.e. represents a full year)  [total_salaries_bens_annualized] | No | Numeric |

[RAND](https://github.com/onetomapanalytics/Meta_Data/wiki/RAND---Hospital-Data) Data dictionary
