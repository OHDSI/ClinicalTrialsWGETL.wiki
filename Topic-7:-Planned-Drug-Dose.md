During studies, the actual administered and planned drug doses can be different. Deviations from the protocol can be relevant, but this does require recording the planned dose.  

## Proposed convention  

To keep administered as well as planned (ordered) drug doses in a way that makes comparing them possible, we propose to use a type concept id in the drug exposure table that allows to distinguish planned vs. administered. The type concept “prescription written” is currently available and could serve the purpose. There are however plans to become slightly more granular by having two concept types to replace this one: “EHR prescription issue” record for the time of issuing the prescription and “EHR planned dispensing record” for scheduled time of dispensing or administration. See also [this discussion on prescribed vs dispensed on the OHDSI forums](https://forums.ohdsi.org/t/prescribed-and-dispensed-drugs-in-the-drug-exposure-table/10997).  

A link between those records can be built during ETL by creating a fact_relationship record, but this link cannot be used with standard tools like Atlas.  

## Example  

From SDTM to drug exposure records we potentially could use the following model using the representation of scheduled and performed administrations (blinded) in EC:  

| Field Name             | Scheduled | Actually Administered |
| ---------------------- | --------- | --------------------- |
| USUBJID | 1 | 1 |
| ECTRT | hydroxychloroquine | hydroxychloroquine |
| ECMOOD | SCHEDULED | PERFORMED |
| ECDOSE | 50 | 40 |
| ECSTDTC | 2019-04-22 | 2019-04-22 |
| ECENDTC | 2019-04-22 | 2019-04-22 |

Table 11. Example record for scheduled and performed doses in EC  
<br>

| Field Name             | Value |
| ---------------------- | ----- |
| drug_exposure_id | 254 |
| person_id | 1 |
| drug_concept_id | 1777087 (hydroxychloroquine) |
| drug_exposure_start_date | 2019-04-22 |
| drug_exposure_end_date | 2019-04-22 |
| quantity | 50 |
| drug_type_concept_id | 38000177 (Prescription written) |

Table 12. Example record for a planned (scheduled) dose  
<br>
  
| Field Name             | Value |
| ---------------------- | ----- |
| drug_exposure_id | 254 |
| person_id | 1 |
| drug_concept_id | 1777087 (hydroxychloroquine) |
| drug_exposure_start_date | 2019-04-22 |
| drug_exposure_end_date | 2019-04-22 |
| quantity | 40 |
| drug_type_concept_id | 38000175 ([Prescription dispensed in pharmacy](https://athena.ohdsi.org/search-terms/terms/38000175)) <br> OR <br> 581452 ([Dispensed in Outpatient office](https://athena.ohdsi.org/search-terms/terms/581452)) <br> OR <br> 38000180 ([Inpatient administration](https://athena.ohdsi.org/search-terms/terms/38000180)) |

Table 13. Example record for a dispensed or administered (performed) dose  
