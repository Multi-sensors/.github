# Proposed Sensor Data Contract

## Status

This is the initial provider-neutral contract for research and prototyping. Breaking changes require a versioned API or contract and coordinated updates across the Arduino, backend, and frontend repositories.

## Reading envelope

```json
{
  "device_id": "lab-sensor-01",
  "metric": "temperature",
  "value": 22.4,
  "unit": "celsius",
  "observed_at": "2026-08-27T20:15:00Z",
  "sequence": 1042
}
```

| Field | Type | Requirement |
| --- | --- | --- |
| `device_id` | string | Required. Stable project identifier; no secret, address, or unnecessary hardware identifier. |
| `metric` | string | Required. Initially `temperature`, `humidity`, or `alcohol`. |
| `value` | number | Required. Finite numeric measurement. |
| `unit` | string | Required. Must be valid for the metric and its documented calibration. |
| `observed_at` | string | Required. UTC ISO 8601 timestamp for when the measurement occurred. |
| `sequence` | non-negative integer | Optional. Monotonic device sequence used for ordering and retry detection when hardware supports it. |

## Initial metrics and units

| Metric | Initial unit | Notes |
| --- | --- | --- |
| `temperature` | `celsius` | Convert other source units before or during controlled ingestion. Preserve raw evidence outside the normalized reading when research requires it. |
| `humidity` | `percent_relative_humidity` | Represents relative humidity as a percentage. |
| `alcohol` | Hardware-defined after selection and calibration | Do not emit an alcohol reading until its physical meaning, unit, operating range, and calibration method are documented from the selected sensor. |

## Validation rules

- `device_id` must be non-empty, at most 128 characters, and registered before production ingestion.
- `metric` must be one of the supported contract values.
- `unit` must match the metric and the active calibration definition.
- `value` must be finite; `NaN`, positive infinity, and negative infinity are invalid.
- `observed_at` must include a UTC offset and normalize to UTC in storage.
- `sequence`, when supplied, must be a non-negative integer and should increase for a device stream.
- A batch must have a configured maximum size and return row-level validation errors.
- Retried ingestion must be idempotent. When `sequence` exists, duplicate detection uses device, metric, observation time, and sequence. Import jobs without device sequences must use a deterministic import identity recorded by the backend.
- Unexpected fields follow the versioned API's explicit policy; they are never silently treated as trusted data.

## Backend-added fields

After validation, the backend adds:

- a server-generated reading UUID;
- a server receipt timestamp in UTC;
- internal sensor and import references required by the database model.

Observation time and receipt time remain separate. Delayed Bluetooth forwarding and legacy imports must not appear to be newly observed measurements.

## Examples

### Live temperature reading

```json
{
  "device_id": "lab-sensor-01",
  "metric": "temperature",
  "value": 22.4,
  "unit": "celsius",
  "observed_at": "2026-08-27T20:15:00Z",
  "sequence": 1042
}
```

### Live humidity reading

```json
{
  "device_id": "lab-sensor-01",
  "metric": "humidity",
  "value": 48.1,
  "unit": "percent_relative_humidity",
  "observed_at": "2026-08-27T20:15:00Z",
  "sequence": 1043
}
```

### Imported historical reading

```json
{
  "device_id": "legacy-study-a",
  "metric": "temperature",
  "value": 21.8,
  "unit": "celsius",
  "observed_at": "2024-06-12T09:30:00Z"
}
```

The import process records dataset and row identity internally so rerunning an import does not duplicate accepted readings.

## Contract evolution

- Additive optional fields may enter the current version only after all consumers safely ignore or support them.
- Required fields, renamed values, changed units, or changed semantics require a versioned endpoint or envelope.
- The architecture documentation and fixture payloads must change with the contract.
- Arduino, FastAPI, and frontend contract tests must use the same approved fixtures before integration.
