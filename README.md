# Carbon Footprint Tracker

Modular Python application for estimating personal carbon emissions (`CarbonEmission`) — combining a **Scikit-Learn training pipeline**, **FastAPI backend**, **interactive `InquirerPy` CLI**, and **static web frontend**.

## Overview

Rather than keeping ML code inside a single notebook, this repository separates model training, inference, API serving, CLI interaction, and frontend UI into clean, reusable modules powered by `Carbon Emission.csv`.

## Architecture & Process

```mermaid
flowchart LR
    D[Carbon Emission.csv] --> T[core/train.py<br/>ColumnTransformer + RF]
    T --> M[core/model.pkl]
    D --> O[core/extract_options.py]
    O --> J[core/options.json]
    M --> P[core/predict.py<br/>CarbonPredictor]
    P --> API[backend/main.py<br/>FastAPI]
    J --> API
    API --> UI[frontend/<br/>index.html · app.js · style.css]
    P --> CLI[cli/main.py<br/>InquirerPy]
```

1. **Preprocessing & Training (`core/train.py`)**
   - Splits `CarbonEmission` target vs. categorical/numeric features (80/20 split, `random_state=42`).
   - Builds a `ColumnTransformer`:
     - Numeric: `SimpleImputer(strategy='median')` + `StandardScaler()`
     - Categorical: `SimpleImputer(strategy='constant', fill_value='missing')` + `OneHotEncoder(handle_unknown='ignore')`
   - Fits a `RandomForestRegressor(n_estimators=100, random_state=42)`, prints test **R² score**, and saves the full pipeline with `joblib`.
2. **Option Extraction (`core/extract_options.py`)** — Generates `core/options.json` for valid dropdown choices.
3. **Inference (`core/predict.py`)** — Wraps the persisted pipeline in `CarbonPredictor`.
4. **Serving (`backend/main.py`)** — FastAPI server exposing `/api/options` and `/api/predict`, mounting `frontend/` as static files with CORS enabled.
5. **CLI (`cli/main.py`)** — Terminal-based interactive prediction flow using `InquirerPy`.

## Repository Structure

```text
carbon-footprint-tracker/
├── Carbon Emission.csv     # Source dataset
├── core/
│   ├── train.py            # End-to-end sklearn Pipeline training script
│   ├── predict.py          # CarbonPredictor inference wrapper
│   ├── extract_options.py  # Generates dropdown metadata
│   └── options.json        # Extracted categorical options
├── backend/
│   └── main.py             # FastAPI app + static frontend mount
├── cli/
│   └── main.py             # InquirerPy CLI entry point
├── frontend/
│   ├── index.html
│   ├── app.js
│   └── style.css
├── requirements.txt
└── README.md
```

## Tech Stack

`Python` · `Scikit-Learn` · `Pandas` · `Joblib` · `FastAPI` · `Uvicorn` · `Pydantic` · `InquirerPy` · `HTML / CSS / JS`

## How to Run

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
2. **Train the model** *(update the absolute dataset/model paths at the bottom of `core/train.py` to match your machine before running)*:
   ```bash
   python core/train.py
   ```
3. **Run the FastAPI server + Web UI:**
   ```bash
   uvicorn backend.main:app --reload
   ```
4. **Or run the interactive CLI:**
   ```bash
   python cli/main.py
   ```

## API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/options` | Returns valid categorical options from `core/options.json` |
| `POST` | `/api/predict` | Accepts `{"features": {...}}` and returns `{"carbon_emission_kg": <float>}` |
| `GET` | `/` | Serves the static frontend dashboard |

---
<sub>Built by [Sunny Kumar](https://github.com/Sunny-Kumar-1) · Portfolio: [sunny-kumar-1.github.io](https://sunny-kumar-1.github.io)</sub>
