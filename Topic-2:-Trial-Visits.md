The key events at which data is gathered from clinical trial participants is during planned visits (traditionally visits at trial sites, but increasingly also as virtual visits / telehealth). Unlike patient visits in observational data, most clinical trial visits are scheduled according to what the protocol of the clinical trial arm prescribes.  

A clinical trial typically consists of several epochs, e.g. screening and treatment. A clinical trial subject can have multiple visits within an epoch. These visits are characterized by combinations of various time indicators (e.g. Cycle2Week1Day4, WEEK 7, UNSCHEDULED 1A, FOLLOW-UP 3). Visits can occur “on time”, or they can be “delayed” or “missed”.  

The current OMOP visit occurrence table is already largely able to capture the relevant information regarding trial visits. To distinguish a clinical trial visit from the observational kind, the visit concept is used. Currently, the visit vocabulary contains a small number of [standard concepts](https://athena.ohdsi.org/search-terms/terms?standardConcept=Standard&vocabulary=Visit&page=1&pageSize=15&query=) to use as visit_concept_id (inpatient visit, outpatient visit, home visit, etc), most of which don’t apply to the typically observed visits that would occur as part of clinical trials.  

For capturing the provenance of a visit concept using the OMOP type concepts, see [Topic 6](https://github.com/OHDSI/ClinicalTrialsWGETL/wiki/Topic-6:-Type-Concept-IDs).  

## Proposed convention  

We propose:
* to extend OMOP CDM vocabularies to capture the different trial visit
concepts across clinical trial epochs
* to have composite source names to capture time indicators within an
epoch.

Each convention is described in detail in the sections below.

In a future version, we will also propose how best to capture and use prior scheduled visits to determine the timeliness of trial visits. Many protocols define what is an acceptable delay to a scheduled visit, and what constitutes a missed visit; in those cases, that data could be stored in the CDM too.  

_Extension to OMOP CDM vocabularies_  

From the extensive list of visit concepts within the [controlled SDTM terminology](https://evs.nci.nih.gov/ftp1/CDISC/SDTM/SDTM%20Terminology.html), we selected four that ensure coverage of the possible epochs and visits - screening, follow-up, treatment and unscheduled.  

We propose the following five new visit concepts, where the ‘Clinical Trial Visit’ is the parent concept of the other four. This hierarchy will facilitate analysis in Atlas.  

| SDTM Study visit (epoch) | Suggested concept_name |
| ----------------------   | --- |
| Screening                | Screening visit |
| Follow-up                | Follow-up visit |
| Treatment                | Scheduled visit |
| Unscheduled              | Unscheduled visit |
| -                        | Clinical Trial visit |

_Composite source values_  

In order to capture when/in what sequence during an epoch a visit occurred, we propose to have the visit_occurrence.visit_source_value field be the concatenation of the epoch and visit values separated by a colon.  

## Example  

| Epoch | Visit | visit_source_value | visit_concept_id |
| ----- | ---- | ---- | ---- |
| TREATMENT | WEEK 7 | TREATMENT:WEEK 7 | Scheduled visit |
| FOLLOW-UP | FOLLOW-UP 3 | FOLLOW-UP:FOLLOW-UP 3 | Follow-up visit |
| TREATMENT | UNSCHEDULED 1A | TREATMENT:UNSCHEDULED 1A | Unscheduled visit |
