Type concepts in OMOP give the provenance of a record. The existing type concept ids are mostly claims and EHR specific, e.g. ‘Primary Condition’ or ‘Derived from EHR’. The only trial specific type concepts are the following visit type and observation period type:
* Visit occurrence: 44818519 - Clinical Study Visit
* Observation period: 44814723 - Period while enrolled in study
For other domains, we need similar new type concepts to indicate the provenance from a clinical trial.  

The supplemental QORIG (data origin) column in SDTM provides information about the origin of the data. Possible values are “Assigned” (for medical dictionary coding terms), “Derived”, “CRF”, “eDT” (electronic data transfer, e.g. data from external labs) and “Protocol”. Other examples of data origin in studies are data collected by doing an oral interview, data collected through an app/wearable, or data collected by email.  

A consolidation of type concepts is currently in progress at OHDSI:
[https://forums.ohdsi.org/t/concept-type-consolidation-please-take-a-look/8306](https://forums.ohdsi.org/t/concept-type-consolidation-please-take-a-look/8306).  

Most important conventions:
* All Concepts are now called in such a way that they can finish the
sentence “This record was obtained from a ...”.
* Only generic type concepts are to be used, eliminating the need for
domain-specific concepts.
* Type concepts have a simple hierarchy. The hierarchy is single-parent.

## Proposed convention  

We define new type concept ids for the missing trial provenances, see the table below. Relevant existing type concepts are given in italic at the bottom.  

The parent term for the newly suggested type concepts will be ‘Clinical study’.  

| Suggested Type concept_name | Condition Type | Death Type | Device Type | Observation Type | Drug Type | Measurement Type | Procedure Type | Note Type | Specimen Type | Episode Type* |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| Case Report Form - medically captured | x | x | x | x | x | x | x | x | x | x |
| Case Report Form - self-reported (app, email, telephone,online questionnaire/e PRO) | x | x | x | x | x | x | x | x | x | x |
| Case Report Form - Derived (e.g. from protocol) | x | x | x | x | x | x | x | x | x | x |
| Existing type concepts |  |  |  |  |  |  |  |  |  |  |
| Randomized drug |  |  |  |  | x |  |  |  |  |  |
| Derived From EHR | x | x | x | x | x | x | x | x | x |  |
| CaseReport Form | x | x | x | x | x | x | x | x | x | x |
| Lab result |  |  |  | x |  | x |  |  |  |  |
