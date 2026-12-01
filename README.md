# GenHealth 2.0

**GenHealth 2.0** is an AI-driven clinical health intelligence platform that combines automated lab report extraction, canonical biomarker normalization, longitudinal trend tracking, multi-generational family pedigree management, a Doctor Portal workstation, and a 4-layer Hereditary Risk Engine.

For complete architectural details, API specifications, ML pipeline provenance, and UI design tokens, see [DOCUMENTATION.md](DOCUMENTATION.md).

---

## Key Capabilities

- **Lab Report Ingestion & Normalization (`backend/app/pipeline/`)**
  - Extracts structured test tables and narrative blocks from lab report images and PDFs using either local **Ollama (`qwen2.5vl:7b`)** or cloud **Google Gemini (`gemini-2.5-flash`)** via `google-genai`.
  - Normalizes raw test names to canonical names and LOINC codes using RapidFuzz against `backend/app/data/lab_lookup.json`, parses numeric values and reference ranges, flags abnormalities (`normal`, `high`, `low`, `unknown`), and detects same-day duplicate measurements.
  - Tags narrative text entities (`Disease_disorder`, `Sign_symptom`, `Lab_value`, `Diagnostic_procedure`) locally with `d4data/biomedical-ner-all` and suppresses generic advisory boilerplate.
- **Multi-Generational Family Tree & Profile Claiming (`backend/app/routers/family.py`, `claims.py`)**
  - Organizes relatives across generational tiers (`grandparents`, `parents`, `peers`, `children`, `extended`) with reciprocal relationship inference and clinical sharing consent (`share_clinical_data`).
  - Supports managed placeholder profiles (`is_placeholder`) for unregistered relatives and an approval-based claim workflow (`ClaimRequest`) to transfer ownership when a relative registers.
- **Doctor Portal & Clinical Workstation (`backend/app/routers/clinical.py`)**
  - Provides disease-focused biomarker summaries, longitudinal trend timelines (confirmed diagnoses + inferred lab episodes), medical history management (`MedicalHistoryRecord`), and cross-family clinical overviews.
- **4-Layer Hereditary Risk Engine (`backend/hereditary_risk/`)**
  - Statelessly evaluates 6 disease categories (`type_2_diabetes`, `dyslipidemia`, `hypothyroidism`, `ckd`, `anemia`, `liver_disease`) across biomarker normalization, clinical guideline rules, Wright's kinship weighting (Option C Bayesian asymmetric floor), calibrated XGBoost + SHAP inference, explicit rule-vs-ML disagreement detection, and grounded Gemini/template clinical narratives.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend Host** | Python 3.12+, FastAPI, Uvicorn, SQLAlchemy 2.0, Alembic, PostgreSQL (`psycopg2-binary`), Pydantic v2, PyJWT (`HS256`), `pwdlib[bcrypt]` |
| **Ingestion & NLP** | Ollama (`qwen2.5vl:7b`), Google GenAI SDK (`google-genai`), HuggingFace `transformers` (`d4data/biomedical-ner-all`), RapidFuzz, `pypdfium2`, Pillow, `httpx` |
| **Hereditary ML** | XGBoost, Scikit-Learn (`SimpleImputer`, `CalibratedClassifierCV`), SHAP (`TreeExplainer`), Pandas, NumPy, Joblib, `ucimlrepo` |
| **Frontend** | React 19, Vite 8, React Router 7, Tailwind CSS v4 (`@tailwindcss/vite`), Axios, Oxlint |

---

## Project Structure

