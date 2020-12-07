The OMOP common data model (OMOP CDM) maintained within the OHDSI community is used for storing and analyzing observational health data from various sources (e.g. EHR records or administrative claims data). This comprises a patient-centric relational database model in which each type of clinical data (e.g. diagnoses, treatments) has its own distinct table for storage. In addition to the actual patient data, it contains an extensive standardized vocabulary schema, to which all the clinical terms are mapped.

The data types that are generally collected during clinical trials have a large degree of overlap with those of observational data. For example, the same kind of lab measurements and condition occurrence reporting takes place for both data sources. There are however some distinct features inherent to clinical trial data collection that do not have an obvious storage location within the OMOP CDM, like adverse event severity and causality, and information on trial arms.

In this document, we describe a proposal for storing the main characteristics of clinical trial specific data types within the OMOP CDM.

_Approach_  

We took a **“minimal changes”** approach that refrains from making structural changes in the form of new tables. Instead, it captures most of the clinical trial source data using the existing OMOP CDM and existing vocabularies. In some cases we propose new standard concepts to capture trial specific events.

_CDM version compatibility_  

This proposal is built on both OMOP CDM v6 and the Oncology extension.

We are aware that OHDSI tools do not support OMOP CDM v6 currently, and hence provide backward compatibility with CDM v5.3.1.

The following four integer fields should be added to OMOP CDM v5.3.1 in order to have a compatible data model to consume the proposals in this document.

* Observation (v6 attributes)
    * observation_event_id
    * obs_event_field_concept_id
* Measurement (oncology extension)
    * modifier_of_event_id
    * modifier_of_field_concept_id

_Future scope_  

We have identified three future areas of interest. They are listed here as illustrations, without firm plans or priorities established as yet.

* This proposal document focuses solely on clinical trial data. We anticipate extending this approach in the future to other types of data such as registries.
* This proposal document assumes data comes from a single clinical trial. In future, we anticipate catering for scenarios where multiple trials are linked, and a person’s data can be a combination of different clinical trials.
* This proposal document addresses SDTM-to-OMOP conversion. In future, we may want to cover OMOP-to-SDTM conversion too, with a view to aiding submission to regulatory bodies.
