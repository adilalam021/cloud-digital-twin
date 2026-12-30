# CloudTwin · Cloud infrastructure simulation and forecasting

[![Live Demo – Open CloudTwin](https://img.shields.io/badge/Live_Demo-Open_CloudTwin-2855D9?style=for-the-badge)](https://cloud-digital-twin-frontend.onrender.com/)

[Live dashboard](https://cloud-digital-twin-frontend.onrender.com/) · [Backend](https://cloud-digital-twin-jpqh.onrender.com/) · [API documentation](https://cloud-digital-twin-jpqh.onrender.com/docs) · [Health check](https://cloud-digital-twin-jpqh.onrender.com/health)

CloudTwin lets you change the workload on a virtual server fleet, simulate a failure, and see how the remaining servers respond. The public demo runs on Render. Both the hosted and local versions use synthetic data. You can explore capacity decisions without a cloud account or access to production systems.

[Explore the screenshots](#screenshots) · [Review the results](#simulation-results) · [Run locally](#run-locally)

## Screenshots

**Infrastructure dashboard** — Four servers are running. The fleet averages 70.85% CPU usage, but two servers are flagged as high risk.

![CloudTwin dashboard with server counts and average CPU and RAM over 13 snapshots](screenshots/dashboard.webp)

| Infrastructure | Simulation Lab |
| --- | --- |
| [![Utilization for four virtual servers](screenshots/infrastructure.webp)](screenshots/infrastructure.webp) | [![Completed 40% workload increase with before and after metrics](screenshots/simulation-lab.webp)](screenshots/simulation-lab.webp) |
| Inspect individual servers. Cloud-Server-04 reached 100% CPU even though the fleet average was lower. | Compare resource usage before and after a workload change and review the scaling recommendation. |

| Prediction | Analytics |
| --- | --- |
| [![Random Forest forecasts and CPU and RAM holdout errors](screenshots/prediction.webp)](screenshots/prediction.webp) | [![Fleet trends and simulation history for three workload increases](screenshots/analytics.webp)](screenshots/analytics.webp) |
| Check the next forecast, training and test counts, and error metrics. | Trace utilization across snapshots and compare the effects of successive workload changes. |

## Features and architecture

| Component | Technology | Role |
| --- | --- | --- |
| [Web interface](frontend/src) | React, Vite, Recharts | Displays the fleet, scenario controls, forecasts, and historical trends. |
| [API](backend/app/main.py) | Python, FastAPI, Uvicorn | Handles requests to inspect, add, and restore virtual servers and run scenarios. |
| [Simulation](backend/app/services/simulation.py) | Python | Adjusts workload or simulates a server failure and redistributes load across running servers. |
| [Storage](backend/app/database.py) | SQLite | Persists server state, scenario history, and snapshots across restarts. |
| [Forecasting](backend/app/services/prediction.py) | scikit-learn, NumPy | Uses separate Random Forest regressors for CPU and RAM, with a last-value fallback for short histories or unavailable scikit-learn. |

Each point on the dashboard represents one snapshot. CloudTwin averages CPU and RAM across running servers at that point, so adding a server does not create an extra time step in the chart.

## Simulation results

In the example above, a **40% workload increase** produced the following changes across four simulated servers.

| Fleet average | Before | After | Change in percentage points |
| --- | ---: | ---: | ---: |
| CPU | 51.75% | 70.85% | +19.10 |
| RAM | 58.50% | 70.20% | +11.70 |

The dashboard and infrastructure views show why both levels matter. A fleet average near 71% can hide a server that has already reached its CPU limit.

### Forecast evaluation

CloudTwin uses the current snapshot and the change since the previous snapshot to predict the next one. It keeps examples in time order and reserves the latest examples for testing. The Prediction screen compares forecasts with held-out values.

The screenshot shows **9 training examples and 3 test examples** under the chronological 80/20 split. Errors below are in percentage points of utilization.

| Resource | Mean absolute error (MAE) | Root mean squared error (RMSE) |
| --- | ---: | ---: |
| CPU | 9.479 | 12.899 |
| RAM | 5.824 | 7.913 |

MAE gives the average size of a miss. RMSE gives more weight to large misses. These preliminary results describe one small simulated run. Three test examples cannot establish performance on real workloads.

## Run locally

Use Python 3.10–3.12 (3.12 recommended), Node.js 20 or newer, and npm. The commands below use a macOS or Linux shell.

```bash
git clone https://github.com/adilalam021/cloud-digital-twin.git
cd cloud-digital-twin
```

Open two terminals in the repository root. If you downloaded a ZIP, extract it first and open both terminals in the extracted folder.

### Terminal 1 — Backend

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
uvicorn app.main:app --reload
```

These local addresses work only while the backend is running on your machine.

Backend: http://127.0.0.1:8000  
API docs: http://127.0.0.1:8000/docs  
Health check: http://127.0.0.1:8000/health

If your Mac has multiple Python versions, use `python3.12` instead of `python3` in the virtual-environment command.

### Terminal 2 — Frontend

```bash
cd frontend
npm install
npm run dev
```

Open the Vite URL printed in Terminal (normally http://127.0.0.1:5173).

Keep both Terminal windows open while using the app. Stop each server with Control+C.

## Existing project data

If you are updating the earlier project version, copy your existing `backend/digital_twin.db` into this new package's `backend/` folder before starting the backend. The startup migration adds the new evaluation columns and creates fleet-level snapshots without deleting the existing servers, metrics, or simulation history.

Do not delete `digital_twin.db` unless you intentionally want to reset your project data.

## Demo sequence

1. Dashboard: explain the virtual fleet and average utilization.
2. Infrastructure: add a server, fail a server in Simulation Lab, then restore it here.
3. Simulation Lab: apply a workload increase and demonstrate before/after metrics.
4. Simulation Lab: fail one currently running server and show the recommendation.
5. Prediction: show the next-step CPU/RAM forecast, chronological split, MAE, RMSE and held-out actual-vs-predicted charts.
6. Analytics: show fleet-level CPU/RAM history and saved simulation records.
7. Restart only the backend and confirm the database records remain.

## Limitations and future work

CloudTwin models virtual servers in software. It neither provisions AWS instances nor reads live cloud telemetry. The scaling recommendations are advisory.

A stronger evaluation would compare the Random Forest with the last-value baseline across longer workload histories, multiple time windows, and different failure scenarios. A separate validation step would test the forecasts against authorized real-world telemetry.
