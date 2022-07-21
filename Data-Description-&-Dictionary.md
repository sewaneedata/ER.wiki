# Data Description

The following is a detailed description of the breakdown of the data being used.

**SCP_Data2:** 
Final dataset; South Cumberland zip codes

Our final, scrubbed data set. This data set was created by filtering “discharges_anon” to only include zip codes within the South Cumberland as defined by the South Cumberland Health Network (all of Grundy County, parts of Franklin and Marion). Columns regarding date/time of patient visit and patient personal information have been removed to preserve patient privacy. A letter has been assigned to each zip code so they remain anonymous, but are individually identifiable. We will be using this dataset to data-mine (track visits regarding non-emergency/ACS conditions which are indicators of ER Overuse) and create our final deliverable.

**Discharge_Anon:**
Anonymized TN Discharge Data

All inpatient and outpatient discharge data from the state of Tennessee in 2019. This dataset was created through the combination of the Inpatient and Outpatient data provided by the State of Tennessee, which has columns regarding date/time of patient visit and patient personal information removed to preserve patient privacy. This dataset has approximately 5.5 million rows of data, with 250+ columns. This dataset was used to create the shrunken dataset, SCP_Data2.

**IP19_redacted:**
Inpatient Discharge Data

All of the inpatient data from Tennessee (2019) provided by the State of Tennessee. This dataset was used to make discharge_anon. It is not actively being used in data analysis. 

**OP19_redacted:**
Outpatient Discharge Data

All of the outpatient data from Tennessee (2019) provided by the State of Tennessee. This dataset was used to make discharge_anon. It is not actively being used in data analysis.

**Non_Emergenct_ICD_10:**
List of Non-Emergent ICD-10 Codes

This dataset was taken from a PDF listing non-emergent/low acuity ICD-10 codes provided by the Division Of Medical Assistance and Human Services. This list is used to identify diagnoses that are not considered emergencies and will be used to flag non-emergency hospital visits. The list was originally in PDF format, and was then transformed into a google sheet to easily be read into R. This data was deemed credible as it is written by a department of the Health and Human Services. 

**ACSC_ICD_10:**
Ambulatory Care Sensitive Conditions ICD-10 Codes

This dataset was taken from a PDF from New York University listing all Ambulatory Care Sensitive ICD-10 Codes. The document provides general categories and their ICD-10 codes. The document was written by John Billings, Professor of Health Policy and Public Service, who worked closely with the Robert Wood Johnson Foundation on an Ambulatory Care project with the State of New York. The list was originally in PDF format and was then transformed into a google sheet to easily be read into R. This data was deemed credible and accurate from the credibility of the author and because the information provided aligns with other resources about ACSC conditions. 

**tl_2019_us_zcta510:**

This file is needed to run any maps in the dashboard. You can access these files at [TIGER/Line Shapefiles](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html). The shapefile used in our dashboard is the 2019 zip code data from the entire state of Tennessee.


# Data Dictionary

The following is a detailed description of the columns used in the data set and their meaning.

**File_Type:** Indicates whether the visit was inpatient or outpatient.

**Hospital_ID:** Hospital Identification Number.

**Type_Bill:** 4 digit code describing what kind of hospital the visited facility is.

**Patient_Zip:** Patient Zipcode.

**Patient_Sex:** Sex of patient.

**Admission_Type:** Code indicating the priority of the admission or visit.

**Admission_Source:** The point of origin of this admission.

**Patient_Discharge_Status:** Location in which patient was discharged to. 

**Creation_dt:** Date the bill was created or prepared for submission.

**Total_Tot_Chrg:** Total for all the Total Charges by Revenue Code Fields for the bill (both covered and non-covered charges).

**Total_Non_Cvrd_Chrg:** Total cost not covered by Insurance.    
   
**Primary_Payer_Class_Cd - Tertiary_Payer_Class_Cd:** Name or type of payer organization from which the hospital first expects some payment for the bill.

**Primary_Patient_Rel_Insr - Tertiary_Patient_Rel_Insr:** Patients relationship to the insured.

**Diag1:** ICD-10-CM code is describing the principal diagnosis at the time of admission or develop subsequently.   

**Patient_Reason_Visit1 - Patient_Reason_Visit3:** ICD-10 codes of patient’s reason for visit.

**JARID:** Joint Annual Report ID, used for hospital identification.

**Patient_Race_Ethnicity:** Race and Ethnicity of patient.

**Type_ER_Visit:** Hospital distinguishing if visit was non-emergency, urgent, or emergency.    
   
**Outcome_ER_Visit:** Distinguishing if patient was treated in ER.

**Patient_ID:** Patient ID from hospital.

**TN_Co_Res:** County of patient residence. 
 
**Race:** Race of patient.

**Age:** Age of patient.

**ER_Record_Flag:** Indicator if the patient was in the Emergency Room. 
           
**TN_Res_Flag:** Indicator if the patient is a TN resident.

**TN_Co_Unk:** Indicator if the patient county is unknown.

**MS_MDC:** Major Diagnostic Category for the patient visit.

# Important Vocabulary

**Ambulatory Care Sensitive Conditions (ACSC):** Health condition diagnoses for which timely and effective outpatient care can help to reduce the risks of hospitalizations.

**Ambulatory Care:** Patient is able to move around and walk; outpatient care.

**Outpatient Care:** Any service without being admitted into a hospital; Ex: X-rays, routine physicals, cancer treatments, etc.

**Acuity:** Level of severity of an illness.

**Patient Acuity:** Measurement of intensity of nursing care needed for a patient; level of attention a patient needs.

**Non-Emergent/Low-Acuity Conditions:** Semi-Urgent or non-urgent conditions that require a low amount of nursing care and attention.

**ER Overuse:** Using the ER for non-emergent or ambulatory care-sensitive conditions.

**ICD-10 Codes:** International Classification of Diseases system used to clarify and code all diagnoses, symptoms, and procedures recorded with hospital care.

**South Cumberland Plateau:** South Cumberland Health Network defines the South Cumberland Plateau as the area that it serves, which encompasses all of Grundy county and parts of Marion and Franklin counties. The following link visualizes this area.

[South Cumberland Plateau map.png.pdf](https://github.com/sewaneedata/ER/files/9162225/South.Cumberland.Plateau.map.png.pdf)


