# Database Contract

## Delivery format

The Data team should deliver a proposed schema, ERD, data dictionary, source mappings, constraints, sample records, and change notes. Preferred formats are version-controlled SQL/DDL proposals or schema exports with their source, but this contract does not require or authorize direct production migration generation.

## Backend review and mapping

The Backend uses PostgreSQL and Spring Data JPA/Hibernate. Flyway migration `V1__identity_authentication.sql` is the confirmed migration inspected in this repository. The project uses Code First and `spring.jpa.hibernate.ddl-auto=validate`.

The proposed process is:

1. Data team delivers and versions the schema proposal.
2. Backend reviews naming, relationships, types, constraints, indexes, nullability, and mappings.
3. Backend maps approved proposal fields to Java entities where appropriate.
4. Database/Backend teams agree on Flyway migration ownership and release sequencing.
5. Migration and entity changes are reviewed and tested.

The Data team should not assume it should directly generate production Flyway migrations; ownership and generation method are pending decisions.

## Naming and design

- Use explicit, consistent names; document the naming convention.
- Document PostgreSQL types and precision.
- Identify primary, foreign, unique, check, and not-null constraints.
- Identify indexes and their query rationale.
- Define cardinalities and delete/update behavior.
- Define timestamp storage and timezone semantics.
- Define patient and encounter/admission/ICU-stay relationships.
- Define historical measurements and result timestamps.
- Define MIMIC-IV source mappings when applicable.

## Clinical timestamp guidance

Do not combine event time, ingestion time, and timezone fields without naming and mapping rules. A finalized convention is TBD.

## Data dictionary template

| Parameter | Source | Table | Column | Data Type | Unit | Required/Optional | Timestamp | Related Entity | Description |
|---|---|---|---|---|---|---|---|---|---|
| Example | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD |

## Illustrative parameter documentation

| Parameter | Illustrative source/field | Unit | Clarification |
|---|---|---|---|
| Heart rate | Vital record; field TBD | beats/min | Illustrative; final code/unit/range TBD |
| Systolic blood pressure | Vital record; field TBD | mmHg | Illustrative; final measurement semantics TBD |
| Temperature | Vital record; field TBD | °C or °F | Unit conversion policy TBD |
| SpO2 | Vital record; field TBD | % | Final data type/range TBD |

These examples are not a clinical validation contract.

