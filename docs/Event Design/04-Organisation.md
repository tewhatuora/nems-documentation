---
title: "Organisation Event Technical Design"
---
 
This a technical design document for the HPI Organisation NEMS event. The target audiences are those working on publisher application, subscriber applications, and NEMS implementation and support of HPI events.

## **Overview**
Organisations are based on legal entities e.g. Company, Charitable Trust, non-registered partnership or Sole Trader. Changes to Organisations is  of interest to various stakeholders in the New Zealand health sector. The HPI Organisation NEMS event enables subscription to HPI Organisation real-time changes.

 
Organisation event and event data:
```mermaid
classDiagram
  class Organisation{
  <<event>>
  organisationId
  dormantOrganisationIDs
  resourceVersion
  }
  class Created{
  }
  class Updated{
  }
  Organisation <|.. Created
  Organisation <|.. Updated
```


## **Topic Taxonomy**
Organisation event has the following topic taxonomy:
`provideridentity/organisation/organisation/{verb}/v1/{type}`


## **Topic Fields**
|**Event Topic Field**|**Field Type**|**Value**|**Description**|
| :-: | :-: | :-: | :-: |
|service-domain|Root|“provideridentity”|“provider identity” is the service domain of organisation events|
|resource|Root|“organisation”|The Organisation resource represents any organisation that provides healthcare services.|
|event category|Root|“organisation”|The Organisation resource represents any organisation that provides healthcare services.|
|verb|Root|["created", "updated"]|Event action, one of the values|
|version|Root|“v1”|Starting version|
|type|Event Property|3 Digit Code|[https://common-ig.hip.digital.health.nz/site/ValueSet-hpi-organisation-type-1.2.html#expansion|


# **Message Header**

|**Header**|**Key Literal**|**Description**|**Required**|**Format/Values**|**Example**|
| :-: | :-: | :-: | :-: | :-: | :-: |
|ID|id|Message id, unique for each publisher|Required|GUID correlation ID|987298dd-c484-462f-a15d-f18a97267959|
|Source|source|publisher URI reference|Required|[https://hip-uat.digital.health.nz](https://hip-uat.digital.health.nz/) for UAT [https://hip.digital.health.nz](https://hip.digital.health.nz/)  for prod| [https://hip-uat.digital.health.nz](https://hip-uat.digital.health.nz/) for UAT and [https://hip.digital.health.nz](https://hip.digital.health.nz/)  for prod|
|Time|time|UTC time when the message is published|Required|YYYY-MM-DDTHH:MM:SS|2023-11-30T18:54:43Z|
|Type|type|substring of the topic taxonomy including root to version|Required|\{root\}/\{version\}|demographics/patient/death/new/v1.0.0|
|Subject|subject|NHI number|Required|[A-Z]\{3\}([0-9]\{4\}|([0-9]\{2\}[A-Z]\{2\}))|ZZZ0008 ZXE24NV|
|Content type|datacontenttype or content-type for REST API|Content type of event data|Required|application/json|application/jso|

## **Message Payload**
### Event : Organisation Event created and updated
#### Payload Schema
~~~json
{
    "type": "object",
    "properties": {
      "organisationID": {
        "type": "string",
        "description": "Organisation ID"     
      },
      "dormantOrganisationIDs": {
        "type": "array",
        "items": {
          "type": "string"
        },
        "description": "Dormant Organisation ID's"
      },
      "resourceVersion": {
        "type": "string",
        "description": "Resource Version"     
      }
    },
    "additionalProperties": false,
    "required": [
      "organisationID",
      "resourceVersion"
    ]
}	
~~~

#### Example

~~~json
{
 "organisationID": "G00011-K",
 "dormantOrganisationIDs": ["G00010-K"],
 "resourceVersion": "1.4.10"
}
~~~
