---
title: " Outreach Referral Service Request Event Technical Design"
---

This a technical design document for NEMS outreach referral service request event. The target audiences are those working on the publisher application, subscriber applications, and NEMS implementation and support of outreach referral service request event.


## **Overview**

The Outreach Referral FHIR Task Service is the central integration point to integrate different services utilising the outreach capability. FHIR workflow pattern H is implemented to support choreographing the service request placers and fillers.

Outreach Referral could produce events based on the state changes of the outreach referral requests. These events consumed by subscribing systems to react on the request state changes and initiate the adequate downstream process.

### ServiceRequest state diagram:

```plantuml
@startuml
active : The request is in force and ready to be acted upon.
onHold : The request (and any implicit authorization to act) has been temporarily withdrawn but is expected to resume in the future.
revoked : The request (and any implicit authorization to act) has been terminated prior to the known full completion of the intended actions. No further activity should occur.
completed : The activity described by the request has been fully performed. No further activity will occur.
[*] --> active : created
active --> active : claimed
active --> onHold : paused
active --> revoked : revoked
active --> active : updated
active --> completed: complete
onHold --> active : resumed
onHold --> revoked : revoked
onHold --> onHold : updated
revoked --> [*]
completed --> [*]
@enduml
```

---

## **Topic taxonomy**

Outreach referral service request event has the following topic taxonomy
`careadmin/servicerequest/outreachreferral/{verb}/v1/{code}/{actioned-by}/{request-status}`

### **Topic fields**

| # | Event Topic Field        | Field Type    | Value                                                                                                   | Description                                                                                                      |
|---|---------------------------|--------------|---------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|
| 1 | service-domain           | Root         | careadmin                                                                                              | “careadmin” is the service domain of outreach referral request events                                           |
| 2 | resource                 | Root         | servicerequest                                                                                        | Aligned with FHIR ServiceRequest resource                                                                        |
| 3 | event category           | Root         | outreachreferral                                                                                      | Event category (outreach referral)                                                                               |
| 4 | verb       | Root         | [created, claimed, updated, paused, resumed, revoked, completed]                                      | Event action, one of the values                                                                                  |
| 5 | version                  | Root         | v1                                                                                                     | Starting version                                                                                                  |
| 6 | code                     | Event Property| String value of intent code (e.g., “CervicalScreening”, “Immunization”, “BreastScreening”)             | Specifies the intent subject type. [FHIR ValueSet](https://fhir-ig-uat.digital.health.nz/shared-care/ValueSet-hnz-task-code-valueset.html) |
| 7 | actioned-by              | Event Property| String value of service/system which caused the event action (e.g., “whaihua”, “csr”, “bsa”)          | The service/system took the action and caused this event.                                                       |
| 8 | service-request-status   | Event Property| String value of the current status of the service request (e.g., “active”, “on-hold”, “completed”, “revoked”) | The status of the service request after the action.                                                             |

---

## Message Header (Event Metadata)

| Header        | Key Literal                               | Description                                | Required | Format/Values                                                                                     | Example                                      |
|--------------|-------------------------------------------|--------------------------------------------|----------|---------------------------------------------------------------------------------------------------|---------------------------------------------|
| ID           | id                  | Message id, unique for each publisher     | ★        | GUID correlation ID                                                                               | 987298dd-c484-462f-a15d-f18a97267959       |
| Source       | source              | Publisher URI reference                   | ★        | - [UAT](https://hip-uat.digital.health.nz/) <br/>- [Prod](https://hip.digital.health.nz/)         |                                             |
| Time         | time                | UTC time when the message is published    | ★        | YYYY-MM-DDTHH:MM:SS                                                                               | 2024-11-30T18:54:43Z                       |
| Type         | type                | Substring of the topic taxonomy           | ★        | `{root}/{version}`                                                                                | careadmin/servicerequest/outreachreferral/created/v1 |
| Subject      | subject             | ServiceRequest Id                         | ★        | servicerequest id                                                                                 | servicerequest id                           |
| Content type | datacontenttype | Content type of event data               | ★        | application/json                                                                                   | application/json                             |

---

## **Message payload**

### Event: Outreach Referral ServiceRequest created and claimed
#### Payload Schema:
```json
{
 "type": "object",
 "properties": {
   "serviceRequestId": { "type": "string", "description": "ServiceRequest ID" },
   "NHI": { "type": "string", "description": "NHI ID" },
   "performer": { "type": "string", "description": "assigned performer display value" },
   "eventTime": { "type": "string", "description": "time of eventing", "format": "date-time" }
 },
 "required": ["serviceRequestId", "NHI", "eventTime", "performer"]
}
```
#### Example
```json
{
 "serviceRequestId": "xyz1234",
 "NHI": "ZGT56KB",
 "eventTime": "2025-04-23T18:25:43.511Z",
 "performer": "air"
}
```

### Event: Outreach Referral Service Request updated, paused, resumed, revoked, and completed
#### Payload schema
~~~ json
{
  "$schema": "https://json-schema.org/draft/2019-09/schema",
  "type": "object",
  "properties": {
    "serviceRequestId": {
      "type": "string",
      "description": "ServiceRequest ID"
    },
    "NHI": {
      "type": "string",
      "description": "NHI ID"
    },
    "performer": {
      "type": "string",
      "description": "assigned performer display value"
    },
    "eventTime": {
      "type": "string",
      "description": "time of eventing",
      "format": "date-time"
    },
    "reason": {
      "type": "string",
      "description": "Reason of change",
      "enum": [
        "ReferredToOutreach",
        "ServiceGiven",
        "ServiceDeclined",
        "ServiceGivenDeclined",
        "ClinicalRecordReceived",
        "ClinicalRecordCollected",
        "ReturningToProvider",
        "ProgrammeToBeCompleted",
        "ProgrammeStatusChanged",
        "CorrespondenceStatusChanged",
        "DeclinedOutreachServices",
        "UnableToContact",
        "MovedOutOfArea",
        "GoneOverseas",
        "UnconfirmedOverseas",
        "Deceased",
        "UnconfirmedDeceased",
        "NoLongerOverdue",
        "OnHold",
        "EnteredInError"
      ]
    }
  },
  "required": [
    "serviceRequestId",
    "NHI",
    "eventTime",
    "performer"
  ]
}
~~~

#### Example
~~~json
{
 "serviceRequestId": "xyz1234",
 "NHI": "ZGT56KB",
 "reason": "ServiceGiven",
 "eventTime": "2025-04-23T18:25:43.511Z",
 "performer": "whaihua"
}
~~~