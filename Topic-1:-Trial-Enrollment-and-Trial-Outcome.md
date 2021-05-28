The first thing one needs to be able to capture is the time period for which a person was enrolled into a clinical trial and what this particular trial was. This is similar to what is stored in the existing OMOP observation period table, which records time spans for which a person is at-risk to have clinical events recorded within the source systems (concept 44814723, ‘Period while enrolled in study’). However, such an observation period is not trial-specific and does not offer the granularity needed for trial enrollment. Patient events that cause trial granularity are for example informed consent, patient eligibility, trial arm randomisation and trial withdrawal. Therefore we will have to look at different options to capture the different trial enrollment events or statuses a person will have during the trial enrollment, especially during trial start and trial end.  

## Proposed convention  

We propose to store trial enrollment and outcomes as an [observation](https://ohdsi.github.io/CommonDataModel/cdm531.html#observation) for each event related to a person’s trial status. This does not require making any changes to the existing CDM definition. The start and end dates of a person’s enrollment in a trial can be captured in two separate observations. Examples of these observations are shown in Table 1 and Table 2. The observation concepts used are children of the SNOMED concept “Research administrative status” ([4204933](https://athena.ohdsi.org/search-terms/terms/4204933)), which subsumes several child concepts indicating the start of a trial enrollment, trial status updates or the reason for ending it.  


Figure 1 shows a diagram of patient events and their corresponding concepts during a clinical trial. For three events associated with patient eligibility and trial arm randomization, there are currently no appropriate concepts available:

* For the two eligibility concepts, there are only general research study counterparts available: “Not eligible for participation in research study” (concept id 44811374) and “Eligible for participation in research study” (concept id 44811245). Ideally these would be trial specific.
* Clinical trial arm randomization could potentially be captured by the observation “Clinical trial arm” (concept id 37208111).  

Novel concepts are discussed in [Topic 5](https://github.com/OHDSI/ClinicalTrialsWGETL/wiki/Topic-5:-Novel-Concepts).  

## Examples  

See also: [https://forums.ohdsi.org/t/omop-cdm-and-clinical-trials/2109/7](https://forums.ohdsi.org/t/omop-cdm-and-clinical-trials/2109/7)  

_Trial enrollment_  

Consent given

| Field Name             | Value |
| ---------------------- | - |
| person_id              | 1 |
| observation_concept_id | 4163733 (Patient consented to clinical trial) |
| observation_date       | 2015-10-01 |

Table 1. Example of observation record excerpts indicating a person’s trial enrollment  

[[images/fig_01.png]]  

Figure 1. Patient events and corresponding mappings during trial start  

In figure 2, outcome events happening during trial end are captured. There are two possible outcome events: “Completion of clinical trial” (concept id 4042840) and Patient withdrawn from trial” (concept id 4163733). These are stored as observation records. Reasons for withdrawal for the observation “Patient withdrawn from trial” are stored as value_as_concept_id of this observation. Table 2 and 3 show examples of these types of observations.  

_Trial outcome_  

Full completion of clinical trial  

| Field Name             | Value |
| ---------------------- | - |
| person_id              | 1 |
| observation_concept_id | 40482840 (Completion of clinical trial)|
| observation_date       | 2016-05-30 |

Table 2. Example of observation record excerpts indicating a person’s full trial completion  

Patient withdrawn from trial  

| Field Name             | Value |
| ---------------------- | - |
| person_id              | 1 |
| observation_concept_id | 4042840 (Completion of clinical trial)|
| observation_date       | 2016-05-30 |

Table 3. Example of observation record excerpts indicating a person’s trial withdrawal  

[[images/fig_02.png]]  

Figure 2. Trial outcomes and corresponding mappings  

Concepts on three patient withdrawal reasons (patient’s decision to withdraw, withdrawal because of a serious adverse event, and withdrawal decided by the investigator) are missing. Novel concepts need to be created in order to capture all trial outcome events.  

Although this approach allows the capture of a person’s start and end of a trial enrollment, as well as other trial status updates, it does not provide a straightforward way to further specify the person’s treatment protocol. For a convention for arm assignment, see [Topic 4](https://github.com/OHDSI/ClinicalTrialsWGETL/wiki/Topic-4:-Study-Information-and-Arm-Assignment).  

Upon re-screening, oftentimes the patient will get a new study ID number. In OMOP, we want a person row to represent a single patient and have a way to link them to each of their study ID numbers and associated visits/data. We leave it to the discretion of the ETL implementer as to what extent to go to identify the same persons with different subject_ids.  

_Observation period_  

When building cohorts or conducting characterization analysis in Atlas, only the current observation period is considered. Hence, instead of capturing clinical trial epochs as separate records in the OMOP CDM observation period table, we propose to store one observation period record only per clinical trial subject, so analysis can be completed across the whole clinical trial duration.  

The single observation period record per person covers the timespan for which a person is “at-risk” to have clinical events recorded within the source systems. Concept 44814723, ‘Period while enrolled in study’ suits the period type of this observation period.

* Store only one observation period record per clinical trial per trial subject.
* The observation period start date will be the date when a person gave informed consent.
* Observation period end date can be set to the last recorded date among all events for a person (concept 44814723, ‘Period while enrolled in study’).  

The clinical trial epoch information is not lost. We propose to store it as part of the visit_occurrence.visit_source_value field, as described in [Topic 2](https://github.com/OHDSI/ClinicalTrialsWGETL/wiki/Topic-2:-Trial-Visits).  
