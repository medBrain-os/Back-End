# Pending Decisions

The following items cannot be finalized until the relevant teams confirm them.

## Database and schema

| Decision | Why it matters |
|---|---|
| Final PostgreSQL clinical schema | Determines entities, migrations, persistence, and APIs |
| Entity/relationship ownership | Determines foreign keys and referential behavior |
| Flyway migration ownership and Code First mapping process | Avoids conflicting entity/migration changes |
| Naming, precision, constraints, and indexes | Determines interoperability and query behavior |

## Clinical data

| Decision | Why it matters |
|---|---|
| Patient/Encounter/ICU stay representation | Determines associations and time windows |
| Canonical clinical parameter definitions | Prevents ambiguous mappings |
| Missing and outlier policies | Determines inference readiness and data quality |
| Source authority for values | Determines which record is used |

## Units and timestamps

| Decision | Why it matters |
|---|---|
| Canonical units | Determines feature conversion and validation |
| Event, result, and ingestion timestamp semantics | Determines historical windows |
| Storage timezone/offset convention | Avoids incorrect time calculations |

## MIMIC-IV mapping

| Decision | Why it matters |
|---|---|
| Whether MIMIC-IV will be used | Determines source/mapping effort and data governance |
| Licensed/source extraction and de-identification approach | Determines permitted use and processing |
| Source-to-local mapping | Determines data lineage and transformation |

## AI model inputs

| Decision | Why it matters |
|---|---|
| Per-model feature list and windows | Required to build requests |
| Required/optional features and missing policy | Determines fallback and validation |
| Unit conversions and preprocessing | Prevents incorrect model inputs |

## AI model outputs

| Decision | Why it matters |
|---|---|
| Output fields, ranges/categories, thresholds | Required for response validation and UI |
| Prediction horizon and confidence semantics | Required for interpretation |
| Whether any result may be described as diagnosis | Requires explicit clinical validation |

## AI deployment

| Decision | Why it matters |
|---|---|
| Hosting/deployment owner | Determines integration ownership |
| Model registry/artifact/version source | Determines reproducibility |
| Service scaling and availability | Determines timeout/fallback design |

## API and communication

| Decision | Why it matters |
|---|---|
| REST or internal Python/proprietary protocol | Determines implementation and dependencies |
| Request/response/error schemas | Determines contract tests |
| Correlation/idempotency approach | Determines retry and audit behavior |

## Security

| Decision | Why it matters |
|---|---|
| Backend-to-AI authentication | Protects inference endpoints |
| Patient/encounter authorization | Protects clinical data |
| Logging, retention, and audit scope | Supports privacy and operations |

## Performance

| Decision | Why it matters |
|---|---|
| Expected latency and availability | Determines synchronous/asynchronous design |
| Retry and timeout limits | Prevents cascading failures |
| Throughput and payload limits | Determines capacity and batching |

## Testing and validation

| Decision | Why it matters |
|---|---|
| Approved test datasets and environments | Enables safe integration tests |
| Clinical sign-off and acceptance criteria | Determines production readiness |
| Monitoring and drift detection | Defines ongoing model governance |

