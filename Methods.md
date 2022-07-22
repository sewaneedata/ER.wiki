The interactive dashboard depicts our findings from the 2019 Tennessee Hospital Discharge data from patients in the South Cumberland Plateau. 

# Scrubbing/adjusting the data

1. **"scp_data2":** The data set was narrowed down to only include information on patients from the 12 zip codes of the Plateau.
2. **"data_scrub.R":** The columns were scrubbed, removing all columns that were deemed unnecessary to our data analysis based on our research questions. We removed nearly 200 columns in this process.
3. **"prep_data.R":** Columns were added to the data set (all of which is clearly outlined and explained in the "prep_data.R" script) that make code easier and more easily reproducible. We added around 12 new columns in this process.

# Creating vectors

We created vectors containing non-emergent ICD-10 codes and ACSC ICD-10 codes in order to compare appropriate ER visits vs. ER overuse visits.

* The ACSC vector was created from documents from New York University and the UK’s Health Services and Delivery Research. 

* The non-emergent vector contains information from the Division Of Medical Assistance and Human Services. This vector was scrubbed of any duplicates in the ACSC vector to avoid overlap.

We created vectors of dental, mental health, and substance abuse conditions as well, so we could take a deeper dive into what types of conditions patients were visiting the ER for.

* The mental health and substance abuse vectors were created in R using "for-loops".
* The dental conditions vector was created by taking the dental codes from the document used to create the ACSC vector.


# Investigating ER overuse

Information on ER Overuse is derived from 3 columns: ER_Record_Flag, Patient_Zip, and Diag1-18. 

* **ER_Record_Flag** is a “Y/N" indicator of whether or not the patient visited the ER during that hospital visit. This included both inpatient and outpatient ER visits. ER_Record_Flag is essential in the tracking of ER Overuse, as it is our main indicator of whether or not that hospital visit was in the ER or elsewhere in the hospital. 

* **Patient_Zip** was used to help us visualize where people from the South Cumberland Plateau are going for medical services and what areas have the most ER Overuse. 

* **Diag1-18** are the columns that helped us in determining which ER visits were for Emergency, ACSC, and Non-Emergency Visits. 

  * **Diag1** is the main column we focused on, as it was the primary diagnosis of the entire patient visit. By using Diag1, we could determine which ER visits were instances of ER overuse. 
