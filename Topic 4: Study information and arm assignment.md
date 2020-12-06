Clinical trial protocols are usually well defined including expected patient inclusion/exclusion criteria, patient disposition, expected visits, treatment and procedure plans, etc. Unlike retrospective observational databases, many events are only recorded if listed as part of the study protocol outcomes or recognized as an adverse event.  

Therefore, contextual metadata about the study protocol needs to be stored for subsequent evaluation and comparison. This extends to trial identifiers (e.g., from clinicaltrials.gov or EudraCT), whether the trial is registered with one entity or multiple entities.  

## Proposed convention  

We propose to use the COHORT and COHORT_DEFINITION tables in OMOP CDM v5 and v6 to store clinical trial inclusion/exclusion requirements, treatment arm definitions (e.g., patient dispositions), outcomes to be measured, and trial visit plan information.  

The idea of the COHORT and COHORT_DEFINITION tables as part of the OMOP CDM schema is to capture retrospective information about cohorts as distributed with data. We propose storing information about which trial arm the individual participants are in using the COHORT table, along with any trial identifiers (e.g., NCT number). We propose storing information about the trial design and trial arms in the COHORT_DEFINITION table (examples below).  

## Examples

| Field Name             | Value |
| ---------------------- | - |
| cohort_definition_name | ‘Inclusion/Exclusion Criteria’ |
| cohort_definition_description | <NCT Number> ‘Males and postmenopausal females at least 50 years of age. Diagnosis of probable AD as defined by NINCDS and the ADRDA guidelines. MMSE score of 10 to 23.’ |
| definition_type_concept_id| 44819246 (Cohort) |

Table 7. Excerpt of the cohort_definition table (in OMOP CDM v6) describing Inclusion/Exclusion criteria from the trial, with reference back to CDISC TI (Trial Inclusion) table  
<br>

| COHORT_DEFINITION field | Example Value | CDISC Origin |
| ----------------------- | ------------- | ------------ |
| cohort_definition_id | 1 | Table: TE Data Element: < ItemGroupData data : ItemGroupDataSeq = ’’> From XML file format |
| cohort_definition_name | ‘Trial Arm - Placebo’ | Table.Field: TE.ELEMENT or TE.ETCD |
| cohort_definition_description | ‘First dose of treatment to 1 month after’ | Table.Field: TE.TESTRL and TE.TEENRL |
| definition_type_concept_id | 44819246 (Cohort) |  |

Table 8. Excerpt of the cohort_definition table (in OMOP CDM v6) describing the Placebo arm of a trial, with reference back to CDISC TE (Trial Element) table  
<br>

| COHORT_DEFINITION field | Example Value | CDISC Origin |
| ----------------------- | ------------- | ------------ |
| cohort_definition_id | 2 | Table: TE Data Element: < ItemGroupData data : ItemGroupDataSeq = ’’> From XML file format |
| cohort_definition_name | ‘Trial Arm - High Dose’ | Table.Field: TE.ELEMENT or TE.ETCD |
| cohort_definition_description | ‘High Dose - First dose of treatment to 1 month after’ | Table.Field: TE.TESTRL and TE.TEENRL |
| definition_type_concept_id | 44819246 (Cohort) |  |

Table 9. Excerpt of the cohort_definition table (in OMOP CDM v6) describing the High Dose arm of a trial, with reference back to CDISC TE (Trial Element) table  
<br>
  
| COHORT field | Example Value | CDISC Origin |
| -------------| ------------- | ------------ |
| cohort_definition_id | 1 (Trial Arm - Placebo) | Table.Field: TE.ELEMENT or TE.ETCD |
| subject_id | 123 (based on cohort_definition.subject_concept_id - this refers to person.person_id = 123) |  |
| cohort_start_date | 2010-01-01 | Table.Field: DM.RFSTDTC or DM.RFXSTDTC |
| cohort_end_date | 2011-04-01 | Table.Field: DM.RFENDTC or DM.RFXENDTC |

Table 10. Excerpt of the cohort table (in OMOP CDM v6) describing a patient in the Placebo arm of a trial, with reference back to CDISC TE (Trial Element) and DM tables  
