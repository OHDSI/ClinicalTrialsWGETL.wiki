Vocabulary extensions can be used for events that are part of trials but are not supported by existing coding vocabularies. For example, drugs not yet on the market or new interventions:
* drugs
* bio-assays
* interventions
* procedures
* devices

## Proposed convention  

For drug concepts, only on the ingredient level, single new concepts can be added without substantial effort. We propose an improved and simplified process to add semantic clinical drug level drug concepts as RxNorm extensions.  

Some drugs cannot be standardised as they haven’t been ‘seen’ before. In that case a 0 should be used; or a custom concept used within the CDM (2B+).
* Possible solution: get ‘trial drug names’ (‘AZxyz’, ‘BMSabc’) as published
on clinicaltrials.gov from e.g. FDA or other central instance.

For other concepts, OMOP extensions can be introduced, presumably without the need for building novel concept classes. For consistency reasons, the new concept should be integrated with the existing hierarchy along with the Standard concepts. A dedicated “Clinical Trial” classifier concept could be linked to the newly created concepts to identify all Clinical Trial related concepts.
