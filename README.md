SunShift-5
Intelligent solar-powered irrigation scheduling for sustainable agriculture.

Built on the SunShift project for Yuva Yodha 2026 — Schneider Electric Energy Tech Hackathon, Sustainable Agriculture track.
Overview
SunShift helps farmers sharing an agricultural electricity feeder coordinate their irrigation schedules. It combines weather forecasts, crop water requirements, solar generation estimates and constrained optimization to recommend when each pump should run.

The goal is to meet crop water needs, maximize useful solar energy consumption, reduce feeder overload and allocate scarce irrigation capacity fairly.
Problem statement
- Uncoordinated pump operation can overload a shared electricity feeder.
- Solar generation varies throughout the day and with weather conditions.
- Irrigation without considering crop demand and rainfall can waste water and energy.
- Farmers need understandable schedules and a way to request changes.
How SunShift works
```mermaid
flowchart TD
    A[Farm and feeder configuration] --> D[Scheduling engine]
    B[Weather data] --> C[Crop water requirements]
    B --> E[Solar power forecast]
    F[ML forecast corrections] --> E
    F --> C
    C --> D
    E --> D
    D --> G[Optimized irrigation schedule]
    G --> H[Dashboard and digital twin]
    G --> I[Farmer notifications]
    I --> J[Farmer feedback]
    J --> D
```
The planning engine estimates crop water requirements using FAO-56, forecasts available solar power using pvlib, and assigns pump operating windows using Google OR-Tools CP-SAT. Forecast corrections and scenario studies help evaluate uncertain conditions.
Core features
Feature	Description
Weather integration	Uses forecasts, historical weather and labeled fallback data.
Crop water assessment	Models evapotranspiration, crop growth stage, soil water depletion and rainfall.
Solar forecasting	Estimates photovoltaic output and available power across time slots.
Irrigation optimization	Coordinates pumps within modeled feeder limits, availability windows and irrigation requirements.
Fairness	Considers allocation across farms when resources are scarce.
Machine learning	Corrects solar forecasts and estimates meaningful rainfall probability in the ML-enabled snapshots.
Interactive dashboard	Presents schedules, constraints, a 3D feeder visualization and scenario comparisons.
Dynamic replanning	Evaluates changes in weather, pump availability and farmer requests.
Farmer messaging	The updated(3) snapshot documents simulated SMS, an optional Twilio integration and farmer replies in Telugu, Hindi and English.
Season analysis	Evaluates irrigation and energy strategies using historical weather and simulation.


Technology stack
Layer	Technologies
Frontend	React, TypeScript, Vite, Tailwind CSS
3D visualization	Three.js, React Three Fiber, Drei
Backend	Python, FastAPI, Uvicorn
Optimization	Google OR-Tools CP-SAT
Agronomy and solar modeling	FAO-56, pvlib
Machine learning	Scikit-learn, gradient-boosted quantile regression, logistic regression
Weather	Open-Meteo, ERA5
Persistence	SQLite, PostgreSQL, SQLAlchemy, Alembic
Testing	pytest, Vitest
Deployment	Docker, Docker Compose, Render configuration
Messaging	Simulated gateway; optional Twilio (updated(3))


Repository structure
This repository contains multiple uploaded source snapshots. Their names are preserved below.
SunShift-5/
├── Project-SunShift-main/
│   └── Project-SunShift-main/        # Base project
├── Project-SunShift-updated ML(2)/
│   └── Project-SunShift-main/        # ML-enhanced snapshot
├── Project-SunShift-updated(3)/
│   └── Project-SunShift-main/        # Updated snapshot used in this guide
└── README.md                        # Repository overview
Inside the selected project directory:
Project-SunShift-main/
├── backend/                        # FastAPI, planning engine, persistence and tests
│   ├── app/
│   ├── migrations/
│   └── tests/
├── frontend/                       # React application and browser planning engine
│   └── src/
├── shared/                         # Shared scenario data and test fixtures
├── Dockerfile
├── docker-compose.yml
├── render.yaml
└── README.md                       # Snapshot-specific technical documentation
The commands below target the updated(3) snapshot. Other snapshots have their own documentation and may differ in functionality and API contracts.
Getting started
Prerequisites
- Git
- Python 3.11 or newer
- Node.js 22.12 or newer (the snapshot also documents Node 20.19+)
- npm
- Docker and Docker Compose (optional)
1. Clone the repository
git clone https://github.com/saisudhamshu-999/SunShift-5.git
cd SunShift-5
cd "Project-SunShift-updated(3)/Project-SunShift-main"
2. Start the backend
Open a terminal in the selected project directory.
cd backend
python -m venv .venv
Activate the virtual environment on Windows PowerShell:
.\.venv\Scripts\Activate.ps1
On Linux or macOS:
source .venv/bin/activate
Install dependencies and run the API:
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --reload --port 8000
API documentation: http://localhost:8000/docs
3. Start the frontend
Open a second terminal in the same selected project directory.
cd frontend
npm ci
npm run dev
Open http://localhost:5173.
4. Optional Docker setup
From the selected project directory:
docker compose up --build
Open http://localhost:8000. The snapshot includes PostgreSQL and Docker configuration; verify the build and service health in your environment.
Application pages
Route	Purpose
/	Project introduction and interactive visualization
/app	Irrigation planning dashboard, schedules and scenario analysis
/demo	Guided demonstration
/docs	Interactive API documentation on the backend server


