# MedZentic AI

MedZentic AI is a local AI-assisted health risk screening application built with FastAPI, Streamlit, and scikit-learn. It analyzes uploaded PDF medical reports, extracts a limited set of clinical parameters, estimates risk for diabetes, heart disease, and Parkinson's disease, stores prediction history in SQLite, and lets users ask follow-up questions through a local LLM endpoint.

The project is structured as a two-part application:

- A FastAPI backend for inference, report analysis, chat orchestration, and analytics.
- A Streamlit frontend for the landing page, dashboard, PDF upload flow, charts, export, and chat experience.

This project is suitable for demos, prototypes, educational work, and local experimentation. It should not be used as a diagnostic or treatment system.

## Features

- Multi-condition risk screening for:
  - Diabetes
  - Heart disease
  - Parkinson's disease
- PDF report upload and text extraction
- Regex-based extraction of selected lab and acoustic parameters
- Local ML inference using pre-trained `.pkl` model files
- Human-readable rule-based explanation of risk results
- SQLite persistence for prediction logs
- Analytics endpoint for historical counts and high-risk ratio
- Streamlit dashboard with:
  - Risk gauges
  - Composite risk score
  - Disease comparison chart
  - Lab parameter overview
  - Clinical interpretation cards
  - PDF export
- Local AI chatbot powered through Ollama
- Sample reports already present in the `uploads/` folder for testing

## Tech Stack

- Python
- FastAPI
- Uvicorn
- Streamlit
- scikit-learn
- pandas
- numpy
- SHAP
- SQLite
- pdfplumber
- Plotly
- ReportLab
- Ollama with `phi3:mini`

## Project Structure

```text
medZentic-AI/
|-- app/
|   |-- analysis_engine.py
|   |-- config.py
|   |-- database.py
|   |-- extraction.py
|   |-- llm_engine.py
|   |-- main.py
|   |-- models_loader.py
|   |-- prediction_engine.py
|-- data/
|   |-- diabetes.csv
|   |-- heart.csv
|   |-- parkinson.csv
|-- frontend/
|   |-- app.py
|   |-- pages/
|       |-- 1_Dashboard.py
|       |-- 2_Chatbot.py
|-- models/
|   |-- diabetes_model.pkl
|   |-- heart_model.pkl
|   |-- parkinson_model.pkl
|-- uploads/
|   |-- sample PDF reports
|-- train_diabetes.py
|-- train_heart.py
|-- train_parkinson.py
|-- requirements.txt
|-- medzentic.db
```

## How It Works

### 1. Report upload

The Streamlit dashboard uploads a PDF to the backend endpoint `POST /analyze-report`.

### 2. Text extraction

The backend uses `pdfplumber` to extract plain text from the PDF.

### 3. Parameter extraction

The backend applies regex rules to extract a limited set of fields.

Examples of currently supported values:

- Diabetes-related: `Glucose`, `BMI`, `BloodPressure`, `Insulin`, `Pregnancies`, `DiabetesPedigreeFunction`, `Age`
- Heart-related: `Cholesterol`, `trestbps`, `thalach`, `Age`
- Parkinson-related: `MDVP:Fo(Hz)`, `MDVP:Fhi(Hz)`, `MDVP:Flo(Hz)`, `MDVP:Jitter(%)`, `MDVP:Shimmer`, `HNR`

### 4. Model inference

Depending on which required parameters are present, the backend runs one or more of the three ML models.

### 5. Result interpretation

The backend converts raw predictions into:

- A risk label: `High Risk` or `Low Risk`
- A risk probability
- A list of interpreted health parameters
- A short doctor-style explanation

### 6. Persistence and analytics

Manual predictions are saved into `medzentic.db`. Analytics are exposed by the backend for counts and high-risk percentages.

### 7. Chat follow-up

The frontend chatbot sends the structured analysis to the backend, which forwards a prompt to a local Ollama model. If the question looks analysis-related, the model is instructed to answer only from the structured result payload.

## Prerequisites

Before running the project, make sure you have:

- Python 3.10 or newer
- `pip`
- Ollama installed locally
- The Ollama model `phi3:mini` pulled locally if you want chat enabled

Optional but recommended:

- A virtual environment
- Git

## Installation

### 1. Clone or open the project

If you already have the folder locally, open it directly in VS Code or a terminal.

### 2. Create and activate a virtual environment

Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

Start with the existing requirements file:

```powershell
pip install -r requirements.txt
```

