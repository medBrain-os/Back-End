# MedBrain OS ERD Alignment Audit

## Scope and authority

The authoritative source is `docs/diagrams/database/MedBrain_OS_ERD.drawio.pdf`.
Pages 2-14 contain the detailed diagrams and page 15 contains the consolidated relational design.
This audit distinguishes PDF-extracted facts from unresolved diagram details. PDF text extraction is used for inventory and cross-checking, not as a substitute for the visual source.

## Entity inventory

The PDF checklist and detailed/consolidated diagrams identify the following entities:

| Domain | ERD entities |
| --- | --- |
| Users and hospital staff | USER, ROLE, USER_ROLE, ADMIN, CLINICIAN, DOCTOR, NURSE, PATIENT_ASSIGNMENT |
| Patient and ICU management | PATIENT, ADMISSION, ICU_STAY |
| Clinical data | LAB_ITEM, LAB_RESULT, MEDICATION, MEDICATION_ADMINISTRATION, VITAL_SIGN, SOFA_ASSESSMENT, INFECTION_EVENT, CLINICAL_OUTCOME, VASOACTIVE_SUPPORT, NOREPINEPHRINE_EQUIVALENT_DOSE |
| Medical digital twin | DIGITAL_TWIN, TWIN_STATE, TWIN_UPDATE, SIMULATION, SIMULATION_RESULT |
| IoT | DEVICE_TYPE, IOT_DEVICE, DEVICE_ASSIGNMENT, IOT_DATA, DEVICE_ALERT |
| Time series | TIME_SERIES_RECORD, TIME_SERIES_WINDOW, TIME_SERIES_FEATURE |
| Graph neural networks | GRAPH, GRAPH_NODE, GRAPH_EDGE, GRAPH_FEATURE |
| Images and NLP | MEDICAL_IMAGE, IMAGE_ANALYSIS, CLINICAL_NOTE, TEXT_ANALYSIS, TEXT_FEATURE |
| AI and predictions | ML_MODEL, MODEL_INPUT, MODEL_TRAINING, MODEL_DEPLOYMENT, PREDICTION, PREDICTION_FEATURE, MODEL_EXPLANATION, FEATURE_CONTRIBUTION |
| Decision support | CLINICAL_RECOMMENDATION, RECOMMENDATION_EVIDENCE, RECOMMENDATION_FEEDBACK, ALERT, ALERT_ACKNOWLEDGEMENT |
| Equipment | EQUIPMENT_CATEGORY, MEDICAL_EQUIPMENT, EQUIPMENT_INVENTORY, EQUIPMENT_ASSIGNMENT, EQUIPMENT_MAINTENANCE, EQUIPMENT_ACTIVITY_LOG |

The detailed PDF uses `NOREPINEPHRINE_EQUIVALENT_DOSE`; the consolidated text abbreviates it. The task checklist spelling `Norepinephrine_Equivalent_Dose` is used as the equivalent ERD name. The PDF uses `TIME_SERIES_FEATURE` in one place and `TIME_SERIES_FEATURE` on the consolidated page; `TIME_SERIES_FEATURE` is the normalized inventory name.

## Initial discrepancy report

### Missing entities

No ERD patient, clinical, twin, IoT, time-series, graph, image/NLP, AI/prediction, recommendation/alert, or equipment entities are implemented as JPA entities.
The only implemented domain entities are authentication/identity support entities (`User`, `ExternalIdentity`, `RefreshSession`, `SecurityAuditEvent`) and an enum (`RoleCode`). The ERD `ROLE`, `USER_ROLE`, `ADMIN`, `CLINICIAN`, `DOCTOR`, `NURSE`, and `PATIENT_ASSIGNMENT` are not represented in JPA or a Flyway ERD-alignment migration.

### Extra entities not present in the ERD

`ExternalIdentity`, `RefreshSession`, and `SecurityAuditEvent` are not present in the supplied ERD. They may be legitimate authentication infrastructure, but are intentionally out of scope until a user/account mapping decision is made; they must not be described as ERD entities.

### Missing and incorrect attributes / keys / relationships

The current `users` table and JPA `User` use `id`, `email`, `display_name`, `password_hash`, `role_code`, `enabled`, lockout fields, and timestamps. The ERD `USER` is shown with `user_id`, `username`, `email`, `password_hash`, `full_name`, `phone`, `account_status`, `created_at`, and `last_login`; `ROLE` is a separate entity and `USER_ROLE` is the M:N junction. This is a structural mismatch, not merely a naming mismatch.

The current implementation has no ERD foreign keys or relationships in JPA.
The current Flyway migration is an authentication schema, not the ERD schema. It conflicts with ERD user/role modeling and invents embedded `role_code`, lockout fields, and a two-value enum constraint.

### Constraints

The ERD PDF does not consistently expose every nullability, length, and database constraint. No ERD constraints should be inferred from application conventions.
The migration's unique email and external identities constraints are authentication additions, not ERD facts.

### Existing migration conflicts

V1 creates `users(id ...)`, `external_identities`, `refresh_sessions`, and `security_audit_events`.
It should not be rewritten after application. A later migration is required if/when the ERD-aligned structure is approved.
No later migration should be created from guessed ERD attributes or cardinalities.

## ERD relationship highlights that are clear

- USER to ROLE is M:N through USER_ROLE.
- PATIENT to ADMISSION is 1:N and ADMISSION to ICU_STAY is represented in the detailed/consolidated design.
- CLINICIAN is linked to USER; DOCTOR and NURSE are role/profile specializations of CLINICIAN.
- PATIENT_ASSIGNMENT connects CLINICIAN and ICU_STAY.
- ICU_STAY is the central clinical context for many clinical, monitoring, twin, image, prediction, recommendation, alert, and graph records.
- GRAPH_NODE and GRAPH_EDGE are connected to GRAPH and each other; GRAPH_FEATURE belongs to GRAPH/NODE where shown.
- PREDICTION is connected to ML_MODEL/MODEL_DEPLOYMENT/ICU_STAY and feeds features, explanations, recommendations, and alerts.
- EQUIPMENT_CATEGORY, MEDICAL_EQUIPMENT, IOT_DEVICE, ICU_STAY, and ADMIN participate in the equipment assignments, inventory, maintenance, and activity-log relationships shown in pages 14-15.

## Unresolved design decisions

The following require visual confirmation from the PDF or author clarification:

1. Exact primary keys and which keys are partial/composite for TWIN_STATE, SIMULATION_RESULT, USER_ROLE, and other junction/weak entities.
2. Exact FK and cardinality mappings for every detailed page; extracted text loses some line ownership and crow's-foot direction.
3. Attribute types, lengths, precision, nullability, defaults, and check constraints.
4. Whether `VITAL_SIGN.charttime` is sufficient as the shown key or whether the relationship diagram implies an FK plus composite/partial key.
5. Whether the detailed and consolidated names `TWIN_STATE`, `TWIN_UPDATE`, `SIMULATION`, `SIMULATION_RESULT` and their partial keys are complete.
6. Which ERD entities are intentionally not to have JPA entities/controllers/services in the current phase.
7. Whether authentication `users` are the ERD `USER` and how V1 authentication infrastructure will be migrated without losing existing functionality.

## Implementation status

The supplied repository is a structural modular-monolith skeleton plus authentication infrastructure.
No ERD entity can yet be claimed implemented.
No Flyway ERD-alignment migration has been added because the PDF text extraction is insufficient for a reliable, non-invented schema.
