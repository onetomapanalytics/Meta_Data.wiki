[NSQIP] data dictionary 

# Variables & Definitions

# Demographics

###### Variable Name: Identification Number (MRN/IDN)

**Intent of Variable:** This number can be used to look up the patient in the ACS NSQIP registry.

**Definition:** The identification number (*IDN) is a unique number, which permanently identifies the patient in the
ACS NSQIP database.

**Criteria:** The IDN is a permanent number which is distinct to that particular patient and is assigned at the discretion
of the participating hospital.

**Options:**

- Enter Value

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**

- If a patient appears in subsequent samplings (operative logs) and meets criteria, a new case form should be
added to that existing patient IDN, instead of creating a new IDN.


###### Variable Name: Local Medical Record Number (LMRN)

**Intent of Variable:** To allow institutions to capture a record number relevant to local purposes.

**Definition:** The LMRN is a distinct number representing the patient and is assigned by the hospital.

**Criteria:** A site may choose to create a LMRN or use an existing site number.

**Options:**

- Enter Value

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**

- This is an optional variable that is not required to complete the case.


###### Variable Name: Date of Birth

**Intent of Variable:** To be able to calculate patient’s age at the time of the primary procedure.

**Definition:** Date the patient was born.

**Criteria:** Enter patient’s date of birth in the format of mm/dd/yyyy.

**Options:**

- Enter date (mm/dd/yyyy)
- Enter year only (yyyy)

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**


###### Variable Name: Sex

**Intent of Variable:** To capture sex for purpose of analysis. Sex can confer differential risk.

**Definition:** Distinguish between male, female or non-binary.

**Criteria:** Report the patient’s sex as per the medical record.

**Options:**

- Male
- Female
- Non-binary

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**

- For patients who do not identify as male or female, please utilize the non-binary option.


###### Variable Name: Race

**Intent of Variable:** To capture the race assigned to the patient at the institution. This may be self-assigned by the
patient or assigned by institutional personnel per internal practices. Race can be utilized to investigate disparities
in care or other relevant issues.

**Definition:**

- **White** : A person having origins in any of the original peoples of Europe, the Middle East, or North Africa.
- **Black or African American** : A person having origins in any of the black racial groups of Africa. Terms such
    as "Haitian" can be used in addition to "Black" or "African American."
- **American Indian or Alaska Native** : A person having origins in any of the original peoples of North and
    South America (including Central America), and who maintains tribal affiliation or community attachment.
- **Native Hawaiian or Other Pacific Islander** : A person having origins in any of the original peoples of Hawaii,
    Guam, Samoa, or other Pacific Islands.
- **Asian** : A person having origins in any of the original peoples of the Far East, Southeast Asia, or the Indian
    subcontinent including, for example, Cambodia, China, India, Japan, Korea, Malaysia, Pakistan, the
    Philippine Islands, Thailand, and Vietnam.
- **Unknown:** If documentation does not state patient’s race, report as Unknown.

**Criteria:** Report the patient’s race as per the medical record or as self-assigned by the patient.

**Options:**

- Whi te
- Black or African American
- American Indian or Alaska Native
- Native Hawaiian or Other Pacific Isl ander
- Asian
- Unknown/Not Reported

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**

- Categories are consistent with the US Census Bureau
- If documentation indicates the patient has more than one race (e.g. Black-White or Indian-White), select
    the first race listed.
- Although the terms Hispanic and Latino are actually descriptions of the patient’s ethnicity, it is not
    uncommon to find them referenced as race. If the patient’s race is documented only as Hispanic/Latino,
    select “White.”
- If the patient is documented as bi -racial such as Black and Hispanic or multi-racial, then use whatever race
    is listed first (e.g. Black-Hispanic – select Black).
- Hispanic/Latino Ethnicity is a separate variable (listed below) where you can report the patient’s ethnicity.


###### Variable Name: Hispanic Ethnicity

**Intent of Variable:** To capture the ethnicity assigned to the patient at the institution. This may be self-assigned by
the patient or assigned by institutional personnel per internal practices. Ethnicity can be utilized to investigate
disparities in care or other relevant issues.

**Definition:** Hispanic or Latino is defined as a person of Cuban, Mexican, Puerto Rican, South or Central American,
or other Spanish culture or origin, regardless of race. The term, “Spanish origin,” can be used in addition to
“Hispanic or Latino.”

**Criteria:** Report if the patient is of Hispanic or Latino ethnicity as per the medical record or as self-assigned by the
patient.

**Options:**

- Yes
- No
- Unknown

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**

- Race is required in addition to this data element.


###### Variable Name: Preferred Language

**Intent of Variable:** This field is linked to the 30 day follow-up letter function. The follow-up letter will be generated
in the language selected.

**Definition** : Language used when printing the 30 day follow-up letter.

**Criteria:** Report the desired language as either English, Spanish or Other.

**Options:**

- English
- Spanish
- Other

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**


# Operative Information


###### Variable Name: Primary Procedure

**Intent of Variable:** To assist in determining which surgical procedure and corresponding CPT® code will be the
primary NSQIP abstracted procedure. This procedure is considered the primary focus of assessment.
**Definition** : See specific criteria below.

**Criteria:** Provide the CPT code of the primary procedure.

Options:

- Enter Value
- Procedure Notes are optional

**Non-Targeted Cases**

The primary procedure is the most complex of all the procedures performed by the operating team during this trip
to the operating room. Do not enter an additional procedure if it is covered by a single CPT® code. A single CPT®
code can cover more than one procedure (e.g. cholecystectomy and common bile duct exploration have a single
CPT® code). Additional procedures requiring separate CPT® codes and/or concurrent procedures will be entered
separately in the “Other Procedures” or “Concurrent Procedures” categories in the Operative page of the website.
E.g., mastectomy performed by general surgery and TRAM flap performed by plastics; sites should review the most
surgically complex procedure as the primary procedure. The TRAM flap is the most surgically complex and would
be reviewed as the primary procedure. The mastectomy would be listed as a concurrent procedure.

An exploratory laparotomy or lysis of adhesions should be entered as the primary procedure only when no other
procedure eligible for assessment has been performed in that particular surgical case. When only an exploratory
laparotomy with lysis of adhesions has been coded, the lysis of adhesions should be considered primary.
Exploratory laparotomy is to be considered primary only when no other eligible procedure has been coded.

If there is any doubt, the SCR should consult with the surgeon who performed the case (or Surgeon Champion if the
surgeon who performed the case is not available) and follow their direction, disregarding the above rules if the
Surgeon advises to do so. Thus, if the surgeon who performed the case advises that the lysis of adhesions is the
most relevant procedure to be considered primary, this is permitted.

**Targeted Cases**

Follow the sampling methodology determined by your site to select targeted cases to be sampled. For those
situations where two targeted procedures are performed under the same anesthetic, the SCR should contact their
Surgeon Champion or the surgical team to determine which case should be reviewed as the primary procedure.
Only the primary procedure chosen for review will enable the procedure targeted variables in the database.
E.g., patient undergoes a colectomy and hepatectomy performed by general surgery and a flap performed by
plastics. Your site has chosen to target all three procedures. To determine the primary procedure to target, the
SCR should contact the site’s Surgeon Champion or the surgical team.

**Scenarios to Clarify (Assign Variable):**

-


**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**

- ACS advises each SCR to discuss and develop an internal process for determining the primary procedure
    with their Surgeon Champion. ACS is reluctant to mandate particular internal processes for each institution
    on this issue, but will attempt to assist institutions once internal resources have been involved.
- A **Procedure notes** section is provided for additional comments to be utilized at the site’s discretion. This
    allows for further description of the procedure or patient conditions which may have been experienced
    during this surgical encounter.
- GUIDANCE:
    o If the intended surgical procedure was not performed or was aborted, then capture the performed
       procedure if the CPT® code meets inclusion criteria.
           Intended surgical procedure is a Whipple. Patient enters the OR, surgeon enters the
             abdomen and discovers unresectable disease, the Whipple is aborted (not performed) and
             the surgeon documents that he/she performs a biopsy and a
             gastrojejunostomy/hepaticojejunostomy. This case would be coded for review in NSQIP
             under the biopsy or gastrojejunostomy/hepaticojejunostomy, and not the Whipple.
           Intended surgical procedure is an open colectomy. Patient enters the OR, surgeon enters
             the abdomen and the case is aborted; however the surgeon documents a laparotomy is
             performed. This case would be reviewed for NSQIP under the laparotomy and not the
             open colectomy.
- EXCEPTION:
    o If the intended procedure was not completed due to an intraoperative complication the case
       should still be captured.
           Patient enters the OR for a ruptured AAA repair, patient codes during surgery; the
             procedure is aborted to administer CPR. The patient expires in the OR. This case would be
             reviewed as the AAA and the intraoperative occurrence of death would be assigned to the
             intended AAA procedure.


###### Variable Name: In/Out-Patient Status

**Intent of Variable:** To capture admission status.

**Definition:** The admission status as determined by your institution.

**Criteria:** Follow your hospital’s definition of inpatient and outpatient status and report as such.

**Options:**

- Inpatient
- Outpatient

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**

- If the patient does not meet your hospital’s criteria of an inpatient, then they would be considered an
    outpatient.


###### Variable Name: Elective Surgery

**Intent of Variable:** To identify a relatively homogeneous group of patients who are well enough to come from
home and to exclude patients who are admitted to the hospital for any period of time or for any reason prior to
going to the OR, to allow for more meaningful comparative analyses.

**Definition:** The patient was brought from their home or normal living environment on the day of surgery for a
non-emergent/non-urgent scheduled surgical procedure.

**Criteria:** The patient must meet criteria of A **AND** B:

```
A. Patient must be brought from their home or normal living environment on the day of surgery
```
**AND**

```
B. Surgery must be non-emergent/non-urgent scheduled procedure
```
**Options:**

- Yes
- No
- Unknown

**Scenarios to Clarify (Assign Variable):**

- If the patient is brought to the hospital or facility for a scheduled (elective) surgery from their home or
    normal living situation on the day that the procedure is performed.