```text
genhealth-2.0/
├── backend/
│   ├── alembic/                      # Database migrations (Alembic)
│   ├── app/
│   │   ├── adapters/                 # DB-to-hereditary-engine integration adapter
│   │   ├── data/                     # lab_lookup.json, disease_mapping.json
│   │   ├── dependencies/             # JWT auth & patient access authorization
│   │   ├── models/                   # SQLAlchemy ORM models
│   │   ├── pipeline/                 # Ollama/Gemini extractors, normalizer, NER, dedup
│   │   ├── routers/                  # auth, ingestion, family, clinical, claims, hereditary
│   │   ├── services/                 # Clinical workstation query service
│   │   ├── config.py                 # Pydantic settings
│   │   ├── database.py               # SQLAlchemy engine & session factory
│   │   └── main.py                   # FastAPI host entrypoint
│   ├── hereditary_risk/              # Standalone & mounted 4-layer risk engine
│   │   ├── app/
│   │   │   ├── api/                  # /normalize and /predict endpoints
│   │   │   ├── config/               # biomarkers, diseases, kinship, thresholds, settings
│   │   │   ├── ml/                   # datasets/cache, dataset_manifest, train_models, xgb_engine, shap_explainer, models/*.joblib
│   │   │   ├── narrative/            # Gemini + deterministic template narrative generator
│   │   │   ├── normalization/        # Aliasing & unit/value normalization
│   │   │   ├── rules/                # Clinical rule engine & family risk aggregation
│   │   │   └── schemas/              # Input/output Pydantic schemas
│   │   ├── model_test_server/        # Isolated ML model inspection playground (port 8100)
│   │   ├── tests/                    # Unit & API tests for the hereditary engine
│   │   ├── main.py                   # Standalone engine FastAPI entrypoint (port 8001)
│   │   └── requirements.txt          # Hereditary engine dependencies
│   └── tests/                        # Host backend integration & pipeline tests
├── frontend/
│   ├── src/
│   │   ├── api/                      # Axios client (JWT interceptor) & endpoint wrappers
│   │   ├── components/               # layout, ui primitives, hereditary, doctor, family, upload
│   │   ├── context/                  # AuthContext, ThemeContext, UploadContext
│   │   ├── pages/                    # Login, Dashboard, Upload, FamilyTree, DoctorPortal, ClaimantWaiting
│   │   ├── styles/tokens.css         # Light & Dark mode CSS custom properties
│   │   └── utils/                    # Relationship graph utilities
│   ├── package.json
│   └── vite.config.js
├── .env.example
├── package.json                      # Root convenience scripts
├── requirements.txt                  # Root backend Python dependencies
├── start.bat                         # Windows double-click launcher
├── start.ps1                         # PowerShell launcher
├── start.py                          # Unified Python full-stack runner
└── DOCUMENTATION.md                  # Master technical & design documentation
```

---

## Setup & Installation

### 1. Prerequisites
- **Python 3.12+** (with a virtual environment at `.venv/` recommended)
- **Node.js & npm** (for the Vite React frontend)
- **PostgreSQL** (default connection configured via `DATABASE_URL`)
- **Ollama** (optional, recommended for local document extraction with `qwen2.5vl:7b`)

### 2. Backend Dependencies
```bash
python -m venv .venv
# Windows PowerShell:
.\.venv\Scripts\Activate.ps1
# Install host and hereditary engine dependencies:
pip install -r requirements.txt
pip install -r backend/hereditary_risk/requirements.txt
```

### 3. Frontend Dependencies
```bash
cd frontend
npm install
```

### 4. Environment Configuration
Copy `.env.example` (or `backend/.env.example`) to `.env` and configure your values:

```ini
DATABASE_URL=postgresql://genhealth_user:your_password_here@localhost:5432/genhealth_dev
SECRET_KEY=change_this_to_a_secure_random_key_in_production
GEMINI_API_KEY=
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=qwen2.5vl:7b
```

If using local Ollama vision extraction:
```bash
ollama pull qwen2.5vl:7b
```

---

## Running the Application

### Unified Launcher (Recommended)
Run the FastAPI backend (`http://127.0.0.1:8000`), Vite frontend (`http://localhost:5173`), and local Ollama check together:

- **Python**: `python start.py`
- **Windows Double-Click**: [start.bat](start.bat)
- **PowerShell**: `.\start.ps1`
- **npm**: `npm start` or `npm run dev`

Useful `start.py` flags:
- `python start.py --no-qwen` — Skip starting/checking Ollama
- `python start.py --no-browser` — Do not auto-open `http://localhost:5173`
- `python start.py --playground` — Also launch the isolated ML Model Testing Playground
- `python start.py --model <tag> --ollama-url <url>` — Override Ollama model or endpoint

### Running Services Individually

**Host Backend API (Port 8000, Swagger at `/docs`):**
```bash
cd backend
uvicorn app.main:app --reload --port 8000
```

**Frontend Dev Server (Port 5173):**
```bash
cd frontend
npm run dev
```

**Standalone Hereditary Risk Engine (Port 8001, requires `HEREDITARY_RISK_API_KEY`):**
```bash
cd backend/hereditary_risk
uvicorn main:app --reload --port 8001
```

**Standalone ML Model Testing Playground (Port 8100, UI at `/playground`):**
```bash
cd backend
python -m uvicorn hereditary_risk.model_test_server.app:app --host 127.0.0.1 --port 8100 --reload
```

---

## Testing, Linting & Model Training

- **Run Backend & Engine Tests** (uses an in-memory SQLite fixture for host tests):
  ```bash
  cd backend
  pytest
  ```
- **Run ML Playground Tests**:
  ```bash
  cd backend
  pytest hereditary_risk/model_test_server/test_server.py -v
  ```
- **Frontend Lint & Production Build**:
  ```bash
  cd frontend
  npm run lint
  npm run build
  ```
- **Retrain & Calibrate Hereditary ML Models**:
  ```bash
  cd backend
  python -m hereditary_risk.app.ml.train_models
  ```
