# Multi-Sensors Research and Delivery Roadmap

The roadmap uses exit criteria instead of invented dates. Each phase produces evidence or an interface required by the next phase.

## 1. Hardware and protocol research

### Objective

Select candidate temperature, humidity, and alcohol sensors and define what a useful measurement means for each one.

### Deliverables

- Candidate board and sensor comparison based on official datasheets.
- Wiring notes, voltage and safety constraints, and expected raw outputs.
- Proposed sampling intervals and experiment success criteria.
- Calibration plan for every selected sensor.
- Explicit definition of the alcohol metric, unit, operating range, and limitations.

### Exit criterion

The team can explain how each candidate produces a measurement, how it will be calibrated, and how correctness will be evaluated without guessed protocol details.

## 2. Arduino sampling prototype

### Objective

Produce repeatable readings locally before adding network or Bluetooth complexity.

### Deliverables

- Firmware modules for each selected sensor.
- Serial output using the proposed normalized data contract.
- Deterministic fixture payloads covering normal, boundary, and invalid readings.
- Recorded calibration procedure and test observations.
- Sequence and timestamp strategy compatible with the selected board.

### Exit criterion

The Arduino emits stable, documented readings and fixtures that backend and frontend developers can use without physical hardware.

## 3. Transport experiment and selection

### Objective

Compare Bluetooth and Wi-Fi with the same hardware, payloads, and acceptance criteria.

### Deliverables

- Bluetooth prototype using a compatible browser or local gateway.
- Wi-Fi prototype using HTTPS and a safe credential-provisioning experiment.
- Measurements for range, reconnection, packet loss, update interval, and power use.
- Compatibility and operational-complexity comparison.
- Written architecture decision with evidence and rejected alternatives.

### Exit criterion

One transport path is selected for the first end-to-end release, and the required bridge or network boundary is understood.

## 4. FastAPI and PostgreSQL foundation

### Objective

Validate, persist, query, and import normalized readings through one backend boundary.

### Deliverables

- FastAPI health, sensor registration, reading ingestion, history, and comparison endpoints.
- Pydantic request and response models aligned with the shared contract.
- SQLAlchemy models and Alembic migrations using portable PostgreSQL.
- Duplicate-handling and bounded-batch behavior.
- Controlled legacy dataset import with row-level error reporting.
- Automated API and migration tests.
- Render deployment with health checks and narrow CORS.

### Exit criterion

Fixture readings can be ingested, queried, compared, and imported on the deployed API with passing tests and repeatable migrations.

## 5. Dashboard delivery

### Objective

Make live and stored data understandable on desktop and mobile screens.

### Deliverables

- Next.js and TypeScript application scaffold.
- Explicit unsupported, ready, connecting, connected, disconnected, stale, loading, empty, and error states.
- Latest-value displays and live time-series charts.
- Sensor, metric, and time-range comparison controls.
- Historical table and chart views, including imported datasets.
- Mock transport and API fixtures for development without hardware.
- Accessibility, responsive-layout, unit, integration, and production-build checks.

### Exit criterion

Researchers can use fixtures to exercise the complete dashboard flow and can distinguish live, stale, historical, and imported readings.

## 6. End-to-end validation and deployment

### Objective

Prove that physical readings move through the selected transport and hosted services into trustworthy dashboard views.

### Deliverables

- Hardware-to-dashboard acceptance run using calibrated sensors.
- Reading comparison against reference measurements.
- Reconnection, retry, duplicate, invalid-payload, and service-outage tests.
- Database backup and restore exercise.
- Logging, monitoring, and correlation workflow.
- Security, privacy, retention, deletion, and export review.
- Updated setup, troubleshooting, and experiment documentation.

### Exit criterion

The deployed system meets recorded accuracy and freshness criteria, survives agreed failure tests, and has an operational runbook.

## Dependency order

1. Hardware evidence precedes final sensor and alcohol-unit choices.
2. Stable Arduino fixtures precede transport comparison.
3. Transport evidence precedes the first integration architecture decision.
4. The shared data contract precedes cross-repository implementation.
5. Backend validation and persistence precede production dashboard integration.
6. Fixture-based dashboard testing precedes physical end-to-end testing.
7. End-to-end validation precedes production hardening and expanded features.
