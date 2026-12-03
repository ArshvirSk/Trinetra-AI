<!-- Banner: add docs/banner.png here -->

<h1 align="center">Trinetra AI</h1>

<p align="center">Smart-traffic dashboard and routing service: a React/Leaflet front end over a FastAPI backend that predicts congestion, compares routes and flags signal and parking state.</p>

<p align="center">
  <img alt="React" src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white" />
  <img alt="Vite" src="https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white" />
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi&logoColor=white" />
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-RandomForest-F7931E?logo=scikitlearn&logoColor=white" />
  <img alt="Leaflet" src="https://img.shields.io/badge/Maps-Leaflet-199900?logo=leaflet&logoColor=white" />
</p>

## What is Trinetra AI?

Trinetra AI is a traffic-operations dashboard for a smart-city brief: it shows congestion state on a map, lets you route between two places and compare the recommendation against live conditions, and includes views for signals, parking and a commuter profile. The backend resolves places and routes through Google Maps and scores congestion with a small scikit-learn model; the front end is a dark dashboard built on Leaflet.

Built for the HackSpark hackathon.

## Screenshots

Not included. The dashboard needs the FastAPI backend plus a Google Maps key for any populated view, and the frontend/backend files are currently deleted in the local working copy used for this audit, so no screen could be captured from the committed code without restoring them. Nothing is simulated in this README to fill the gap.

## Features

### Implemented

| Area | What it does | Where |
| --- | --- | --- |
| Place resolution | Source/destination text → coordinates via Google Places | `backend/main.py` (`get_coordinates`) |
| Route lookup | Driving route between two points via Google Directions | `backend/main.py` (`get_route`) |
| Congestion prediction | `RandomForestRegressor` trained on a small synthetic sample (hour, day, congestion → travel time) | `backend/models/traffic_model.py` |
| Rerouting service | Alternate-route suggestion service | `backend/services/rerouting_service.py` |
| Traffic map | Leaflet map view of traffic state | `frontend/src/pages/TrafficMap.jsx` |
| Routing view | Route request and comparison UI | `frontend/src/pages/Routing.jsx` |
| Signal & lights views | Signal state and lights map screens | `frontend/src/pages/TrafficSignal.jsx`, `TrafficLightsMap.jsx` |
| Parking view | Smart parking screen | `frontend/src/pages/SmartParking.jsx` |
| Commuter profile | User profile and reward-style view | `frontend/src/pages/UserProfile.jsx` |
| API client | Frontend service layer for backend calls | `frontend/src/services/TrafficService.js`, `frontend/src/api.js` |
| Datasets | Traffic-flow tensor committed for experimentation | `datasets/pems08.npz` |

### Status / Roadmap

- **The congestion model is a stub.** It fits three hand-written samples at import time; it is a placeholder for a trained model, not a validated predictor. No accuracy figure is claimed.
- **IoT, blockchain and video analytics are described in the original README but not implemented.** There is no ingestion, ledger or CV code in the repository; they remain roadmap items.
- **Signal, parking and profile screens are dashboards over static/local state**, not live integrations.
- The backend requires `GOOGLE_MAPS_API_KEY`; without it the place and route calls return nothing.

## Architecture

```
HackSpark/                     (GitHub: Trinetra-AI)
├─ backend/
│  ├─ main.py                  # FastAPI: health, places, routes
│  ├─ config.py
│  ├─ models/traffic_model.py  # RandomForestRegressor (synthetic training data)
│  ├─ services/rerouting_service.py
│  └─ requirements.txt         # fastapi, uvicorn, osmnx, networkx, numpy, scikit-learn
├─ frontend/                   # React + Vite + Leaflet dashboard
│  └─ src/
│     ├─ pages/                # Dashboard, Routing, TrafficMap, TrafficSignal,
│     │                        # TrafficLightsMap, SmartParking, UserProfile
│     ├─ services/TrafficService.js
│     └─ api.js
└─ datasets/pems08.npz
```

```mermaid
flowchart LR
    UI[React dashboard] -->|/route, /predict| API[FastAPI]
    API --> GM[Google Places + Directions]
    API --> RF[RandomForest congestion model]
    UI --> L[Leaflet map tiles]
```

## Tech stack

| Layer | Choice |
| --- | --- |
| Frontend | React 18, Vite 6, Leaflet, Tailwind-style utility classes |
| Backend | Python, FastAPI, uvicorn, python-dotenv |
| ML | scikit-learn `RandomForestRegressor` |
| Geo | Google Maps Places & Directions APIs, `osmnx`, `networkx` |

## Setup

### Prerequisites

- Node.js 18+ and npm
- Python 3.10+
- A Google Maps API key with Places and Directions enabled

### Backend

```bash
git clone https://github.com/ArshvirSk/Trinetra-AI.git
cd Trinetra-AI/backend
python -m venv .venv
.venv\Scripts\activate            # Windows; source .venv/bin/activate elsewhere
pip install -r requirements.txt
uvicorn main:app --reload         # http://127.0.0.1:8000
```

### Frontend

```bash
cd ../frontend
npm install
npm run dev
```

### Environment variables

| Variable | Purpose |
| --- | --- |
| `GOOGLE_MAPS_API_KEY` | Places and Directions calls in `backend/main.py` |

The frontend expects the backend on the local dev origin; adjust the base URL in `frontend/src/api.js` if you change the port.

## Status

The routing path (place lookup → directions → congestion estimate) is wired end to end against Google Maps, and the dashboard screens exist. The predictive model, live signal data and the wider IoT/blockchain story are prototypes or plans.

## License

No license file is present in this repository.

---

Built by [Arshvir Singh Kalsi](https://github.com/ArshvirSk)
