git diff --stat main...feature/push-email-notifications# Integration Workflow

## End-to-end proposed workflow

```mermaid
flowchart TD
  A[Data team prepares and documents data] --> B[Data team delivers schema, ERD, dictionary, mappings]
  B --> C[Backend reviews and maps approved proposal]
  D[AI team defines model inputs] --> E[Backend and AI agree request/response contract]
  C --> E
  E --> F[AI team delivers model and deployment details]
  F --> G[Backend implements integration]
  G --> H[Teams perform integration testing]
  H --> I[Teams validate approved samples and outputs]
  I --> J[Final acceptance and documentation update]
```

This is a proposed workflow; owners and sign-off gates are TBD.

## Stage acceptance checklist

### 1-2: Data preparation and delivery

- [ ] Source and target ownership identified.
- [ ] Schema, ERD, data dictionary, mappings, constraints, and version supplied.
- [ ] Synthetic/approved samples supplied.
- [ ] Data-quality and missing/outlier policies documented.

### 3: Backend review and mapping

- [ ] Types, nullability, constraints, relationships, and indexes reviewed.
- [ ] Field mapping and unit/timestamp semantics agreed.
- [ ] Java/Flyway impact and migration owner identified.

### 4-5: Model requirements and contract

- [ ] Separate model specification supplied.
- [ ] Feature and output semantics, units, ranges, and thresholds agreed.
- [ ] Request/response and error contract approved.

### 6-7: Model delivery and backend implementation

- [ ] Deployment endpoint/mechanism and security confirmed.
- [ ] Model version is identifiable.
- [ ] Timeouts, retries, and unavailable-service behavior approved.

### 8-10: Testing and acceptance

- [ ] Contract tests pass.
- [ ] Synthetic end-to-end test passes.
- [ ] Unauthorized/invalid/error cases tested.
- [ ] Clinical and privacy approval obtained where required.
- [ ] Documentation and pending decisions updated.

