# Team Deliverables

## Data Engineering / Database team

Provide:

- A proposed final schema and complete ERD.
- A data dictionary: source, table, column, type, unit, nullability, constraints, relationships, and timestamps.
- Primary/foreign/unique/check keys and indexes.
- Clinical parameter definitions and units.
- Patient, encounter/admission, and ICU stay mapping.
- Raw/source-to-application mapping, including MIMIC-IV mapping when applicable.
- Cleaning, preprocessing, missing-value, and outlier handling.
- Data quality rules and test results.
- Synthetic or approved de-identified sample records.
- Schema version and change notes.

The existing [database ERD](../../diagrams/database/database-erd.mmd) is a proposed design, not proof that those entities are implemented. It must be reconciled with current code and migrations before acceptance.

### Complete delivery

The Backend can validate a delivery when it contains an unambiguous schema proposal, source and target mappings, constraints, data dictionary, ERD, sample data, data-quality expectations, and schema/change version. Backend review does not by itself authorize production Flyway changes.

## AI / Data Science team

Provide a separate specification for every model:

- Model ID/name/version and clinical purpose.
- Problem statement and intended use.
- Input and output fields, types, units, ranges, and required status.
- Historical windows and preprocessing.
- Missing-value handling and valid ranges.
- Prediction horizon and thresholds.
- Evaluation metrics and dataset description.
- Expected latency and error cases.
- Deployment/API details and examples.
- Limitations and clinical interpretation.

Backend integration should not start until model identity, input/output contracts, unit and timestamp conventions, deployment endpoint or mechanism, authentication, error behavior, and service ownership are agreed.

## Backend Engineering team

Document or implement, when approved:

- Clinical data retrieval and persistence.
- Field-to-feature mapping and unit/time handling.
- AI request construction and invocation.
- AI response validation and persistence.
- Patient/encounter association and model-version tracking.
- Authorized frontend APIs.
- Timeout, retry, unavailable-service, logging, audit, and correlation behavior.
- Secure service authentication.
- Frontend response/error formats.

