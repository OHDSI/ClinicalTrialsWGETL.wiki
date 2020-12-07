Welcome to the Clinical Trials Working Group wiki!

The Clinical Trials Working Group proposes conventions for the OMOP CDM and Standardized Vocabularies to capture clinical trial specific data.

Our use case is the conversion of clinical trial data in CDISC SDTM format to OMOP, with a view to allowing trial planning optimization. SDTM was chosen as it is a clinical trials’ submission standard that is “required” by the FDA and PMDA, “preferred” by the China NMPA, and “accepted” by the EMA. All our proposals assume the source data is in SDTM format and represent the final set of data from a clinical trial.

We advocate minimum changes to the OMOP CDM and Standardized Vocabularies to minimize impact on OHDSI tools like Atlas, whilst providing a value-add SDTM-to-OMOP conversion with minimum data loss.

Our proposals cover eight main topics for which there is currently insufficient support in the OMOP CDM and Standardized Vocabularies. They include introducing new concepts and modifiers, but no new CDM tables. Furthermore, we provide guidance for ETL developers when dealing with some data that is more complicated in nature, or certain scenarios that may be present in clinical trial submitted datasets (e.g., non-unique subject ids).

This document details our proposals for each of those eight topics, built on OMOP CDM v6 and the Oncology extension, with v5.3.1 backward compatibility.
