# Mental Health Signal

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-API-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.7.2-F7931E?logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)

[Live application](https://mental-health-score-predictor-2-g4ex.onrender.com)

Mental Health Signal is a student wellness prediction application that combines a responsive web interface with a machine-learning API. It estimates a mental health score from academic, digital-habit, lifestyle, demographic, and stress-related inputs.

> **Disclaimer:** This project provides informational estimates only. It is not a medical, psychological, or clinical assessment and must not replace care from a qualified health professional.

## Features

- Responsive, accessible prediction form
- Client-side validation for all required inputs
- FastAPI backend with Pydantic request validation
- Pretrained scikit-learn pipeline for score prediction
- Country grouping for less-common country values
- CORS-enabled API for frontend integration
- Loading, validation, success, and error states
- Interactive 0–10 gauge and score-band explanation
- Interactive API documentation at `/docs`

## How It Works

1. The user enters demographic, academic, social-media, and lifestyle information in the web interface.
2. The browser validates the values and sends a JSON `POST` request to `/predict`.
3. FastAPI validates the request and groups countries outside the model's primary country list as `Other`.
4. The serialized scikit-learn pipeline transforms the inputs and predicts a numeric mental health score.
5. The frontend displays the score on a 0–10 gauge and provides a contextual result band.

## Tech Stack

| Area | Technology |
| --- | --- |
| Frontend | HTML5, CSS3, vanilla JavaScript |
| API | FastAPI, Uvicorn |
| Data validation | Pydantic |
| Machine learning | scikit-learn, pandas, joblib |
| Model artifact | `Mental_Health_Model.pkl` |
| Dataset | `SMental_Health.csv` |
| Model experiment | `ML_Project.ipynb` |

## Project Structure

```text
Mental Scores Predictor/
├── index.html                  # Main web interface
├── style.css                   # Responsive visual design
├── script.js                   # Form, validation, API, and gauge logic
├── main.py                     # FastAPI application and prediction endpoint
├── requirements.txt            # Python dependencies
├── Mental_Health_Model.pkl     # Serialized trained prediction pipeline
├── SMental_Health.csv          # Training/dataset file (5,000 rows)
├── ML_Project.ipynb            # Data preparation, training, and evaluation
└── README.md
```

## Dataset and Model

The dataset contains 5,000 records and 13 columns, including:

- Age and gender
- Country and academic level
- Primary social-media platform and purpose of use
- Daily usage, phone unlocks, study, activity, and sleep hours
- Perceived stress level
- Mental health score

The notebook compares Linear Regression with default and tuned Random Forest pipelines. The reported test-set results include:

| Model | R² | MAE | RMSE |
| --- | ---: | ---: | ---: |
| Linear Regression | 0.739794 | 0.536178 | 0.676032 |
| Random Forest (default) | 0.877589 | 0.347221 | 0.463681 |
| Random Forest (tuned) | 0.865014 | 0.368902 | 0.486915 |

The exported `Mental_Health_Model.pkl` is a scikit-learn pipeline containing preprocessing and a random forest regressor. It was serialized with scikit-learn 1.7.2, so using the pinned dependency version is recommended.

## Local Setup

### 1. Clone the repository

```bash
git clone https://github.com/arzaulsbg/Mental-Health-Score-Predictor.git
cd Mental-Health-Score-Predictor
```

### 2. Create and activate a virtual environment

**Windows (PowerShell):**

```powershell
py -3 -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS/Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 4. Start the API

From the project directory:

```bash
uvicorn main:app --host 127.0.0.1 --port 2200 --reload
```

- API: `http://127.0.0.1:8000`
- Swagger UI: `http://127.0.0.1:8000/docs`
- ReDoc: `http://127.0.0.1:8000/redoc`

### 5. Serve the frontend

Run a static server from the project directory:

```bash
python -m http.server 5500
```

Open `http://127.0.0.1:5500`.

> `script.js` currently points to a deployed API by default. To use the local API, change `API_BASE` in `script.js`:
>
> ```javascript
> const API_BASE = "http://127.0.0.1:8000";
> ```

## API Reference

### Health check

```http
GET /
```

Example response:

```json
{
  "message": "Welcome to the Mental Health Prediction API"
}
```

### Predict mental health score

```http
POST /predict
Content-Type: application/json
```

Example request:

```json
{
  "age": 21,
  "gender": "Male",
  "country": "India",
  "academic_level": "Undergraduate",
  "most_used_platform": "Instagram",
  "purpose_of_use": "Entertainment",
  "avg_daily_usage_hours": 4.6,
  "daily_unlocks": 166,
  "study_hours": 4.0,
  "physical_activity_hours": 1.8,
  "sleep_hours_per_night": 6.7,
  "stress_level": "Medium"
}
```

Example response:

```json
{
  "predicted_mental_health_score": 7.0
}
```

### Validation rules

| Field | Constraint |
| --- | --- |
| `age` | Integer from 10 to 100 |
| `gender` | `Male` or `Female` |
| `academic_level` | `High School`, `Undergraduate`, or `Graduate` |
| `most_used_platform` | Supported social-media platform |
| `purpose_of_use` | `Networking`, `Education`, `Entertainment`, or `News` |
| `avg_daily_usage_hours` | Number from 0 to 24 |
| `daily_unlocks` | Non-negative integer |
| `study_hours` | Number from 0 to 24 |
| `physical_activity_hours` | Number from 0 to 24 |
| `sleep_hours_per_night` | Number from 0 to 24 |
| `stress_level` | `Low`, `Medium`, `High`, or `Very High` |
| `country` | Free text; uncommon values are grouped as `Other` |

## Deployment

### Backend

Deploy `main.py`, `Mental_Health_Model.pkl`, and `requirements.txt` to a Python-capable platform such as Render or a virtual server. Configure the process command as:

```bash
uvicorn main:app --host 0.0.0.0 --port $PORT
```

Keep the model file in the process working directory, as `main.py` loads it with a relative path.

### Frontend

Deploy `index.html`, `style.css`, and `script.js` with any static host, such as GitHub Pages or Netlify. Set `API_BASE` in `script.js` to the public HTTPS URL of the backend.

If the frontend and backend use different origins, configure CORS for the deployed frontend rather than leaving `allow_origins=["*"]` in production.

## Troubleshooting

### The frontend cannot connect to the API

- Confirm Uvicorn is running.
- Confirm `API_BASE` matches the backend URL and protocol.
- Use HTTPS for the frontend when the backend is HTTPS.
- If serving the frontend as a file or from a different origin, check browser CORS errors.

### Model loading fails

- Run the API from the project directory or adjust the model path to an absolute path.
- Install the dependencies pinned in `requirements.txt`.
- Avoid creating the model with a different scikit-learn version; retrain and re-export it if compatibility warnings persist.

### The API returns 422 Validation Error

Use the exact allowed enum values and ensure numeric fields fall within their documented ranges.

## Privacy and Responsible Use

Do not submit sensitive or personally identifying information to a public deployment. The current frontend sends form values to the configured API and does not implement authentication, rate limiting, consent tracking, or secure storage.

For a public or production release, consider adding authentication, request limits, structured logging, privacy controls, HTTPS, input retention policies, and appropriate clinical review.

## Author

**Mohd Arzaul Haque** — AI/ML Engineer
