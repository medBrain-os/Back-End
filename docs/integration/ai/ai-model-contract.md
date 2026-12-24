# AI Model Contract

## Contract principles

Every deployed or proposed model must have a separate specification. The contract must be versioned and must not rely on implicit field meanings.

Required fields:

- Model ID, name, version, clinical purpose, and intended use.
- Problem statement and prediction horizon.
- Input features: names, definitions, types, units, required/optional status, valid ranges, and historical windows.
- Preprocessing and missing-value rules.
- Output fields, types, ranges/categories, thresholds, confidence semantics, and horizon.
- Evaluation metrics and dataset description.
- Latency and error cases.
- Deployment details and API/protocol.
- Limitations and clinical interpretation.

An AI output must not be represented as a diagnosis unless the AI/Data Science and clinical/product teams have explicitly validated and approved that use. If the model supports an explanation, the contract must define whether contributions are estimations and how they can be interpreted.

## Backend responsibilities

- Resolve patient/encounter/feature values only according to approved mappings.
- Convert units only according to an approved mapping.
- Validate required fields and ranges.
- Invoke the agreed service and correlate requests.
- Validate and normalize response fields where the contract permits.
- Persist predictions, model version, request/response metadata, and association fields allowed by policy.
- Handle invalid or unavailable AI responses without presenting an unapproved clinical result.

## API alternatives

REST is not confirmed. Internal Python service communication or another mechanism may be proposed; deployment and protocol require team agreement.