Example demonstration scenario
Parameter	Reference scenario
Farms and pumps	20
Solar plant capacity	120 kWp
Inverter capacity	95 kW
Feeder limit	60 kW
Grid backup limit	15 kW
Planning interval	15 minutes
Operating window	06:00–18:00


These are example scenario values, not universal deployment requirements.
API overview
Method	Endpoint	Purpose
GET	/api/health	Health and engine information
GET	/api/scenario	Scenario configuration
GET	/api/weather	Planning weather inputs
GET	/api/ml	ML model card
POST	/api/plan	Generate a daily plan
POST	/api/jobs	Queue a planning or analysis job
GET	/api/jobs/{id}	Retrieve job status and result
POST	/api/fairness	Compare allocation strategies
POST	/api/sensitivity	Assess limiting constraints
POST	/api/rain-event	Analyze a rainfall scenario
POST	/api/season	Run a multi-day simulation
GET	/api/runs	View stored runs
POST	/api/dispatch	Generate and dispatch farmer schedules (protected operation)


The table describes the updated(3) snapshot. Use its API documentation for the exact payloads and authorization requirements.
Configuration
Use local environment variables or your deployment's secret manager. Never commit credentials.
Variable	Purpose
DATABASE_URL	Selects database storage; local defaults use SQLite.
SUNSHIFT_API_KEY	Authorizes supported privileged API operations.
ALLOWED_ORIGINS	Configures allowed frontend origins.
SMS_PROVIDER	Keep simulated for development and demonstrations.
TWILIO_ACCOUNT_SID	Twilio account identifier, if real messaging is later approved.
TWILIO_AUTH_TOKEN	Twilio authentication secret.
TWILIO_FROM	Configured messaging sender.
PUBLIC_BASE_URL	Public webhook base URL, when applicable.


Testing
From the selected project directory, with the backend virtual environment active:
cd backend
python -m pip install -r requirements-dev.txt
python -m pytest
In a separate terminal, from the selected project directory:
cd frontend
npm ci
npm test
npm run build
Development roadmap
Phase 1 — Software requirements and validation
- [x] Initial SunShift software architecture and prototype from the uploaded snapshots.
- [x] Initial critical analysis of the original Project-SunShift repository.
- [ ] Confirm the intended release audience and supported operating scope.
- [ ] Finalize data models, role permissions and planning policies.
- [ ] Specify authoritative, versioned irrigation schedules.
- [ ] Resolve notification, delivery recovery and farmer reply workflows.
- [ ] Define reallocation rules, daily water-balance continuity and exception handling.
- [ ] Validate security, performance, usability and reproducibility requirements.
- [ ] Approve the software specification before further implementation.
The proposed improvements remain subject to project-owner review. Findings from the original repository must be checked against the chosen SunShift-5 snapshot.
Phase 2 — Hardware integration
Hardware requirements, interfaces and integration will be reviewed separately after Phase 1 is finalized.
Project status and limitations
SunShift-5 contains uploaded prototype snapshots. Its demonstration uses modeled crop demand, modeled solar output, simulated farm parameters and simulated telemetry. Real weather may be used when available. The current software review has not established production readiness, reliable live farmer delivery, real-world irrigation outcomes or physical pump-control integration.

The prototype's simulation results should not be represented as verified field savings. This README documents source structure and intended functionality; it does not certify that installation, deployment or tests pass on a particular host.
Original project
- Project-SunShift
- SunShift-5
References
- FAO Irrigation and Drainage Paper 56
- Open-Meteo
- pvlib Python
- Google OR-Tools
License
Refer to the applicable license and notices in the source snapshots. Confirm the repository's licensing terms before redistribution.
SunShift — Coordinating irrigation with available solar energy, crop water needs and fair resource allocation.
