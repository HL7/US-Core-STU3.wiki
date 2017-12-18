### Capstatements

1. Need QA conformance.md
1. How do I implement SHOULD in DocumentReference search?
1. How do require support for $docref operation?
1. How do I require composite Searches in PractitionerRole?
1. Need to fix update narrative at top of both Client and Server.

#### Downloads

_Fixed_ 

download add Schematrons to list

### DR: 
_Open_
1. broken link to DR example (link is fixed, sample is out of date)


_Fixed_
1. It is inspired by ITI-68 in IHE MHD specification -->  It is compatible with the ITI-68 in IHE MHD specification
1. remove '(Code Set)'  from summary
1. "One reference to an encounter in DocumentReference.context.encounter" ? vs "One time period value in DocumentReference.context.period"  need to get documents based on time.
1. in Quick Start - 
- bug in the markdown  - need to add a '\\' somewhere to get link to stop.
- remove active links to GETs - not supported
- remove response classes since part of capstatements
- remove extra query at bottom of page?  is this a cut and paste error?
1. add example queries for $docref

### $docref

1. for 'THIS MD SEEMS TO BE REQUIRED….will remove?' need add inline example -fixed
1.  I think that patient input parameter should be type url.  - no change 
1.  changee type fro Codeable to string (token search type)  - no change

### Encounter
_Open_
1. need example

_Fixed_
1. 'encoutner' 
1. change "One or more Encounter numbers in Encounter.identifier" to At least one identifier in Encounter.identifier (updated to Must Support rather than mandatory based on Argonaut Data Query call)
1. 'The class of the Encounter in Encounter.class from EncounterCode value set' to 'A class in Encounter.class from EncounterCode value set'
1. 'One or more participants in Encounter.participant associated with the encounter.' to 'One or more participants in Encounter.participant.'
1. 'The Encounter.period to record the start and end date of the encounter' to 'An Encounter.period'
1. 'One or more reasons in Encounter.reason to specify why the encounter took place' to 'One or more reasons in Encounter.reason which is bound to/has a extensible/example binding to:...'
1. 'One or more Encounter.diagnosis.condition to specify the encounter diagnosis.' to 'One or more Encounter.diagnosis.condition'
1. 'A disposition in Encounter.hospitalization.dischargeDisposition which is bound to/has a extensible/example binding to:...'
1. 'The location of the encounter in Encounter.location' to 'One or more locations in Encounter.location'
1. change 'At least one type in Encounter.type ADD VALUE SET - DAF value set?, FHIR Core?'  to 'At least one type in Encounter.type which is bound to/has a extensible/example binding to: - DAF value set?, FHIR Core?'
1. Quick start:
   - search by patient,type and status,  what about period etc?

### PractitionerRole
1. change 
'Argonaut Provider Directory (http://www.fhir.org/guides/argonaut/pd//release1/index.html)' to '[Argonaut Provider Directory] (http://www.fhir.org/guides/argonaut/pd//release1/index.html)'
1. broken link to DR example 

1. in Quick Start - 
- bug in the markdown  - need to add a '\\' somewhere to get link to stop.  - fixed
1. keep 'Searches to consider for future' ?

### Todo 

1. add TOC

1. update history.md and changenotes.md

1. add breadcrumbs (probably after ballot)

   
