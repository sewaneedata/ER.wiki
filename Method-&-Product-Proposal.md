# Product Proposal

The final product is an interactive dashboard designed in RShiny showing information regarding ER overuse by zip code, patient demographics, ACSC vs. Non-Emergent vs. Emergency ER visits, and relationships between insurance and instances of ER overuse. The dashboard will have 3 tabs, each containing unique graphs depicting the topic of the tab. Some graphs will have widgets for the user to interact with to select what they are viewing on the data, for example, select what zip code they are viewing or what age range. The main tab will introduce general main findings, as well as provide a general description of what our project is and the vocab needed to understand the scope of the problem. Each tab will include graphs and descriptions. 

The interactive dashboard was explicitly requested by the client, South Cumberland Health Network (SCHN). An interactive dashboard will provide a detailed and effective means of presenting the data findings while also providing the flexibility for the SCHN to explore all aspects of the data. As of now, the client has an understanding that ERs are being overused as a result of general ER Overuse symptoms appearing in local hospitals and medical professionals' first-hand experiences, however, there is a lack of data to support these claims. The interactive dashboard provides data-based insight into the access barriers that exist in this community and will inform the SCHN's advocacy moving forward.

# Methods

The interactive dashboard will depict our findings from the 2019 Tennessee Hospital Discharge data from patients in the South Cumberland Plateau. The SCHN defines the South Cumberland Plateau to a specific geographical region, in which we retrieved 12 zip codes from the defined area. 

From there, the data set was narrowed to patients who are from those zip codes in order to see where those patients are seeking medical care, and for what reasons. Information on ER Overuse is derived from 3 columns: ER_Record_Flag, Patient_Zip, and Diag1-18. 

**ER_Record_Flag** is a “Y/N" indicator of whether or not the patient visited the ER during that hospital visit. This included both inpatient and outpatient ER visits. ER_Record_Flag is essential in the tracking of ER Overuse, as it is our main indicator of whether or not that hospital visit was in the ER or elsewhere in the hospital. 

**Patient_Zip** was used to help us visualize where people from the South Cumberland Plateau are going for medical services and what areas have the most ER Overuse. 

**Diag1-18** are the columns that helped us in determining which ER visits were for Emergency, ACSC, and Non-Emergency Visits. 

* **Diag1** is the main column we focused on, as it was the primary diagnosis of the entire patient visit. By using Diag1, we could determine which ER visits were instances of ER overuse. 

We created vectors containing non-emergent ICD-10 codes and ACSC ICD-10 codes in order to compare emergency visits vs. ACSC/Non-Emergent.

* The ACSC vector was created from documents from New York University and the UK’s Health Services and Delivery Research. 

* The non-emergent vector contains information from the Division Of Medical Assistance and Human Services. This vector was scrubbed of any duplicates in the ACSC vector to avoid overlap.

