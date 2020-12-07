A typical use case of observational data in OMOP CDM is comparing treatment groups or treatment versus non-treatment on the incidence rates of certain outcomes. In clinical trials, it is of great interest to record any adverse events (AEs) that may occur after a treatment has been started, along with their severity and causality. AEs may be classed as serious (SAEs), requiring timely reporting to regulators.  

For example:
* an AE may be ‘possibly related’ to the treatment drug
* an AE may be of ‘mild’ severity
* an AE may be an ‘SAE’ if the subject requires hospitalization.

Additionally, as a condition is diagnosed in a clinical trial, extra measurements can be taken to qualify that condition. For example, in a cancer diagnosis, the grade may be captured.  

Seriousness, severity and causality are not existing attributes in any of the OMOP tables. Tumor size and grades are available in the Oncology Extension only.  

## Proposed convention  

We propose to use both oncology extensions and attributes from OMOP CDM v6.  

Specifically, to use the following fields to link an observation or condition to another record:
* Observation (v6 attributes)
    * observation_event_id
    * obs_event_field_concept_id
* Measurement (oncology extension)
    * modifier_of_event_id
    * modifier_of_field_concept_id

The _event_id contains the primary key of the record that is to be modified (e.g. a condition_occurrence_id).  

The _field_concept_id is a concept specifying to which table the given
_event_id points (e.g. concept_id 1147663 refers to the condition_occurrence_id).  

These columns make it explicit that the information in the record does not represent an independent measurement or observation, but only serves the purpose of modifying another record. A record can be modified by multiple observations and measurements.  

## Examples  

An adverse event with two additional attributes, the severity and relatedness to study drug.  

| Subject_id | Diagnosis | Date | Severity | Related |
| ----- | ---- | ---- | ---- | ---- |
| 1 | Cough | 2018-02-21 | Mild | Possible |

This results in one condition occurrence record and two modifiers records.  

| Field Name             | Value |
| ---------------------- | - |
| condition_occurrence_id | 4321 |
| person_id | 1 |
| condition_concept_id | 254761 (Cough) |
| condition_start_date | 2018-02-21 |

Table 4. Excerpt of the condition_occurrence table containing a record that is modified by referencing in an observation (see Tables 5,6)  

| Field Name             | Value |
| ---------------------- | - |
| person_id | 1 |
| observation_concept_id | 4077563 (Severity)|
| observation_date| 2018-02-21 |
| value_as_concept_id | 4116992 (Mild) |
| observation_event_id | 4321 |
| obs_event_field_concept_id | 1147663 (Condition_Occurrence.condition_occurrence_id) |

Table 5. Excerpt of the observation table (in OMOP CDM v6) containing one record that modifies a record from the condition occurrence table by indicating a mild severity  

| Field Name             | Value |
| ---------------------- | - |
| person_id | 1 |
| observation_concept_id | 45912709 (Relationship to study drug) [non-standard, CIEL]|
| observation_date| 2018-02-21 |
| value_as_concept_id | 4162850 (Possible) |
| observation_event_id | 4321 |
| obs_event_field_concept_id | 1147663 (Condition_Occurrence.condition_occurrence_id) |

Table 6. Excerpt of the observation table (in OMOP CDM v6) containing one record that modifies a record from the condition occurrence table by indicating the possible relationship to the study drug
