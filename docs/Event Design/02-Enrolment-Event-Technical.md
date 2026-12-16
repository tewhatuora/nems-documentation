---
title: "Enrolment Event Technical Design"
---

This a technical design document for the NEMS enrolment event. The target audiences are those working on enrolment publisher applications, enrolment subscriber applications, and NEMS implementation of enrolment events.

## **Overview**

The National Enrolment Service (NES) records the relationship of a patient to their provider for a particular health service. Changes to these relationships (“events”) are of interest to organisations and systems in the health sector.


Enrolment events and event data:


```mermaid
classDiagram
    class Enrolment
    <<event>> Enrolment
    Enrolment : enrolmentId
    Enrolment : NHI
    Enrolment : dormantNHIs[]
    Enrolment <|.. created
    Enrolment <|.. updated
    Enrolment <|.. ended
    ended:endReason
```
**Note:**
~~~Text
 An enrolment transfer should result in two enrolment events: an enrolment ended event and an enrolment created event.
~~~
## **Topic taxonomy**

Enrolment event has the following topic taxonomy:
`careadmin/episodeofcare/enrolment/{verb}/v1/{patient-district}/{facility-district}/{pho}/{enrolling-org}/{service-type}`

## **Topic fields**

|**Enrolment Event Topic Field**|**Field Type**|**Value**|**Description**|
| :-: | :-: | :-: | :-: |
|service-domain|Root|careadmin|“careadmin” is the service domain of enrolment events|
|resource|Root|episodeofcare|Aligned with FHIR EpsodeOfCare resource|
|event category|Root|enrolment|Event category|
|verb (past tense)|Root|[created, ended, updated]|Event action, one of the values|
|version|Root|v1|Starting version|
|patient-district|Event Property|String value of DHB Code of patient’s physical address from NHI|DHB Code of patient’s physical address from NHI|
|facility-district|Event Property|String value of DHB Code of practice’s physical address from HPI Location|DHB Code of practice’s physical address from HPI Location|
|pho|Event Property|String value of HPI ORG ID of the Affiliated PHO of the GP Practice (uses PPA table)|HPI ORG ID of the Affiliated PHO of the GP Practice|
|enrolling-org|Event Property|String value of organisation ID of the enrolment|Organisation ID of the enrolment|
|service-type|Event Property|[“FLS”,”FLS-NF”,”LMC”,”WCTO”]|[NES Enrolment Type - HIP FHIR Common Terminology Guide v1.8.2 (digital.health.nz)](https://common-ig.hip.digital.health.nz/site/ValueSet-nes-enrolment-type-1.0.html)|

## **Message header (Event metadata)**

|**Header**|**Key Literal**|**Description**|**Required**|**Format/Values**|**Example**|
| :-: | :-: | :-: | :-: | :-: | :-: |
|ID|id|Message id, unique for each publisher|✅ |GUID correlation ID|987298dd-c484-462f-a15d-f18a97267959|
|Source|source|Publisher URI reference|✅ |[https://uat.nes.digital.health.nz](https://hip-uat.digital.health.nz/) for UAT [https://nes.digital.health.nz](https://hip.digital.health.nz/)  for prod| [https://uat.nes.digital.health.nz](https://hip-uat.digital.health.nz/) for UAT and [https://nes.digital.health.nz](https://hip.digital.health.nz/)  for prod|
|Time|time|UTC time when the message is published|✅ |YYYY-MM-DDTHH:MM:SSZ|2024-11-30T18:54:43Z|
|Type|type|substring of the topic taxonomy including root to version|✅ |\{root\}/\{version\}|careadmin/episodeofcare/enrolment/created/v1|
|Subject|subject|Enrolment ID|✅ |Enrolment identifier|35823158|
|Content type|datacontenttype|Content type of event data|✅ |application/json|application/json|

## Message payload

### Event : Enrolment created and Enrolment updated
~~~json
{
  "type": "object",
  "properties": {
    "enrolmentId": {
      "type": "string",
      "description": "Enrolment ID",     
    },
    "NHI": {
      "type": "string",
      "description": "NHI ID",     
    },
    "dormantNHIs": {
      "type": "array",
      "items": {
        "type": "string",
      },
      "description": "Dormant NHI's"
    }
  },
  "additionalProperties": false,
  "required": [
    "enrolmentId",
    "NHI"
  ]
}
~~~
#### Example

~~~JSON
{ 
    "enrolmentId": "xyz1234", 
    "NHI": "ZGT56KB", 
    "dormantNHIs": ["ZZZ0008"]
}
~~~

### Event : Enrolment ended
### Payload Schema
~~~JSON
{
  "type": "object",
  "properties": {
    "enrolmentId": {
      "type": "string",
      "description": "Enrolment ID",     
    },
    "NHI": {
      "type": "string",
      "description": "NHI ID",     
    },
    "dormantNHIs": {
      "type": "array",
      "items": {
        "type": "string",
      },
      "description": "Dormant NHI's"
    },
    "endReason": {
      "type": "string",
      "description": "Reason of ending enrolment",
      "enum": [
        "Transfer",
        "OptOut",
        "Died",
        "NotEligible",
        "LinkNHI",
        "Expire",
        "OrgEnd",
        "Overseas",
        "EnrolledInError"
      ]
    }
  },
  "additionalProperties": false,
  "required": [
    "enrolmentId",
    "NHI",
    "endReason"
  ]
}
~~~
#### Example
~~~JSON
{
 "enrolmentId": "xyz1234",
 "NHI": "ZGT56KB",
 "dormantNHIs": ["ZZZ0008"],
 "endReason": "Transfer"
}
~~~
