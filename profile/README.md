# Multi-Sensors Research Platform

Multi-Sensors is a research project for collecting, transporting, storing, and visualizing temperature, humidity, and alcohol sensor measurements. We are building an end-to-end platform that connects Arduino-based hardware to a FastAPI service and a web dashboard for live experiments, historical analysis, and imported legacy datasets.

## Research goals

- Acquire repeatable readings from temperature, humidity, and alcohol sensors.
- Compare Bluetooth and Wi-Fi using measured hardware and deployment constraints.
- Normalize readings before they enter shared storage.
- Visualize fresh readings in real time with honest connection and freshness states.
- Query, compare, and chart stored readings over selectable time ranges.
- Import older datasets through the same validation model used for live data.
- Preserve datasheets, calibration methods, and sanitized test evidence so results can be reproduced.

## System direction

```mermaid
flowchart LR
  Sensors[Temperature, humidity, and alcohol sensors]
  Arduino[Arduino sampling and normalization]
  Transport{Bluetooth or Wi-Fi}
  Bridge[Browser or network bridge when required]
  API[FastAPI on Render]
  DB[(PostgreSQL on Neon or Supabase)]
  Web[Live and historical web dashboard]

  Sensors --> Arduino --> Transport --> Bridge --> API --> DB
  API --> Web
```

Bluetooth versus Wi-Fi is not decided. A Bluetooth design may require the browser or another local gateway to forward readings to the hosted API; a Wi-Fi design may send HTTPS requests from the device. We will choose after experiments measure compatibility, reliability, range, power use, and operational complexity.

## Repositories

| Repository | Responsibility | Status |
| --- | --- | --- |
| [Sensors-web-application](https://github.com/Multi-sensors/Sensors-web-application) | Responsive dashboard for live readings, connection state, charts, comparisons, history, and legacy dataset visualization. | Architecture blueprint |
| [multi-sensors-backend](https://github.com/Multi-sensors/multi-sensors-backend) | FastAPI ingestion and query service, PostgreSQL persistence, dataset import, and Render deployment. | Planning and research |
| [Sensors-arduino](https://github.com/Multi-sensors/Sensors-arduino) | Sensor sampling, calibration evidence, payload serialization, and Bluetooth/Wi-Fi experiments. | Planning and research |

The special `.github` repository contains organization documentation. It is not a fourth product repository.

## Data paths

### Live hardware readings

Arduino samples a sensor and creates a normalized reading. The chosen transport delivers it directly or through a bridge to FastAPI. The API validates and stores the reading, and the dashboard displays the latest value with its observation time and freshness state.

### Stored history

The dashboard requests a time range, metric, and sensor selection from FastAPI. The API queries PostgreSQL and returns paginated or comparison-ready time-series data.

### Imported legacy datasets

An import process maps each source row into the shared reading contract. Invalid rows are reported; valid rows enter PostgreSQL through controlled validation. The dashboard then treats imported and live readings consistently while preserving their original observation times.

## Current decisions

| Area | Direction | State |
| --- | --- | --- |
| API | Python, FastAPI, and Pydantic | Planned |
| Backend hosting | Render | Planned |
| Data model | Portable PostgreSQL with migrations | Planned |
| Device transport | Bluetooth or Wi-Fi | Open decision |
| Managed database | Neon or Supabase | Open decision |
| Frontend hosting | HTTPS-capable platform | Open decision |
| Hardware | Arduino board and exact sensor models | Open decision |
| Alcohol measurement | Unit and calibration method based on selected hardware | Open decision |

## Roadmap

Work proceeds from hardware evidence to transport selection, backend persistence, dashboard delivery, and end-to-end validation. See the [project roadmap](../docs/roadmap.md) for deliverables and exit criteria.

## Documentation

- [Architecture](../docs/architecture.md)
- [Research and delivery roadmap](../docs/roadmap.md)
- [Proposed sensor data contract](../docs/data-contract.md)
- [Contribution guide](../CONTRIBUTING.md)

## Current status

The project is in planning and research. The frontend repository contains an architecture blueprint; backend and firmware code will be developed incrementally after shared contracts and hardware evidence are ready.