The current codebase imports additional packages that are not listed in `requirements.txt`. Install them as well:

```powershell
pip install shap pdfplumber plotly reportlab python-multipart
```

Notes:

- `python-multipart` is required by FastAPI for file upload handling.
- `shap` is imported when models are loaded.
- `pdfplumber`, `plotly`, and `reportlab` are used by the frontend and extraction flow.
- The `openai` package is listed in `requirements.txt`, but the current code uses Ollama through `requests`, not the OpenAI SDK.

### 4. Verify model files exist

The repository already contains:

- `models/diabetes_model.pkl`
- `models/heart_model.pkl`
- `models/parkinson_model.pkl`

If these files are missing in another environment, run the training scripts described later in this README.

### 5. Start Ollama for chat support

Install Ollama if needed, then pull the model:

```powershell
ollama pull phi3:mini
```

Run Ollama so the backend can reach:

```text
http://localhost:11434/api/generate
```

If Ollama is not running, the app still works for prediction, but chatbot replies will return `LLM service unavailable.`

## Running the Application

Run the backend and frontend in separate terminals.

### Terminal 1: Start the FastAPI backend

From the project root:

```powershell
uvicorn app.main:app --reload
```

Backend default URL:

```text
http://127.0.0.1:8000
```

Interactive API docs:

```text
http://127.0.0.1:8000/docs
```

### Terminal 2: Start the Streamlit frontend

From the project root:

```powershell
streamlit run frontend/app.py
```

Streamlit will open a browser tab automatically, typically at:

```text
http://localhost:8501
```

## User Flow

### Landing page

Launches from `frontend/app.py` and provides a branded intro screen with a button into the dashboard.

### Dashboard

Implemented in `frontend/pages/1_Dashboard.py`.

Main actions:

- Upload a PDF report
- Trigger backend analysis
- View condition-specific risk gauges
- View a composite health score
- Compare risk across diseases
- Review lab distributions and clinical flags
- Export a PDF report
- Open the AI assistant page

### Chatbot

Implemented in `frontend/pages/2_Chatbot.py`.

Behavior:

- Uses the analysis result already stored in Streamlit session state
- Sends conversation history and structured analysis to `POST /chat`
- Supports general conversational questions and analysis-specific questions

## Backend API

### `GET /health`

Returns service status.

Example response:

```json
{
  "status": "running"
}
```

### `POST /predict`

Runs a manual prediction for a selected disease using a JSON payload.

Request body:

```json
{
  "disease": "diabetes",
  "features": {
    "Pregnancies": 2,
    "Glucose": 160,
    "BloodPressure": 85,
    "SkinThickness": 20,
    "Insulin": 85,
    "BMI": 31.2,
    "DiabetesPedigreeFunction": 0.42,
    "Age": 45
  }
}
```

Response shape:

```json
{
  "summary": {
    "condition": "diabetes",
    "risk_level": "High Risk",
    "risk_probability": 0.81
  },
  "health_parameters": [
    {
      "parameter": "Glucose",
      "value": 160,
      "status": "Above Normal"
    }
  ],
  "doctor_explanation": "Your Glucose values are higher than normal, which increases the likelihood of diabetes.",
  "prediction_id": 1
}
```

### `POST /analyze-report`

Accepts a PDF upload, extracts values, runs disease-specific models when enough data is present, and returns a multi-condition analysis.

The response includes:

- `extracted_values`
- `results.diabetes`
- `results.heart`
- `results.parkinson`

If insufficient data is found for a condition, the response includes a `status` message for that section instead of a prediction.

### `POST /chat`

Accepts:

- `question`
- `analysis`
- `history`

Returns:

```json
{
  "answer": "..."
}
```

### `GET /analytics`

Returns summary statistics from the SQLite database.

Example response:

```json
{
  "total_predictions": 12,
  "high_risk_cases": 4,
  "high_risk_percentage": 33.33,
  "disease_distribution": {
    "diabetes": 5,
    "heart": 4,
    "parkinson": 3
  }
}
```

## Model Training

The repository already contains pre-trained model files. Retraining is only needed if you want to regenerate or improve them.

### Train diabetes model

```powershell
python train_diabetes.py
```

Current approach:

- Dataset: `data/diabetes.csv`
- Model: `RandomForestClassifier`
- Preprocessing: replaces invalid zeros in selected columns with the median
- Output: `models/diabetes_model.pkl`

### Train heart model

```powershell
python train_heart.py
```

Current approach:

