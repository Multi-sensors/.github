# Multi-Sensors Architecture

## Status

This document defines the target boundaries for research and prototyping. It does not finalize the device transport, database provider, Arduino board, sensor models, or alcohol calibration method.

## Component responsibilities

| Component | Responsibility | Does not own |
| --- | --- | --- |
| Sensors and Arduino | Sample physical signals, apply documented calibration, normalize payloads, and report observation time or sequence information when available. | Database writes, dashboard presentation, or API authorization. |
| Transport path | Move readings by Bluetooth or Wi-Fi and bridge them to HTTPS when needed. | Sensor calibration or long-term storage. |
| FastAPI service | Validate readings, register sensor metadata, ingest live/imported data, query history, and shape comparison responses. | Raw electrical sampling or chart rendering. |
| PostgreSQL | Persist normalized sensors, metrics, readings, observation times, and receipt times using portable schema and migrations. | Transport protocol handling. |
| Web dashboard | Show connection and freshness states, live charts, historical queries, comparisons, and imported datasets. | Trusting unvalidated payloads or storing server secrets. |

## End-to-end flow

```mermaid
flowchart LR
  Physical[Physical environment]
  Sensor[Temperature, humidity, or alcohol sensor]
  Arduino[Arduino firmware]
  Decision{Selected transport}
  BLE[Bluetooth to browser or local gateway]
  WiFi[Wi-Fi over HTTPS]
  API[FastAPI on Render]
  DB[(PostgreSQL on Neon or Supabase)]
  Dashboard[Web dashboard]

  Physical --> Sensor --> Arduino --> Decision
  Decision --> BLE --> API
  Decision --> WiFi --> API
  API --> DB
  API --> Dashboard
```

Render cannot receive a local Bluetooth connection directly. If Bluetooth is selected, a browser or local gateway must receive the Bluetooth payload and forward it to FastAPI over HTTPS. If Wi-Fi is selected, firmware may call the HTTPS ingestion API directly, subject to device security and reliability testing.

## Live ingestion sequence

```mermaid
sequenceDiagram
  participant S as Sensor
  participant A as Arduino
  participant T as Transport or bridge
  participant F as FastAPI
  participant P as PostgreSQL
  participant W as Web dashboard

  S->>A: Physical measurement
  A->>A: Calibrate, normalize, and serialize
  A->>T: Reading payload
  T->>F: HTTPS ingestion request
  F->>F: Validate identity, metric, unit, value, and time
  F->>P: Store accepted reading
  P-->>F: Stored identity and receipt time
  F-->>T: Accepted or structured validation error
  W->>F: Request latest/live data
  F-->>W: Normalized readings with freshness timestamps
```

The dashboard update mechanism can begin with short polling. WebSocket or server-sent event delivery should be added only if experiments show polling cannot meet the required update interval.

## Historical query sequence

```mermaid
sequenceDiagram
  participant U as Researcher
  participant W as Web dashboard
  participant F as FastAPI
  participant P as PostgreSQL

  U->>W: Select sensors, metrics, and time range
  W->>F: Filtered history request
  F->>F: Validate filters and pagination
  F->>P: Indexed time-range query
  P-->>F: Ordered reading rows
  F-->>W: Paginated or comparison-ready series
  W-->>U: Chart and table with units and timestamps
```

## Legacy dataset import sequence

```mermaid
sequenceDiagram
  participant O as Authorized operator
  participant I as Import process
  participant F as FastAPI validation layer
  participant P as PostgreSQL

  O->>I: Provide a known dataset and column mapping
  I->>I: Parse rows and preserve observation times
  I->>F: Submit normalized reading batches
  F->>F: Validate each reading and detect duplicates
  F->>P: Store accepted rows in a controlled transaction
  F-->>I: Accepted count and row-level errors
  I-->>O: Import report
```

The import process must not bypass validation or write directly to production tables. Authentication and the final operator workflow require a separate design before production use.

## Deployment boundaries

- **Frontend:** deploy to an HTTPS-capable platform after the dashboard exists. The provider remains open.
- **Backend:** deploy FastAPI on Render with health checks and structured logs.
- **Database:** use PostgreSQL on Neon or Supabase through a server-side `DATABASE_URL`.
- **Hardware:** run Arduino firmware at the experiment site. Do not place database credentials on the device.
- **Bluetooth bridge:** run in a compatible browser or approved local gateway if Bluetooth wins the transport study.

## Reliability and security rules

- Represent observation times as UTC ISO 8601 values.
- Include a monotonic device sequence when the hardware can supply one.
- Make ingestion safe to retry without creating uncontrolled duplicates.
- Validate identity, metric/unit pairing, finite values, timestamp, and request size before storage.
- Store backend receipt time separately from sensor observation time.
- Return structured validation failures and a correlation identifier for unexpected server errors.
- Keep API and database credentials server-side; public frontend variables are never secrets.
- Restrict CORS to known frontend origins in deployed environments.
- Use migrations as the source of truth for PostgreSQL schema changes.
- Add retention, backup, deletion, and export policies before collecting production-scale telemetry.

## Open decision: Bluetooth or Wi-Fi

Evaluate both options using the same prototype payload and record:

- supported browsers, operating systems, and Arduino hardware;
- range, reconnection behavior, packet loss, and achievable sampling interval;
- power consumption and network availability;
- secure provisioning and credential handling;
- need for a browser or gateway to reach Render;
- implementation, testing, and field-support complexity.

Choose only after the experiment results identify which constraints matter for the intended environment.

## Open decision: Neon or Supabase

Keep SQL and migrations portable while comparing:

- PostgreSQL compatibility and migration workflow;
- connection limits, pooling, backups, and observability;
- cost at the expected write rate and retention period;
- authentication or real-time features the project actually needs;
- Render connectivity and operational simplicity;
- export and provider-migration path.

## Non-goals for the first delivery

- Guessing undocumented sensor protocols, UUIDs, units, or calibration formulas.
- Finalizing hardware before datasheet review and bench tests.
- Fleet management, alerting, native mobile parity, or offline synchronization.
- Treating Bluetooth permission as application identity.
- Production collection before authentication, retention, and privacy requirements are designed.