- Patients staying with friends or family, or in a local hotel, because of logistics (e.g., patient lives 50 miles
    from the hospital and stays in a hotel across from the hospital the night before their scheduled (elective
    surgery)
- Patients who come from their present "home" (which may include patients whose home is a nursing home,
    assisted care facility, prison or other non-hospital institution)

**Scenarios to Clarify (Do Not Assign Variable):**

- Patients who are inpatient at an acute care hospital (e.g., patient transferred from another acute care
    hospital to your hospital for surgery)
- Patients who are transferred from an ED
- Patients who are transferred from a clinic
- Patients who undergo an emergent/urgent surgical case
- Patients whose admission to the hospital was on any date prior to the date of the scheduled surgical
    procedure for any reason (e.g. cardiac or pulmonary workup or "tuning", bowel cleanout, TPN, hydration,
    anticoagulation reversal, etc.)

**Notes:**


###### Variable Name: Origin Status

**Intent of Variable:** To capture patients admitted from home or transferred from another facility.

**Definition:** Designate whether the patient arrived to your hospital from their home or from another type of facility
for this encounter.

**Criteria:** The patient must meet criteria of one of the following:

- **Not transferred (admitted from home)**
- **From acute care hospital inpatient**
- **Nursing home/Chronic care/Intermediate care**
- **Transfer from other**
- **Outside emergency department**
- **Unknown**

**Options:**

- Select the appropriate origin status from the dropdown menu located in the database.

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**

- If the patient was admitted directly from home, select “Not transferred, admitted directly from home.”
- If the patient was transferred from another facility and was considered an inpatient at that facility, please
    select from the following choices: “Acute Care Hospital”, “Nursing Home / Chronic Care Facility /
    Intermediate Care Unit”, or “Transfer from other.”
- If a patient arrives from another hospital’s emergency department, report as “Transfer from outside
    Emergency Department.”
- If you cannot determine what kind of facility, enter “Unknown.”


###### Variable Name: Primary Payor Status

**Intent of Variable:** To identify the form of medical coverage/reimbursement

**Definition:** The level of insurance coverage used to finance or reimburse the cost of the health services provided.

**Criteria:** Select the primary type of patient coverage/reimbursement from the list below.

**Options:**

- Medicare
- Medicaid
- Private Insurance
- Self-Pay
- No Charge
- Other
- Unknown

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**

- Medicare includes both fee-for-service and managed care Medicare patients.
- Medicaid includes both fee-for-service and managed care Medicaid patients.
- “Other” includes Worker's Compensation, CHAMPUS, CHAMPVA, Title V, Tricare,, other government
    programs, and Charity.
- “No Charge” would include a case where the account has "$0.00" total charges and the patient is not billed,
    i.e. cancelled procedure, etc.
- “Self-Pay” would include a case where the patient has no insurance, is ineligible for governmental
    assistance and is not a "no charge" patient.


###### Variable Name: Hospital Admission Date /Time

**Intent of Variable:** This is to capture the date that the patient was considered officially admitted to the acute
hospital setting.

**Definition** : The date the patient was admitted to your hospital/institution’s acute care setting.

**Criteria:** The date the institution has assigned to the start of the **acute care** stay for the hospital admission for the
primary procedure.

**Options:**

- Enter date MM/DD/YYYY
- Enter date and time MM/DD/YYYY HH:MM

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**

- If the patient came through the Emergency Department or a same-day elective surgery program, went
    directly to the operating room, and was admitted to the hospital, then use either the date the patient
    enters the operating room or the date that anesthesia care begins; (whichever comes first) as the date of
    admission. Do not use the date the patient came into the Emergency Department.
- Admission time is an optional variable that is not required to complete the case.


###### Variable Name: Operation Date

**Intent of Variable:** To capture the date when the patient enters the surgical suite for the primary procedure.

**Definition:** The date the patient enters the surgical suite for the primary procedure.

**Criteria:** Enter the date the patient enters the surgical suite for the primary procedure being captured in NSQIP.

**Options:**

- Enter date MM/DD/YYYY

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**

- If the date of operation runs over into the next day enter either the date that anesthesia care begins or the
    date the patient enters the operating room, whichever comes first.
- Subsequently the operative date fields are prepopulated from this date, but finish date can be modified if
    needed.


###### Variable Name: Principal Anesthesia Technique

**Intent of Variable:** To capture the type of anesthesia administered.

**Definition:** The type of anesthesia administered during the primary procedure, as reported by the anesthesia
provider.

**Criteria:** Select from the list below the principal anesthesia technique used during the primary procedure as
documented by the anesthesia provider or nurse providing IV sedation:

- **General** - including IV anesthesia with intubation or Laryngeal Mask Airway (LMA)
- **Spinal**
- **Epidural**
- **Regional**
- **Local –** usually performed by the surgeon
- **Monitored anesthesia care/IV Sedation.** Also categorize cases where IV sedation is administered
    in the OR by a Registered Nurse.
- **None**
- **Other**
- **Unknown**

**Options:**

- Select the appropriate anesthesia technique from the dropdown menu.

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**

- If the patient is given a regional/spinal or epidural and MAC, MAC anesthesia would take precedence
- Anesthesia providers would include: anesthesiologists, anesthesia fellows, anesthesia residents, Certified
    Registered Nurse Anesthetists and Certified Registered Nurse Anesthetist students.
- If IV sedation is provided by a nurse you may utilize the medical record.


###### Variable Name: Additional Anesthesia Technique(s)

**Intent of Variable:** To capture additional type(s) of anesthesia administered, if any, outside of the principal
anesthesia technique.

**Definition:** The type(s) of anesthesia administered, outside of the primary anesthesia technique, as reported in
the medical record.

**Criteria:** Select from the list below the additional anesthesia technique used during the primary procedure:

- General
- Spinal
- Epidural
- Regional
- Local
- Monitored Anesthesia Care/IV Sedation
- Other

**Options:**

- Select the appropriate anesthesia technique(s) by clicking next to each option (choose all that apply).

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**

- This is an optional variable that is not required to complete the case.
- This variable can be utilized to answer what additional anesthesia techniques, outside of the primary
    technique, was utilized.


###### Variable Name: Surgical Specialty

**Intent of Variable:** To capture the surgical specialty area that best characterizes the primary procedure.

**Definition:** The surgical specialty area (from the options below) that best characterizes the primary procedure.

**Criteria:** Choose the surgical specialty area which best characterizes the primary procedure.

**Options:**

- General Surgery
- Vascular
- Thoracic
- Cardiac
- Orthopedics
- Neurosurgery
- Urology
- Otolaryngology (ENT)
- Plastics
- Gynecology
- Obstetrics
- Interventional Radiologist

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**

- For targeted sites, any targeted CPT code should be captured regardless of subspecialty performing the
    procedure. For sites who will be using a subspecialty not listed above, capture and assign the most closely
    related surgical specialty designation.
- ACS advises each SCR to discuss this issue with their Surgeon Champion and develop an internal process for
    determining the best surgical specialty designation for each procedure, and utilize this method consistently
    when assigning this variable. Any of the following criteria can be used by an institution to characterize the
    specialty of a procedure. This guidance is not all inclusive, nor is it in order of preference. Each institution
    should determine its assignments.
       o Surgical service line most closely associated with the primary procedure. If a surgeon is privileged
          to perform cases within multiple specialties (regardless of board certification), the service
          line/specialty most closely related to the primary procedure would be assigned.
              **Example** : A surgeon can be designated under multiple specialties. If a surgeon at your site
                has privileges to perform general surgery and vascular surgery, a site may designate the
                general surgery cases he/she performs under ‘General’ and the vascular surgery cases
                he/she performs under ‘Vascular’. (E.g., Dr. Smith is privileged at your hospital to perform


```
general and vascular cases. In one day he performs an appendectomy and a carotid
endarterectomy.
```
```
As Dr. Smith is privileged as a general and vascular surgeon, the SCR would assign the surgical
specialty of general for the appendectomy and vascular for the carotid endarterectomy.)
o Surgeon’s Board Certification or Board Eligibility
 Note : If a Surgeon is “Board Certified” in both Vascular Surgery and General Surgery and
performs an appendectomy, the surgeon’s specialty should be designated as general
surgery; but if he/she performs a vascular bypass, it should be designated as vascular.
o Surgeon’s self-declared specialty
```

###### Variable Name: Attending/Staff Surgeon ID

**Intent of Variable:** For sites to have the ability to track each surgeon’s surgical cases.

**Definition:** Select attending surgeon from custom list.

**Criteria:** Each surgeon must be given a unique identifying number assigned by the hospital. Assign the Attending
Surgeon’s NPI for U.S. sites.

**Options:**

- Select the appropriate Surgeon (IDN/NPI) from the dropdown menu.

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**

1. Select the “Form Management” tab
2. Select “Custom Lists”
3. Select “Attending/Staff Surgeon”
4. Select “Create New”
5. Enter the surgeon information and select “Save”
o If you have entered a duplicate surgeon or need to deactivate a surgeon, go to the “Form
    Management” Tab and select “Custom Lists”. Select the “Attending/Staff Surgeon” link, and then
    select “Edit” for the duplicate surgeon or surgeon which needs to be deactivated from the list.
    Enter the past date 01/01/1999 for “Starting Date” and 01/02/1999, for “Ending Date,” and select
    “Save.” This surgeon entry will now be removed from the list on the forms.
6. Assign the Attending Surgeon’s NPI for U.S. sites

```
“The National Provider Identifier (NPI) is a Health Insurance Portability and Accountability Act (HIPAA)
Administrative Simplification Standard. The NPI is a unique identification number for covered health
care providers. Covered health care providers and all health plans and health care clearinghouses must
use the NPIs in the administrative and financial transactions adopted under HIPAA. The NPI is a 10-
position, intelligence-free numeric identifier (10-digit number). This means that the numbers do not
carry other information about healthcare providers, such as the state in which they live or their medical
specialty.”^1
```
(^1) Centers for Medicare & Medicaid Services (2012). Retrieved February 19, 2013 from
**[http://www.cms.gov/Regulations-and-Guidance/HIPAA-Administrative-](http://www.cms.gov/Regulations-and-Guidance/HIPAA-Administrative-)
Simplification/NationalProvIdentStand/index.html?redirect=/nationalprovidentstand/**


###### Variable Name: LCN

**Intent of Variable:** To allow hospitals the option to assign a separate unique tracking number.

**Definition:** The local case number (LCN) is an optional number the hospital can assign.

**Criteria:** Per sites discretion.

**Options:**

- Enter value (optional)

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**

- This field may be utilized for internal tracking purposes.
- This is an optional variable that is not required to complete the case.


###### Variable Name: Encounter Number

**Intent of Variable:** To allow hospitals the option to assign a separate unique tracking number.

**Definition:** The encounter number is an additional optional number the hospital can assign.

**Criteria:** Per sites discretion.

**Options:**

- Enter value (optional)

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**

- This field may be utilized for internal tracking purposes.
- This is an optional variable that is not required to complete the case.


###### Variable Name: Emergency Case

**Intent of Variable:** The intent is to identify a patient population with heightened surgical risk due to an ongoing
acute process that is currently having a negative impact on the patients’ health and for which continued,
potentially rapid deterioration could occur. The increased risk might be partly due to the fact that the procedure is
being performed with limited preoperative preparation time and the surgical team does not necessarily have the
ability to optimize the patient’s status. The emergency case variable is not intended to capture urgent/semi-
elective/elective cases.

**Definition:** An emergency case is usually performed within a short interval of time between patient diagnosis or
the onset of related preoperative symptomatology. Emergency status is determined by anesthesiologist and/or
surgeon.

**Criteria:** The case must meet the following criteria, A **AND** B below:

```
A. The NSQIP primary procedure must be performed during the hospital admission for the diagnosis
```
```
AND
```
```
B. The surgeon and/or anesthesiologist must report the case as emergent
```
```
o In the case of a discrepancy in the assignment of this variable by the anesthesia and surgical teams,
please consult with the attending surgeon to determine if the intent of this variable was met. The
attending surgeon’s decision is definitive.
```
**Options:**

- Yes
- No

**Scenarios to clarify (Assign Variable):**

- Case assigned as an emergency case by the surgeon and/or anesthesiologist, even if due to backlog the
    patient must wait for an OR to become available (the patient must be kept in the hospital and cannot be
    sent home)
       o Patient comes to ER for ruptured appendix. Numerous traumas requiring emergent surgery take
          precedence and the patient must wait for surgery later that day. If the surgeon or anesthesiologist
          designates the case as emergent in the operative record, then assign the variable.

**Scenarios to Clarify (Do Not Assign Variable):**

- Urgent/semi-elective cases are not considered emergencies
- Patients who are discharged after diagnosis and return for an elective, semi-elective, or urgent procedure
    related to the diagnosis

**Notes:**


###### Variable Name: Wound Classification

**Intent of Variable:** To capture an important determinant of the risk of postoperative infection.

**Definition:** Wound classification determines the level of contamination of the surgical wound by estimating the
bacterial load at the surgical site at the time of the primary procedure.

**Criteria:** Indicate the wound as:
**A. Clean:**
An uninfected operative wound in which no inflammation is encountered and the respiratory,
alimentary, genital, or uninfected urinary tract is not entered. In addition, clean wounds are primarily
closed and, if necessary, drained with closed drainage. Operative incisional wounds that follow
nonpenetrating (blunt) trauma should be included in this category if they meet the criteria.

```
o Examples of “Clean” cases include mastectomy, vascular bypass graft, exploratory laparotomy,
hernia repair, thyroidectomy, total hip or knee replacement, total hip replacements for avascular
necrosis, removal of ‘old’ hardware without evidence of infection.
```
```
B. Clean/Contaminated:
An operative wound in which the respiratory, alimentary, genital or urinary tracts are entered under
controlled conditions and without unusual contamination. Specifically, operations involving the biliary
tract, appendix, vagina, and oropharynx are included in this category, provided no evidence of infection
or major break in technique is encountered.
```
```
o Examples of “Clean/Contaminated” cases include uncomplicated cholecystectomy, colectomy,
colostomy reversals, roux-en-Y, laryngectomy, small bowel resection, transurethral resection of the
prostate, Whipple pancreaticoduodenectomy.
```
```
C. Contaminated:
Open, fresh, accidental wounds. In addition, operations with major breaks in sterile technique or gross
spillage from the gastrointestinal tract, and incisions in which acute, nonpurulent inflammation is
encountered including necrotic tissue without evidence of purulent drainage (e.g., dry gangrene) are
included in this category.
```
```
o Examples of “Contaminated” cases include appendectomy for acute appendicitis, cholecystectomy
for acute cholecystitis, or open surgical wounds returning to the OR.
```
```
o Examples of major break in sterile technique include but are not limited to non-sterile equipment or
debris found in the operative field.
```

```
D. Dirty/Infected:
Old traumatic wounds with retained devitalized tissue and those that involve existing clinical infection
or perforated viscera. This definition suggests that the organisms causing postoperative infection were
present in the operative field before the operation.
o Examples of “Dirty/Infected” cases include excision and drainage of abscess, perforated bowel,
peritonitis, ruptured appendix, gangrenous gallbladder.
```
```
*Wound Class for Non-Skin Incision Surgeries (Natural Orifice): assign the wound classification based on
which orifice was entered.
```
**Options:**

- Clean
- Clean/Contaminated
- Contaminated
- Dirty/Infected

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**

- ACS advises each SCR to discuss and develop an internal process for determining wound classification
    with their Surgeon Champion. ACS is reluctant to mandate particular internal processes for each
    institution on this issue, but will attempt to assist institutions once internal resources have been involved.
- Multiple surgical procedures performed with different incision sites = Assign wound classification based
    on the Primary procedure being reviewed in NSQIP.
       o _Example: Primary procedure: Carotid Endarterectomy (clean) Other Procedure: I & D of an infected_
          _right big toe (dirty/infected). The wound class assigned to this case would be clean._
- Multiple surgical procedures performed in the same operative space, assign wound classification based
    on the most contaminated assessment of the space.
       o _Example: Primary procedure: Lysis of adhesions (clean) Other Procedure: cholecystectomy with_
          _gross bile spillage (contaminated). The wound class would be contaminated, as the spillage is in the_
          _same operative space as the Primary procedure._
- Placement of a closed drain at the time of surgery does not change the classification of the wound.
- AORN makes the following statement regarding major breaks in sterile technique, “The term major break
    is used throughout the wound classification schema although it is not clearly defined in regard to aseptic
    technique; therefore, clinical judgment again becomes instrumental. Major breaks in aseptic technique
    may include those that come in direct contact with a patient (e.g., skin-to-skin) or those that are indirect
    through a malfunction of environmental controls” (Chard, 2008)^2.

(^2) Chard, R. (2008). Wound Classifications_. AORN Journal_ , _88_ (1), 103-110.


###### Variable Name: Surgical Wound(s) Closure

**Intent of Variable:** To differentiate three clinical scenarios with respect to wound closure. This will assist in
matching NSQIP data to other data systems. This also allows more relevant classification of postoperative
infections.

**Definition:** This variable classifies three layers of wound closure.

**Criteria:** Code the most complete closure of any incision based on the criteria below:

```
A. All layers of incision (deep and superficial) are fully closed by some means. Often referred to as
“Incision Primarily Closed.” This category includes complex reconstructive cases where autologous
grafts or biologic or synthetic materials are used to reconstruct the closure of the site, as long as the
reconstruction is ultimately covered or closed at the skin level. For example, biologic dermal grafts
might be used to reconstruct fascial closure of an abdominal hernia, and would still be included in this
category. Furthermore, if an incision is described as being “loosely closed” at the skin, or closed with
“wicks” employed in the skin, the case would still be included in this category.
```
```
B. Only deep layers of incision are closed; superficial layers are left open. For example, for a laparotomy
this would occur when the fascial layers are closed but the skin and subcutaneous tissues are left open
(usually due to concerns about infection). The wound may or may not be described as "packed” with
gauze or other material. Furthermore, if an incision is described as only the superficial layer being
opened with no entry into the deep layers (e.g., I&D of superficial layers only), the case would be
included in this category.
```
```
C. No layers of the incision are surgically closed. For example, for a laparotomy with findings of
catastrophic bowel infarction, the fascia might not even be closed. Often such “open abdomen” cases
are simply covered with plastic or other synthetic material. Occasionally, such cases are reexplored one
or more times, and ultimately reapproximation of the abdominal wall might or might not be
undertaken. Sometimes these wounds are allowed to granulate and heal by secondary intention, or
might be covered with skin allografts or other biologic material at a subsequent operation.
```
**Options:**

- All layers of incision (deep and superficial) fully closed
- Only deep layers closed; superficial left open
- No layers of incision are surgically closed

**Scenarios to Clarify (Assign Variable):**

- Assign the surgical wound closure that applies when the patient leaves the OR from the primary procedure
- If there is one or multiple incisions or access sites involved in the index procedure, choose the answer
    corresponding to the most complete level of closure of any incision.
- If a portion of a single incision is partially closed (e.g., ends reapproximated) choose the option which
    corresponds to the level of closure performed
- Assign “All layers of incision (deep and superficial) fully closed” in the following example settings:
    o Laparoscopic Colectomy with hand-assist incision and three port sites, all closed primarily


```
o Laparoscopic Colectomy with hand-assist incision and three port sites, port sites closed but hand
site open. In such a situation, the port sites have the potential for developing superficial, deep, or
organ space infection. The hand incision site has the potential for only developing deep or organ
space infection (since skin was left opened). Should the patient develop any SSI, assign in
accordance with the SSI variable definition
o If there were multiple incisions or access sites involved in the index procedure with some entry
sites primarily closed and others were left open...assign All layers of incision (deep and superficial)
are fully closed by some means
o If there is no incision to close (e.g., tonsillectomy, TURPS, LEEPS)...assign All layers of incision (deep
and superficial) are fully closed by some means
o If a drain is placed during the primary procedure and the incision is otherwise reapproximated....All
layers of incision (deep and superficial) are fully closed by some means
o Puncture site where pressure is held to “close” the wound....assign All layers of incision (deep and
superficial) are fully closed by some means
```
**Scenarios to Clarify (Do Not Assign Variable):**

- Placement of a wound vac does not constitute closure of a surgical wound.

**Notes:**

- To clarify terms: “Closed Primarily” means closed during the original surgery. If a wound is not “Closed
    Primarily” it can either "Closed Secondarily" at some later date, or be described as “healing by secondary
    intention”, meaning that it is allowed to granulate on its own and scab over and heal without ever
    undergoing deliberate surgical closure. Again guidance is to classify the surgical wound closure that
    applies when the patient leaves the OR from the primary procedure.


###### Variable Name: ASA Classification

**Intent of Variable:** ASA class is intended to capture patient disease levels which affect the risk of anesthesia and
surgery.

**Definition:** The American Society of Anesthesiology (ASA) Physical Status Classification of the patient’s present
physical condition on a scale from 1-6 as it appears on the anesthesia record. The ASA Classifications are as follows:

- **ASA 1 –** Normal healthy patient
- **ASA 2 –** Patient with mild systemic disease
- **ASA 3 –** Patient with severe systemic disease
- **ASA 4 –** Patient with severe systemic disease that is a constant threat to life
- **ASA 5 –** Moribund patient who is not expected to survive without the operation
- **ASA 6 –** Declared brain-dead patient whose organs are being removed for donor purposes
_(NOTE: ASA 6 cases are not accrued in NSQIP)_
- **None Assigned –** For cases performed under local anesthesia that meet inclusion criteria but do not have
an ASA class assigned, report as ‘none assigned’. For cases that are not local anesthesia cases, an ASA
class must be assigned.

**Criteria:** Report the ASA category, 1 – 5, assigned to the patient as it appears on the anesthesia record.

**Options:**

- ASA I - Normal/Healthy
- ASA II - Mild systemic disease
- ASA III - Severe systemic disease
- ASA IV - Severe systemic disease threat to life
- ASA V - Moribund
- ASA not assigned

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**

- ACS advises each SCR to discuss and develop an internal process for determining the ASA with their
    Surgeon Champion. ACS is reluctant to mandate particular internal processes for each institution on this
    issue, but will attempt to assist institutions once internal resources have been involved.
- Some hospitals may note the ASA classification as the ‘Acuity Code.’
- If there is a second assessment available prior to anesthesia induction, report this most recent
    assessment.


###### Variable Name: Procedure/Surgery Start

**Intent of Variable:** To capture the time the primary procedure has begun (e.g., incision for a surgical procedure).
This variable is often used to determine total time of surgical procedure.

**Definition:** Time the procedure began (e.g., incision for a surgical procedure).

**Criteria:**

- Procedure start time is recorded on the anesthesia, nursing, or operative record.
- There must be a recorded start time.

**Options:**

- Date (mm/dd/yyyy)
- Time (hh:mm)

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**


###### Variable Name: Procedure/Surgery Finish

**Intent of Variable:** To capture the time when the physician/surgeons have completed all procedure-related
activities on the patient. This variable is often used to determine total time of surgical procedure.

**Definition:** Time when the physician/surgeons have completed all procedure-related activities on the patient.

**Criteria:**

- Procedure finish time is recorded on the anesthesia, nursing, or operative record.
- There must be a recorded finish time.

**Options:**

- Date (mm/dd/yyyy)
- Time (hh:mm)

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**

- Should the patient expire in the operating room, indicate the time the patient was pronounced dead.


#### OTHER PROCEDURES


###### Variable Name: Other Procedures

**Intent of Variable:** To capture additional surgical procedures performed by the same surgical team (e.g., under
direction of the same surgical attending) under the same anesthetic, which have CPT® codes different from that of
the Primary procedure. In some cases, additional captured CPT® codes might be analyzed separately from the
Primary procedure code. This makes it in the best interest of the program to capture all relevant CPT® codes.

**Definition** : An additional surgical procedure performed by the same surgical team, under the same anesthetic
which has a CPT® code different from that of the Primary procedure.

**Criteria:**

- Any additional CPT® code is eligible for this variable, regardless of whether it is on the NSQIP CPT® Code
    Inclusion List.

**Options:**

- Enter CPT® Code
- Enter Procedure Description (optional)

**Scenarios to Clarify (Assign Variable):**

- Dr. Smith is a general surgeon and his team performs a colectomy and appendectomy; enter the
    appendectomy as an “other” procedure, as the same surgical team performed all of the procedures listed
    under the same anesthetic.
- Invasive procedures performed at the time of the primary procedure
    o Bronchoscopy (not performed by anesthesia)
    o Esophagogastroduodenoscopy (EGD)
    o Ureteral Stent placement

**Scenarios to Clarify (Do Not Assign Variable):**

- Imaging performed during the primary procedure, such as X-ray or CT scan
- Anesthesia Procedures
- Central line placement
- Sheath Placement
- Nerve Monitoring
- Lymph Node Dye Injection
- Transesophageal Echocardiogram (TEE)

**Notes:**

- If a Laparoscopic procedure is converted to an Open procedure, the laparoscopic portion will not be
    included as an “Other.” For example, if the primary procedure was a colectomy and was initiated via the
    laparoscopic approach and then a determination was made to convert to an open approach due to
    extensive disease, you would code the open approach as the primary procedure only.
- ACS advises each SCR to discuss and develop an internal process for determining the other procedure
    with their Surgeon Champion. ACS is reluctant to mandate particular internal processes for each
    institution on this issue, but will attempt to assist institutions once internal resources have been involved.


- To signify that a bilateral procedure was performed enter the CPT code as the primary procedure and
    again as an Other or Concurrent Procedure.

**An Other Procedure Notes section is provided for additional comments to be utilized at the site’s discretion. This
allows for further description of the procedure or patient conditions which may have been experienced during
this surgical encounter.**


###### Variable Name: Concurrent Procedures

**Intent of Variable:** To capture concurrent surgical procedures performed by a different surgical team (e.g., under
direction of a different surgical attending) and under the same anesthetic which have CPT® codes different from
that of the Primary procedure. In some cases, additional captured CPT® codes might be analyzed separately from
the primary procedure code. This makes it in the best interest of the program to capture all relevant CPT® codes.

**Definition:** A surgical procedure performed by a different surgical team or surgeon, under the same anesthetic
which has a CPT® code different* from that of the Primary procedure.

*Certain CPT® codes can be billed for a patient more than one time reflecting repeated performance of a particular
procedure. In such cases the codes could be considered different.

**Criteria:**

- Any additional CPT® code is eligible for this variable, regardless of whether it is on the NSQIP CPT® Code
    Inclusion List.

**Options:**

- Enter CPT® Code
- Enter Procedure Description (optional)

**Scenarios to Clarify (Assign Variable):**

- Dr. Smith is a neurosurgeon whose team performs a vertebrectomy/laminectomy and Dr. Doe is a
    neurosurgeon who performs a reconstruction of vertebra, posterior arthrodesis, and posterior segmental
    stabilization using screws/rods. Enter one procedure as the primary procedure and the other as a
    “concurrent” procedure, as two different surgical attending’s performed procedures under the same
    anesthetic.
- Invasive procedures performed at the time of the pripcipal operative procedure
    o Bronchoscopy (not performed by anesthesia)
    o Esophagogastroduodenoscopy (EGD)
    o Ureteral Stent placement

**Scenarios to Clarify (Do Not Assign Variable):**

- Imaging performed during the primary procedure, such as X-ray or CT scan
- Anesthesia Procedures
- Central line placement
- Sheath Placement
- Nerve Monitoring
- Lymph Node Dye Injection
- Transesophageal Echocardiogram (TEE)


**Notes:**

- ACS advises each SCR to discuss and develop an internal process for determining the concurrent surgical
    procedure with their Surgeon Champion. ACS is reluctant to mandate particular internal processes for each
    institution on this issue, but will attempt to assist institutions once internal resources have been involved.
- To signify that a bilateral procedure was performed enter the CPT code as the Primary procedure and again
    as an Other or Concurrent Procedure.

**A Concurrent Procedure Notes section is provided for additional comments to be utilized at the site’s discretion.
This allows for further description of the procedure or patient conditions which may have been experienced
during this surgical encounter.**


## Preop Risk Factors

###### There are differing timeframes for preoperative risk factors. Please be aware of the

###### specific times frames when assigning these variables.

###### Only preoperative information can be utilized to assign preoperative variables; unless

###### otherwise specified by the definition.

###### Exception : In the scenario where an urgent or emergent surgery is performed and

###### the situation does not allow for complete preoperative documentation of a history

###### and physical (H&P), information from the H&P, which was dictated postoperatively

###### but within 48 hours of the primary procedure, may be utilized to assign preoperative

###### variables. Such documentation must describe the patient’s previous medical

###### history. Information derived solely as a result of the primary procedure or

###### established during the postoperative timeframe may not be utilized, unless a

###### particular variable specifically allows it. This guidance resembles current Centers for

###### Medicare and Medicaid (CMS) rules.


#### GENERAL


## Variable Name: Height

**Intent of Variable:** To capture the height of the patient to calculate body mass index (BMI).

**Definition:** The height of a patient.

**Criteria:** Report the patient’s most recent height documented in the medical record in either inches (in) or
centimeters (cm), within the 30 days prior to the primary procedure or at the time the patient is being considered a
candidate for surgery.

**Options:**

- Enter value
- Select centimeters/inches
- Unknown

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**


###### Variable Name: Weight

**Intent of Variable:** To capture the weight of the patient to calculate body mass index (BMI).

**Definition:** The amount a patient weighs.

**Criteria:** Report the patient’s most recent weight documented in the medical record in either pounds (lbs.) or
kilograms (kg), within the 30 days prior to the primary procedure or at the time the patient is being considered a
candidate for surgery.

**Options:**

- Enter value
- Select pounds/kilograms
- Unknown

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**


###### Variable Name: Diabetes Mellitus

**Intent of Variable:** To differentiate three groups of patients with respect to diabetes: those not requiring therapy
or controlled by diet alone, those requiring a non-insulin agent, and those requiring insulin. This should reflect how
the patient is treated on a chronic basis prior to admission, not how they are managed in the hospital immediately
prior to surgery. The diabetic who comes in and is sick, who has been treated with oral agents may need coverage
with a sliding scale. This does not qualify as a diabetic treated with insulin. Diabetes may put a patient at increased
risk for infection, delayed wound healing, renal and cardiac dysfunction.

**Definition:** Diabetes mellitus is a metabolic disorder of the pancreas whereby the individual requires careful
monitoring of diet or _regular_ dosages of exogenous parenteral insulin or a non-insulin anti-diabetic agent to
prevent hyperglycemia/metabolic acidosis.

**Criteria:** Report the treatment regimen of the patient’s **chronic, long-term management (treated > 2 weeks)**
within the 30 days prior to the primary procedure or at the time the patient is being considered a candidate for
surgery.

- **No:** no diagnosis of diabetes or diabetes controlled by diet alone
- **Non-Insulin:** a diagnosis of diabetes requiring therapy with a non-insulin anti-diabetic agent (such as oral
    agents or other non-insulin agents)
- **Insulin:** a diagnosis of diabetes requiring daily insulin therapy

**Options:**

- No
- Non-insulin
- Insulin

**Scenarios to Clarify (Assign Variable):**

- Patients with insulin resistance (e.g., polycystic ovarian syndrome, metabolic syndrome, pre-diabetes)
    that routinely take anti-diabetic agents
- Patients prescribed oral or insulin treatment and are noncompliant

**Scenarios to Clarify (Do Not Assign Variable):**

- Diabetes controlled by diet alone

**Notes:**

- If the patient requires treatment with both non-insulin and insulin, assign insulin.


###### Variable Name: Current Smoker

**Intent of Variable:** To capture a patient who has smoked cigarettes at any point within the 12 months prior to
surgery. The use of cigarettes may have negative cardiopulmonary effects, increase risk for stroke, delay wound
healing, along with increased anesthesia risk and venous thromboembolism (VTE).

**Definition:** A current smoker has smoked cigarettes at any point within the 12 months prior to admission for
surgery. This does not include the use of cigars, pipes, chewing tobacco, marijuana, mechanical /electronic
cigarettes, or hookah.

**Criteria:** Patient has smoked **cigarettes within the 12 months** prior to admission for the primary procedure.

**Options:**

- Yes
- No

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**


###### Variable Name: Dyspnea

**Intent of Variable:** To capture the **usual or typical level of dyspnea** (patient’s baseline). Dyspnea may indicate a
chronic/underlying disease state that compromises a patient’s physiologic status putting them at increased risk for
negative surgical outcomes. The intent is not to include patients solely because of an acute respiratory condition
leading to intubation prior to surgery, but rather to reflect a chronic disease state.

**Definition:** Dyspnea may be symptomatic of numerous disorders that interfere with adequate ventilation or
perfusion of the blood with oxygen and is defined as difficult, painful or labored breathing.

**Criteria:** Characterize the patient's dyspnea status when they were in their **usual state of health** , prior to the onset
of the acute illness, within the 30 days prior to the primary procedure or at the time the patient is being considered
a candidate for surgery.

- **No dyspnea**
- **Dyspnea upon moderate exertion** (e.g., is unable to climb one flight of stairs without shortness of
    breath)
- **Dyspnea at rest** (e.g., cannot complete a sentence without needing to take a breath)

**Options:**

- No
- Moderate exertion
- At rest

**Scenarios to Clarify (Assign Variable):**

- A patient who is prescribed supplemental oxygen and utilizes it on a regular basis would be assigned as
    dyspnea upon moderate exertion unless there is documentation of dyspnea at rest
- If dyspnea is noted but a level is not specified, assign Moderate exertion

**Scenarios to Clarify (Do Not Assign Variable):**

- Hyperventilation
- Obstructive sleep apnea
- Paroxysmal nocturnal dyspnea
- Orthopnea

**Notes:**

- Acute preop dyspnea associated with the acute illness will be captured through other variables like preop
    vent dependence, emergency status or ASA Class. The patient does not need to state that they are
    symptomatic; not all patients are able to verbalize this symptomatology.
- For patients who require oxygen, a patient’s baseline is defined as their status without supplemental
    oxygen


###### Variable Name: Functional Health Status

**Intent of Variable:** To capture the best physical functional status/level of self-care as demonstrated by the patient
prior to the onset of acute illness. This may indicate a chronic/underlying disease state that may impact the
patient’s risk.

**Definition:** Activities of daily living (ADLs) are defined as, ‘the activities usually performed in the course of a normal
day in a person’s life’. ADLs include: bathing, feeding, dressing, toileting, and mobility.

**Criteria:** Report the **best** functional status demonstrated by the patient, within the 30 days prior to the primary
procedure or at the time the patient is being considered a candidate for surgery. Report the level of functional
health status as defined by the following criteria:

- **Independent:** The patient does not require assistance from another person for any activities of daily
    living. This includes a person who is able to function independently with prosthetics, equipment, or
    devices.
- **Partially dependent:** The patient requires some assistance from another person for activities of daily
    living. This includes a person who utilizes prosthetics, equipment, or devices but still requires some
    assistance from another person for ADLs.
- **Totally dependent:** The patient requires total assistance for all activities of daily living.
- **Unknown:** If unable to ascertain the functional status prior to surgery, report as unknown.

**Options:**

- Independent
- Partially dependent
- Totally dependent
- Unknown

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**

- If there is a change in the patient’s functional status (e.g., improvement to worsening) within the 30 days
    prior to surgery, or at the time the patient is being considered a candidate for surgery, report the
    patient’s best functional status.
- All patients with psychiatric illnesses should be evaluated for their ability to function with or without
    assistance with ADLs just as the non-psychiatric patient. For instance, if a patient with schizophrenia is
    able to care for him/herself without the assistance of nursing care, he/she is considered independent.


#### PULMONARY


###### Variable Name: Ventilator Dependent

**Intent of Variable:** To capture a patient who has required ventilator-assisted respirations within 48 hours prior to
the primary procedure. The need for ventilator-assisted respirations may reflect physiologic issues that increase
risk.

**Definition:** The patient requires ventilator-assisted respiration.

**Criteria:** A preoperative patient requiring ventilator-assisted respiration at any time during the **48 hours preceding
the primary procedure.**

**Options:**

- Yes
- No

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

- Treatment of sleep apnea with CPAP or BiPAP

**Notes** :

- The following applies to patients assigned with the postoperative outcome of “On the ventilator >48
    hours”: If the patient meets criteria above for ‘Ventilator Dependent’ **AND** was taken to the operating
    room on ventilator support **AND** the postoperative occurrence of ‘On Ventilator > 48 hours’ is assigned,
    you will need to document **P** resent **A** t **T** ime **O** f **S** urgery ( **PATOS** ) for the postoperative occurrence of ‘On
    Ventilator > 48 hours’.


###### Variable Name: History of Severe COPD

**Intent of Variable:** To capture patients who suffer from severe Chronic Obstructive Pulmonary Disease (COPD).
This may impact the patient’s outcome or ability to recover postoperatively. COPD may have negative
cardiopulmonary effects, end organ dysfunction and anesthesia risks.

**Definition:** “... COPD [emphysema and/or chronic bronchitis/bronchiectasis/ bronchiolitis obliterans organizing
pneumonia (BOOP)] is a progressive disease that makes it hard to breathe. ‘Progressive’ means the disease gets
worse over time. “COPD can cause coughing that produces large amounts of mucus.. ., wheezing, shortness of
breath, chest tightness, and other symptoms” (National Heart Lung and Blood Institute, 2010)^3.

**Criteria:** Medical record must document that there is a historical or current diagnosis of COPD **AND** at least **one** of
the following, within the 30 days prior to the primary procedure or at the time the patient is being considered as a
candidate for surgery:

- Functional disability from COPD (e.g., dyspnea at rest, inability to perform ADLs)
**OR**
- Requires chronic bronchodilator therapy with oral or inhaled agents or other medication specifically
targeted to this disease
**OR**
- Hospitalization at any time in the **past** (can be outside of the 30 day preop timeframe) for treatment of
COPD
**OR**
- An FEV 1 of <75% of predicted on a **prior** (can be outside of the 30 day preop timeframe) pulmonary
function test (PFT)*
**Options:**
- Yes
- No

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

- Patients whose only pulmonary disease is asthma, an acute and chronic inflammatory disease of the
    airways resulting in bronchospasm
- Patients with diffuse interstitial fibrosis, sarcoidosis, or silicosis, Use of PRN bronchodilator therapy does
    not meet criterion of chronic bronchodilator therapy
**Notes:**
- *Utilize post bronchodilator values if available

(^3) _National Heart Lung and Blood Institute_. (2010). Retrieved May 29, 2012 from [http://www.nhlbi.nih.gov/health/health-topics/topics/copd/](http://www.nhlbi.nih.gov/health/health-topics/topics/copd/)


#### HEPATOBILIARY


###### Variable Name: Ascites

**Intent of Variable:** To capture patients with a current fluid accumulation in the abdomen due to advanced liver
disease or malignancy. This may indicate a composite of risks including: malignancy, hemodynamic changes, liver,
kidney and/or cardiopulmonary dysfunction. This may affect wound healing, medication metabolization, and cause
electrolyte imbalances.

**Definition:** The presence of fluid accumulation in the peritoneal cavity.

**Criteria:** Fluid noted on physical examination, abdominal ultrasound, or abdominal CT/MRI, within 30 days prior to
the primary procedure or at the time the patient is being considered as a candidate for surgery. Documentation
**must** also state either active or a history of liver disease (e.g., jaundice, encephalopathy, hepatomegaly, portal
hypertension, liver failure, or spider telangiectasia) to qualify or must state secondary to malignancy (e.g.,
malignant ascites).

**Options:**

- Yes
- No

**Scenarios to Clarify (Assign Variable):**

- Malignant ascites (exclusive of liver disease) due to extensive cancer
- Ascites due to liver disease or malignancy that was drained within 30 days prior to the primary procedure
    or since the patient was considered for surgery

**Scenarios to Clarify (Do Not Assign Variable):**

- Ascites that was first appreciated intraoperatively. Ascites must be noted preoperatively
- Ascites documented as “minimal,” “trace,” or “small amount”

**Notes:**


#### CARDIAC


###### Variable Name: Congestive Heart Failure

**Intent of Variable:** To capture patients with a new diagnosis of congestive heart failure (CHF), or recent
exacerbation of chronic and active CHF, which may decrease their physiologic reserve postoperatively. Effects may
include delayed wound healing, VTE, and severe cardiopulmonary complications.

**Definition:** CHF is the inability of the heart to pump a sufficient quantity of blood to meet the metabolic needs of
the body or a situation where the heart can do so only at increased ventricular filling pressure.

**Criteria:** Newly diagnosed CHF or a diagnosis of chronic and active CHF with current signs or symptoms, in the 30
days prior to the primary procedure or at the time the patient is being considered as a candidate for surgery.

**Options:**

- Yes
- No

**Scenarios to Clarify (Assign Variable):**

- Patients with the presence of a Venticular Assist Device

**Scenarios to Clarify (Do Not Assign Variable):**

- Documentation which indicates that pulmonary edema is not an exacerbation of CHF
- Documentation of an asymptomatic low ejection fraction

**Notes:**
Common CHF manifestations may include:

- Abnormal limitation in exercise tolerance due to dyspnea or fatigue
- Orthopnea (dyspnea when lying supine)
- Paroxysmal nocturnal dyspnea (PND-awakening from sleep with dyspnea)
- Increased jugular venous pressure (JVP)
- Pulmonary rales on physical examination
- Worsening cardiomegaly
- Pulmonary vascular engorgement
- Pulmonary edema in the setting of chronic CHF


###### Variable Name: Hypertension Requiring Medication

**Intent of Variable:** To capture patients with a diagnosis of hypertension severe enough that medication is or should
be prescribed. This condition may impact the patient’s risk for cerebrovascular, renal and cardiac disease.

**Definition: “** Hypertension (HTN) is the term used to describe high blood pressure. Blood pressure is a
measurement of the force against the walls of your arteries as your heart pumps blood through your body. High
blood pressure (hypertension) is when your blood pressure is 140/90 mmHg or above most of the time.”
(MedlinePlus, April 2012)^4.

**Criteria:** The diagnosis of HTN must be documented in the patient’s medical record **and** the condition is severe
enough that it requires antihypertensive medication, within 30 days prior to the primary procedure or at the time
the patient is being considered as a candidate for surgery. The patient must have been receiving or required **long-
term treatment of their chronic hypertension for > 2 weeks.**

**Options:**

- Yes
- No

**Scenarios to Clarify (Assign Variable):**

- Patients who are prescribed antihypertensives and are noncompliant

**Scenarios to Clarify (Do Not Assign Variable):**

- Patients who receive a onetime dose of antihypertensive medication
- HTN controlled by diet alone
- Patients diagnosed with Pulmonary Hypertension

**Notes:**

- Examples of antihypertensive medications include: diuretics, beta blockers, ACE inhibitors, calcium
    channel blockers
- Pulmonary Hypertension without a diagnosis of Systemic Hypertension should not be assigned

(^4) _MedlinePlus._ (2012). Retrieved May 29, 2012 from [http://www.nlm.nih.gov/medlineplus/ency/article/000468.htm](http://www.nlm.nih.gov/medlineplus/ency/article/000468.htm)


#### RENAL


###### Variable Name: Acute Renal Failure

**Intent of Variable:** To capture patients who have demonstrated renal compromise within 24 hours prior to
surgery. This is a unique risk which signifies end organ failure/dysfunction.

**Definition:** A clinical condition associated with rapid decline of kidney function.

**Criteria:** Patient must meet **ONE** of the following scenarios (A or B) within 24 hours prior to the primary procedure:

```
A. An increase in BUN based on two measurements and two creatinine (Cr) results above 3mg/dL. There
must be at minimum two measurements per lab value, the most recent of which must be within 24 hours
prior to the start of the primary procedure; the second must be within 90 days of the primary procedure.
```
```
 Guidance: BUN may also meet criteria if there is an increase within normal range (based on
your hospital’s reference range for BUN)
OR
```
```
B. The surgeon or attending physician or advanced practitioner has documented Acute Renal Failure in the
medical record and the patient demonstrates ONE of the following:
```
1. An increase in BUN based on at least two measurements, _the most recent of which must be within_
    _24 hours prior to the start of the primary procedure; the second must be within 90 days of the_
    _primary procedure_ **and** one creatinine above 3mg/dL, _which must be within 24 hours prior to the_
    _start of the primary procedure._

```
 Guidance: BUN may also meet criteria if there is an increase within normal range (based on
your hospital’s reference range for BUN)
```
```
OR
```
2. Two creatinine results above 3mg/dL, _the most recent of which must be within 24 hours prior to the_
    _start of the primary procedure; the second must be within 90 days of the primary procedure_ **and**
    one abnormal BUN (based on your hospital’s reference range for BUN), _which must be within 24_
    _hours prior to the start of the primary procedure._

**Options:**

- Yes
- No

**Scenarios to Clarify (Assign Variable):**

- Example for criteria A (Patient does not have a diagnosis of acute renal failure):
    o 07/01/2012 13:03 BUN 10, Cr 3.10
    o 07/02/2012 11:23 BUN 15, Cr 3.01
    o 07/02/2012 14:00 OP Date


```
The most recent lab values within 24 hours prior to the primary procedure show an increase in BUN
(although the two measurements are within a “normal” range) and a decrease in Cr; however, since
both Cr results are >3mg/dL; hence, criteria are met to assign Acute Renal Failure.
```
- Example for criteria B1 (Patient has a diagnosis of acute renal failure):
    o 07/01/2012 05:57 BUN 15, Cr 2.85
    o 07/02/2012 02:34 BUN 23, Cr 3.01
    o 07/02/2012 09:00 OP Date

```
The most recent lab values within 24 hours prior to the primary procedure show an increase in BUN, at
least one Cr result >3mg/dL AND there is a diagnosis of acute renal failure; hence, criteria for scenario
B1 are met to assign acute renal failure.
```
- Example for criteria B2 (Patient has a diagnosis of acute renal failure):
    o 07/01/2012 05:57 BUN 14, Cr 3.3
    o 07/02/2012 02:34 BUN 32, Cr 4.0
    o 07/02/2012 09:00 OP Date

```
The most recent lab values within 24 hours prior to the primary procedure show one abnormal BUN
and two Cr results >3mg/dL AND there is also a diagnosis of acute renal failure; hence, criteria for
scenario B2 are met to assign acute renal failure.
```
- Example: If the criteria for A, B1 or B2 are met within 24 hours prior to the primary procedure, and the
    patient subsequently demonstrates improved lab values, assign the variable of acute renal failure.
    Volume resuscitation can give the appearance of transient improvement of the patient’s renal status.
       o 07/01/2012 05:57 BUN 14, Cr 3.3
       o 07/02/2012 02:34 BUN 32, Cr 4.0
       o 07/02/2012 06:38 BUN 10, Cr 2.7 **_(lab values normalized following fluid resuscitation)_**
       o 07/02/2012 09:00 OP Date

```
The first two measurements meet conditions for criteria A for assigning acute renal failure (one
measurement of lab values within 24 hours prior to the primary procedure show an increase in BUN
and two Cr results >3mg/dL); however, subsequent lab values within 24 hours prior to the
primary procedure show an improvement, criteria for scenario A are already met in the first two
measurements to assign acute renal failure.
```
**Scenarios to Clarify (Do Not Assign Variable):**

- Example for criteria A (Patient does not have a diagnosis of acute renal failure):
    o 07/01/2012 05:57 BUN 62, Cr 3.46
    o 07/02/2012 02:34 BUN 57, Cr 3.25
    o 07/02/2012 09:00 OP Date

```
Although the most recent lab values are within the 24 hours prior to the primary procedure and both Cr
results are >3mg/dl, there is a decrease in BUN; accordingly, criteria are not met to assign ARF.
```
- Example for criteria B1: Patient has a diagnosis of acute renal failure:


```
o 07/01/2012 05:57 BUN 40, Cr 3.01
o 07/02/2012 02:34 BUN 35, Cr 3.0
o 07/02/2012 09:00 OP Date
```
```
Although there is a diagnosis of acute renal failure, and the most recent lab values are within the 24
hours prior to the primary procedure, there is a decrease in BUN and Cr is not >3mg/dL within 24 hours
of the primary procedure; accordingly, criteria are not met to assign acute renal failure.
```
- Example for criteria B2: Patient has a diagnosis of acute renal failure:
    o 07/01/2012 05:57 BUN 16, Cr 3.00
    o 07/02/2012 02:34 BUN 14, Cr 3.17
    o 07/02/2012 09:00 OP Date

```
Although there is a diagnosis of acute renal failure, and the most recent lab values are within the 24
hours prior to the primary procedure and there is a decrease in BUN and only one Cr >3mg/dL;
accordingly, criteria is not met to assign acute renal failure.
```
**Notes:**


###### Variable Name: Currently Requiring/On Dialysis

**Intent of Variable:** To capture patients who have demonstrated renal compromise severe enough to require
dialysis within two weeks prior to surgery. This would indicate end organ failure/dysfunction and may cause
physiologic changes such as electrolyte imbalances and metabolic/hematologic abnormalities.

**Definition:** A clinical condition associated with the decline of kidney function severe enough requiring dialysis.

**Criteria:** Acute or chronic renal failure requiring treatment with peritoneal dialysis, hemodialysis, hemofiltration,
hemodiafiltration, or ultrafiltration, within **two weeks prior to the primary procedure.** The medical record must
document that such a treatment was indicated.

**Options:**

- Yes
- No

**Scenarios to Clarify (Assign Variable):**

- A patient requires dialysis, but refuses it
- A patient whose physical condition is documented in the medical record as warranting dialysis
    preoperatively and is unable to undergo dialysis due to the need for surgery
- A dialysis catheter that is placed during the primary procedure and used for dialysis or filtration within 14
    days following placement; this reflects a situation where dialysis was indicated prior to surgery.

**Scenarios to Clarify (Do Not Assign Variable):**

- A dialysis catheter that is placed during the primary procedure but not used for dialysis or filtration within
    14 days following placement; this reflects a situation where dialysis was not indicated prior to surgery

**Notes:**


#### NUTRITIONAL/IMMUNE/ONCOLOGY/OTHER


###### Variable Name: Disseminated Cancer

**Intent of Variable:** To capture patients with advanced malignancy reflecting serious physiologic compromise. In
this situation, there are a multitude of risks related to the progression of cancer. Some types of cancer, even
though metastatic or disseminated, might still be considered to have minimal acute physiologic risk.

**Definition:** Primary cancer that has metastasized to a major organ or is otherwise disseminated and is being
actively treated or otherwise reflects high severity per criteria below.

**Criteria** : The patient has a primary cancer that has metastasized or disseminated to a major organ **AND** the patient
also meets **AT LEAST ONE** of the following criteria:

- The patient has received active treatment for the cancer within one year of their ACS NSQIP assessed
    procedure surgery date. If the ACS NSQIP assessed surgical procedure is the treatment for the primary or
    metastatic cancer, assign disseminated cancer to the case.
- The extent of disease is first appreciated at the time of the surgical procedure in question.
- The patient has elected not to receive treatment for the metastatic disease, but such treatment was
    indicated.
- The patient’s metastatic cancer has been deemed untreatable.
- Information is obtained within 30 days following the primary procedure indicating disseminated cancer
    was present at the time of the primary procedure.

**Options:**

- Yes
- No

**Scenarios to Clarify (Assign Variable):**

- Report the following cancers as Disseminated Cancer: Acute Lymphocytic Leukemia (ALL), Acute
    Myelogenous Leukemia (AML), and Stage IV Lymphoma
- A patient with primary breast cancer with positive nodes in the axilla, liver metastases and is also
    receiving chemotherapy at the time of the assessed ACS NSQIP surgical procedure
- A patient with colon cancer with liver metastasis and/or peritoneal seeding with tumor, who received
    their last dose of chemotherapy and radiation therapy 2 months prior to their ACS NSQIP assessed
    procedure
- A patient with preoperative Stage III colon cancer is admitted for a colectomy. Upon entering the
    abdomen the surgeon identifies cancer which has spread to the surrounding organs
- A patient with a history of Stage IV Lymphoma who received their second round of chemotherapy two
    months prior to surgery
- Cancer treatments include not only chemotherapy and radiation therapy, but also surgery and hormone
    therapy


**Scenarios to Clarify (Do Not Assign Variable):**

- Cancers that have only metastasized to lymph nodes
- Chronic Lymphocytic Leukemia (CLL), Chronic Myelogenous Leukemia (CML), Lymphomas Stages I - III
- Multiple Myeloma
- A patient with a primary breast cancer with disease extent limited to positive lymph nodes in the axilla
- A patient with colon cancer and no positive lymph nodes or distant metastasis
- A patient with colon cancer and several local lymph nodes positive for tumor, but no other evidence of
    metastatic disease
- A patient with adenocarcinoma of the prostate confined to the capsule
- A patient with prostate cancer that extends through the capsule of the prostate only
- A patient with prostate cancer with bony metastasis who received their last dose of chemotherapy 14
    months ago
- A patient with a history of Stage IV Lymphoma who is now without evidence of disease since finishing
    chemo six years ago

**Notes:**

- Common sites of metastasis include: brain, lung, liver, meninges, abdomen, peritoneum, pleura, and
    bone.
- Examples of cancer treatments include, but are not limited to chemotherapy, radiation therapy, hormone
    therapy and surgery.


###### Variable Name: Open Wound

**Intent of Variable:** To capture patients with an open wound in the skin which may place them at increased risk for
infection and may indicate an underlying disease state. The intent is not to capture simple, uncomplicated, acute
cuts, abrasions, or skin rashes.

**Definition:** An open wound is a breach in the integrity of the skin or separation of skin edges and includes open
surgical wounds, with or without cellulitis or purulent exudate.

**Criteria:** Preoperative evidence of a documented open wound at the time of the primary procedure.

**Options:**

- Yes
- No

**Scenarios to Clarify (Assign Variable):**

- Open drains currently in place and placed during a previous procedure should be considered an open
    wound ( e.g., Penrose drains)
- Open wounds currently undergoing dressing changes or with negative pressure wound devices (e.g.,
    wound vacs)
- Any abnormal passageway leading from an internal organ (e.g., intestinal tract) to the surface of the body
    / skin (e.g., enterocutaneous fistula [ECF])

**Scenarios to Clarify (Do Not Assign Variable):**

- This does not include osteomyelitis or localized abscesses that have not broken through the skin
- An ostomy would not be considered an open wound
- A scabbed over wound with or without drainage
- A minor wound (break in skin) smaller than 2 cm
- Oral sores
- A tracheostomy would not be considered an open wound

**Notes:**


###### Variable Name: Steroid/Immunosuppressant for a Chronic Condition

**Intent of Variable:** To capture patients who are receiving long-term pharmaceutical immunosuppressants which
may lead to delayed wound healing, postoperative infection, and other effects. A short immunosuppressant course,
one-time pulse or short taper would not qualify. Long-interval injections of long-acting agents (e.g., monthly) that
are part of an ongoing regimen would qualify.

**Definition:** Corticosteroids and other immunosuppressants are utilized to decrease the body’s inflammatory
response and can inhibit various portions of the immune system.

**Criteria:** Patient has required the regular administration of oral or parenteral corticosteroid medications or
immunosuppressant medications, for a chronic medical condition, within the 30 days prior to the primary
procedure. A one-time pulse, limited short course, or a taper of less than 10 days duration **would not qualify**.
Long-interval injections of long-acting agents (e.g., monthly) that are part of an ongoing regimen **would** qualify.

**Options:**

- Yes
- No

**Scenarios to Clarify (Assign Variable):**

- Patient has a diagnosis of Crohn’s Disease and receives a dose of Infliximab 7 weeks prior to the primary
    procedure and has an active order to receive one dose of Infliximab every 8 weeks
- Corticosteriod therapy of 10 cumulative days or greater in the 30 days prior to surgery. The days do not
    need to be consecutive

**Scenarios to Clarify (Do Not Assign Variable):**

- Topical corticosteroids applied to the skin or corticosteroids administered by inhalation or rectally
- Short course steroids, pulse or taper (less than 10 days duration) in the 30 days prior to surgery
    o ‘P ulse dose’ is intravenous administration of a high dose of steroids given over a short period of
       time or intermittently
- Chemotherapy alone does not meet criteria (while these medications may have immunosuppressant
    properties, these medications are not classified as steroids or immunosuppressants)

**Notes:**

- Examples of corticosteroid medications include, but are not limited to Prednisone and Decadron.
- Examples of chronic medical conditions include, but are not limited to: COPD, asthma, rheumatologic
    disease, rheumatoid arthritis, and inflammatory bowel disease
- Examples of patients who may take immunosuppressant medications include those on chemotherapy,
    transplant patients or patients with chronic inflammatory conditions
- Drugs prescribed to treat HIV would not be assigned unless they are classified as Steroids or
    Immunosuppressants


```
Immunosuppre ssant medications may include:*
```
```
Brand Generic
CellCept Mycophenolate Mofetil
Enbrel Etanercept
Humira Adalimumab
Imuran Azathioprine
Neoral Cyclosporine
Prograf Tacrolimus
Rapamune Sirolimus
Remicade Infliximab
Sandimmune Cyclosporine
Tysabri Natalizumab
Rheumatrex Methotrexate
Cimzia Certolizumab Pegol
*This list is NOT inclusive.
```

###### Variable Name: > 10% Loss of Body Weight

**Intent of Variable:** To capture patients with an unintentional weight loss which may indicate nutritional imbalances
related to underlying disease.

**Definition:** A substantial unintentional drop in weight.

**Criteria:** A greater than 10% decrease in body weight in the **_six month interval immediately preceding the
primary procedure_** manifested by:

- Serial weights in the chart; or
- Reported by the patient; or
- Evidenced by change in clothing size; or
- Documentation of cachexia

**Options:**

- Yes
- No

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

- Patients who have intentionally lost weight as part of a weight reduction program
- Patients who experience weight loss due to bariatric surgery

**Notes:**

- Calculation Guidance:
    o Current weight = 216lbs; six months prior weight to surgery = 238lbs.
    o 238 – 216 = 22; total weight loss = 22lbs.
    o 10% of 238 = 23.8
    o To assign variable weight loss must be > 23.8 lbs.
    o Since weight loss (22lbs.) is < 23.8lbs., the variable would not be assigned
    o Always use the weight closest to the primary procedure for comparison with the highest weight
       within the preceding six months


###### Variable Name: Bleeding Disorders

**Intent of Variable:** To capture patients with an increased risk for bleeding due to an underlying hematologic
disorder or chronic anticoagulation. This may indicate a greater need for intra/postop transfusion, and might also
affect wound healing and other complications.

**Definition:** Any chronic/persistent/active condition that places the patient at risk for excessive bleeding (e.g.,

vitamin K deficiency, hemophilia, thrombocytopenia, chronic anticoagulation therapy that has not been
discontinued prior to surgery).

**Criteria:** Documented diagnosis in the medical record of a chronic/persistent/active hematologic disorder **or** the
administration of medication (anticoagulants, antiplatelet agents other than aspirin, thrombin inhibitors,

thrombolytic agents) that interferes with blood clotting thereby predisposing the patient to excessive bleeding.

```
o Diagnosis of a chronic/persistent/active hematologic disorder: There must be a diagnosis of a
hematologic disorder in the medical record AND the condition must be active at the time of the
primary procedure or at the time the patient is considered a candidate for surgery. Abnormal lab
values, based on your hospital’s reference range, may be utilized to verify/confirm an active bleeding
disorder, in conjunction with an existing medical diagnosis.
```
```
o Administration of Medication :
Below is a non-exhaustive list of medications that can affect the patient’s risk for bleeding. Please
utilize the associated time frames for discontinuation of medication to determine whether the patient
can be considered OFF this medicine at the time of surgery. The time frames are up to and including
the day or hour listed. If there is no documentation of discontinuation of medication, answer “Yes” for
bleeding disorder. Do not utilize lab values to determine the discontinuation of a medication.
```
**Options:**

- Yes
- No

**Scenarios to Clarify (Assign Variable):**

- Active heparin-induced thrombocytopenia (HIT)
- Patient has a past medical history of thrombocytopenia and a low platelet count (below your hospital’s
    normal reference range) at the time of the primary procedure or at the time the patient is considered a
    candidate for surgery
- Patients with a history of Von Willebrand disease.


**Scenarios to Clarify (Do Not Assign Variable):**

- Patient on chronic aspirin therapy
- Patient on Nonsteroidal Anti-inflammatory Drugs (NSAIDs)
- A patient with a history/diagnosis of sickle cell anemia alone
- When medications are prescribed for prophylactic use, for the primary procedure only Patient with a
    history of HIT in the past which is not deemed active

```
Anticoagulants
Brand Name Generic Stop before procedure time
Arixtra Fondaparinux 4 days
Coumadin Warfarin 4 days
Fragmin Dalteparin 24 hours
Heparin – standard or unfractionated 6 hours
Heparin- Low molecular weight 24 hours
Lovenox Enoxaparin 24 hours
Pentasaccaride 4 days
APC 12 hours
Ximelagatran 24 hours
Trental Pentoxifylline 24 hours
Xarelto Rivaroxaban 24 hours
Eliquis Apixaban 48 hours
```
```
Antiplatelet Agents
Brand Name Generic Stop before procedure time
Aggrastat Tirofiban 12 hours
Aggrenox ASA/Dipyridamole 48 hours
Agrylin Anagrelide HCL 3 days
Integrilin Eptifibatide 12 hours
Persantine Dipyridamole 48 hours
Plavix Clopidogrel 5 days
Pletal Cilostazol 2 - 4 days
ReoPro Abciximab 96 hours
Ticlid Ticlopidine 10 days
Effient Prasugrel 7 days
Brilinta Ticagrelor 5 days
Thrombin Inhibitors
Brand Name Generic Stop before procedure time
Angiomax Bivalirudin 8 hours
Argatroban, Novastan Argatroban 4 hours
Refludan Lepirudin, Hirudin 8 hours
Xigris Drotrecogin alpha 6 hours
Pradaxa Dabigatran 5 days
```

```
Thrombolytic Agents
Brand Name Generic Stop before procedure time
Activase Alteplase 4 hours
Retavase Reteplase 4 hours
THKase Tenecteplase 8 hours
Streptase, kabikinase Streptokinase 24 hours
Alteplase tPA 40 hours
```
**Notes:**


###### Variable Name: RBC Transfusions

**Intent of Variable:** To capture patients who have received a preop blood transfusion. This may indicate an
underlying disease process or deficiency that may compromise the patient’s overall surgical outcome.

**Definition:** Preoperative blood loss or anemia necessitating transfusion of whole blood/packed red blood cells.

**Criteria:** Preoperative loss of blood or anemia necessitating any transfusion (minimum of 1 unit) of whole
blood/packed red blood cells initiated during the 72 hours prior to the primary procedure surgery start time,
including any blood transfused in the emergency room.

**Options:**

- Yes
- No

**Scenarios to Clarify (Assign Variable):**

- Transfusions of RBC/PRBC

**Scenarios to Clarify (Do Not Assign Variable):**

- Transfusions of fresh frozen plasma (FFP), platelets, or volume expanders (e.g., crystalloids or colloids)

**Notes:**


###### Variable Name: SIRS/Sepsis/Septic shock

**Intent of Variable:** The intent is to capture the patient population, whose physiology is compromised by an ongoing
inflammatory or infectious process, thereby increasing the patient’s risk of complications during or after surgery.

**Definition** : Sepsis takes a variety of forms and spans from relatively mild physiologic abnormalities to septic shock.

```
SIRS (Systemic Inflammatory Response Syndrome): A widespread inflammatory response to any of a
variety of severe clinical insults.
```
```
Sepsis : Sepsis is the systemic response to infection; it can be thought of as SIRS caused by infection.
```
```
Septic Shock: Sepsis is considered severe when it is associated with organ and/or circulatory dysfunction.
```
**Criteria:** Report the **most significant** level (A, B, or C) using the criteria below: Septic shock is more severe than
sepsis. Sepsis is more severe than SIRS. Criteria must be noted **within 48 hours prior to the primary procedure** :

```
A. SIRS:
Report this variable if the patient has at least TWO of the following five clinical signs and symptoms of SIRS :
```
1. Temp >38 oC (100.4 oF) or < 36 oC (96.8 oF)
2. HR >90 bpm
3. RR >20 breaths/min or PaCO 2 <32 mmHg (<4.3 kPa)
4. WBC >12,000 cell/mm^3 , <4000 cells/mm^3 , or >10% immature (band) forms
5. Anion gap acidosis: this is defined by either: (check with your Lab on calculation)
    A. [Na + K] – [Cl + HCO 3 (or serum CO 2 )]. If this number is greater than 16, then an anion gap
       acidosis is present
    B. Na – [Cl + HCO 3 (or serum CO 2 )]. If this number is greater than 12, then an anion gap acidosis
       is present

```
B. Sepsis :
Report this variable if the patient meets criteria to assign SIRS as listed above AND meets either Scenario 1
or Scenario 2:
```
```
Scenario 1 : One of the following:
A. Positive blood culture
B. Clinical documentation of purulence or positive culture from any site for which there is
correlating physician or advanced practitioner‘s documentation that the site was
thought to be the acute cause of the septic picture
```
```
OR
```

```
Scenario 2: Suspected preoperative clinical condition of infection, or bowel infarction, which leads to
the surgical procedure. The findings during the primary procedure must confirm this
suspected diagnosis with ONE OR MORE of the following:
A. Confirmed ischemic/infarcted bowel (for instance, requiring resection)
B. Purulence in the operative site
C. Enteric/gastric contents in the operative site
D. Positive intraoperative cultures
```
```
C. Septic Shock: Report this variable if the patient meets both of the following:
```
1. Sepsis criteria (B) above

```
AND
```
2. Has documented organ and/or circulatory dysfunction.
    o Examples of organ dysfunction include: oliguria, acute alteration in mental status, acute
       respiratory distress.
    o Examples of circulatory dysfunction include: hypotension with the requirement of inotropic
       or vasopressor agents.
**Options:**
- None
- SIRS
- Sepsis
- Septic sh ock

**Scenarios to Clarify (Assign Variable):**

- The presence of pneumatosis along with the presence of SIRS.

**Scenarios to Clarify (Do Not Assign Variable):**

- Patient meets SIRS criteria; however, they have only a positive culture from a chronic leg wound, which is
    otherwise unchanged in its chronic appearance. Sepsis would not be assigned, but SIRS would be
    assigned
- Cardiogenic, neurogenic, distributive or hypovolemic shock in the absence of meeting above criteria
- In cases where there is a documented explanation or evidence that the criteria being reviewed for SIRS
    (i.e. HR, RR, Temp) are likely due to a cause other than an inflammatory or infectious process, SIRS should
    not be assigned. For instance, preoperatively a patient’s heart rate and respiratory rate are elevated.
    Her WBC, temperature, and anion gap were all normal and there is no other evidence of infection.
    Nursing and physician documentation state the patient is anxious and teary-eyed about her diagnosis and
    concern for her family. As there is no evidence of an ongoing inflammatory process, it is highly unlikely
    that her elevated heart rate and respiratory rate are due to SIRS and are more likely due to anxiety.
    Therefore, this case will not meet SIRS criteria.
- In instances where an intraoperative event occurred (e.g. enterotomy, iatrogenic injury) documentation
    of enteric/gastric contents in the operative site cannot be utilized to assign pre-operative sepsis or septic
    shock.

**Notes:**


- **Sepsis PATOS Reminder:** The following applies to the patients who have sepsis as a postoperative
    outcome: if preoperative data are highly suggestive or suspicious of Sepsis being present at the time of
    surgery, you will need to document **P** resent **A** t **T** ime **O** f **S** urgery ( **PATOS** ) under the postoperative
    occurrence for sepsis. If the record indicates that sepsis was present at some point preoperatively but
    fully and definitively resolved prior to the time of surgery, then PATOS should not be assigned.
- **Sepsis PATOS Reminder** : If sepsis is noted as a postoperative outcome, select YES (for PATOS) if
    preoperative data are highly suggestive or suspicious of Sepsis **OR** the more severe level of Septic Shock
    is present at the time of surgery. If the record indicated that Sepsis **OR** the more severe level of Septic
    Shock was present at some point preoperatively but fully and definitively resolved prior to the time of
    surgery, then PATOS should not be assigned.
- **Septic Shock PATOS Reminder:** The following applies to the patients who have Septic Shock as a
    postoperative outcome: if preoperative data are highly suggestive or suspicious of Septic Shock being
    present at the time of surgery, you will need to document **P** resent **A** t **T** ime **O** f **S** urgery ( **PATOS** ) under
    postoperative occurrence for septic shock. If the record indicates that septic shock was present at some
    point preoperatively but fully and definitively resolved prior to the time of surgery, then PATOS should
    not be assigned.
- A positive fungal result would meet criteria as a positive culture.


## Preop Labs


###### Variable Name: Preoperative Lab Value Information

**Intent of Variable:** To capture patients with preoperative lab variances. Altered lab values may indicate an
underlying disease process/state that may affect surgical outcomes

**Definition:** Diagnostic blood tests performed to evaluate a patient’s physical status prior to the surgical visit or
surgical procedure.

**Criteria:** All of the following preoperative lab values are to be reported if they are drawn within 90 days prior to the
primary procedure. Report the lab value drawn closest to the documented primary procedure surgery start date
and time. Values below are provided in American units (A) and International Units (I).

- Serum Sodium (Na) (mEq/L) A (mmol/L) I
- Blood Urea Nitrogen (BUN) (mg/dL) A, (mmol/L) I
- Serum Creatinine (Cr) (mg/dL)A (μmol/L) I
- Albumin (Alb) (g/dL) A (g/L) I
- Total Bilirubin (TB)(mg/dL) A (μmol/L) I
- Aspartate Transaminase (AST) / Serum Glutamic-Oxaloacetic Transaminase (SGOT) (U/L) A,I
- Alkaline Phosphatase (Alk Phos) (U/L) A,I
- White Blood Cell Count (WBC) (K/mm3)A,I
- Hematocrit (Hct) (%)A,(decimal)I
- Platelets (Plt) (K/cumm)
- International Normalized Ratio (INR) (unitless ratio)A,I
- Partial Thromboplastin Time (PTT) (seconds)A,I

**Options:**

- Enter value
- Enter date (mm/dd/yyyy)
- Unknown

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**

- Report the lab value drawn closest to the documented Procedure/Surgery Start date and time (PST)
- If you have a value greater than or less than symbol with a numeric lab value, enter the numeric value
    only, as the system will not capture symbols. For example, if a resulted value is >4 or <4 enter the value
    of “4” in the space provided.
- Decimals can be recorded


## Postop Occurrences

###### Guidance: A postoperative occurrence must be reported if it presents within 30 days

###### following the primary procedure AND meets any of the corresponding variable criteria.

###### Each day comprising this 30 day postop period is commonly referred to as a p ost o p d ay or

###### POD. The 30-day postop period begins the date the patient’s surgery ends. This date is

###### considered postop day (POD) “0”, the next day POD 1, etc.

###### This section includes both variables and additional guidance


###### Additional Guidance: Present at Time of Surgery (PATOS)

**Intent:** Present at the time of surgery (PATOS) modifiers preclude the assigned postoperative event from being
counted as a postoperative occurrence in modeling.

**Definition:** PATOS captures a condition or diagnosis that the patient has at the time of the start of or during the
index surgical procedure (in other words, it is present preoperatively). Included conditions or diagnoses are limited
to the following:

- Wound Occurrence: superficial, deep, organ/space
- Pneumonia
- On Ventilator > 48 hours
- UTI
- Sepsis
- Septic Shock

**Criteria:** The case must meet the following criteria, A **AND** B below:

```
A. The corresponding postoperative occurrence is assigned
```
```
AND
```
```
B. The case meets the PATOS criteria for inclusion as detailed in the criteria section specific to each of
these occurrences.
```
**Notes:**

- PATOS does not apply if there is a period of wellness between the time of this preoperative condition
    and surgery.
- PATOS criteria are frequently less stringent than criteria for a preoperative risk factor or postoperative
    occurrence. This means at times PATOS can be assigned to a postoperative occurrence despite the fact
    that criteria for a preoperative risk factor may not be met.


#### WOUND OCCURRENCES


###### Variable Name: Superficial Incisional SSI

**Intent of Variable:** To capture the occurrence of infection that does not meet the more severe criteria of deep
incisional SSI or organ/space SSI.

**Definition:** Superficial Incisional SSI is an infection that involves only skin or subcutaneous tissue of the surgical
incision.

**Criteria:** An infection that occurs within 30 days after the primary procedure **AND** the infection involves only skin or
subcutaneous tissue of the incision **AND** at least **ONE** of the following:

```
A. Purulent drainage, with or without laboratory confirmation, from the superficial incision
```
```
B. Organisms isolated from an aseptically obtained culture of fluid or tissue from the superficial
incision
```
```
C. Superficial incision is deliberately opened by the surgeon (see note below)
```
```
AND
```
```
At least one of the following signs or symptoms of infection:
o pain or tenderness
o localized swelling
o redness
o heat
```
```
If the patient meets criterion C and the surgical incision is cultured, a negative culture result would
exclude the assignment of Superficial SSI based on criterion C only.
```
```
NOTE : Please also refer to Appendix H. Superficial Incisional SSI Algorithm posted to the Resource
Portal,Program Resources Tab, ACS NSQIP Operations Manual, Appendix H for additional guidance
in assigning a Superficial SSI to a case utilizing criterion C.
```
```
D. Diagnosis of superficial incisional SSI by the physician or advanced practitioner
```
**Options:**

- Select “Superficial incisional SSI” from the dropdown menu
- Enter date (mm/dd/yyyy)
- Comments (optional)

**Scenarios to clarify (Assign Variable):**

- Superficial SSI which occurs at a drain site, in which the drain was placed during the primary procedure
- If patient meets criteria A or D, a negative culture of the surgical incision will not affect the assignment of
    this occurrence.

**Scenarios to clarify (Do Not Assign Variable):**


- Stitch abscess (minimal inflammation and discharge confined to the points of suture penetration)
- Infected burn wound
- Incisional SSI that extends into the fascia and muscle layers (see Deep Incisional SSI)
- If wound closure for the primary procedure is documented as “superficial layers are left open” or “no
    layers closed”
- Report infection that involves both superficial and deep incision sites as Deep Incisional SSI
- A diagnosis of "cellulitis" alone does not meet criteria to assign a Superficial Incisional SSI if this is in
    reference to an inflammatory response at the surgical site.
       o If cellulitis is treated with antibiotics this would be considered a diagnosis of an infection
- Diagnosis of superficial vaginitis, after vaginal surgery would not meet criterion D
- Diagnosis of superficial oral thrush after oral surgery would not meet criterion D

**Notes:**

- Only SSIs at the incision site of the primary procedure should be assessed. Incision sites for “other” or
    “concurrent” procedures, if they are in distinctly different anatomical sites should not be assessed. If
    there is question as to whether or not an incision site was an integral portion of the primary procedure,
    include this site in your SSI assessment. Please note: a single primary procedure can have more than one
    incision.
- Criteria will be assigned when modifying terms such as “possible”, “probable”, “evolving”, “highly
    suspicious” or “suggestive” are used to describe an infection, in conjunction with otherwise meeting
    criteria.
- A positive fungal result would meet criteria as a positive culture
- A Gram Stain result is not considered a culture and cannot be utilized as criterion to assign this post-
    operative occurrence.
- When bilateral procedures are performed (e.g. bilateral mastectomy, TKA), both sides need to be
    assessed for occurrences even if the CPT code for the primary procedure represents only one side.
- Can be assigned multiple times within the 30 day postop period each time criteria is met


###### Variable Name: Superficial Incisional SSI – PATOS

**Intent of Variable:** To identify patients who enter the operating room with evidence or suspicion of an existing
superficial infection at the surgical site. Present at the time of surgery (PATOS) modifiers preclude the assigned
postoperative event from being counted as a postoperative occurrence in modeling.

**Definition:** Evidence/suspicion of an active superficial infection (e.g., skin / subcutaneous) noted at the time the
patient enters the OR or intraoperatively for the primary procedure.

**Criteria:** The case must meet the following criteria, A **AND** B below:

```
A. Superficial incisional SSI is assigned as a postoperative occurrence
```
```
AND
```
```
B. Evidence or suspicion of a superficial infection found at the intended surgical site. This must be noted
preoperatively or found intraoperatively at the surgical site and may include an open wound, cellulitis
(erythema, tenderness and/or swelling), or wound infection.
```
**Options:**

- Yes
- No
- Comments (optional)

**Scenarios to clarify (Assign Variable):**

- A postop superficial infection is assigned intraoperatively during the surgical “time out”, cellulitis is
    noted at the intended surgical site prior to incision

**Scenarios to clarify (Do Not Assign Variable):**

- If a superficial SSI has not been assigned as a postop occurrence

**Notes:**

- If a Superficial Incisional SSI is assigned as a postoperative occurrence -- only Superficial Incisional SSI
    PATOS can be assigned if the patient meets criteria for Superficial Incisional PATOS **[Cannot assign Deep**
    **Incisional or Organ/Space PATOS unless the corresponding postoperative occurrence is assigned]**
- PATOS criteria are frequently less stringent than criteria for a preoperative risk factor or postoperative
    occurrence. This means at times PATOS can be assigned to a postoperative occurrence despite the fact
    that criteria for a preoperative risk factor may not be met.


###### Variable Name: Deep Incisional SSI

**Intent of Variable:** To capture the occurrence of infection that does not meet the criteria of Superficial Incisional
SSI or Organ/Space SSI. These infections are typically more severe than the superficial SSI category.

**Definition:** Deep Incisional SSI is an infection which involves deep soft tissues. Deep soft tissues are typically any
tissue beneath skin and immediate subcutaneous fat, for example fascial and muscle layers.

**Criteria:** An infection that occurs at the surgical site within 30 days after the primary procedure **AND** involves deep
soft tissues **AND** at least **ONE** of the following:

```
A. Purulent drainage from the deep incision but not from the organ/space component of the surgical
site
```
```
B. A deep incision spontaneously dehisces or is deliberately opened by a surgeon when the patient has
at least one of the following signs or symptoms: fever (> 38⁰ C), localized pain, or tenderness, unless
the site is culture-negative
```
```
C. An abscess or other evidence of infection involving the deep incision is found on direct examination,
during reoperation, or by histopathologic or radiologic examination
```
```
D. Diagnosis of a deep incision SSI by a physician or advanced practitioner
```
**Options:**

- Select “Deep incisional SSI” from the dropdown menu
- Enter date (mm/dd/yyyy)
- Comments (optional)

**Scenarios to clarify (Assign Variable):**

- Report an infection that involves both superficial and deep incision sites as Deep Incisional SSI
- Diagnosis of pharyngitis in association with purulent drainage after oral surgery

**Scenarios to clarify (Do Not Assign Variable):**

- Refer to superficial SSI variable for further clarification regarding superficial vaginitis and pharyngitis

**Notes:**

- Only an SSI at the incision site of the primary procedure should only be assessed. Incision sites for
    “other” or “concurrent” procedures, if they are in distinctly different anatomical sites should not be
    assessed. If there is question as to whether or not an incision site was an integral portion of the primary
    procedure, include this site in your SSI assessment.
- Criteria will be assigned when modifying terms such as “possible”, “probable”, “evolving”, “highly
    suspicious” or “suggestive” are used to describe an infection, in conjunction with otherwise meeting
    criteria. An SSI can only be assigned at or below the level of closure


- A positive fungal result would meet criteria as a positive culture.
- Can be assigned multiple times within the 30 day postop period each time criteria is met
- When bilateral procedures are performed (e.g. bilateral mastectomy, TKA), both sides need to be
    assessed for occurrences even if the CPT code for the primary procedure represents only one side.


###### Variable Name: Deep Incisional SSI – PATOS

**Intent of Variable:** To identify patients who enter the operating room with evidence or suspicion of a deep
infection at the surgical site. Present at the time of surgery (PATOS) modifiers preclude the assigned postoperative
event from being counted as a postoperative occurrence in modeling.

**Definition:** Evidence/suspicion of an active deep layer infection (e.g., muscle and fascial layers) noted at the time
the patient enters the OR or intraoperatively for the primary procedure.

**Criteria:** The case must meet the following criteria, A **AND** B below:

```
A. Deep incisional SSI is assigned as a postoperative occurrence
```
```
AND
```
```
B. Evidence or suspicion of a deep infection (e.g., muscle and fascial layers) found at the intended
surgical site. This must be noted preoperatively or found intraoperatively at the surgical site and
may include an open wound, cellulitis (erythema, tenderness AND swelling), or wound infection.
```
**Options:**

- Yes
- No
- Comments (optional)

**Scenarios to clarify (Assign Variable):**

-

**Scenarios to clarify (Do Not Assign Variable):**

- Deep incisional SSI has not been assigned as a postop occurrence
- Iatrogenic injuries that occur during the primary procedure with no other evidence of infection

**Notes:**

- If a Deep Incisional SSI is assigned as a postoperative occurrence, then -- only Deep Incisional SSI PATOS
    can be assigned if the patient meets criteria for Deep Incisional SSI PATOS **[Cannot assign Superficial or**
    **Organ/Space PATOS]**
- PATOS criteria are frequently less stringent than criteria for a preoperative risk factor or postoperative
    occurrence. This means at times PATOS can be assigned to a postoperative occurrence despite the fact
    that criteria for a preoperative risk factor may not be met.
- In instances where criteria for deep SSI was met due to an intraoperative event (e.g., iatrogenic injury)
    PATOS would not be assigned


###### Variable Name: Organ/Space SSI

**Intent of Variable:** To capture the occurrence of infection that does not meet the criteria of Superficial Incisional
SSI or Deep Incisional SSI. This category of infection is typically the most severe and is more likely to require
procedural intervention.

**Definition:** Organ/Space SSI is an infection that involves any part of the anatomy (e.g., organs or spaces), other
than the incision, which was opened or manipulated during an operation.

**Criteria:** An infection that occurs within 30 days after the primary procedure **AND** involves any of the anatomy
(e.g., organs or spaces), other than the incision, which was opened or manipulated during the operation **AND** at
least **ONE** of the following:

```
A. Purulent drainage from a drain that is placed through a stab wound into the organ/space.
```
```
B. Organisms isolated from an aseptically obtained culture of fluid or tissue in the organ/space
```
```
C. An abscess or other evidence of infection involving the organ/space that is found on direct
examination, during reoperation, or by histopathologic or radiologic examination. (Please see note
below)
```
```
NOTE : If criterion C is met, please also refer to Appendix H. Organ/Space SSI Algorithm posted to the
Resource Portal, Program Resources Tab, ACS NSQIP Operations Manual, Appendix H for additional
guidance in assigning an Organ/Space SSI to a case.
```
```
D. Diagnosis of an organ/space SSI by a physician or advanced practitioner
```
**Options:**

- Select “Organ/Space SSI” from the dropdown menu
- Enter date (mm/dd/yyyy)
- Comments (optional)

**Scenarios to clarify (Assign Variable):**
Anastomotic leaks involving the GI tract or which involve enteric contents

- Anastomotic leaks involving the GU tract which involve evidence of an active infection (e.g., elevated
    WBC/fever attributed to the leak, diagnosis by physician or advanced practitioner, collection or leak is
    culture positive)
- Injury to intestine (e.g., enterotomy, iatrogenic injury) which results in a postoperative leak of enteric
    contents into the abdomen

**Scenarios to clarify (Do Not Assign Variable):**

- Fistulas alone, unless they independently meet the other criteria listed above
- Anastomotic leaks involving vasculature (e.g., lower extremity bypass), unless one of the 4 criteria above
    is met
- Anastomotic leaks involving the GU tract, which do not meet criteria above


- A diagnosis of C diff in isolation (a positive culture without any other signs and symptoms of infection)
- A bile leak alone, unless the bile is leaking from the G.I. tract (small intestine)

**Notes:**

- See Site-Specific Classifications of Organ/Space Surgical Site Infection Table below
- Only SSIs at the incision site of the primary procedure should be assessed. Incision sites for “other” or
    “concurrent” procedures that are in distinctly different anatomical sites should not be assessed. If there
    is question as to whether or not an incision site was an integral portion of the primary procedure, then
    include this site in your SSI assessment.
- Criteria will be assigned when modifying terms such as “possible”, “probable”, “evolving”, “highly
    suspicious” or “suggestive” are used to describe an infection, in conjunction with otherwise meeting
    criteria.
- A Gram Stain result is not considered a culture and cannot be utilized as criterion to assign this post-
    operative occurrence.
- An SSI can only be assigned at or below the level of closure
- Can be assigned multiple times within the 30 day postop period each time criteria is met
- A positive fungal result would meet criteria as a positive culture.
- When bilateral procedures are performed (e.g. bilateral mastectomy, TKA), both sides need to be
    assessed for occurrences even if the CPT code for the primary procedure represents only one side.

```
**Organ/Space Table below may help to clarify/distinguish the anatomical location of Organ/Space infections.
```
```
**Centers for Disease Control and Prevention. Surgical Surgical Site Infection (SSI) Event (January 2015).
From http://www.cdc.gov/nhsn/PDFs/pscManual/9pscSSIcurrent.pdf
```

###### Variable Name: Organ/Space SSI – PATOS

**Intent of Variable:** To identify patients who enter the operating room with evidence or suspicion of an organ/space
infection at the surgical site. Present at the time of surgery (PATOS) modifiers preclude the assigned postoperative
event from being counted as a postoperative occurrence in modeling.

**Definition:** Evidence/suspicion of an active organ/space infection noted at the time the patient enters the OR or
intraoperatively for the primary procedure.

**Criteria:** The case must meet the following criteria, A **AND** B below:

```
A. Organ/Space SSI is assigned as a postoperative occurrence
```
```
AND
```
B. Evidence or suspicion of an abscess or other infection involving the organ or space manipulated
during the operation. This must be noted preoperatively or found intraoperatively in the surgical
space.
**Options:**

- Yes
- No
- Comments (optional)

**Scenarios to clarify (Assign Variable):**

-

**Scenarios to clarify (Do Not Assign Variable):**

- Organ/Space SSI has not been assigned as a postop occurrence
- Enterotomies or iatrogenic injuries that occur during the primary procedure with no other evidence of
    infection

**Notes:**

- If an Organ/Space SSI is assigned as a postoperative occurrence—only Organ/Space SSI PATOS can be
    assigned if the patient meets criteria for Organ/Space SSI PATOS **[Cannot assign Superficial or Deep**
    **PATOS]**
- PATOS criteria are frequently less stringent than criteria for a preoperative risk factor or postoperative
    occurrence. This means at times PATOS can be assigned to a postoperative occurrence despite the fact
    that criteria for a preoperative risk factor may not be met.
- In instances where criteria for Organ/Space SSI was met due to an intraoperative event (e.g., enterotomy,
    iatrogenic injury) PATOS would not be assigned


###### Variable Name: Wound Disruption

**Intent of Variable:** To capture cases where the integrity of the surgical closure has been compromised.

**Definition:** The spontaneous reopening of a previously surgically closed wound**.**

**Criteria:** A spontaneous reopening of a surgically closed wound that occurs within 30 days after the primary
procedure **AND** one of the following criteria A **OR** B below:

```
A. Abdominal site : refers primarily to loss of the integrity of fascial closure (or whatever closure was
performed in the absence of fascial closure)
```
```
OR
```
```
B. Other Surgical Sites : there must be a total breakdown of the surgical closure compromising the
integrity of the procedure
```
**Options:**

- Select “Wound disruption” from the dropdown menu
- Enter date (mm/dd/yyyy)
- Comments (optional)

**Scenarios to clarify (Assign Variable):**

- Tissue flap coverage where the surgical incisions, which were closed, have lost the integrity of closure
- Above the knee amputation wound which spontaneously opens exposing the bone

**Scenarios to clarify (Do Not Assign Variable):**

- An ostomy with a small separation around it

**Notes:**

- If a wound is closed in a subsequent procedure within the 30 day postop period, assign disruption based
    on this closure
- Can be assigned multiple times within the 30 day postop period each time criteria is met
- When bilateral procedures are performed (e.g. bilateral mastectomy, TKA), both sides need to be
    assessed for occurrences even if the CPT code for the primary procedure represents only one side.


#### RESPIRATORY OCCURRENCES


###### Variable Name: Pneumonia

**Intent of Variable:** To identify patient(s) that developed an ongoing infectious process involving the lung(s)
postoperatively affecting their physiology as described.

**Definition:** Pneumonia is an infection of one or both lungs caused by bacteria, viruses, fungi, or aspiration.
Pneumonia can be community acquired or acquired in a healthcare setting. For more information about pneumonia
definition, please see CDC document [http://www.cdc.gov/nhsn/PDFs/pscManual/6pscVAPcurrent.pdf](http://www.cdc.gov/nhsn/PDFs/pscManual/6pscVAPcurrent.pdf)

**Criteria:** The case must meet Radiology (A) criteria **AND** ONE of the following TWO Signs/Symptoms/Laboratory (B)
scenarios as listed below within the 30 days after the primary procedure.

```
A. Radiology:
ONE chest radiological exam (X-ray or CT)* demonstrating at least ONE of the following:
ο Infiltrate
ο Consolidation
ο Opacity
ο Cavitation
ο Pneumonia, possible, probable, suspicious for pneumonia
OR
o A diagnosis of pneumonia is rendered by an attending physician or advanced
practitioner based on the findings demonstrated on a chest radiological exam (X-ray or
CT).
```
```
*Two imaging tests are required for patients with underlying pulmonary or cardiac disease (e.g.,
respiratory distress syndrome, bronchopulmonary dysplasia, pulmonary edema, or chronic
obstructive pulmonary disease).
```
```
*See notes section below.
```
```
B. Signs/Symptoms/Laboratory:
SCENARIO #1
At least ONE of the following:
o Fever (>38^0 C or >100.4^0 F) with no other recognized cause
o Leukopenia (<4000 WBC/mm^3 ) or leukocytosis (≥12,000 WBC/mm^3 )
o For adults ≥ 70 years old, altered mental status with no other recognized cause
AND
At least ONE of the following:
o 5% Bronchoalveolar lavage (BAL) -obtained cells contain intracellular bacteria on direct
microscopic exam (e.g., Gram stain)
o Positive growth in blood culture not related to another source of infection
o Positive growth in culture of pleural fluid
o Positive quantitative culture from minimally contaminated lower respiratory tract (LRT)
specimen (e.g., BAL or protected specimen brushing)
```

```
OR
```
SCENARIO #2
At least **ONE** of the following:
o Fever (>38^0 C or >100.4^0 F) with no other recognized cause
o Leukopenia (<4000 WBC/mm^3 ) or leukocytosis (≥12,000 WBC/mm^3 )
o For adults ≥ 70 years old, altered mental status with no other recognized cause
**AND**
At least **TWO** of the following:
o New onset of purulent sputum, or change in character of sputum, or increased
respiratory secretions, or increased suctioning requirements
o New or worsening cough, dyspnea, or tachypnea
o Rales (crackles) or rhonchi
o Worsening gas exchange (e.g., O 2 desaturations (e.g., PaO 2 /FiO 2 ≤ 240), increased
oxygen requirements, or increased ventilator demand)
**Options:**

- Select “Pneumonia” from the dropdown menu
- Enter date (mm/dd/yyyy)
- Comments (optional)

**Scenarios to clarify (Assign Variable):**

- When pneumonia criteria are met and the patient has aspiration pneumonitis or aspiration pneumonia
- Clearly defined description of airspace disease (such as “suspicious for aspiration or infection”) would
    meet radiologic criteria.

**Scenarios to clarify (Do Not Assign Variable):**

- Documentation of undefined airspace disease and densities on an X-ray would not qualify. Airspace
    disease may be referring to infection. If this is not clearly defined by the radiologist this description
    cannot be used. Densities may be referring to tumors rather than evidence of infection.
- A sputum culture is not considered a lower respiratory tract (LRT) specimen and cannot be utilized to
    assign Pneumonia.
- Pneumonia progressing to another lobe is not a new Pneumonia.
- At the time of care, the physician or advanced practitioner documents that the patient does not have
    pneumonia and treats the patient for a noninfectious pulmonary process (e.g.,pulmonary edema, pleural
    effusion, pulmonary hemorrhage, atelectasis) and subsequent serial radiographs demonstrate a rapid
    decrease or resolution in the positive radiological findings.

**Notes:**

- If serial radiological exams are assessed, the occurrence should be assigned on the date the patient first
    met all of the criteria of the definition (e.g., if the patient meets all PNA criteria on the day of the first X-
    ray, assign this date to the occurrence).
- In patients with underlying pulmonary or cardiac disease (e.g., respiratory distress syndrome,
    bronchopulmonary dysplasia, pulmonary edema, chronic obstructive pulmonary disease, CHF, valvular
    disease), two or more serial chest radiological exams (X-ray or CT) are required.
       o The two exams should both confirm the diagnosis or the first exam can serve as a baseline exam
          and allows the second exam to establish the definitive new diagnosis.


```
o A preoperative X-ray used as a baseline must have been obtained within 30 days of the primary
procedure or at the time the patient is being considered a candidate for surgery.
o Postoperative serial radiological exams should be taken no less than 12 hours apart, but not more
than 7 days apart.
o Multiple X-rays taken at the same time but from different positions (e.g. posteroanterior,
anteroposterior, and lateral) are not considered serial chest radiological exams.
```
- Can be assigned multiple times within the 30 day postop period each time criteria is met.
- A positive fungal result would meet criteria as a positive culture.


###### Variable Name: Pneumonia – PATOS

**Intent of Variable:** To identify patients who enter the OR with evidence of pneumonia or symptoms that are highly
suggestive or suspicious of pneumonia. PATOS modifiers preclude the assigned postoperative event from being
counted as a postoperative occurrence in the Semiannual Report (SAR) modeling.

**Definition:** Evidence/suspicion of active pneumonia noted at the time the patient enters the OR or intraoperatively
for the primary procedure.

**Criteria:** The case must meet the following criteria, A **AND** B below:

```
A. Pneumonia is assigned as a postoperative occurrence
```
```
AND
```
```
B. Preoperative data are highly suggestive or suspicious of pneumonia
```
**Options:**

- Yes
- No
- Comments (optional)

**Scenarios to clarify (Assign Variable):**

- Preoperative physician or advanced practitioner diagnosis of pneumonia on the day of surgery
- Preoperative diagnosis of pneumonia (day of surgery or prior) with patient undergoing treatment at time
    of surgery
- Preoperative X-ray results stating pneumonia and patient being treated at time of surgery Patient being
    treated for pneumonia at the time of surgery

**Scenarios to clarify (Do Not Assign Variable):**

- Pneumonia has not been assigned as a postop occurrence

**Notes:**

- PATOS criteria are frequently less stringent than criteria for a preoperative risk factor or postoperative
    occurrence. This means at times PATOS can be assigned to a postoperative occurrence despite the fact
    that criteria for a preoperative risk factor may not be met.


###### Variable Name: Unplanned Intubation

**Intent of Variable:** The variable intent is to capture all unplanned intubations for **any reason/cause** , including, but
not limited to, unplanned intubations for refractory hypotension, cardiac arrest, and inability to protect airway.

**Definition:** The placement of an endotracheal tube or other similar breathing tube [Laryngeal Mask Airway (LMA),
nasotracheal tube, etc.] and ventilator support.

**Criteria:** An unplanned intubation must be noted intraoperatively or within 30 days after the primary procedure
**AND** the following criteria, A **AND** B below:

```
A. Patient required placement of an endotracheal tube or other similar breathing tube [ Laryngeal Mask
Airway (LMA), nasotracheal tube, etc. ]
```
```
AND
```
```
B. Patient required ventilator support, which was not intended or planned.
```
**Options:**

- Select “Unplanned intubation” from the dropdown menu
- Enter date (mm/dd/yyyy)
- Comments (optional)

**Scenarios to clarify (Assign Variable):**

- Patients who were intubated for their surgery, an unplanned intubation occurs after the patient has been
    extubated
- Accidental self extubation requiring reintubation
- For patients who were not intubated for the primary procedure or a return to the OR, intubation at any
    time after their surgery is complete
- Emergency tracheostomy
- If patient is intubated and hand ventilated

**Scenarios to clarify (Do Not Assign Variable):**

- CPAP, BiPAP, etc.
- Patients undergoing time off the ventilator during weaning trial and who fail the trial and are placed back
    on the ventilator
- Intubations for an unplanned return to the OR would not be assigned, as the intubation is planned, it is
    the return to the OR which is unplanned. For patients who were intubated for a return to the OR for a
    surgical procedure, unplanned intubation occurs after they have been extubated after surgery
- Intraoperative conversion from local or MAC anesthesia to general anesthesia, during the Primary
    procedure, with placement of a breathing tube and ventilator support, secondary to the patient not
    tolerating local or MAC anesthesia, in the absence of an emergency, would not be assigned.
       o **Example:** Patient undergoes an inguinal hernia repair under MAC, but, patient doesn’t tolerate the
          procedure well and is not cooperating; anesthesia switches to general and the patient is intubated.


```
This scenario would not be assigned as an unplanned intubation; it is considered part of the normal
safe management of anesthesia for the case.
```
- If the patient required placement of an endotracheal tube or other similar breathing tube and refused
    placement of the tube.

**Notes:**

- Patients with a chronic/long-term tracheostomy who are on and off the ventilator would not be assigned,
    unless the tracheostomy tube itself is removed and the patient requires reintubation (endotracheal or a
    new tracheostomy tube) or an emergency tracheostomy.
- Can be assigned multiple times within the 30 day postop period each time criteria is met


###### Variable Name: Pulmonary Embolism

**Intent of Variable:** The identification of a new blood clot in a pulmonary artery causing obstruction (complete or
partial) of the blood supply to the lungs. However, since there are not always preoperative studies proving that a
clot or thrombus was not present preoperatively, the technical specification of the variable requires only a “new
diagnosis”- in other words _the clot or thrombus was not previously known_.

**Definition** : Lodging of a blood clot in the pulmonary artery with subsequent obstruction of blood supply to the
lung parenchyma. The blood clots usually originate from the deep leg veins or the pelvic venous system.

**Criteria:** A pulmonary embolism must be noted during or within 30 days after the primary procedure **AND** the
following criteria, A **AND** B below:

```
A. New diagnosis of a new blood clot in a pulmonary artery
```
```
AND
```
```
B. The patient has a V-Q scan interpreted as high probability of pulmonary embolism or a positive CT
exam, TEE, pulmonary arteriogram, CT angiogram, or any other definitive imaging modality (including
direct pathology examination such as autopsy)
```
**Options:**

- Select “Pulmonary embolism” from the dropdown menu
- Enter date (mm/dd/yyyy)
- Comments (optional)

**Scenarios to clarify (Assign Variable):**

-

**Scenarios to clarify (Do Not Assign Variable):**

- Pulmonary emboli diagnosed prior to the primary procedure
- Cement PE (if this diagnosis is definitive)
- Fat PE (if this diagnosis is definitive)

**Notes:**

- Can only be assigned once within 30 day postop period


###### Variable Name: On Ventilator > 48 Hours

**Intent of Variable:** To capture patients who have a total cumulative duration of ventilator-assisted respirations
greater than 48 hours during the postoperative hospitalization and any subsequent hospitalizations within 30 days
after primary procedure.

**Definition:** Total cumulative time of ventilator-assisted respirations exceeding 48 hours.

**Criteria:** The total CUMULATIVE time a patient is receiving ventilator support, exceeding 48 hours within 30 days
after the primary procedure.

**Options:**

- Select “On ventilator > 48 hours” from the dropdown menu
- Enter date (mm/dd/yyyy)
- Comments (optional)

**Scenarios to clarify (Assign Variable):**

- If the patient was discharged from the OR intubated and remains on ventilator support, more than 48
    hours, assign the date 48 hours from the “Patient Out of Room” time.
- If the patient is on the ventilator for greater than 48 hours (cumulatively) postoperatively, regardless of
    ventilator status preoperatively.
- If the patient was readmitted and placed on ventilation for greater than 48 hours (cumulatively)
    postoperatively, within the 30 day timeframe.
- If the patient is extubated in the OR and requires intubation at any point within 30 days, the date
    recorded should be the point at which the 48 cumulative hours have been reached.

**Scenarios to clarify (Do Not Assign Variable):**

- CPAP, BiPAP, etc if patient is not intubated.
- Cumulative time periods during weaning trials off the ventilator
- Time the patient spends intubated during any return to the OR, while the patient is in the operating room
    suite, within the 30 day postoperative timeframe, does not count in the cumulative time to assign the
    variable. Time intubated during a return to OR reflects the proper safe management of the patient for
    the reoperation; it does not necessarily reflect respiratory failure/insufficiency requiring vent support.

**Notes:**

- Variable can only be assigned once during the 30-day postoperative timeframe


###### Variable Name: On Ventilator > 48 Hours – PATOS

**Intent of Variable:** To identify patients who are either: 1) intubated and receiving mechanical ventilator support
upon entering the operating room, or 2) requires an unplanned intubation intraoperatively prior to the initiation of
anesthesia for the primary procedure. Present at the time of surgery (PATOS) modifiers preclude the assigned
postoperative event from being counted as a postoperative occurrence in the Semiannual Report (SAR) modeling.

**Definition:** To identify patients who are intubated and receiving mechanical ventilator support upon entering the
operating room for the primary procedure **OR** requires an unplanned intubation intraoperatively prior to the
initiation of anesthesia for the primary procedure.

**Criteria:** The case must meet the following criteria, A **AND** B below:

```
A. On the Ventilator > 48 Hours is assigned as a postoperative occurrence
```
```
AND
```
```
B. One of the following scenarios (1 or 2):
```
1. The patient is intubated and receiving mechanical ventilator support upon entering the
    operating room

```
OR
```
2. The patient requires an unplanned intubation intraoperatively prior to the initiation of
    anesthesia for the primary procedure.
**Options:**
- Yes
- No
- Comments (optional)

**Scenarios to clarify (Assign Variable):**

-

**Scenarios to clarify (Do Not Assign Variable):**

- CPAP, BiPAP, etc.
- Patients who required intubation and ventilator support at some point prior to the primary procedure,
    but who are not intubated and receiving ventilator support prior to the initiation of anesthesia for the
    primary procedure

Notes:

- PATOS criteria are frequently less stringent than criteria for a preoperative risk factor or postoperative
    occurrence. This means at times PATOS can be assigned to a postoperative occurrence despite the fact
    that criteria for a preoperative risk factor may not be met.


#### URINARY TRACT OCCURRENCES


###### Variable Name: Progressive Renal Insufficiency/Acute Renal Failure

**Intent of Variable:** To identify the patient with significant renal compromise at their most severe renal
insufficiency/failure stage.

**Definition:**
Progressive Renal Insufficiency: the reduced capacity of the kidney(s) to perform its function in comparison to the
preoperative state.

Acute Renal Failure Requiring Dialysis: A clinical condition associated with significant decline of kidney function in
comparison to the preoperative state.

**Criteria:** The following criteria, A or B below, must be met within 30 days after the primary procedure, reporting
the most severe level (Criterion B)

```
A. Progressive Renal Insufficiency: A rise in creatinine of >2 mg/dl from preoperative value, but with no
requirement for preoperative (within the 2 week timeframe prior to surgery) or postoperative dialysis.
```
```
OR
```
```
B. Acute Renal Failure Requiring Dialysis: In a patient who did not require dialysis preoperatively (within
the 2 week timeframe prior to surgery), worsening of renal dysfunction postoperatively requiring
dialysis.
```
**Options:**

- Select “Progressive renal insufficiency” **OR** “Acute renal failure” from the dropdown menu
- Enter date (mm/dd/yyyy)
- Comments (optional)

**Scenarios to clarify (Assign Variable):**

- Progressive Renal Insufficiency:
- Acute Renal Failure Requiring Dialysis:
    o If the patient refuses a recommendation for dialysis, you would answer ‘Yes’ to this variable
       because the patient required dialysis.
    o Hemodialysis, peritoneal dialysis, hemofiltration, hemodiafiltration, or ultrafiltration all qualify

**Scenarios to clarify (Do Not Assign Variable):**

- Progressive Renal Insufficiency:
- Acute Renal Failure Requiring Dialysis:
    o Placement of a dialysis catheter is indicative of the need for dialysis preoperatively, if **used within**
       **14 days of placement**


**Notes:**

- The preoperative creatinine level that should be utilized when assigning the postoperative occurrence of
    "progressive renal insufficiency" should be taken closest to the surgery start time, but no greater than 90
    days prior to surgery.
- Acute Renal Failure requiring dialysis is the most severe level.
- Can only be assigned once within the 30 day postop period.


###### Variable Name: Urinary Tract Infection

**Intent of Variable:** To identify patient(s) who developed a symptomatic urinary tract infection postoperatively 30
days after the primary procedure.

**Definition:** An infection in the urinary tract (kidneys, ureters, bladder, and urethra).

**Criteria:** Must be noted within 30 days after the primary procedure **AND** patient must meet **ONE** of the following
A **OR** B below:

```
A: ONE of the following six criteria:
o fever (>38oC or 100.4o F)
o urgency
o frequency
o dysuria
o suprapubic tenderness
o costovertebral angle pain or tenderness
```
**AND**

```
 A urine culture of > 100,000 colonies/ml urine with no more than two species of organisms.
Signs and symptoms should be reported within 72 hours prior to a urine culture being sent
or 24 hours after the culture was sent.
```
**OR**

```
B: TWO of the following six criteria:
o fever (>38o C or 100.4o F)
o urgency
o frequency
o dysuria
o suprapubic tenderness
o costovertebral angle pain or tenderness
```
**AND**

```
At least one of the following:
o Two urine cultures with repeated isolation of the same uropathogen with >100 colonies/ml
urine in non-voided specimen. Signs and symptoms should be reported within 72 hours
prior to a urine culture being sent or 24 hours after the culture was sent.
o Urine culture with < 100,000 colonies/ml urine of single uropathogen in patient being
treated with appropriateantimicrobial therapy. Signs and symptoms should
```

o be reported within 72 hours prior to a urine culture being sent or 24 hours after the culture
was sent.
o Physician or Advanced Practitioner diagnosis
o Physician or Advanced Practitioner institutes appropriate antimicrobial therapy
**Options:**

- Select “Urinary tract infection” from the dropdown menu
- Enter date (mm/dd/yyyy)
- Comments (optional)

**Scenarios to clarify (Assign Variable):**

-

**Scenarios to clarify (Do Not Assign Variable):**

- Asymptomatic UTI which are treated or untreated
- Patients with Foley catheters who do not display signs or symptoms

**Notes:**

- The CDC provides the following guidance: Laboratory cultures reported as “mixed flora” represent at
    least 2 species f organisms. Therefore an additional organism recovered from the same culture, would
    represent > 2 species of microorganisms. Such a specimen cannot be used to meet the UTI criteria.
- Can be assigned multiple times within the 30 day postop period each time criteria is met
- A positive fungal result would meet criteria as a positive culture.


###### Variable Name: UTI – PATOS

**Intent of Variable:** To identify patients who enter the operating room with symptomatic UTI or preoperative
evidence that is highly suggestive or suspicious of a urinary tract infection (symptomatic or asymptomatic). Present
at the time of surgery (PATOS) modifiers preclude the assigned postoperative event from being counted as a
postoperative occurrence in modeling.

**Definition:** Evidence/suspicion of an active urinary tract infection noted at the time the patient enters the OR or
intraoperatively for the primary procedure.

**Criteria:** The case must meet the following criteria, A **AND** B below:

```
A. A Urinary Tract Infection (UTI) is assigned as a postoperative occurrence
```
```
AND
```
```
B. One of the following scenarios (1 or 2):
```
1. Preoperative evidence of a symptomatic UTI that had not started treatment or is currently
    undergoing treatment

```
OR
```
2. Preoperative evidence was highly suggestive or suspicious of a UTI (symptomatic or
    asymptomatic) at the time of surgery

**Options:**

- Yes
- No
- Comments (optional)

**Scenarios to clarify (Assign Variable):**

- Results from a sterile urine culture obtained at the start of the primary procedure can be utilized for
    evidence

**Scenarios to clarify (Do Not Assign Variable):**

-

**Notes:**

- PATOS criteria are frequently less stringent than criteria for a preoperative risk factor or postoperative
    occurrence. This means at times PATOS can be assigned to a postoperative occurrence despite the fact
    that criteria for a preoperative risk factor may not be met.


#### CENTRAL NERVOUS SYSTEM OCCURRENCES


###### Variable Name: Stroke/ (CVA)

**Intent of Variable:** To identify patient(s) who developed an acute cerebral vascular accident or acute stroke during
or after surgery affecting their physiology as described.

**Definition:** An interruption or severe reduction of blood supply to the brain resulting in severe dysfunction.

**Criteria:** The following criteria, A or B below must be met during or within 30 days after the primary procedure

```
A. There is motor, sensory, or cognitive dysfunction which persists for 24 hours or more in the setting of
a suspected stroke.
```
```
OR
```
```
B. If a specific timeframe for the dysfunction is not documented in the medical record, but there is a
diagnosis of a stroke, assign the occurrence, unless documentation specifically states that the motor,
sensory, or cognitive dysfunction resolved within 24 hours.
```
**Options:**

- Select “CVA” from the dropdown menu
- Enter date (mm/dd/yyyy)
- Comments (optional)

**Scenarios to clarify (Assign Variable):**

- A hemorrhagic stroke with motor, sensory, or cognitive dysfunction which persists for 24 hours or more
- A new subdural hematoma with motor, sensory, or cognitive dysfunction which persists for 24 hours or
    more

**Scenarios to clarify (Do Not Assign Variable):**

- A Stroke/CVA is ruled out by a physician and a different reason is documented at the time of care for
    postoperative motor, sensory, and/or cognitive dysfunction, such as a brain tumor, cranial nerve injury,
    or encephalopathy. Information documented retrospectively in a discharge summary or follow up visit
    note would not be utilized.

**Notes:**

- Can be assigned multiple times within the 30 day postop period each time criteria is met


#### CARDIAC OCCURRENCES


###### Variable Name: Cardiac Arrest Requiring CPR

**Intent of Variable:** To identify patient(s) who experienced a cardiac arrest or dysfunction
and required the initiation of CPR.

**Definition:** The absence of cardiac rhythm or presence of a cardiac rhythm requiring the initiation of
cardiopulmonary resuscitation.

**Criteria:** Cardiac Arrest Requiring CPR must be noted intraoperatively or within 30 days after the primary
procedure **AND** one of the following three scenarios (A or B or C) below:

```
A. The absence of a cardiac rhythm or presence of cardiac rhythm requiring the initiation of chest
compressions
```
```
OR
```
```
B. Patients in pulseless VT or V-Fib in which defibrillation is performed with or without chest
compressions
```
```
OR
```
```
C. Patients with automatic implantable cardioverter defibrillator (AICD) that fires and the patient has
loss of consciousness
```
**Options:**

- Select “Cardiac arrest requiring CPR” from the dropdown menu
- Enter date (mm/dd/yyyy)
- Comments (optional)

**Scenarios to clarify (Assign Variable):**

- PEA (pulseless electrical activity) arrests requiring chest compressions
- Patient receives open cardiac massage

**Scenarios to clarify (Do Not Assign Variable):**

- Patient receives initial ACLS medications but do not proceed to the initiation of chest compressions
    (except for VT or V-Fib as noted above)
- Patient with a DNR status; keep in mind that you would report the death of a patient who is a DNR and
    has a cardiac arrest

**Notes:**

- Can be assigned multiple times within the 30 day postop period each time criteria is met


###### Variable Name: Myocardial Infarction

**Intent of Variable:** To identify patient(s) who sustain an acute myocardial infarction (intraop or postop) affecting
their physiology as described.

**Definition** : Reduction of blood flow to the heart causing damage or death to part of the heart muscle**.**

**Criteria:** The following criteria, A, B or C below must be met during or within 30 days after the primary procedure

```
A. Documentation of ECG changes indicative of acute MI ( one or more of the following three):
```
1. ST elevation > 1 mm in two or more contiguous leads
2. New left bundle branch block
3. New q-wave in two or more contiguous leads

```
OR
```
```
B. New elevation in troponin greater than three times the regular upper level of the reference range in
the setting of suspected myocardial ischemia
```
```
OR
```
```
C. Physician or advanced practitioner diagnosis of myocardial infarction
```
**Options:**

- Select “Myocardial infarction” from the dropdown menu
- Enter date (mm/dd/yyyy)
- Comments (optional)

**Scenarios to clarify (Assign Variable):**

- Diagnosis of demand ischemia along with any troponin elevation.
- Documentation of a Non-STEMI or NSTEMI is a diagnosis of an myocardial infarction.

**Scenarios to clarify (Do Not Assign Variable):**

- A diagnosis of MI is rendered, however, cardiology is consulted and renders an official opinion that signs
    and symptoms are unrelated to an MI

**Notes:**

- The article on which the ACS NSQIP MI criteria are based {Journal of the American College of Cardiology.
    2012; 60(16): 1583-1598} and can be referenced at the following website:
    [http://www.onlinejacc.org/content/60/16/1581](http://www.onlinejacc.org/content/60/16/1581)
- This table can be found in the article mentioned above. Please note that all types of MI noted are assigned.
- Table 2- Universal Classification of Myocardial Infarction
- Type 1: Spontaneous myocardial infarction


- Spontaneous myocardial infarction related to atherosclerotic plaque rupture, ulceration, assuring, erosion,
    or dissection with resulting intraluminal thrombus in one or more of the coronary arteries leading to
    decreased myocardial blood flow or distal platelet emboli with ensuing myocyte necrosis. The patient may
    have underlying severe CAD but on occasion non-obstructive or no CAD.
- Type 2: Myocardial infarction secondary to an ischemic imbalance
- In instances of myocardial injury with necrosis where a condition other than CAD contributes to an
    imbalance between myocardial oxygen supply and/or demand, e.g. coronary endothelial dysfunction,
    coronary artery spasm, coronary embolism, tachy-/brady-arrhythmias, anemia, respiratory failure,
    hypotension, and hypertension with or without LVH.
- Type 3: Myocardial infarction resulting in death when biomarker values are unavailable
- Cardiac death with symptoms suggestive of myocardial ischemia and presumed new ischemic ECG changes
    or new LBBB, but death occurring before blood samples could be obtained, before cardiac biomarker could
    rise, or in rare cases cardiac biomarkers were not collected.
- Type 4a: Myocardial infarction related to percutaneous coronary intervention (PCI)
- Myocardial infarction associated with PCI is arbitrarily defined by elevation of cTn values 5 x 99th percentile
    URL in patients with normal baseline values (99th percentile URL) or a rise of cTn values 20% if the baseline
    values are elevated and are stable or falling. In addition, either (i) symptoms suggestive of myocardial
    ischemia, or (ii) new ischemic ECG changes or new LBBB, or (iii) angiographic loss of patency of a major
    coronary artery or a side branch or persistent slow- or no-flow or embolization, or (iv) imaging
    demonstration of new loss of viable myocardium or new regional wall motion abnormality are required.
- Type 4b: Myocardial infarction related to stent thrombosis
- Myocardial infarction associated with stent thrombosis is detected by coronary angiography or autopsy in
    the setting of myocardial ischemia and with a rise and/ or fall of cardiac biomarkers values with at least one
    value above the 99th percentile URL.
- Type 5: Myocardial infarction related to coronary artery bypass grafting (CABG)
- Myocardial infarction associated with CABG is arbitrarily defined by elevation of cardiac biomarker values
    10 x 99th percentile URL in patients with normal baseline cTn values (99th percentile URL). In addition,
    either (i) new pathological Q waves or new LBBB, or (ii) angiographic documented new graft or new native
    coronary artery occlusion, or (iii) imaging evidence of new loss of viable myocardium or new regional wall
    motion abnormality.
- Can be assigned multiple times within the 30 day postop period each time criteria is met


#### OTHER OCCURRENCES


###### Variable Name: Blood Transfusion

**Intent of Variable:** To identify those patients for whom it was deemed to be in the patient’s best interest to
transfuse blood products (specifically red blood cell & whole blood products) or reinfuse autologous red blood cell
or cell-saver products, and to quantify the units utilized/initiated during the primary procedure and up to 72 hours
from the surgical start time, postoperatively.

**Definition:** Transfusion of red blood cells, whole blood, autologous blood, and cell-saver products.

**Criteria:** Indicate the number of units of red blood cells or whole blood (autologous blood, cell-saver products)
utilized/initiated from the primary procedure surgical start time up to and including 72 hours from the surgical start
time, postoperatively.

**Options:**

- Select Blood transfusion from the dropdown menu
- Enter the number of Blood Units Transfused
- Enter date of initial transfusion (mm/dd/yyyy)
- Comments (optional)

**Scenarios to clarify (Assign Variable):**

- If the patient receives shed blood, autologous blood, cell-saver blood, other reinfusion products such as
    Constavac or Pleurovac, intraoperatively or postoperatively, then count this blood in terms of equivalent
    units (see notes below).

**Scenarios to clarify (Do Not Assign Variable):**

- Intraoperative blood to prime the bypass pump for CABG is not shed blood and should not be included as
    cell-saver blood
- Blood initiated prior to the surgical start time and continuing intraoperatively and/or postoperative would
    not be assigned as an intraoperative/postoperative occurrence
- Transfusions of fresh frozen plasma (FFP), platelets, or volume expanders (e.g., crystalloids or colloids)

**Notes:**

- If greater than 200 units are given, enter 200 units
- For shed blood, autologous blood, cell-saver blood, other reinfusion products such as Constavac or
    Pleurovac every 500 mL's of fluid will equal 1 unit of packed cells
       o If there are less than 250 mL of cell saver, round down, this would not constitute a unit and would
          not be reported.
       o If there are 250mL, or more of cell saver, round up to 1 unit. The blood may be given for **any**
          reason, use the table below to assist in determining number of units given;


```
1500 - 1749mL 3units
```
```
1250 - 1499mL 3units
```
```
1000 - 1249mL 2units
```
```
750 - 999 mL 2 units
```
```
500 - 749mL 1 unit
```
```
250 - 499mL 1 unit
```
```
0 - 249mL 0 units
```
- Record the number of units given or initiated. Record the date the first transfusion was **initially started**
    intraoperatively* or postoperatively
- *For a transfusion intiated intraoperatively, when the primary procedure crosses over 2 days enter the date
    the procedure ended.
- Can only be assigned once within the 30 day postop period.


###### Variable Name: Vein Thrombosis Requiring Therapy

**Intent of Variable:** To identify patient(s) that developed a new blood clot or thrombus within the **venous system**
postoperatively affecting their physiology and requiring treatment as described. However, since there are not
always preoperative studies proving that a clot or thrombus was not present preoperatively, the technical
specification of the variable requires only a “new diagnosis”- in other words, the clot or thrombus was not
previously known.

**Definition:** New diagnosis of blood clot or thrombus within the **venous system** (superficial or deep) which may be
coupled with inflammation and requires treatment.

**Criteria:** Must be noted within 30 days after the primary procedure **AND** one of the following A or B below:
A. New Diagnosis of a [new] venous thrombosis (superficial or deep), confirmed by a duplex, venogram,
CT scan, or any other definitive imaging modality (including direct pathology examination such as
autopsy) **AND** the patient **must be treated.** Treatment includes anticoagulation therapy, placement
of a vena cava filter, clipping of the vena cava, or thrombectomy. If the record indicates that
treatment was warranted but there was no additional appropriate treatment option available, this
would meet treatment criteria.
**OR**

B. As per (A) above, but the patient or decision maker has refused treatment. There must be
documentation in the medical record of the [patient’s] refusal of treatment.
**Options:**

- Select “Vein Thrombosis Requiring Therapy” from the dropdown menu
- Enter date (mm/dd/yyyy)
- Comments (optional)

**Scenarios to clarify (Assign Variable):**

- Internal jugular (IJ) clots
- Cephalic Vein clots
- Portal vein clots
- Patient requires therapy, but refuses
- Chronic venous thrombosis present preoperatively, which are also noted postoperatively with evidence of
    new progression
- If the patient is already on an anticoagulant, a new thrombus is noted and the medical professional caring
    for the patient documents that the current anticoagulant is sufficient to treat the new thrombus.

**Scenarios to clarify (Do Not Assign Variable):**

- Chronic venous thrombosis present preoperatively, which are also noted postoperatively but without
    evidence of new progression
- If only an intravenous catheter is thrombosed and the vein is not.
- Arterial clots
- Aspirin alone does not constitute treatment sufficient to assign vein thrombosis requiring therapy

Notes:

- Can only be assigned once within the 30 day postop period


###### Variable Name: Clostridium Difficile (C. diff)

**Intent of Variable:** To identify patients who develop C.diff colitis within 30 days after the primary procedure and
did not have an active C. diff infection at the time of the primary procedure.

**Definition:** C. diff. colitis is diarrhea of varying severity, from mild to fulminant and life-threatening. It results from
a disturbance of the normal bacterial flora of the colon and colonization by C. diff. which releases toxins (A&B) that
cause mucosal inflammation and damage.

**Criteria:** No active C. diff infection (including diagnosis or treatment) at the time of the primary procedure, and at
least one of the following:

```
A. There is documentation in the medical record of a positive C. diff laboratory test in the 30 day post-
operative period.
```
```
OR
```
```
B. There is documentation in the record that the patient is receiving current treatment for C. diff.
```
**Options:**
You must first select “yes” to “Was there a postoperative occurrence?” Then select “C. diff” from the drop down
menu and complete the additional questions.

- Date of occurrence (mm/dd/yyyy)
- Answer “C. diff Test Performed.”
    1. Toxin
    2. DNA
    3. Other - C. diff
    4. Other - Non C. diff
    5. Unknown
    6. None
- Answer “C. diff Test Result” (if selected options 1-4 above)
    1. Positive
    2. Negative
- Answer “C. diff Treatment given ?”
    1. Yes
    2. No
- Answer “Diarrhea/loose stools?”
    1. Yes
    2. No

**Scenarios to Clarify (Assign Variable):**

- Document the date all criteria is met for options selected


**Scenarios to Clarify (Do Not Assign Variable):**

- Do not assign if a patient is treated for C.diff, but the initial C. diff test comes back negative and then the
    treatment is discontinued within 24 hours of the negative result.

**Notes:**

- Do not assign the occurrence if the patient was being treated for C. diff at the time of the primary
    procedure.
- Can only be assigned once per 30 days
- Laboratory assays may include:
    o Stool culture
    o Glutamate dehydrogenase EIA or latex agglutination
    o PCR assay,
    o Stool cytotoxin test
    o EIA for toxins A&B
- Treatments may include:
    o Oral and/or IV antibiotics
    o Fecal enemas
    o Surgical treatment for fulminant/uncontrolled C. diff. colitis


###### Variable Name: Sepsis

**Intent of Variable:** To capture the patient who has developed an acute infectious process postoperatively affecting
their physiology as described.

**Definition:** Sepsis takes a variety of forms and spans from relatively mild physiologic abnormalities to septic shock

**Sepsis:** Sepsis is the systemic response to infection.

**Septic Shock:** Sepsis is considered severe when it is associated with organ and/or circulatory dysfunction.

**Criteria:** Report the **most significant** level using the criteria below: Septic Shock is more severe than sepsis. Criteria
must be noted within 30 days after the primary procedure**.** Report this variable if the criteria below are met.

```
A. Five Clinical Signs of SIRS (need two):
```
1. Temp >38 oC (100.4 oF) or < 36 oC (96.8 oF)
2. HR >90 bpm
3. RR >20 breaths/min or PaCO 2 <32 mmHg (<4.3 kPa)
4. WBC >12,000 cell/mm^3 , <4000 cells/mm^3 , or >10% immature (band) forms
5. Anion gap acidosis: this is defined by either: (check with your Lab on calculation)
    a. [Na + K] – [Cl + HCO 3 (or serum CO 2 )]. If this number is greater than 16, then an anion gap
       acidosis is present
    b. Na – [Cl + HCO 3 (or serum CO 2 )]. If this number is greater than 12, then an anion gap acidosis
       is present
**AND**

```
B. Sepsis: Either scenario 1, 2, 3, or 4:
```
**Scenario 1: Following the primary procedure or a reoperation.**

The patient must meet SIRS criteria (any two of the five) **and** One of the following:

1. Positive blood culture
2. Clinical documentation of purulence or positive culture from any site for which there is correlating
    physician or advanced practitioner documentation that the site was thought to be the **acute** cause of the
    septic picture
**OR**

**Scenario 2: Immediately following and up to 8 hours after the primary procedure or a reoperation**

Immediately following and up to 8 hours after the primary procedure or reoperation an elevated heart rate and
elevated respiratory rate together will **not** satisfy SIRS criteria. SIRS criteria must be met utilizing at least one
criterion of temperature, leukocyte count, or anion gap acidosis if an elevated heart rate or elevated respirations is
used.


The patient must meet SIRS criteria as specified above **AND** one of the following findings during the primary
procedure or reoperation:

1. Confirmed ischemic/infarcted bowel (for instance requiring resection)
2. Purulence in the operative site
3. Enteric/gastric contents in the operative site
4. Positive intraoperative culture

```
OR
```
**Scenario 3: 8- 48 hours after the Primary procedure**

The patient must meet SIRS criteria (any two of the five) between 8 and 48 hours after the primary procedure
**AND** one of the following findings during the primary procedure:

1. Confirmed ischemic/infarcted bowel (for instance requiring resection)
2. Purulence in the operative site
3. Enteric/gastric contents in the operative site
4. Positive intraoperative culture

```
OR
```
**Scenario 4** : **48 hours before or 8 – 48 hours after a Reoperation**

The patient must meet SIRS criteria (any two of the five) within 48 hours before or between 8 and 48 hours after a
subsequent reoperation **AND** one of the following findings during a subsequent operation:

1. Confirmed ischemic/infarcted bowel (for instance requiring resection)
2. Purulence in the operative site
3. Enteric/gastric contents in the operative site
4. Positive intraoperative culture

**Options:**

- Select “Sepsis” from the dropdown menu
- Enter date (mm/dd/yyyy)
- Comments (optional)

**Scenarios to clarify (Assign Variable):**

- The presence of pneumatosis along with the presence of SIRS.

**Scenarios to clarify (Do Not Assign Variable):**

- Patient meets SIRS criteria; however, they have only a positive culture from a chronic leg wound, which is
    otherwise unchanged in its chronic appearance
- In cases where there is a documented explanation or evidence that the criteria being reviewed for SIRS
    (i.e. HR, RR, Temp) are likely due to a cause other than an inflammatory or infectious process, SIRS should
    not be assigned. For instance, if the patient’s heart rate and respiratory rate are elevated and the WBC,
    temperature, and anion gap were all normal and there is no other evidence of infection. Nursing and
    physician documentation state the patient is anxious about their diagnosis and concern for family. As


```
there is no evidence of an ongoing inflammatory process, in this example, it is highly unlikely that the
patient’s elevated heart rate and respiratory rate are due to SIRS and are more likely due to anxiety.
Therefore, this case will not meet SIRS criteria.
```
**Notes:**

- Report only the most significant level of sepsis or septic shock
- If the patient meets the criteria to assign **preop sepsis** and postop sepsis you would assign the preop risk
    factor and the postop occurrence and then you would assign sepsis PATOS.
- Assign variable once during the 30 day postoperative timeframe
- A positive fungal result would meet criteria as a positive culture.


###### Variable Name: Sepsis – PATOS

**Intent of Variable:** To identify patients in which preoperative/intraoperative data are highly suggestive or
suspicious of sepsis being present at time of surgery. Present at the time of surgery (PATOS) modifiers preclude the
assigned postoperative event from being counted as a postoperative occurrence in modeling.

**Definition:** Evidence is highly suggestive or suspicious of a systemic response to infection preoperatively/
intraoperatively for the primary procedure.

**Criteria:** The case must meet the following criteria, A **AND** B below:

```
A. Sepsis is noted as a postoperative occurrence
```
```
AND
```
B. Preoperative/intraoperative evidence was highly suggestive or suspicious of sepsis at the time of the
primary procedure.
**Options:**

- Yes
- No
- Comments (Optional)

**Scenarios to clarify (Assign Variable):**

- The preoperative sepsis variable does not need to be assigned in order to assign PATOS to a postoperative
    occurrence of sepsis.

**Scenarios to clarify (Do Not Assign Variable):**

- If the record indicates that sepsis was present at some point preoperatively but fully and definitively
    resolved prior to the time of surgery, then PATOS should not be chosen.
- Injury to intestine (e.g., enterotomy, iatrogenic injury) which results in a postoperative leak of enteric
    contents into the abdomen

**Notes:**

- If postoperative “Sepsis” is assigned--only “PATOS Sepsis” can be assigned (provided that the patient meets
    criteria for PATOS Sepsis). Cannot assign “PATOS Septic shock” unless septic shock occurs postoperatively.
- PATOS criteria are frequently less stringent than criteria for a preoperative risk factor or postoperative
    occurrence. This means at times PATOS can be assigned to a postoperative occurrence despite the fact
    that criteria for a preoperative risk factor may not be met.
- **Sepsis PATOS** : If sepsis is noted as a postoperative outcome; select YES (for PATOS) if preoperative data are
    highly suggestive or suspicious of Sepsis **OR** the more severe level of Septic Shock being present at the time
    of surgery. If the record indicated that Sepsis **OR** the more severe level of Septic Shock was present at
    some point preoperatively but fully and definitively resolved prior to the time of surgery, then PATOS
    should not be chosen.
- In instances where criteria for sepsis was met due to an intraoperative event (e.g., enterotomy, iatrogenic
    injury) PATOS would not be assigned.


###### Variable Name: Septic Shock

**Intent of Variable** : To capture the patient who has developed an acute infectious process postoperatively affecting
their physiology as described. Sepsis takes a variety of forms and spans from relatively mild physiologic
abnormalities to septic shock

**Definition** : Septic shock is more severe than sepsis as it is associated with organ and/or circulatory dysfunction.

**Criteria** : Criteria must be noted within 30 days after the primary procedure. Report this variable if the patient
meets SIRS criteria (A) **AND** meets the criteria of Septic Shock below:

```
Report this variable if the patient meets both of the followings:
```
1. Sepsis criteria

```
AND
```
2. Has documented organ and/or circulatory dysfunction.
    o Examples of organ dysfunction include oliguria, acute alteration in mental status, acute
       respiratory distress.
    o Examples of circulatory dysfunction include hypotension with requirement of inotropic or
       vasopressor agents.

**Options:**

- Select “Septic Shock” from the dropdown menu
- Enter date (mm/dd/yyyy)
- Comments (optional)

**Scenarios to clarify (Assign Variable):**

**Scenarios to clarify (Do Not Assign Variable):**

- Cardiogenic, neurogenic, distributive or hypovolemic shock, in the absence of meeting above criteria

**Notes:**

- Report only the most significant level of sepsis or septic shock
- If the patient meets the criteria to assign preop septic shock and postop Septic Shock you would assign the
    preop risk factor and the postop occurrence and then you would assign Septic Shock PATOS.
- Assign variable once during the 30 day postoperative timeframe


###### Variable Name: Septic Shock – PATOS

**Intent of Variable:** To identify patients in which preoperative/intraoperative data are highly suggestive or
suspicious of septic shock being present at time of surgery. Present at the time of surgery (PATOS) modifiers
preclude the assigned postoperative event from being counted as a postoperative occurrence in modeling.

**Definition:** Evidence is highly suggestive or suspicious of a systemic response to infection with organ/circulatory
dysfunction preoperatively/intraoperatively for the primary procedure.

**Criteria:** The case must meet the following criteria, A **AND** B below:

```
A. Septic Shock is noted as a postoperative occurrence
```
```
AND
```
B. Preoperative/intraoperative evidence was highly suggestive or suspicious of septic shock at the time
of the primary procedure.
**Options:**

- Yes
- No
- Comments (Optional)

**Scenarios to clarify (Assign Variable):**

- The preoperative Septic Shock variable does not need to be assigned in order to assign PATOS to a
    postoperative occurrence of Septic Shock.

**Scenarios to clarify (Do Not Assign Variable):**

- If the record indicates that septic shock was present at some point preoperatively but fully and definitively
    resolved prior to the time of surgery, then PATOS should not be assigned.
- Injury to intestine (e.g., enterotomy, iatrogenic injury) which results in a postoperative leak of enteric
    contents into the abdomen

**Notes:**

- If postoperative “Septic Shock” is assigned--only “PATOS Septic Shock” can be assigned (provided the
    patient meets criteria for PATOS Septic Shock). “PATOS Sepsis” cannot assign because Septic Shock is the
    occurrence that is more severe and takes precedence over Sepsis.
- PATOS criteria are frequently less stringent than criteria for a preoperative risk factor or postoperative
    occurrence. This means at times PATOS can be assigned to a postoperative occurrence despite the fact
    that criteria for a preoperative risk factor may not be met
- In instances where criteria for Septic Shock was met due to an intraoperative event (e.g., enterotomy,
    iatrogenic injury) PATOS would not be assigned.


###### Variable Name: Other Occurrence (ICD-10 Code)

**Intent of Variable:** To capture postoperative occurrences not previously captured on a site by site basis.

**Definition:** Individual sites determine the use of this field.

**Options:**

- Select “Other (list ICD code)” from the dropdown menu
- Enter date (mm/dd/yyyy)
- Enter ICD Code

**Notes:**

- This is an optional variable that is not required to complete the case.
- These “other postoperative occurrences” will not be risk-adjusted for the semi-annual report (SAR). If this
    data needs to be analyzed, a data download or case details report may be run.


## Discharge


###### Variable Name: Acute Hospital Discharge Date

**Intent of variable:** To capture the date on which the patient’s level of care reflects discharge from the acute level of
care whether or not the patient leaves your institution.

**Definition:** The date when the patient is discharged or transferred from the acute hospital setting at your
institution.

**Criteria:** Enter the date the patient is transferred or discharged from **your** hospital’s acute care setting.

**Options:**

- Enter Date (mm/dd/yyyy)

**Scenarios to clarify (Assign Variable):**

- Patient remains in institution but is transferred from acute to subacute care, assign the date of this transfer
    from acute care.
- Patient is transferred from the acute care setting of your institution to the acute care setting of another
    institution; assign the date of this transfer out of your institution as the discharge date from your hospital
    and enter discharge destination appropriately.

**Scenarios to clarify (Do Not Assign Variable):**

- The transfer from an intensive care unit to a regular acute medical/surgical floor is not a discharge from
    acute care.

**Notes:**

- If the patient remains in the acute hospital setting at 30 days, record as ‘still in-hospital at 30 days’.
- If the patient dies in the acute hospital setting, record the date of death as the hospital discharge date.


###### Variable Name: Hospital Discharge Destination

**Intent of variable:** To capture information that might be utilized to assess completeness of care episode or
utilization of resources.

**Definition:** The place where the patient was discharged following their acute care stay.

**Criteria:** Choose the patient’s discharge destination from the following options.

**Options:**

- **Skilled care, not home** (e.g., transitional care unit, subacute hospital, ventilator bed, skilled nursing home)
- **Unskilled facility, not home** (e.g., nursing home or assisted facility-if not patient’s home preoperatively)
- **Facility which was home** (e.g., return to a chronic care, unskilled facility, or assisted living-which was the
    patient’s home preoperatively, prison)
- **Home**
- **Separate acute care** (e.g., transfer to another acute care facility)
- **Rehab**
- **Multi-level senior community**
- **Hospice**
- **Against medical advice (AMA)**
- **Expired**
- **Unknown**

**Scenarios to clarify (Assign Variable):**

- See CMS-NSQIP Discharge Destination Crosswalk (Appendix C)

**Scenarios to clarify (Do Not Assign Variable):**

-

**Notes:**

**-** Do not assign **Multi-level Senior Community** when a more specific discharge destination is identified


###### Variable Name: Postoperative ICD-10 Code

**Intent of Variable:** To capture information regarding the indication for the primary procedure. In some cases, this
information further stratifies risk.

**Definition:** The diagnosis code which corresponds to the patient’s condition**.**

**Criteria:** Enter the appropriate ICD code corresponding to the condition noted as the postoperative diagnosis in the
brief operative note, operative report, and/or after the return of the pathology reports.

**Options:**

- Enter ICD Code

**Scenarios to clarify (Assign Variable):**

-

**Scenarios to clarify (Do Not Assign Variable):**

-

**Notes:**

- ACS advises each SCR to discuss and develop an internal process for determining the postoperative
    diagnosis with their Surgeon Champion. ACS is reluctant to mandate particular internal processes for each
    institution on this issue, but will attempt to assist institutions once internal resources have been involved.


###### Variable Name: Still in Hospital > 30 Days

**Intent of Variable:** To indicate that the patient has not yet been discharged from the acute care setting at your
institution within 30 days after the primary procedure. Postoperative day 30 represents the final day of follow-up
for the patient, for any occurrence.

**Definition:** The patient remains in the acute care setting at your institution continuously for > 30 days after the
primary procedure.

**Criteria:** Patient has a **continuous** stay in the acute care setting **at your institution** > 30 days after the primary
procedure.

**Options:**

- Check box

**Scenarios to clarify (Assign Variable):**

-

**Scenarios to clarify (Do Not Assign Variable):**

- Patients discharged from the acute care setting at your institution, but remained in the hospital (rehab or
    hospice unit)

**Notes:**


###### Variable Name: 30-Day Mortality

**Intent of Variable:** To capture any death that occurs during the intraoperative period or at any point within 30 days
after the primary procedure.

**Definition:** Any death, regardless of cause, noted during the intraoperative period or within 30 days after the
primary procedure. The date the patient leaves the surgical suite is treated as POD 0. The intraoperative period is
defined from the time the patient arrives in the OR (Patient In Room time) to the time the patient is transported
out of the OR (Patient Out of Room time). Deaths occurring by midnight of POD 30 would be included.

**Criteria:** Death, regardless of cause, must be noted intraoperatively **OR** within 30 days after the primary procedure

**Options:**

- Yes
- No

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**

- A death that occurs within 30 days after the primary procedure is considered full 30 day follow-up as no
    additional follow-up can be obtained.


###### Variable Name: Date of Death

**Intent of Variable:** To capture the date of death of the patient.

**Definition:** The date on which the patient expires.

**Criteria:** Enter date of death based on **ONE** of the following five scenarios (A or B or C or D or E) below:

```
A. If the patient dies in the OR, enter the date of death for the patient
B. If patient enters the OR and death occurs intraoperatively, but on the following day, document the
actual date the death occurred if different from the date the patient entered the OR
C. If the patient dies within 30 days after the primary procedure, regardless of cause, in or out of the
hospital, enter the date of death for the patient
D. If date of death is not reported assign ‘Unknown’
```
**Options:**

- Enter date (mm/dd/yyyy)
- Unknown

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**


###### Variable Name: End of Life/Withdrawal of Care

**Intent of variable:** To capture the status of a patient who has reached the end of their life prior to the primary
procedure and is undergoing surgery for comfort measures only **OR** is deemed to be at the end of life within 30
days following the primary procedure.

**Definition:** A patient has been determined to be at the end of their life and no additional measures to prolong life
are being performed.

**Criteria:** Was the patient receiving hospice/comfort care or was acute care withdrawn at any time within 30 days
prior to the primary procedure **OR** within 30 days after the primary procedure.

**Options:**

- Yes
- No

**Scenarios to clarify (Assign Variable):**

- Documentation of a hospice consult, “end of life care,” “comfort care only.”

**Scenarios to clarify (Do Not Assign Variable):**

-

**Notes:**

- The patient does not need a hospice consult to assign the variable


### Readmission/Return to OR


###### Variable Name: 30-Day Readmission

**Intent of Variable:** To capture inpatient readmission(s) by midnight of POD 30 and distinguish between planned
and unplanned readmissions at the time of the primary procedure; and to distinguish those that are likely related
or unlikely related to adverse events following the primary procedure.

**Definition:** Patients who were discharged from their index hospital stay or encounter (whether inpatient or
outpatient basis) after their primary procedure, and within 30 days of the primary procedure, are subsequently
formally readmitted by a qualified practitioner as an inpatient to an acute care bed or otherwise have a subsequent
hospital (or facility-based) encounter (receiving outpatient, emergency department or observation services) that
crosses at least two midnights.

**Criteria & Options:** Enter each hospital inpatient readmission separately.

Were there any readmissions (to the same or another hospital), for any reason, within 30 days after the primary
procedure as per the definition above.

- Yes
- No

```
For each readmission enter the following:
```
- Date of Readmission, if known, or select “Unknown”
- Information Source:
    o Medical record
    o Patient/Family report
    o Other
- Unplanned Readmission at the time of the primary procedure?
    o Yes
    o No
- Readmission Related to Principal Procedure?
    “Yes” is the default answer unless it is definitively indicated that the readmission is not related to
    the primary procedure.
       o Yes
       o No
- Primary Suspected Reason for Readmission:
    Choose the primary suspected reason (from the list below) or “Other” and then enter the ICD code,
    or if code unknown please describe the reason for the readmission. Choosing one of these
    occurrences does not indicate that the NSQIP criteria for the occurrence were met; it merely
    indicates that this diagnosis was given as a reason for readmission.
       o Superficial Incisional SSI
       o Deep Incisional SSI
       o Organ/Space SSI
       o Wound Disruption
       o Pneumonia
       o Unplanned Intubation
       o Pulmonary Embolism
       o On Ventilator > 48 Hours


```
o Progressive Renal Insufficiency
o Acute Renal Failure
o Urinary Tract Infection (UTI)
o Stroke/CVA
o Cardiac Arrest Requiring CPR
o Myocardial Infarction
o Transfusion Intra/Postop (RBC within the First 72 Hrs of Surgery Start Time)
o Vein Thrombosis Requiring Therapy
o Clostridium Difficile (C.diff) Colitis
o Sepsis
o Septic Shock
o Other
```
**Scenarios to Clarify (Assign Variable):**

- If a patient is admitted to an outside Emergency Department and you do not have access to this site’s
    orders, utilize the patient arrival date to that outside Emergency Department as the hospital stay or
    encounter start date when assessing for readmission.

**Scenarios to Clarify (Do Not Assign Variable):**

**-** If a patient is transferred from your acute care site directly to another acute care site, this is not a
    readmission. An example of this would be a transfer to a higher level of care or for a procedure that
    cannot be done at your institution.

```
For DOD and international sites only:
```
- If your site is a DOD or international site which does not utilize the “Outpatient” or “Observation” status
    designation, however, documentation indicates that the patient is being admitted for outpatient or
    observation services and the stay does not cross 2 midnights.

**Notes:**

**-** This definition follows the spirit of CMS's "two midnight" rule, though it differs in the sense that for
    NSQIP purposes, a two-midnight stay will definitely constitute a readmission (CMS does not require two-
    midnight stays to constitute inpatient admission, though it does provide guidance that outpatient or
    observational stays longer than 48 hrs should be rare). In considering this NSQIP definition, the following
    verbiage from CMS regarding Rule 1599F can also provide guidance:
"consider time the beneficiary spent receiving outpatient services (including observation services,
    treatments in the emergency department, and procedures provided in the operating room or other
    treatment area) for purposes of determining whether the 2-midnight benchmark is [met]... the starting
    point for medical review purposes [should be] the time the patient starts receiving any services after
    arrival at the hospital.
" -CMS Rule “
Thus, for NSQIP purposes, if a patient is in observation or receiving some combination of outpatient
    services this time counts against the two-midnight judgment.
- Multiple readmissions can be entered, similar to how multiple postoperative occurrences can be entered.
- A field is provided for readmission comments


###### Variable Name: 30-Day Unplanned Return to OR

**Intent of Variable:** To capture any procedures that occurred prior to midnight of POD 30 and were unplanned at
the time of the primary procedure. To further differentiate reoperations that were or were not likely related to the
Primary Procedure.

**Definition:** A return to the OR that was not planned at the time of the primary procedure.

**- Note:** In cases where institutions have obtained permission to accrue cases performed outside of a main
    OR, a return to OR would have to be a return to a main OR or to the same venue where the Primary
    Procedure took place.

**Criteria & Options:** Enter each unplanned reoperation separately.

Were there any reoperations, for any reason, within 30 days after the primary procedure which was not planned
prior to or at the time of the primary procedure.

- Yes
- No

```
For each unplanned return to OR enter the following:
o Date of Unplanned Return to OR, if known, or select “Unknown”
o Unplanned Return to OR Procedure(s)
o Enter the CPT® code(s) which corresponds to the procedures performed during the return to the
o OR. If no CPT® code is available, enter a description in Procedure Notes.
o Unplanned Return to OR Related to Primary Procedure?
o “Yes” is the default answer unless it is definitively indicated that the unplanned return to the OR is
not related to the Primary Procedure.
 Yes
 No
o If related to the Primary Procedure, record the ICD 10 Code, or provide a Diagnosis Description if
code is not documented or is unavailable
```
**Scenarios to Clarify (Assign Variable):**

**-** If the Primary Procedure was performed in the main OR (regardless of the specific type of suite, such as
    vascular, cardiac, gyne)

**Scenarios to Clarify (Do Not Assign Variable):**

**-** If there is documentation preoperatively or intraoperatively that the patient requires a return to the OR
    following the Primary Procedure
- A return to the OR if:
    o An unintended principal procedure is aborted due to patient physiology and is rescheduled for the
       completion of the initial procedure at a later date.
    o Unanticipated findings are discovered, such as a progressed disease state, during the Primary
       Procedure requiring additional or subsequent operations.
    o An unintentional bowel perforation occurred during the Primary Procedure and intraoperatively
       was noted will require additional procedures or closure at a later date.


- This definition is not meant to capture patients who go back to the operating room within 30 days for a
    follow-up procedure based on the pathology results from the primary procedure or concurrent procedure.
    Examples of such procedures include breast biopsies which return for re-excisions and insertion of port-a-
    caths for chemotherapy.

**Notes:**

**-** Multiple returns to the OR can be entered, similar to how multiple postoperative occurrences can be
    entered.
- A field is provided for Return to OR notes


## ENHANCED RECOVERY

## COLECTOMY


###### Variable Name: Pre-admission Counseling

**Intent of Variable:** To capture **whether or not the patient received counseling before admission** describing
expectations and detailing the postoperative care plan.

**Definition:** Pre-admission counseling refers to the provision of written information prior to admission which details
expectations specific to diet and bathing preoperatively and breathing/coughing exercises, mobility, and diet
advancement postoperatively.

**Criteria:** Describe if patient was provided with specific written instructions detailing expectations and
responsibilities before surgery (fasting times, oral carbohydrate, showering) and after surgery (pain control, deep
breathing and coughing exercises, mobility expectations, goals for nutritional intake, discharge criteria, and
expected hospital stay).

- **No:** patient not provided with specific written instructions
- **Yes:** patient provided with specific written instructions

**Options:**

- Yes
- No

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**

- Hospitals can meet these criteria by providing ERIN pilot instructions, or by using their own instructions
    which address all of the elements above
**For ISCR**
- Hospitals can meet these criteria by providing ISCR Patient Education booklet or by using their own
instructions which address all of these elements:

```
Preoperative information
o Fasting times
o Oral carbohydrate
o Showering
```
```
Postoperative Information
o Pain control
o Deep breathing and coughing exercises, mobility expectations
o Goals for nutritional intake
o Discharge criteria
o Expected hospital stay
```

###### Variable Name: Preop Mechanical Bowel Prep

**Intent of Variable:** To capture patients who underwent a complete mechanical bowel preparation prior to surgery.

**Definition:** A mechanical bowel preparation refers to a medication taken by mouth (e.g. polyethylene glycol with or
without electrolytes) to clear fecal material from the bowel lumen.

**Criteria:**

- **Yes:** Patient underwent a mechanical bowel preparation prior to surgery
- **No:** Patient did not undergo a mechanical bowel preparation prior to surgery

**Options:**

- Yes
- No

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

- Assign “No” if the patient received only an enema or suppository
- Assign “No” if there is no documentation of a bowel prep that meets criteria.
- Assign “No”, if the bowel prep is started, but not completed in its entirety.

**Notes:
For ISCR sites:**

- If there is no consistent documentation of this information at your site, we recommend following up with
    nursing/surgery to determine whether it is done and where it is documented
- The purpose of this variable is to identify patients who have completed the mechanical bowel preparation.
    This would not include patients which attempted but could not tolerate or complete the process.


###### Variable Name: Preop Oral Antibiotics

**Intent of Variable:** To capture patients who **received oral antibiotics** prior to surgery.

**Definition:** Preoperative oral antibiotics include erythromycin, neomycin, and metronidazole.

**Criteria:**

- Yes: Patient received preoperative oral antibiotics within 24 hours prior to surgery
- No: Patient did not receive preoperative oral antibiotics

**Options:**

- Yes
- No

**Scenarios to Clarify (Assign Variable):**

-

**Scenaros to Clarify (Do Not Assign Variable):**

- Assign "No" if prophylactic antibiotics were only administered intravenously at the time of surgery and no
    oral antibiotics were received within 24 hours prior to surgery.
- Assign “No” if there is no documentation of preop oral antibiotics that meet criteria.
- Assign “No”, if the preop oral antibiotics were prescribed or started, but not completed.

**Notes:
For ISCR sites** :

- If there is no consistent documentation of this information at your site, we recommend following up with
    nursing/surgery to determine whether it is done and where it is documented.
- The purpose of this variable is to identify patients who have completed preoperative oral antibiotics. This
    would not include patients which attempted but could not tolerate or complete the process.
- If patient is taking other antibiotics for other medical conditions and not specifically for surgery, do not
    assign this variable.


##### Variable Name: Preop VTE Chemoprophylaxis

**Intent of Variable:** To capture whether patient received preoperative VTE chemoprophylaxis

**Definition:** VTE chemoprophylaxis agents include heparin, enoxaparin, and fondaparinux administered
subcutaneously immediately preoperatively or intraoperatively. High risk of bleeding is considered a
contraindication to the administration of VTE chemoprophylaxis. Patients who are at high risk of bleeding
complications have a contraindication to receiving VTE prophylaxis. Patients at high risk of bleeding include those
with:

- Active GI bleeding, cerebral hemorrhage, or retroperitoneal bleeding
- Documented bleeding risk
- Thrombocytopenia

**Criteria:**

- **Yes:** Patient received a dose of chemoprophylaxis preoperatively or intraoperatively
- **No:** Patient did not receive chemoprophylaxis preoperatively or intraoperatively
- No, high bleeding risk: Patient did not receive chemoprophylaxis preoperatively or intraoperatively, but
    has a documented contraindication to receiving VTE chemoprophylaxis (high risk of bleeding)

**Options:**

- Yes
- No
- No, high bleeding risk

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

- Do not assign yes if the first dose of VTE chemoprophylaxis is administered postoperatively

**Notes:**


###### Variable Name: Clear Liquids up to 2 hrs before Induction

**Intent of Variable:** To capture whether **patients take clear liquids up to 2 hours before surgery start time,** rather
than traditional fasting after midnight.

**Definition:** Clear liquids refer to transparent liquids that are easily digested, and include: water, juices without pulp,
lemonade, sport drinks, clear broth, clear sodas, ice pops, tea, jello.

High risk patients are those with:

- Delayed gastric emptying
- Gastroparesis
- Gastrointestinal obstruction
- Upper gastrointestinal malignancy

**Criteria:** Indicate whether the patient actually consumed clear liquids between midnight and 2 hours prior to
surgery, rather than traditional fasting after midnight.

- **Yes:** Consumption of clear liquids any time between midnight and 2 hours before surgery
- **No:** No consumption of clear liquids between midnight and 2 hours before surgery; consumption of
    liquids not documented
- No-high risk patient: Patient has one of the conditions listed above

**Options:**

- Yes
- No
- No-high risk patient

**Scenarios to Clarify (Assign Variable):**

- Assign as ‘Yes’ if there is documentation that patients consumed clear liquids or carbohydrate drinks in
    the preoperative holding area up to 2 hours prior to surgery.

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**


###### Variable Name: Use of Regional Anesthesia

**Intent of Variable:** To capture whether a form of regional anesthesia was employed intraoperatively for
postoperative pain control.

**Definition:** Regional anesthesia includes epidural analgesia with anesthetics or opioids, intrathecal (spinal) opioid
administration, and transversus abdominis plane (TAP) blocks.

- A thoracic epidural is placed in the T1-T12 levels, and is used for infusion of anesthetics or opioids (e.g.,
    bupivacaine, lidocaine, mepivacaine, fentanyl, morphine) into the epidural space for pain control during
    and after surgery. A thoracic epidural is indicated for an open case.
- Intrathecal (spinal) anesthesia is a single dose of intrathecal opioid and or anesthetic (e.g. morphine,
    fentanyl and/or lidocaine, procaine, ropivacaine) administered once prior to surgery.
- TAP blocks are performed under ultrasound guidance, where local anesthetic (e.g. ropivacaine,
    bupivicaine) is injected into the space between the internal oblique and transverse abdominis muscles to
    anesthetize the nerves supplying the anterior abdominal wall (T6 to L1). TAP blocks are performed at the
    end of the procedure and are indicated for laparoscopic surgery.

**Criteria:** Indicate whether a form of regional anesthesia was employed

- Yes, thoracic epidural:
    o A thoracic epidural was placed
- Yes, spinal anesthesia:
    o Intrathecal (spinal) anesthesia was performed
- Yes, TAP blocks:
    o TAP blocks were administered
- No: None of the above regional anesthesia methods were employed

**Options:**

- Yes, thoracic epidural
- Yes, spinal anesthesia
- Yes, TAP blocks
- No

**Scenarios to Clarify (Do Not Assign Variable):**

- Subcutaneous local wound injection of bupivacaine liposome injectable
    suspension/bupivacaine/lidocaine or OnQ Pump would not be included as a type of regional anesthesia.

**Notes:
For ISCR:**

- See examples per pathway


###### Variable Name: Use of Anti-emetic Prophylaxis

**Intent of Variable:** To capture whether anti-emetic prophylaxis was used.

**Definition:** Examples include:

- Antiemetics (cholinergic, dopaminergic (D2), serotonergic (5-HT3), or histaminergic)
- Dexamathasone; **OR**
- Omission of nitrous oxide; **OR**
- Total intravenous anesthesia with propofol and remifentanil; **OR**

**Criteria:** Indicate whether intraoperative anti-emetic interventions were used:

- Yes: If the patient has documented pre-operative anti-emetic interventions within 2 hours before
    surgery; OR if intraoperative anti-emetic interventions were used.
- No: Pre or Intraoperative anti-emetic intervention was not used**.**

**Options:**

- Yes
- No

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**


###### Variable Name: Use of Multi-modal Pain Management

**Intent of Variable:** To capture whether multimodal approaches to pain management were utilized postoperatively
within 48 hours of the surgery finish time.

**Definition:** Multimodal pain management refers to use of non-opioid analgesics to reduce opioid-related side
effects. Strategies or medications that would qualify include 2 or more of the following:

- Non-steroidals anti-inflammatory drugs (NSAIDs) (including ibuprofen, ketorolac, cyclooxygenase-2
    inhibitors)
- Acetaminophen
- Gabapentinoids (gabapentin or pregabalin)
- Ketamine
- Intravenous lidocaine (infusion)
- Regional anesthesia (refer to “Use of Regional Anesthesia” variable)

**Criteria:** Indicate whether a multimodal approach to pain management was used in the postoperative period.

- **Yes:** Two more of the above analgesics were administered (simultaneously) in the postoperative period
    within 48 hours of surgery finish time
- **No:** Two or more of the above analgesics were not administered simultaneously in the postoperative
    period within 48 hours of surgery finish time

```
Options:
```
- Yes
- No

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

- PRN orders for pain medication alone would not qualify

**Notes:**

- Combination opioid medications which include acetaminophen, do not count as a dose of
    acetaminophen.


###### Variable Name: First Postop VTE Chemoprophylaxis Dose

**Intent of Variable:** To capture the date and time of first VTE prophylaxis dose following surgery

**Definition:** VTE chemoprophylaxis agents include heparin, low molecular weight heparin (e.g. enoxaparin,
dalteparin) and fondaparinux administered subcutaneously.

**Criteria:** Specify the date and time of the first dose of VTE chemoprophylaxis administered following surgery.

- Enter date (mm/dd/yyyy)
- Enter time (hh:mm)(00:00 – 24:00)
- N/A: Patient discharged without receiving VTE prophylaxis or VTE prophylaxis documentation unavailable

**Options:**

- Enter date (mm/dd/yyyy)
- Enter time (hh:mm)(00:00 – 24:00)
- N/A

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

- If the patient has a documented high risk of bleeding and did not receive VTE chemoprophylaxis, mark
    “N/A”
- If a time is not available, you may enter 00:00 in this field.

**Notes:**


###### Variable Name: First Postop Mobilization

**Intent of Variable:** To capture the date and time when a patient is first mobilized following surgery.

**Definition:** Mobilization is defined as ambulation (any distance or length of time), including with the assistance of a
walking aid.

A patient has been mobilized if they perform either of the following:

- Ambulation a distance of 10 feet or more
- Ambulation for a duration of 2 minutes or more

**Criteria:** Specify the first documented date and time of patient ambulation following surgery.

- Enter date (mm/dd/yyyy)
- Enter time (hh:mm)(00:00 – 24:00)
- N/A: Patient discharged prior to mobilization or documentation of first mobilization unavaiable

**Options:**

- Enter date (mm/dd/yyyy)
- Enter time (hh:mm)(00:00 – 24:00)
- N/A

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

- Standing at bedside
- Up to chair

**Notes:**

- If a time is not available, you may enter 00:00 in this field


###### Variable Name: First Postop Intake of Liquids

**Intent of Variable:** To capture the date and time when a patient was first ordered clear liquids following surgery.

**Definition:** Clear liquids refer to any transparent liquids that are easily digested, and include: water, juices without
pulp, lemonade, sport drinks, clear broth, clear sodas, ice pops, tea, or jello.

**Criteria:** Specify the first documented date and time the patient was ordered clear liquids following surgery

- Enter date (mm/dd/yyyy)
- Enter time (hh:mm)(00:00 – 24:00)
- N/A: Patient discharged prior to intake of liquids or documentation of intake of liquids unavailable

**Options:**

- Enter date (mm/dd/yyyy)
- Enter time (hh:mm)(00:00 – 24:00)
- N/A

**Scenarios to Clarify (Assign Variable):**

- Regular or other diet includes clear liquids
- Diet order is sufficient to assign the date

**Scenarios to Clarify (Do Not Assign Variable):**

- Ice chips order is not sufficient to assign the date

**Notes:**

- If a time is no available, you may enter 00:00 in this field


###### Variable Name: First BID Mobilization

**Intent of Variable:** To capture the first date following surgery when patients are mobilized BID**.**

**Definition:** Mobilization is defined as ambulation (any distance or length of time), including with the assistance of a
walking aid. BID mobilization is defined as two documented episodes of ambulation on the same calendar day. A
patient has been mobilized if they perform either of the following:

- Ambulation a distance of 10 feet or more
- Ambulation for a duration of 2 minutes or more

**Criteria:** Indicate the first date when there were at least two documented episodes of mobilization on the same
calendar day:

- Enter date (mm/dd/yyyy)
- Enter time (hh:mm) (00:00 – 24:00)
- N/A: Patient discharged prior to BID mobilization or documentation of BID mobilization unavailable

Options:

- Enter date (mm/dd/yyyy)
- Enter time (hh:mm) (00:00 – 24:00)
- N/A

**Scenarios to Clarify (Assign Variable):**

- If the patient ambulates more than twice on the same calendar date

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**

- If a time is not available, you may enter 00:00 in this field


###### Variable Name: First Postop Intake of Solids

**Intent of Variable:** To capture the date and time when a patient first ordered to receive solids following surgery.

**Definition:** Solid food indicates non-liquid, non-puree food (e.g., regular diet, low residue diet, cardiac/diabetic
diet).

**Criteria:** Specify the first documented date and time the patient receives solids following surgery

- Enter date (mm/dd/yyyy)
- Enter time (hh:mm)(00:00 – 24:00)
- N/A: Patient discharged prior to intake of solids or documentation of intake of solids unavailable

**Options:**

- Enter date (mm/dd/yyyy)
- Enter time (hh:mm)(00:00 – 24:00)
- N/A

**Scenarios to Clarify (Assign Variable):**

- Diet ordered sufficient (does not require documentation of whether patient consumes their meal)

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**

- If a time is not available, you may enter 00:00 in this field


###### Variable Name: Foley Removal

**Intent of Variable:** To capture the date and time of urinary catheter removal following surgery.

**Definition:** A urinary catheter (Foley) is typically placed at the time of surgery and removed within the first 48 hours
after surgery.

**Criteria:** Indicate the documented date and time of urinary catheter removal, or indicate if the patient did not have
a Foley placed for the procedure.

- Enter date (mm/dd/yyyy)
- Enter time (hh:mm)(00:00 – 24:00)
- N/A: No Foley placed pre- or intraoperatively

**Options:**

- Enter date (mm/dd/yyyy)
- Enter time (hh:mm)(00:00 – 24:00)
- N/A

**Scenarios to Clarify (Assign Variable):**

- If Foley was removed >48 hours after operation end time, you will be prompted to answer the following
    variable “Prolonged Foley Catheterization”.
- Enter date and time of urinary catheter removal, even if the patient is subsequently straight-cathed or
    has their urinary catheter replaced for urinary retention.
- If Foley is removed at the end of the case, specify the date and time of the end of the procedure.
- If patient is discharged from the hospital with a Foley in place, please enter discharge date and time as
    date and time.

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**

- If a time is not available, you may enter 00:00 in this field


###### Variable Name: Prolonged Foley Catheterization

**Intent of Variable:** To capture Foley urinary bladder catheters that remained in place beyond 48 hours after
surgery

**Definition:** Foley catheters should be removed within 48 hours after surgery. If the Foley remains in place longer
than 48 hours after surgery, this is considered prolonged Foley catheterization, and it should be documented in the
chart why the Foley was kept. Examples of clinical reasons for prolonged Foley catheterization include performance
of a urologic, gynecologic, or perineal procedure, concern for a bladder injury at the time of surgery, and others.

**Criteria:** Indicate whether the patient had prolonged Foley catheterization, and if so, whether a clinical reason was
documented to maintain the Foley

- No documented reason: The patient’s Foley catheter remained in place longer than 48 hours after surgery,
    and no clinical reason was documented
- Documented reason: The patient’s Foley catheter remained in place longer than 48 hours after surgery, but
    a clinical reason was documented

**Options:**

- Blank
- No documented reason
- Documented reason

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

- If the patient’s Foley catheter was removed within 48 hours after surgery, but reinserted for urinary
    retention, a change in clinical status requiring urinary output monitoring, etc., do not assign “Prolonged
    Foley Catheterization”. Enter date and time of original Foley removal under “Foley Removal” variable.

**Notes:**


###### Variable Name: IV Fluid Discontinuation

**Intent of Variable:** To capture the date and time of maintenance intravenous fluid discontinuation following
surgery.

**Definition:** Maintenance intravenous fluids are run at a continuous, steady rate (usually 42 – 150 cc/hour).

**Criteria:** Indicate the date and time of maintenance intravenous fluids discontinuation, or if the patient did not
receive IV fluids postoperatively.

- Date (mm/dd/yyyy)
- Time (hh:mm)(00:00 – 24:00)
- No postoperative IV fluids administered

**Options:**

- Date (mm/dd/yyyy)
- Time (hh:mm)(00:00 – 24:00)
- No postoperative IV fluids administered

**Scenarios to Clarify (Assign Variable):**

- Enter date and time if maintenance rate intravenous fluids are stopped, even if the patient subsequently
    receives a bolus of a set volume of fluid (e.g., 500cc or 1,000cc).
- Enter date and time if the maintenance rate intravenous fluids are stopped, but are subsequently
    resumed for a change in the patient’s clinical status.

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**

- If a time is not available, you may enter 00:00 in this field


###### Variable Name: Date of Return of Bowel Function

**Intent of Variable:** To capture the date on which patients first have return of bowel function.

**Definition:** Return of bowel function has occurred when the patient has passed flatus or had a bowel movement.

**Criteria:** Indicate the first date on which return of bowel function occurs.

- Enter date (mm/dd/yyyy)
- N/A: Patient discharged before return of bowel function or documentation of return of bowel function
    unavailable

**Options:**

- Enter date (mm/dd/yyyy)
- N/A

**Scenarios to Clarify (Assign Variable):**

- For patients with a stoma, bowel function would be indicated by stoma output of stool.

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**


###### Variable Name: Date Tolerating Diet

**Intent of Variable:** To capture the date on which patients first tolerated a diet.

**Definition:** First date on which the patient tolerated oral intake including at least 1 solid meal and could drink
liquids (800-1,000cc) without need for intravenous fluids.

**Criteria:** Indicate the first date on which the patient tolerated a diet.

- Enter date (mm/dd/yyyy)
- N/A: Patient discharged before tolerating diet or documentation of diet toleration unavailable

**Options:**

- Enter date (mm/dd/yyyy)
- N/A

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**

- While vomiting may be a sign that a patient did not tolerate their diet, vomiting can be due to multiple
    factors and we do not have a specific threshold defined for when vomiting indicates lack of tolerating
    diet. Documentation of emesis/vomiting by itself is not an indication that a patient did not tolerate the
    diet. However, if documentation indicates directly that a patient both was not tolerating a diet and had
    vomiting, then do not assign this variable.
- Solid food indicates non-liquid, non-puree food (e.g., regular diet, low residue diet, cardiac/diabetic diet).


###### Variable Name: Date Pain Controlled with PO Medication

**Intent of Variable:** To capture the date on which patient’s pain is controlled with oral (PO) medication alone.

**Definition:** First date on which pain is adequately controlled with oral pain medications alone for 24 hours without
significant pain (significant pain is a score **>** 4 on a scale from 0 to 10).

**Criteria:** Indicate the first date on which the patient has adequate pain control without use of intravenous or
epidural pain medications.

- Enter date (mm/dd/yyyy)
- N/A: Patient discharged prior to documented pain control on PO medication or documentation of pain
    control on PO medication unavailable

**Options:**

- Enter date (mm/dd/yyyy)
- N/A

**Scenarios to Clarify (Assign Variable):**

- Assign the date even if the patient has a continuous subcutaneous wound infusion device (e.g. OnQ
    Pump) or topical pain patch in place.

**Scenarios to Clarify (Do Not Assign Variable):**

- Do not assign date if thoracic epidural was in place or discontinued within the last 24 hours

**Notes:**

- If pain is controlled with PO pain medications (which may include PO narcotic medication) this would be
    acceptable to assign as date controlled with PO medication.


## Measures


###### Variable Name: Preop Surgical Plan and Goals of Care Communicated

**Intent of Variable:** To capture whether the surgeon discussed the patient’s diagnosis, treatment options, final
surgical plan, and the patient’s goals of care during a preoperative visit.

**Definition:** The surgical plan includes the reason the operation is being performed (documentation of the
diagnosis), the treatment options that were discussed, and the surgical procedure to which the patient is
consenting. Goals of care can include maximizing survival, maximizing the amount of time with good function, or
any other outcome that is relevant to the patient in the decision-making process.

**Criteria:** Indicate whether there is documentation in a preoperative note that the surgeon communicated the
diagnosis, discussed treatment options, the ultimate surgical procedure that will be performed, AND there is
documentation that the patient’s goals of care were discussed.

- **Yes:** All of the above elements are documented in a preoperative note
- **No:** Not all of the above elements are documented in a preoperative note
- **N/a:** Patient was not seen in a preoperative clinic

**Options:**

- Yes
- No
- N/A

**Scenarios to Clarify (Assign Variable):**

- Assign this variable as long as there is documentation that the final surgical plan and the patient’s goals
    of care were discussed.

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**


###### Variable Name: Identification of Major Co- morbid Medical Conditions

**Intent of Variable:** To capture whether the surgeon documented the patient’s major medical comorbidities in a
preoperative visit.

**Definition:** Major comorbid medical conditions include a history of stroke, coronary artery disease, a history of
myocardial infarction or cardiac arrest, atrial fibrillation, hypertension, hyperlipidemia, congestive heart failure,
history of venous thromboembolism, chronic obstructive pulmonary disease, asthma, renal failure or chronic
kidney disease, malignancy, inflammatory bowel disease, or any other condition that is actively managed by
another healthcare provider.

**Criteria:** Indicate whether there is documentation in a preoperative note by the surgeon of any of the patient’s
major medical comorbidities

- **Yes:** There is documentation of one or more medical comorbidity(ies) (or documentation that the patient
    has no comorbidities) in a preoperative note
- **No:** There is no documentation in a preoperative note of the presence or absence of comorbidities
- **N/A:** Patient was not seen in a preoperative clinic

**Options:**

- Yes
- No
- N/A

**Scenarios to Clarify (Assign Variable):**

- Assign the variable if at least one comorbidity is documented, even if the patient has additional
    comorbidities documented elsewhere in the medical record.

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**


###### Variable Name: Tobacco Screening and Cessation Intervention

**Intent of Variable:** To capture whether the surgeon screened for tobacco use and offered cessation aides during a

###### preoperative visit.

**Definition:** Tobacco use screening entails asking the patient if they are a current or former smoker or user of
tobacco-containing products. If the patient is a current tobacco user, the surgeon should formally provide cessation
counseling, which includes formally recommending that the patient quit smoking and offering the patient smoking
cessation aides including nicotine patches, gum, counseling, or medication. If the surgery is elective, the surgeon
should counsel delaying surgery until the patient has quit smoking.

**Criteria:** Indicate whether there is documentation in a preoperative note by the surgeon of the patient’s tobacco
use history, and if the patient is a current smoker, indicate whether there is documentation that cessation
counseling was performed

- **Yes:** There is documentation of the patient’s tobacco use history, and if the patient is a current smoker,
    there is documentation that cessation counseling was performed
- **No:** There is no documentation in a preoperative note of the patient’s tobacco use history, OR if the
    patient is a current smoker, there is no documentation that cessation counseling was performed
- **N/A:** Patient was not seen in a preoperative clinic

**Options:**

- Yes
- No
- N/A

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**


###### Variable Name: Perioperative Composite

**Intent of Variable:** To capture whether the surgeon reviewed or updated a history and physical, reviewed recent
laboratory results, and verified the site and side of surgery in the immediate preoperative period.

**Definition:** A full history and physical must be performed within the 30 days prior to surgery and must be updated
within the 24 hours prior to surgery. Laboratory results that come back between the last preoperative clinic visit
and the procedure date should be reviewed by the surgeon prior to surgery. The site and side of surgery should be
verified by the surgeon on the day of surgery.

**Criteria:** Indicate whether there is documentation of an updated history and physical (H&P), review of recent
laboratory results, and verification of the site and side of surgery by the surgeon within the 24 hours prior to
surgery.

- **Yes:** There is documentation of an updated H&P, review of laboratory results, and verification of site and
    side of surgery within the 24 hours prior to surgery.
- **No:** There is incomplete or no documentation of an updated H&P, review of laboratory results, and
    verification of site and side of surgery within the 24 hours prior to surgery.

**Options:**

- Yes
- No

**Scenarios to Clarify (Assign Variable):**

- Assign the variable as long as there is documentation of an updated H&P and the site and side of surgery
    within the 24 hours before surgery.

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**


###### Variable Name: Intraoperative Timeout Safety Checklist

**Intent of Variable:** To capture whether an intraoperative timeout safety checklist was employed prior to incision.

**Definition:** An intraoperative timeout safety checklist is performed prior to incision, and includes verification of the
patient’s name, the procedure, laterality, confirmation of site marking, allergies, confirmation of antibiotic
prophylaxis administration, confirmation of administration of VTE prophylaxis if applicable, anticipated equipment
needs, placement of the Bovie pad, correct patient positioning, and display of essential imaging. All staff involved in
the procedure, including the anesthesiologist, the surgeon, and circulating and scrub nurses are required to
participate.

**Criteria:** Indicate whether there is documentation that an intraoperative timeout safety checklist was performed
prior to incision.

- **Yes:** There is documentation that an intraoperative timeout safety checklist was performed prior to
    incision.
- **No:** There is no documentation that an intraoperative timeout safety checklist was performed prior to
    incision.

**Options:**

- Yes
- No

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**


###### Variable Name: Postoperative Care Coordination with Primary/Referring Provider

**Intent of Variable:** To capture whether the surgeon communicated with the patient’s primary care physician
and/or referring provider regarding the procedure performed.

**Definition:** Following a surgical procedure, a surgeon should communicate with the patient’s primary care provider
and/or referring provider. This communication should include the procedure performed, and may also include
medication updates, anticipated follow-up, and expectations regarding recovery.

**Criteria:** Indicate whether there is documentation in the medical record that the surgeon communicated with the
patient’s primary care provider and/or referring provider following surgery.

- **Yes:** There is documentation that the surgeon communicated with the primary/referring provider
    following surgery
- **No:** There is no documentation that the surgeon communicated with the primary/referring provider
    following surgery

**Options:**

- Yes
- No

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**


## Follow Up


###### Variable Name: Complete 30-Day Follow-Up

**Intent of Variable:** To capture mortality and morbidity data through the 30 th day after the primary procedure.
Sites must consistently complete full 30 day follow-up on a minimum of 80 % of the cases submitted to the
Program. Sites with complete 30 day follow-up rates of less than 80% will not be included in the Semiannual
Report.

**Definition:** The ACS NSQIP requires the reporting of mortality and morbidity data up to and including the 30 th day
after the primary procedure on all cases entered into the Program.

**Criteria:** A minimum of three (3) attempts should be made to contact the patient.

**Options:**

- Yes
- No
    o If no, enter the number of days from the drop down that you were able to follow this case.
    o Assign the methods and number of attempts which were utilized to obtain follow-up information.
- **Methods**
    o **Phone**
    o **Letter**
    o **Email**
    o **Documentation**
    o **Other**
- **Number of attempts**
    o **1-10**

**Scenarios to Clarify (Assign Variable):**

- A death that occurs within 30 days after the primary procedure is considered full 30 day follow-up as no
    additional follow-up can be obtained.

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**

- All reasonable attempts to obtain complete follow-up data should be made by the SCR and documented
    in this section. The SCR will incorporate some or all of the strategies for obtaining follow-up data
    recommended in the ACS NSQIP Operations Manual: Appendix G – Policies & Procedures.
- If a patient returns a 30-day follow-up letter and reports that they developed one of the NSQIP
    postoperative occurrences within 30-days of the primary procedure, the patient or physician should be
    contacted to determine if they meet the criteria of the definition to assign the postoperative occurrence.


###### Variable Name: Patient Contact Management

**Intent of Variable:** To assist with SCR workflow management.

**Definition:** This field is used to assist the SCR in managing patient follow up activities.

**Criteria:** Enter the method of completion for 30 day follow-up.

**Options:**

- Contact Date
    o Contact Action
    o Phone
    o Letter
    o Email
    o Documentation
    o Other
- Contact Results
    o No answer
    o Left message
    o Letter/Email sent
    o Letter/Email received
    o Talked to patient
    o Talked to family or caregiver
    o Incorrect contact information
    o Patient refused
    o Family or caregiver refused
    o Other
- Contact Notes

**Scenarios to Clarify (Assign Variable):**

-

**Scenarios to Clarify (Do Not Assign Variable):**

-

**Notes:**

- The **Patient Contact Management** field is required and will be audited during an IRR.
