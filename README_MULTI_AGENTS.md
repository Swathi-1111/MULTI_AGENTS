# NEXORA — Multi-Agent Smart City Management System

An event-driven, multi-agent smart-city prototype that coordinates specialist agents to assess incidents, recommend department-level actions, allocate response resources, and expose live city-state updates through a web-based 3D command center.

**Project period:** September 2026 – Present  
**Project type:** Team project  
**My contribution:** Development of specialized AI agents and their incident-perception, analysis/planning, and inter-agent communication workflows.  
**Repository:** https://github.com/Swathi-1111/MULTI_AGENTS

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Multi-Agent Architecture](#multi-agent-architecture)
- [Machine Learning Models](#machine-learning-models)
- [Resource Optimization](#resource-optimization)
- [Simulation and Visualization](#simulation-and-visualization)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [API Overview](#api-overview)
- [Model Evaluation](#model-evaluation)
- [My Contribution](#my-contribution)
- [Current Scope and Limitations](#current-scope-and-limitations)

---

## Overview

NEXORA is a smart-city command-center prototype built around a set of cooperating specialist agents. When an incident is received, the agents can assess the event from their respective departmental perspectives, exchange structured messages, and contribute recommendations to a coordinated response plan.

The backend provides incident APIs, agent coordination, machine-learning predictions, resource-allocation optimization, simulation services, and persistent incident history. A browser-based frontend presents the city environment, agent activity, incidents, and response information in a 3D command-center interface.

The system is intended as a development and simulation prototype. Its generated datasets and simulated city environment should not be interpreted as validated real-world emergency infrastructure.

## Key Features

- **Eight-agent architecture:** A coordinator and seven specialist agents cover city operations.
- **Event-driven communication:** Agents subscribe to department and city-wide channels and exchange structured messages.
- **Incident handling:** Create and broadcast incidents, collect specialist assessments, and formulate coordinated action plans.
- **ML-assisted prediction:** Classify incident severity and estimate traffic congestion five minutes ahead.
- **Resource allocation:** Use Google OR-Tools to solve resource-allocation requests against available fleet resources.
- **Human approval flow:** Critical response plans can be marked as requiring human approval.
- **Traffic and incident simulation:** Simulate city vehicles, incident events, emergency dispatch, and traffic responses.
- **GIS-style city data:** Serve road and building data, including GeoJSON output.
- **Live updates:** WebSocket events provide updates to connected frontend clients.
- **Persistent records:** Store incident history, action plans, timelines, and model evaluation records in SQLite.

## Multi-Agent Architecture

The backend initializes eight agents:

| Agent | Responsibility |
|---|---|
| Coordinator Agent | Collects specialist assessments, coordinates response planning, invokes resource allocation, and records plans. |
| Traffic Agent | Assesses traffic and mobility impacts and proposes traffic-related actions. |
| Emergency Agent | Assesses healthcare and emergency response needs, including ambulance and hospital-related recommendations. |
| Safety Agent | Handles public safety and law-enforcement response recommendations. |
| Disaster Agent | Assesses disaster and fire-management requirements. |
| Utility Agent | Assesses utility and infrastructure impacts. |
| Environment Agent | Assesses environmental and waste-related impacts. |
| Transit Agent | Assesses public-transit and fleet-related impacts. |

### Agent communication flow

1. An incident is submitted through the backend API or simulation interface.
2. The backend publishes a structured incident alert to the message bus.
3. Specialist agents receive the alert and run their incident-perception and analysis/planning workflows.
4. Agents send structured assessments and messages through the bus.
5. The Coordinator Agent collects available recommendations and prepares a city action plan.
6. The coordinator invokes the OR-Tools allocation engine for supported resource requests.
7. The plan records whether human approval is required for critical incidents.
8. The backend exposes plan, history, telemetry, and WebSocket updates to the frontend.

Each agent inherits shared functionality from `BaseAgent`, including initialization, subscriptions, message handling, memory logging, telemetry, and abstract methods for incident perception, analysis/planning, and message processing.

## Machine Learning Models

The ML service in `backend/app/ml_service/predictor.py` trains two models when the backend ML service is initialized.

### 1. Incident severity classification

- **Algorithm:** `RandomForestClassifier`
- **Number of estimators:** 100
- **Maximum depth:** 9
- **Output classes:** LOW, MEDIUM, HIGH, CRITICAL
- **Input features:** Casualties, fire level, smoke density, structural damage, traffic density, average speed, rainfall, and peak-hour indicator.
- **Evaluation split:** 80% training / 20% test, with stratification and a fixed random state.

### 2. Traffic congestion prediction

- **Algorithm:** `GradientBoostingRegressor`
- **Number of estimators:** 100
- **Learning rate:** 0.08
- **Maximum depth:** 5
- **Prediction target:** Estimated traffic density five minutes ahead.
- **Input features:** Current density, current speed, lane capacity, peak-hour indicator, incident-active indicator, and rainfall.
- **Evaluation split:** 80% training / 20% test, with a fixed random state.

### Dataset note

The current ML service generates its training/evaluation data programmatically in `_generate_grounded_dataset()` with a fixed random seed. The code calls this synthetic dataset generation; it is not a collection of independently sourced, real-world city sensor records. Model metrics therefore describe performance on the generated held-out test split, not proven accuracy on live city data.

## Resource Optimization

The coordinator uses the Google OR-Tools-based allocation engine in `backend/app/negotiation/ortools_engine.py`.

The coordinator converts specialist recommendations into resource requests (for example, ambulance, police, and fire-truck requests when corresponding agent assessments are available), obtains available resources from the fleet manager, and passes the requests and resource state to the allocation engine. Allocated resources are then marked as assigned and included in the city action plan.

## Simulation and Visualization

### Backend simulation services

- **Fleet manager:** Tracks available response resources and assignments.
- **Traffic simulation engine:** Maintains simulated vehicles, traffic state, incident events, emergency vehicle dispatch, and signal/green-corridor behavior.
- **Scenario lab:** Provides scenario/strategy comparison logic.
- **Risk engine:** Supports risk-related simulation logic.
- **GIS dataset:** Supplies city roads, buildings, coordinates, and GeoJSON data.

**Implementation note:** The Python file is named `sumo_sim_engine.py` and its classes/log messages use SUMO/TraCI terminology. However, the supplied source implements its own Python vehicle simulation and does not show an imported SUMO/TraCI runtime integration. Do not describe this as a verified external SUMO/TraCI integration unless that integration is added and tested.

### Frontend

The frontend is a browser-based 3D command center built with HTML, CSS, and JavaScript. It includes city visualization, agent status/activity, incident workflows, simulation controls, and live backend communication.

## Technology Stack

| Area | Technologies |
|---|---|
| Backend API | Python, FastAPI, Uvicorn |
| Data validation | Pydantic |
| Machine learning | Scikit-learn, NumPy |
| Optimization | Google OR-Tools |
| Messaging | Internal publish/subscribe message bus; Redis support is included in dependencies |
| Real-time communication | WebSockets |
| Database | SQLite |
| GIS / simulation | Project-specific GIS dataset, fleet manager, traffic simulation and scenario modules |
| Frontend | HTML, CSS, JavaScript, Three.js-based 3D visualization |
| Development / testing | Pytest test modules |

## Project Structure

```text
MULTI_AGENTS/
├── index.html
├── styles.css
├── app.js
├── agents.js
├── city3d.js
├── city_data.js
├── city_data/
│   ├── buildings.json
│   ├── roads.json
│   └── zones.json
├── start_all.bat
└── backend/
    ├── requirements.txt
    ├── run.py
    ├── nexora_city.db
    ├── app/
    │   ├── main.py
    │   ├── agents/
    │   ├── bus/
    │   ├── db/
    │   ├── gis/
    │   ├── ml_service/
    │   ├── models/
    │   ├── negotiation/
    │   └── simulation/
    └── tests/
```

## Getting Started

### Prerequisites

- Python 3.10 or later (use a Python version compatible with the installed dependencies).
- Node.js and npm (needed by the supplied Windows launcher to run `http-server` through `npx`).
- Redis is included as a dependency/optional message-bus backend; check the message-bus configuration for the selected runtime mode.

### 1. Clone the repository

```bash
git clone https://github.com/Swathi-1111/MULTI_AGENTS.git
cd MULTI_AGENTS
```

### 2. Create and activate a virtual environment

**Windows PowerShell:**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install backend dependencies

```bash
cd backend
pip install -r requirements.txt
```

### 4. Start the backend

From the `backend` directory:

```bash
python run.py
```

The backend launcher is configured to serve the FastAPI application on:

```text
http://localhost:8000
```

FastAPI interactive API documentation is normally available at:

```text
http://localhost:8000/docs
```

### 5. Start the frontend

Open a second terminal in the repository root and run:

```bash
npx http-server . -p 8080 -c-1 --cors
```

Then open:

```text
http://localhost:8080/
```

### Windows quick start

The repository includes `start_all.bat`, which starts the backend and frontend development servers and opens the command-center page in the default browser. Run it from Windows after installing the prerequisites and backend dependencies.

## API Overview

The FastAPI backend exposes routes including:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/health` | Backend, agent, bus, and simulation health information. |
| GET | `/api/gis/data` | City road and building data. |
| GET | `/api/gis/geojson` | GIS data as a GeoJSON FeatureCollection. |
| GET | `/api/sumo/vehicles` | Current simulated vehicle snapshot. |
| GET | `/api/agents` | Agent telemetry and status. |
| POST | `/api/incidents` | Submit an incident to the multi-agent workflow. |
| POST | `/api/simulation/trigger-scenario/{scenario_type}` | Trigger a simulation incident scenario. |
| POST | `/api/simulation/autonomous` | Configure autonomous incident generation. |
| GET | `/api/plans` | Retrieve active coordinated action plans. |
| POST | `/api/decisions/{incident_id}/approve` | Approve a response plan. |
| GET | `/api/ml/metrics` | Retrieve the ML evaluation report. |
| GET | `/api/history` | Retrieve persisted incident history. |

Additional endpoints are defined in `backend/app/main.py`. Refer to the FastAPI documentation at `/docs` while the backend is running.

## Model Evaluation

The backend exposes its current model evaluation report through:

```http
GET /api/ml/metrics
```

The report includes the severity classifier's accuracy, macro F1, macro precision, macro recall, and feature importances, along with the congestion regressor's R², RMSE, and feature importances.

Metrics are generated at runtime from the deterministic synthetic-data pipeline. For a resume, paper, or presentation, copy the exact values returned by the running version of `/api/ml/metrics` and state that the evaluation uses a synthetic held-out test dataset. Do not add unverified MAE or scenario-count claims.

## My Contribution

**Individual contribution — AI agent development**

- Developed specialized agent modules within the multi-agent architecture.
- Worked on agent-specific incident perception and analysis/planning workflows.
- Implemented agent message-processing behavior for inter-agent communication.
- Contributed to the coordination workflow in which specialist assessments are collected for city-level action planning.

This contribution summary should be adjusted if the team division of work assigns any of these modules or tasks to another member.

## Current Scope and Limitations

- ML training/evaluation data is generated synthetically in code; real-world generalization has not been established.
- The traffic simulation is implemented in project Python code; the supplied source does not establish an external SUMO/TraCI runtime integration.
- The system is a prototype and should not be used as a live emergency-dispatch system.
- Performance and scenario benchmark claims should only be published when supported by reproducible test logs.
- External integrations, production deployment, security hardening, and operational validation require additional work.

---

## License

No license file was included in the supplied project archive. Add a license only after the project owners decide how the repository may be used, modified, and distributed.

## Acknowledgement

Developed as a collaborative smart-city technology project.  
**GitHub:** https://github.com/Swathi-1111/MULTI_AGENTS
