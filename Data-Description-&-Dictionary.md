# Data Description

The following is a detailed description of the breakdown of the data being used.

**SCP_Data2:** 
Final dataset; South Cumberland zip codes

Our final, scrubbed data set. This data set was created by filtering “discharges_anon” to only include zip codes within the South Cumberland as defined by the South Cumberland Health Network (all of Grundy County, parts of Franklin and Marion). Columns regarding date/time of patient visit and patient personal information have been removed to preserve patient privacy. A letter has been assigned to each zip code so they remain anonymous, but are individually identifiable. We will be using this dataset to data-mine (track visits regarding non-emergency/ACS conditions which are indicators of ER Overuse) and create our final deliverable.

**Discharge_Anon**
Anonymized TN Discharge Data

All inpatient and outpatient discharge data from the state of Tennessee in 2019. This dataset was created through the combination of the Inpatient and Outpatient data provided by the State of Tennessee, which has columns regarding date/time of patient visit and patient personal information removed to preserve patient privacy. This dataset has approximately 5.5 million rows of data, with 250+ columns.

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

This dataset was taken from a PDF from New York University listing all Ambulatory Care Sensitive ICD-10 Codes. The document provides general categories and their ICD-10 codes. The document was written by John Billings, Professor of Health Policy and Public Service, who worked closely with the Robert Wood Johnson Foundation on an Ambulatory Care project with the State of New York. The list was originally in PDF format, and was then transformed into a google sheet to easily be read into R. This data was deemed credible and accurate as from the credibility of the author and the information provided aligning with other resources about ACSC conditions. 
