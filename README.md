# CortexOps — Intelligent Fleet Monitoring

CortexOps is a local fleet-monitoring prototype that combines Prometheus metrics, Loki log collection, anomaly detection, and a Next.js dashboard. It uses three Node Exporter containers labelled as a local node and two simulated remote servers, then presents their health and anomaly history through a FastAPI service and live WebSocket updates.

> **Scope:** The checked-in Docker Compose stack starts the metrics/logging infrastructure and exporters only. The API, PostgreSQL database, and web UI are run separately. This repository is a development/demo setup, not a production-hardened deployment.

## Contents

- [What it does](#what-it-does)
- [Architecture](#architecture)
- [Technology](#technology)
- [Repository layout](#repository-layout)
- [Prerequisites](#prerequisites)
- [Run locally](#run-locally)
- [Open the services](#open-the-services)
- [Dashboard pages](#dashboard-pages)
- [Backend API](#backend-api)
- [Anomaly detection](#anomaly-detection)
- [Configuration and data](#configuration-and-data)
- [Troubleshooting](#troubleshooting)
- [Known limitations](#known-limitations)

## What it does

- Scrapes CPU, memory, filesystem, and network metrics from three Node Exporter targets.
- Ships sample fleet log files to Loki using Promtail. The host `/var/log` directory is mounted read-only, but the current scrape configuration does not collect from that mount.
- Repeatedly evaluates fleet metrics and recent log text in the backend.
- Stores instance status and anomaly events in PostgreSQL.
- Pushes fleet snapshots and newly detected anomalies to browser clients over WebSockets.
- Shows fleet summaries, per-instance telemetry, charts, and paginated anomaly history.
- Lets an operator mark an anomaly as verified; unverified matching alerts are deduplicated for two hours.

## Architecture

```mermaid
flowchart LR
    A[Local Node Exporter] --> P[Prometheus]
    B[Simulated Server A Exporter] --> P
    C[Simulated Server B Exporter] --> P
    L[Sample fleet log files] --> T[Promtail]
    T --> K[Loki]
    P --> API[FastAPI monitoring API]
    K --> API
    API --> DB[(PostgreSQL)]
    API -->|REST and WebSocket| UI[Next.js dashboard]
    P --> G[Grafana]
```

The monitoring loop runs approximately every three seconds. Prometheus is configured to scrape every second. The API expects Prometheus, Loki, and PostgreSQL on the host at their configured local addresses; it is not currently included as a Compose service.

## Technology

- **Frontend:** Next.js 16, React 19, TypeScript, Tailwind CSS 4, Recharts, Lucide.
- **API:** Python, FastAPI, Uvicorn, SQLAlchemy, Requests.
- **Detection:** NumPy, scikit-learn Isolation Forest, and a serialized scikit-learn classifier loaded from `backend/root_cause_model.pkl` when available.
- **Observability:** Prometheus, Node Exporter, Grafana, Loki, and Promtail.
- **Persistence:** PostgreSQL.

## Repository layout

```text
.
├── docker-compose.yml             # Prometheus/Loki/Promtail/exporters/Grafana
├── prometheus/
│   └── prometheus.yml             # Scrape interval and three exporter targets
├── promtail-config.yaml           # Log file discovery and Loki destination
├── logs/
│   ├── server-a/sys.log           # Sample log input
│   └── server-b/sys.log           # Sample log input
├── backend/
│   ├── app/
│   │   ├── main.py                # REST API, WebSockets, and monitor loop
│   │   ├── database.py            # PostgreSQL models and sessions
│   │   ├── log_service.py         # Loki log query helper
│   │   └── ml_service.py          # Threshold, Isolation Forest, classifier
│   └── root_cause_model.pkl       # Optional pre-trained cause classifier
├── data/scripts/                  # Currently empty
└── frontend/
    ├── app/
    │   ├── page.tsx               # Fleet dashboard
    │   ├── anomalies/page.tsx     # Anomaly history and verification
    │   ├── instances/page.tsx     # Fleet instance list
    │   ├── instances/[id]/page.tsx # Per-instance 30-day detail
    │   └── lib/                   # API URL and WebSocket client/context
    └── package.json
```

## Prerequisites

- Docker Engine and the Docker Compose plugin.
- Python 3 and `pip` for the backend.
- Node.js and npm for the frontend.
- A reachable PostgreSQL server and a database named `monitoring_db`.
- Ports `3000`, `8000`, `9090`, `9100`–`9102`, and `3100` available. Grafana also uses port `3000`, so the frontend and Grafana cannot both bind that host port at the same time with the current Compose file. Change one mapping if you want to run both simultaneously.

There is currently no backend dependency manifest (`requirements.txt` or `pyproject.toml`) and no PostgreSQL service in Compose. The backend imports FastAPI, Uvicorn, Requests, SQLAlchemy, a PostgreSQL driver, NumPy, scikit-learn, and joblib. Install these into a virtual environment as shown below; pin versions before relying on repeatable deployments.

## Run locally

### 1. Start the observability stack

From the repository root:

```bash
docker compose up -d
```

To stop the stack later:

```bash
docker compose down
```

Prometheus data is stored in the named `prometheus-data` volume. Loki is using its container's local configuration; no persistent Loki volume is declared in this Compose file.

### 2. Prepare PostgreSQL

Start or use a PostgreSQL server on `localhost:5432`, then create the `monitoring_db` database and ensure the login used by the backend can access it.

The current connection string is hard-coded in `backend/app/database.py` as `postgresql://postgres:123456@localhost:5432/monitoring_db`. Update it to match your local PostgreSQL credentials **before** starting the API. Do not use the checked-in demo credential for a shared or production environment. The API creates its tables on startup, but it does not create the PostgreSQL server or database.

### 3. Install and start the backend

In a terminal:

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install fastapi uvicorn requests sqlalchemy psycopg2-binary numpy scikit-learn joblib
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Run Uvicorn with `backend/` as the working directory: the ML service looks for `root_cause_model.pkl` using a relative path. If the classifier cannot be loaded, the API falls back to an unknown-cause label while its threshold/anomaly logic can still run. The API's Prometheus and Loki addresses are currently fixed to `localhost:9090` and `localhost:3100` in the backend source.

### 4. Install and start the frontend

In a separate terminal:

```bash
cd frontend
npm ci
npm run dev
```

Open `http://localhost:3000`. The frontend derives the backend host from the browser's hostname and uses port `8000` by default. Override the public port at build/dev startup if needed:

```bash
NEXT_PUBLIC_BACKEND_PORT=8000 npm run dev
```

`NEXT_PUBLIC_BACKEND_HOST` can override the default backend host when the frontend is accessed in a network/container setup where the browser hostname is not the API hostname. These values are compiled into the client bundle by Next.js.

## Open the services

| Service | Address | Notes |
| --- | --- | --- |
| Web dashboard | `http://localhost:3000` | Next.js development server. |
| FastAPI docs | `http://localhost:8000/docs` | Interactive OpenAPI documentation. |
| FastAPI health/data | `http://localhost:8000/api/v1/fleet/intelligence` | Current fleet snapshot. |
| Prometheus | `http://localhost:9090` | Query and target status UI. |
| Loki | `http://localhost:3100` | Loki HTTP API; not a dashboard. |
| Grafana | `http://localhost:3000` | Conflicts with the frontend's default host port; remap one service to use both. Compose sets Grafana's admin password to `admin`; change it before exposing Grafana beyond a local demo. |
| Node Exporter targets | `localhost:9100`–`localhost:9102` | Local, simulated server A, and simulated server B exporters. |

Grafana is not provisioned with a Prometheus data source or dashboards by this repository. Add those in Grafana after startup if you want to explore the metrics there.

## Dashboard pages

- **`/` — Fleet dashboard:** fleet status and aggregate metrics, live charts, node cards, and recent anomaly events.
- **`/instances` — Instances:** fleet list and current per-node metric summaries.
- **`/instances/[id]` — Instance detail:** Prometheus time series and anomaly history for the selected node, covering the last 30 days when data is available.
- **`/anomalies` — Anomaly history:** paginated events and a verification action.

The frontend uses a shared WebSocket connection to `/ws/combined`; it reconnects after disconnects. If the WebSocket is unavailable, the main dashboard falls back to periodic REST polling.

## Backend API

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/api/v1/fleet/intelligence` | Current fleet metrics, status, reason, recent logs, and summary counts. |
| `GET` | `/api/v1/fleet/history?page=1&page_size=20` | Paginated anomaly records; page size is limited to 100. |
| `POST` | `/api/v1/anomalies/{anomaly_id}/verify` | Mark an anomaly as verified. |
| `GET` | `/api/v1/instances/{instance_id}/monthly-intelligence` | Metrics range and anomaly history for the previous 30 days. |
| WebSocket | `/ws/fleet` | Fleet snapshots. |
| WebSocket | `/ws/anomalies` | Newly created anomaly records. |
| WebSocket | `/ws/combined` | Tagged fleet and anomaly messages on one connection; sends an initial fleet snapshot. |

The combined socket sends messages shaped like `{ "type": "fleet", "data": { ... } }` or `{ "type": "anomalies", "data": { ... } }`. Fleet snapshots are sent about every three seconds.

## Anomaly detection

The backend combines a hand-written rule layer with an Isolation Forest:

1. CPU or RAM above 70%, network receive rate above 876 bytes/second, or known log markers (`ERROR_1000`–`ERROR_1003` / `ERR1`–`ERR4`) can trigger the rule layer.
2. The Isolation Forest begins evaluating after it has accumulated 40 metric samples. A detected outlier is only promoted when CPU or RAM is also at least 1.5 times its corresponding rolling mean.
3. If `root_cause_model.pkl` loads, its classifier predicts a cause from CPU, memory, network-delay, and error-marker features. Otherwise the fallback cause is `Unknown Behavior`.
4. Anomaly records include the metric snapshot, trigger, predicted cause, log text, timestamp, and a `verified` flag. Repeated unverified records with matching instance, trigger, and cause are suppressed for two hours.

The history buffer and Isolation Forest state live in process memory and reset when the backend restarts. Stored anomaly and instance-status records are in PostgreSQL.

## Configuration and data

- **Exporter targets and labels:** `prometheus/prometheus.yml`. The configured instance names are `local-fedora`, `remote-server-01`, and `remote-server-02`.
- **Log collection:** `promtail-config.yaml`. Promtail reads matching `*.log` files under the mounted `logs/` directory and sends them to Loki with the `job="server_logs"` label. Compose also mounts host `/var/log` read-only, though the current Promtail scrape path targets `/mnt/fleet_logs/**/*.log`.
- **Monitoring stack and ports:** `docker-compose.yml`.
- **Prometheus/Loki addresses, queries, API routes, and polling interval:** `backend/app/main.py`.
- **Database URL and table models:** `backend/app/database.py`.
- **Detection thresholds and classifier loading:** `backend/app/ml_service.py`.
- **Loki query:** `backend/app/log_service.py`. The current query reads the latest `server_logs` stream entries; it does not apply an instance-specific label filter.
- **Frontend backend port/host:** `frontend/app/lib/backend.ts`; the port and fallback host can be overridden with `NEXT_PUBLIC_BACKEND_PORT` and `NEXT_PUBLIC_BACKEND_HOST`.
- **Sample log inputs:** `logs/server-a/sys.log` and `logs/server-b/sys.log`. Add more `.log` files under `logs/` to feed Promtail.

## Troubleshooting

- **No instances appear:** Check `http://localhost:9090/targets` and confirm all three `fleet-metrics` targets are `UP`. Then check that the backend can reach Prometheus on port `9090`.
- **No recent logs:** Check that Promtail and Loki are running, that files match the configured `*.log` path, and that Loki is reachable on port `3100`. The API log helper returns an error entry if Loki is unavailable.
- **API fails during startup:** Verify PostgreSQL is running, the `monitoring_db` database exists, and the URL in `backend/app/database.py` has valid credentials. Tables are created by the API at startup.
- **Dashboard reports a disconnected socket:** Confirm the API is listening on port `8000` and that the browser can access that host/port. Check the browser console and API terminal output.
- **Model warning appears:** Confirm `root_cause_model.pkl` exists and start Uvicorn from the `backend/` directory. A model serialized under incompatible Python/scikit-learn versions may also fail to load.
- **Port already in use:** The Compose Grafana mapping and frontend both default to host port `3000`. Change the Grafana mapping in `docker-compose.yml` (for example to `3001:3000`) or run the frontend on another port.

## Known limitations

- Compose does not start PostgreSQL, the FastAPI backend, or Next.js; those require separate setup and startup steps.
- The database URL is hard-coded, CORS allows all origins, and the current demo Grafana password is `admin`. This setup is not safe to expose publicly without configuration and security changes.
- Several Compose images use the `latest` tag, and Python dependencies are not pinned or declared in a manifest.
- The Node Exporter containers do not mount host `/proc`, `/sys`, or the host root filesystem. Their metrics therefore describe their container environment rather than providing full host-level telemetry; the server A/B log directory mounts are not consumed by Node Exporter.
- Grafana has no datasource/dashboard provisioning, and Loki has no declared persistent data volume.
- The UI contains links to `/history`, but the implemented history page is `/anomalies`; use the Anomalies navigation entry. The dashboard's historical list is still available on `/`.
- The Isolation Forest state and sampled metric history are process-local; the root-cause classifier artifact is loaded from disk. This is a prototype rather than a durable model-training pipeline.

## Frontend checks

From `frontend/`:

```bash
npm run lint
npm run build
```
