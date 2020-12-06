In some clinical trials, for example when a trial is anonymized, the timepoints of events are given as days offset from a patient’s Informed Consent or randomization date. The OMOP CDM always requires a date to be associated with an event. In general, even for anonymized trials, we can assume that at least the year of randomization or consent is given. This can be used to derive the dates of the events.  

## Proposed convention  

If days since a reference is given, calculate the date using the given patient’s reference date. The reference date is typically the Informed Consent date or the randomization date. If a reference date is not specified, then use the patient’s date of Informed Consent.  

If the reference date is given in month or year precision, use the first day of the month and/or first month of the year as the reference date.  

A record can be stored in [the metadata table](https://ohdsi.github.io/CommonDataModel/cdm531.html#metadata) to indicate that the dates within the data set are derived, such that it is clear that e.g. seasonal effects might be obfuscated.  

## Example  

SDTM source data records:

a. SDTM Demographics record

| SUBJID | RFSTDTC |
| -------| ------- |
| 1 | 2019-03 |

b. SDTM Drug Exposure record

| SUBJID | EXTRT | EXSTDY |
| -------| ----- | ------ |
| 1 | Hydroxychloroquine | 52 |

Table 14. a. Example record in the SDTM Demographics domain, containing a subject identifier (SUBJID) and a subject reference start date (RFSTDTC). b. Example record in the SDTM Drug Exposure domain, containing a subject identifier (SUBJID), treatment name (EXTRT) and study day of start of observation expressed in integer days relative to the reference date (EXSTDY)  

Mapping these SDTM source data records to the OMOP CDM will lead to the following records in the drug exposure, observation and metadata tables:
<br>
  
| Field Name             | Value |
| ---------------------- | ----- |
| drug_exposure_id | 255 |
| person_id | 1 |
| drug_concept_id | 1777087 (hydroxychloroquine) |
| drug_exposure_start_date | 2019-04-22 |

Table 15. Excerpt of the drug_exposure table containing a record with drug_exposure_start_date calculated from the reference date (2019-03-01 + 52 days)  
<br>

| Field Name             | Value |
| ---------------------- | ----- |
| observation_id | 123 |
| person_id | 1 |
| observation_concept_id | 4163733 (Patient consent to clinical trial) |
| observation_date | 2019-03-01 |

Table 16. Excerpt from the observation table containing a record with a reference date for a particular patient, which in this case is a date of a consent given. The original date of consent (2019-03) has been imputed according to the recommendations above (with the first date of month)  
<br>

| Field Name             | Value |
| ---------------------- | ----- |
| metadata_concept_id | 0 |
| metadata_type_concept_id | 0 |
| name | ‘Subject reference start date’ |
| value_as_string | ‘Observation|Patient consent’ |
| value_as_concept_id | 4163733 (Patient consent to clinical trial) |
| metadata_date | CURRENT_DATE |

Table 17. Excerpt from the metadata table containing a record that indicates that a reference date is used. The concept used as a reference is stored in value_as_concept_id
