# Project Integration Overview

## Status

- **Confirmed:** Java/Spring Boot backend, PostgreSQL, Spring Data JPA/Hibernate, Flyway, and a modular-monolith package structure.
- **Confirmed partially:** identity/authentication code and a Flyway identity migration exist.
- **Proposed:** end-to-end patient/clinical/AI flows and deployment topology.
- **TBD:** final clinical schema, AI deployment, REST/internal communication choice, and authorization details.

## Architecture

```mermaid
flowchart LR
  F[Frontend - TBD] -->|Authenticated API calls| B[Spring Boot backend]
  B --> P[(PostgreSQL)]
  B -->|Proposed AI call| AI[AI service - TBD]
  DE[Data Engineering / Database team] -->|Schema proposal and mappings| P
  DS[AI / Data Science team] -->|Model specification and deployment| AI
  B -.->|Future clinical and AI modules| CL[Clinical / ICU / monitoring modules]
```

The repository currently implements the identity/authentication area more fully than the clinical modules. `patient`, `icu`, `clinical`, `monitoring`, `dashboard`, `aiintegration`, and `notification` are package placeholders unless repository code proves otherwise.

## Component responsibilities

| Component | Responsibility |
|---|---|
| Frontend | Doctor/Admin interaction and authorized result presentation; implementation/deployment TBD |
| Spring Boot backend | Authentication, authorization, application APIs, persistence, validation, and future AI orchestration |
| PostgreSQL | Application persistence; exact clinical schema pending team confirmation |
| Data Engineering/Database | Schema proposal, mapping, data dictionary, data quality and source mapping |
| AI service | Model deployment and inference according to an agreed model contract; mechanism TBD |
| AI/Data Science | Model training, evaluation, specification, limitations, and deployment metadata |

## Clinical data flow

```mermaid
sequenceDiagram
  actor D as Doctor
  participant FE as Frontend
  participant BE as Spring Boot Backend
  participant DB as PostgreSQL
  participant AI as AI service - TBD
  D->>FE: Access patient
  FE->>BE: Authorized patient request
  BE->>DB: Retrieve patient/encounter/clinical data
  DB-->>BE: Stored clinical records
  BE->>BE: Validate, map, and prepare AI input (proposed)
  BE->>AI: Call AI service (proposed)
  AI-->>BE: Prediction response
  BE->>BE: Validate response
  BE->>DB: Store result and model metadata (proposed)
  BE-->>FE: Authorized result
  FE-->>D: Display result
```

The AI call, prediction persistence, and frontend result contracts are proposed and require confirmation. A model result is not to be represented as a diagnosis unless explicitly clinically validated and approved.

## Prediction flow boundaries

The backend should not infer missing clinical meaning, silently convert units, or select model features outside a reviewed model specification. Such behavior requires a documented mapping and team agreement.

