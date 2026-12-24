# IoT Integration Contract

## Status

This is a proposed contract. No IoT implementation, protocol, device inventory, or payload format is confirmed by the repository.

## Integration scope

The IoT deliverable should define how approved devices send measurements to MedBrain OS and how measurements are associated with a patient and encounter.

## Device inventory

The IoT team should deliver:

- Device or device-type identifier.
- Manufacturer/model and firmware version.
- Communication protocol and transport security.
- Supported sensors and units.
- Registration and decommissioning process.
- Known limitations and expected availability.

Device specifications are TBD until the team provides them.

## Payload

Every payload specification should define:

- Device identifier and optional gateway identifier.
- Sensor/measurement type.
- Data type, unit, and precision.
- Measurement timestamp and ingestion timestamp semantics.
- Sequence or deduplication identifier.
- Required and optional fields.
- Validation and range policy.
- Missing, malformed, duplicate, stale, or out-of-order handling.
- Error response and acknowledgement behavior.

Do not invent device ranges or clinical thresholds.

## Registration and associations

- Device registration and authentication are TBD.
- Patient and encounter association ownership is TBD.
- A device must not be associated with a patient or encounter unless an approved mapping exists.
- Bed, ICU stay, and encounter mappings require database team and backend confirmation.

## Backend responsibilities

- Authenticate and authorize approved ingest paths.
- Validate device, payload, units, timestamps, and associations.
- Reject or quarantine invalid measurements according to an agreed policy.
- Deduplicate retries safely.
- Persist accepted telemetry and audit metadata.
- Return contract-defined acknowledgements and errors.

## Proposed flow

See [IoT device flow](../../diagrams/integration/iot-device-flow.mmd).

## Unresolved items

Protocol, endpoint, security, device inventory, payload schema, timestamp policy, deduplication key, patient/encounter association, and error codes are TBD.
