# Contributing to Multi-Sensors

## Choose the right repository

- Use [`Sensors-web-application`](https://github.com/Multi-sensors/Sensors-web-application) for dashboard, browser connection, visualization, and frontend API-client work.
- Use [`multi-sensors-backend`](https://github.com/Multi-sensors/multi-sensors-backend) for FastAPI, validation, PostgreSQL, migrations, import, and Render deployment work.
- Use [`Sensors-arduino`](https://github.com/Multi-sensors/Sensors-arduino) for hardware, firmware, calibration, payload, and transport experiments.
- Use [`.github`](https://github.com/Multi-sensors/.github) for organization-wide architecture, roadmap, contract, and contribution changes.

## Workflow

1. Start a focused branch from the repository's current default branch.
2. Keep each pull request limited to one coherent change.
3. Explain the problem, approach, verification, and remaining risks.
4. Update tests and documentation whenever behavior or an interface changes.
5. Run the repository's lint, type, test, migration, and build checks that apply.
6. Request review before merging shared contracts, migrations, hardware protocols, or cross-repository interfaces.

## Evidence by repository

### Frontend

- Include screenshots or recordings for visible changes.
- Cover loading, empty, disconnected, stale, unsupported, and error states when affected.
- Mock browser Bluetooth and API boundaries in automated tests; normal CI must not require physical hardware.

### Backend

- Include request/response examples for API changes.
- Add migration notes and rollback considerations for schema changes.
- Test validation, pagination, duplicate handling, and error responses affected by the change.
- Keep SQL portable between Neon, Supabase, and local PostgreSQL unless an approved decision says otherwise.

### Arduino

- Cite official datasheets for electrical, protocol, scaling, unit, and calibration claims.
- Record the board, sensor model, wiring, firmware version, and experiment conditions.
- Add sanitized raw and normalized fixture payloads for parser and integration tests.
- Separate measured facts from hypotheses and unresolved questions.
- Never guess GATT UUIDs, byte order, units, or calibration formulas.

## Cross-repository decisions

Update the organization architecture or data-contract document before implementations diverge. A cross-repository decision must state the evidence, selected approach, compatibility impact, migration path, and rejected alternatives.

## Security and research data

Never commit:

- passwords, tokens, private keys, or database URLs containing credentials;
- unnecessary stable device identifiers, Bluetooth addresses, or captured advertising data;
- personal or sensitive research data without an approved handling plan;
- proprietary protocol material or datasets without authorization.

Use deployment secret stores for credentials. Sanitize fixture data. Define retention, deletion, backup, and export requirements before production-scale collection.
