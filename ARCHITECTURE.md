# Architecture outline

> **Status: draft for discussion.** Components and technologies are proposals until tested with pilot facilities.

## Overview

Facility systems do not connect directly to each other. Each connects once to a shared interoperability layer, which checks, routes and records every exchange.

```mermaid
flowchart TD
    A[Hospital EMRs] --> C[Connectors]
    B[Primary care systems] --> C
    C <--> D[Interoperability gateway]
    D <--> E[Patient registry]
    D <--> F[Facility registry]
    D <--> G[Terminology service]
    D <--> H[Shared health record - FHIR]
    H --> I[Indicator service]
    I --> J[DHIS2]
```

## Components

| Component | Purpose | Options to evaluate |
|---|---|---|
| Connectors | Convert data from each EMR to FHIR and back | Custom adapters |
| Interoperability gateway | Authenticate systems, route messages, keep an audit log | OpenHIM |
| Patient registry | Match records that belong to the same person | OpenCR, SanteMPI |
| Facility registry | Identify each health facility consistently | Nepal's national registry, if access is available |
| Terminology service | Manage shared codes and mappings | Open Concept Lab, HAPI FHIR |
| Shared health record | Store the agreed minimum clinical data | HAPI FHIR |
| Indicator service | Calculate aggregate indicators | Custom service |
| Reporting | Receive routine aggregate data | DHIS2 |

## Example: a referral

1. A clinician at Facility A creates a referral in the local EMR.
2. The connector converts it to FHIR and sends it to the gateway.
3. The gateway checks the sender and validates the message.
4. The patient registry finds or creates the patient's shared identity.
5. The referral is stored in the shared health record.
6. An authorised clinician at Facility B retrieves it.
7. The audit log records each access.

## Initial FHIR resources

`Patient`, `Organization`, `Location`, `Practitioner`, `Encounter`, `Condition`, `Observation`, `MedicationRequest`, `ServiceRequest`, `Composition` and `MeasureReport`.

## Security and privacy

- Encrypt data in transit and at rest.
- Limit access by role and facility.
- Keep an audit log of every access and exchange.
- Share the minimum data needed for each purpose.
- Send only aggregate data to DHIS2 for routine reporting.
- Define consent, retention and breach procedures before using real data.
- Confirm compliance with Nepal's privacy law and Ministry of Health and Population requirements.

## Working with unreliable connections

- Each facility keeps working in its own EMR when offline.
- Connectors queue messages and resend them when the connection returns.
- Repeated messages must not create duplicate records.

## Open decisions

1. **FHIR version:** R4 or R5, to be aligned with the national implementation guide.
2. **Patient identifiers:** which to use, and how to match people who have none.
3. **Hosting:** provincial data centre, government cloud or another approved option.
4. **Data governance:** who is responsible for shared data, and who approves access.
5. **Consent:** how it is obtained, recorded and withdrawn.
6. **Minimum dataset:** which clinical information to exchange first.