- Dataset: `data/heart.csv`
- Model: `GradientBoostingClassifier` inside a `Pipeline`
- Preprocessing: `StandardScaler`
- Validation: cross-validation plus train/test evaluation
- Output: `models/heart_model.pkl`

### Train Parkinson model

```powershell
python train_parkinson.py
```

Current approach:

- Dataset: `data/parkinson.csv`
- Model: `RandomForestClassifier` inside a `Pipeline`
- Preprocessing: `StandardScaler`
- Output: `models/parkinson_model.pkl`

Important implementation note:

The prediction path in `app/config.py` expects Parkinson input features named:

- `MDVP:Fo(Hz)`
- `MDVP:Fhi(Hz)`
- `MDVP:Flo(Hz)`
- `MDVP:Jitter(%)`
- `MDVP:Shimmer`
- `HNR`

But `train_parkinson.py` currently trains the model on different feature names:

- `PPE`
- `DFA`
- `RPDE`
- `locPctJitter`
- `locShimmer`
- `meanNoiseToHarmHarmonicity`

That means the current Parkinson inference pipeline is likely inconsistent with the trained model input schema. The app may still load the model, but predictions for Parkinson's disease are not guaranteed to be valid unless training and inference are aligned.

## Database

The application uses SQLite and creates `medzentic.db` in the project root.

Current table:

### `predictions`

Columns:

- `id`
- `disease`
- `risk_label`
- `probability`
- `confidence`
- `analysis_json`
- `timestamp`

The database is initialized automatically when the backend starts.

## Sample Files

The `uploads/` directory already contains sample PDFs you can use for testing, including files such as:

- `diabetes_sample_report.pdf`
- `heart_sample_report.pdf`
- `Mock_Report_Exact_Backend_Match.pdf`
- `full_body_medical_report_sample.pdf`

These are useful for validating the upload and extraction flow quickly.

## Configuration Notes

Current hardcoded runtime assumptions:

- Backend URL in frontend pages: `http://127.0.0.1:8000`
- Ollama URL in backend: `http://localhost:11434/api/generate`
- Ollama model name: `phi3:mini`

These values are currently embedded directly in the source code rather than loaded from environment variables.

## Known Limitations

This codebase works as a local prototype, but there are important constraints:

- Report extraction is regex-based and only supports a narrow set of label formats.
- The backend currently only saves manual predictions from `POST /predict`, not report-analysis results from `POST /analyze-report`.
- `requirements.txt` is incomplete for the current codebase.
- Parkinson training features and inference features appear mismatched.
- SHAP explanations are computed only for diabetes and heart models, and the resulting SHAP data is not exposed in the final API response.
- Some clinical thresholds in the dashboard are simplified and not medically comprehensive.
- The app is not intended for diagnosis, emergency care, or clinical deployment.

## Troubleshooting

### FastAPI fails on file upload

Install `python-multipart`:

```powershell
pip install python-multipart
```

### `ModuleNotFoundError` for `shap`, `pdfplumber`, `plotly`, or `reportlab`

Install the missing libraries:

```powershell
pip install shap pdfplumber plotly reportlab
```

### Chatbot says `LLM service unavailable.`

Check that:

- Ollama is installed
- Ollama is running locally
- `phi3:mini` has been pulled
- The backend can reach `http://localhost:11434/api/generate`

### Model file not found

Recreate the model artifacts:

```powershell
python train_diabetes.py
python train_heart.py
python train_parkinson.py
```

### Frontend cannot connect to backend

Make sure the backend is running on:

```text
http://127.0.0.1:8000
```

Then retry the Streamlit app.

## Suggested Improvements

- Move runtime URLs and model names into environment variables
- Fix the Parkinson feature mismatch between training and inference
- Expand PDF extraction beyond rigid regex patterns
- Persist report-analysis results in the database
- Add automated tests for API endpoints and extraction logic
- Add a reproducible dependency lockfile
- Add authentication if this becomes multi-user

## Disclaimer

MedZentic AI is for educational, demonstration, and screening-support purposes only. It is not a medical device, does not provide diagnosis, and must not replace a licensed clinician's judgment.

## Quick Start

If you just want to run the project locally as fast as possible:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
pip install shap pdfplumber plotly reportlab python-multipart
ollama pull phi3:mini
uvicorn app.main:app --reload
```

In a second terminal:

```powershell
.\.venv\Scripts\Activate.ps1
streamlit run frontend/app.py
```

Then open the Streamlit UI, upload one of the sample PDFs from `uploads/`, and review the generated analysis.