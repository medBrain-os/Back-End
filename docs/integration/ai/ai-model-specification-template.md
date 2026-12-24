# AI Model Specification Template

> Complete this separately for every model. The example below is illustrative and not a confirmed project requirement.

## Identity

- Model ID:
- Model name:
- Model version:
- Owner/team:
- Clinical purpose:
- Intended use and users:
- Explicitly excluded uses:
- Prediction horizon:

## Inputs

| Feature | Definition | Type | Unit | Required | Valid range | Historical window | Missing policy | Preprocessing |
|---|---|---|---|---|---|---|---|---|
| | | | | | | | | |

## Outputs

| Field | Definition | Type | Valid range/categories | Required | Clinical interpretation |
|---|---|---|---|---|---|
| | | | | | |

Document confidence semantics, thresholds, and whether an explanation is supported.

## Data and evaluation

- Training dataset description:
- Validation/test dataset description:
- Data provenance:
- Evaluation metrics:
- Calibration or threshold process:
- Known limitations/biases:
- Retraining and monitoring:

## Operational contract

- Deployment mechanism:
- Endpoint or protocol:
- Authentication:
- Expected latency:
- Availability target:
- Timeout/retry behavior:
- Error cases and codes:
- Request/response examples:
- Model artifact/version location:

## Illustrative hypothetical: Sepsis Risk Prediction

The following is a hypothetical example, not a confirmed clinical model or contract:

| Field | Example |
|---|---|
| Model ID | `sepsis-risk-hypothetical` |
| Model version | `0-example` |
| Purpose | Illustrate a risk-score response format |
| Horizon | TBD |
| Inputs | Hypothetical heart rate, temperature, respiratory rate, and lactate features; definitions/windows/units TBD |
| Output | `riskScore` numeric, range TBD; `riskCategory` TBD |
| Thresholds | TBD and not clinically validated |

