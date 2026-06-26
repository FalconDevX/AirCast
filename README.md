<p align="center">
  <img src="backend/AirCast.png" alt="AirCast project logo" width="280" />
</p>

<h1 align="center">AirCast - Krakow Air Quality Forecasting</h1>

<p align="center">
  <a href="https://aqi-ml-prediction-krakow-frontend.vercel.app/">
    <img src="https://img.shields.io/badge/Demo-Live-22c55e?style=for-the-badge&logo=vercel&logoColor=white" alt="Live demo">
  </a>
  <img src="https://img.shields.io/badge/Status-Prototype-F59E0B?style=for-the-badge" alt="Status">
  <img src="https://img.shields.io/badge/Monorepo-3_modules-181717?style=for-the-badge&logo=github&logoColor=white" alt="Monorepo">
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=next.js&logoColor=white" alt="Next.js">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/scikit--learn-1.8-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Leaflet-199900?style=flat-square&logo=leaflet&logoColor=white" alt="Leaflet">
</p>

**AirCast** is an end-to-end system for forecasting air quality (AQI and selected pollutants) in Krakow. It combines historical measurements from GIOŚ/Kaggle, near real-time data from the Airly API, and machine learning models, and presents the results in an interactive web application with a map of monitoring stations.

**Live demo:** [aqi-ml-prediction-krakow-frontend.vercel.app](https://aqi-ml-prediction-krakow-frontend.vercel.app/)

---

## Screenshots

### Station map — overview

Interactive Leaflet map of Krakow with real-time monitoring stations. The sidebar provides station search and map display options, including pollutant selection and geospatial color interpolation.

<p align="center">
  <img src="sreenshots/0.png" alt="AirCast station map overview" width="800" />
</p>

### Station map — districts

Map view with Krakow district boundaries and labels. Green markers indicate active sensor locations across all city districts.

<p align="center">
  <img src="sreenshots/1.png" alt="AirCast map with district labels" width="800" />
</p>

### Measurement chart with AI forecast

Time-series chart for a selected pollutant (PM2.5). Historical measurements are shown as a solid line; the dashed segment at the end is the ML model forecast. Supports interpolation, metric switching, and a configurable forecast horizon (e.g. 15 h).

<p align="center">
  <img src="sreenshots/2.png" alt="AirCast PM2.5 chart with AI forecast" width="800" />
</p>

### Geospatial interpolation

Map with IDW-based color approximation enabled. Station markers are colored by pollutant level; highlighted areas indicate elevated concentrations with a spatial heat overlay.

<p align="center">
  <img src="sreenshots/3.png" alt="AirCast map with geospatial interpolation" width="800" />
</p>

---

## Monorepo structure

| Folder | Description |
|--------|-------------|
| [`backend/`](backend/) | FastAPI, PostgreSQL, Airly/Kaggle integration, REST API |
| [`frontend/`](frontend/) | Next.js app — station map, charts, forecasts |
| [`ml/`](ml/) | Model training, data preparation, verification |

```
AirCast/
├── backend/     # API, database, data ingestion jobs
├── frontend/    # Web application (Next.js)
├── ml/          # ML scripts, training data, .joblib models
└── README.md
```

---

## Quick start

### Backend

```bash
cd backend
pip install -r requirements.txt
# Configure app/.env (AIRLY_API_KEY, DB_*, TOKEN)
uvicorn app.main:app --reload
```

Or with Docker:

```bash
cd backend
docker compose up --build
```

See [`backend/README.md`](backend/README.md) for details.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### ML

```bash
cd ml
pip install -r requirements.txt
python train.py          # train models
python verify_models.py  # evaluate models
```

---

## Architecture

```mermaid
flowchart LR
    subgraph sources [Data sources]
        Kaggle[KaggleHub 2017-2023]
        Airly[Airly API]
    end

    subgraph ml [ml/]
        Train[Model training]
        Models[.joblib models]
    end

    subgraph backend [backend/]
        API[FastAPI REST]
        DB[(PostgreSQL)]
    end

    subgraph frontend [frontend/]
        UI[Next.js map & charts]
    end

    Kaggle --> Train
    Train --> Models
    Airly --> API
    Models --> API
    API --> DB
    API --> UI
```

---

## Goals

- Train ML models that predict air quality changes in Krakow based on historical measurements and station context.
- Provide a web interface with a map, station-level views, and forecasts.
- Explore an AIoT monitoring station concept (Raspberry Pi + sensors) sending local measurements to the backend.

---

## License

This project is licensed under the [MIT License](LICENSE).
