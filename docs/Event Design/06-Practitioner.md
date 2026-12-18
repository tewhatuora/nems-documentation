---
title: "Practitioner Event Technical Design"
---

This document provides the technical design for the NEMS HPI practitioner event.

## **Overview**
The Health Provider Index (HPI) system manages and maintains the identity and registration details for practitioners who have been registered in accordance with Health Practitioner Competency Assurance Act 2003.

The NEMS practitioner event enables subscribing systems to receive timely notifications when a practitioner's details change.

### Practitioner events and event data
```mermaid
classDiagram
  class Practitioner{
  <<event>>
  practitionerId
  dormantPractitionerIDs
  resourceVersion
  }
  class Created{
  }
  class Updated{
  }
  Practitioner <|.. Created
  Practitioner <|.. Updated
```

## **Topic Taxonomy**
Practitioner event has the following topic taxonomy:
`provideridentity/practitioner/practitioner/{verb}/v1/{registration-authority}`

## **Topic Fields**
|**Topic Field**|**Field Type**|**Value**|**Description**|
| :- | :- | :- | :- |
|service-domain|Root|“provideridentity”|“provider identity” is the service domain of facility events|
|resource|Root|“practitioner”|The practitioner exposed by the HPI. This is the person who delivers healthcare or healthcare related services. The set of valid registration authority identifiers. [HPI Practitioner - New Zealand HPI Implementation Guide v1.4.10](https://hpi-ig.hip-uat.digital.health.nz/StructureDefinition-HPIPractitioner.html)  |
|event category|Root|“practitioner”|The set of valid registration authority identifiers.|
|verb|Root|["created", "updated"]|Event action, one of the values|
|version|Root|“v1”|Starting version|
|registration authority|Event Property|Registration Authority ID|The regulatory body responsible for the registration of health practitioners e.g. CH Chiropractic Board Register<br/> [RaIdentifier - HIP FHIR Common Terminology Guide v1.9.5](https://common-ig.hip.digital.health.nz/site/ValueSet-hpi-ra-identifier-1.0.html) <br/>Multiple events will be prompted where the practitioner is associated to multiple Registration Authorities|


## **Message Header**
|**Header**|**Key Literal**|**Description**|**Required**|**Format/Values**|**Example**|
| :- | :- | :- | :- | :- | :- |
|ID|id|Message id, unique for each publisher|✅|GUID correlation ID|987298dd-c484-462f-a15d-f18a97267959|
|Source|source|publisher URI reference|✅|[https://hip-uat.digital.health.nz](https://hip-uat.digital.health.nz/) for UAT [https://hip.digital.health.nz](https://hip.digital.health.nz/)  for prod| [https://hip-uat.digital.health.nz](https://hip-uat.digital.health.nz/) for UAT and [https://hip.digital.health.nz](https://hip.digital.health.nz/)  for prod|
|Time|time|UTC time when the message is published|✅|YYYY-MM-DDTHH:MM:SS|2023-11-30T18:54:43Z|
|Type|type|substring of the topic taxonomy including root to version|✅|\{root\}/\{version\}|demographics/patient/death/new/v1.0.0|
|Subject|subject|NHI number|✅|[A-Z]\{3\}([0-9]\{4\}|([0-9]\{2\}[A-Z]\{2\}))|ZZZ0008 ZXE24NV|
|Content type|datacontenttype or content-type for REST API|Content type of event data|✅|application/json|application/jso|


## **Message Payload**
### Event : Practitioner created and updated
#### Payload Schema

~~~json
{
    "type": "object",
    "properties": {
      "practitionerID": {
        "type": "string",
        "description": "Practitioner ID"     
      },
      "dormantPractitionerIDs": {
        "type": "array",
        "items": {
          "type": "string"
        },
        "description": "Dormant Practitioner ID's"
      },
      "resourceVersion": {
        "type": "string",
        "description": "Resource Version"     
      }
    },
    "additionalProperties": false,
    "required": [
      "practitionerID",
      "resourceVersion"
    ]
}
~~~

#### Example
~~~json
{
 "practitionerID": "90ZZLP",
 "dormantPractitionerIDs": ["80ZZLA"],
 "resourceVersion": "1.4.10"
}
~~~