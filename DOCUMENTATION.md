# GenHealth 2.0 — Technical & Design Documentation

This document is the single authoritative reference for **GenHealth 2.0**, covering system architecture, database schema, the lab ingestion pipeline, the 4-layer Hereditary Risk Engine, API endpoints, security & consent rules, the frontend application, and the Clinical Intelligence Design System.

---

## 1. System Overview

GenHealth 2.0 is composed of two tightly integrated backend subsystems paired with a React 19 single-page application:

1. **Host Clinical Application (`backend/app/`)**
   - Handles user authentication (JWT `HS256` + `bcrypt`), PostgreSQL persistence via SQLAlchemy 2.0, multi-modal lab report ingestion (Ollama Qwen2.5-VL / Google Gemini + RapidFuzz normalization + local biomedical NER), multi-generational family pedigree links, placeholder profile claiming, and the Doctor Portal clinical workstation.
2. **Hereditary Risk Engine (`backend/hereditary_risk/`)**
   - A modular, stateless 4-layer clinical and ML evaluation engine that can run standalone (`backend/hereditary_risk/main.py` on port `8001` with `X-API-Key` fail-closed auth) or integrated inside the host FastAPI app via `backend/app/adapters/hereditary_adapter.py` and `backend/app/routers/hereditary.py`.
3. **Frontend SPA (`frontend/`)**
   - Built with React 19, Vite 8, React Router 7, Tailwind CSS v4, and Axios, styled using CSS custom properties in `frontend/src/styles/tokens.css` with full light and dark mode support.

```text
Browser (React 19 + Vite SPA)
   │  HTTP + Authorization: Bearer <JWT>
   ▼
FastAPI Host Application (backend/app/main.py :8000)
   ├── /api/v1/auth          ──► User signup, login, JWT issuance
   ├── /api/v1/reports       ──► Ingestion pipeline (Ollama / Gemini -> Normalizer -> NER -> Dedup)
   ├── /api/v1/family        ──► Pedigree tiers, placeholders, consent toggles
   ├── /api/v1/claims        ──► Placeholder ownership claim approval / rejection / abandon
   ├── /api/v1/clinical      ──► Doctor Portal panels, disease timelines, medical history
   └── /api/v1/hereditary-risk
         │
         ▼
   Integration Adapter (backend/app/adapters/hereditary_adapter.py)
         │  Reads patient + consenting relatives' ReportResult rows (single batch query)
         ▼
   Hereditary Risk Engine (backend/hereditary_risk/app/api/routes.py)
     ├── Layer 1: Biomarker & Unit Normalization (aliasing.py, value_normalizer.py)
     ├── Layer 2: Clinical Rules + Wright Kinship + Option C Floor (clinical_rule_engine.py, family_risk.py)
     ├── Layer 3: Calibrated XGBoost + Population Median Imputation + SHAP (xgb_engine.py, shap_explainer.py)
     ├── Disagreement Detector (Rule/Family vs. ML divergence check)
     └── Layer 4: Grounded Gemini / Deterministic Narrative (gemini_narrative.py)
```

---

## 2. Technology Stack

- **Backend Runtime & Web**: Python 3.12+, FastAPI, Uvicorn, Pydantic v2, `pydantic-settings`
- **Database & Migrations**: PostgreSQL (`psycopg2-binary`), SQLAlchemy 2.0 (`DeclarativeBase`), Alembic (`backend/alembic/`)
- **Security**: PyJWT (`HS256` signed tokens, 7-day expiry), `pwdlib[bcrypt]` password hashing, `HTTPBearer` + `X-User-ID` fallback support
- **Document AI & NLP**:
  - Local Vision/Text Extraction: Ollama (`qwen2.5vl:7b` default) via `httpx`, `pypdfium2`, Pillow
  - Cloud Extraction Fallback/Option: Google Gemini (`gemini-2.5-flash` with `gemini-2.5-flash-lite` fallback) via `google-genai`
  - Test Name Normalization: `rapidfuzz` (`token_sort_ratio`) against `backend/app/data/lab_lookup.json`
  - Narrative NER: HuggingFace `transformers` (`d4data/biomedical-ner-all` on CPU)
- **Machine Learning & Explainability**: XGBoost (`XGBClassifier`), Scikit-Learn (`SimpleImputer`, `CalibratedClassifierCV`), SHAP (`TreeExplainer`), Pandas, NumPy, Joblib, `ucimlrepo`
- **Frontend**: React 19, Vite 8, React Router 7, Tailwind CSS v4 (`@tailwindcss/vite`), Axios, Oxlint

---

## 3. Configuration & Environment Variables

Settings are loaded via `pydantic-settings` from `.env` or `../.env` (`backend/app/config.py` and `backend/hereditary_risk/app/config/settings.py`):

| Variable | Default / Example | Scope | Purpose |
| :--- | :--- | :--- | :--- |
| `DATABASE_URL` | `postgresql://genhealth_user:...@localhost:5432/genhealth_dev` | Host Backend | PostgreSQL connection string |
| `SECRET_KEY` | `default_secret_key_change_in_production` | Host Backend | `HS256` JWT signing key (must be changed in production) |
| `GEMINI_API_KEY` | `""` | Host + Engine | Google Gemini API key for cloud extraction and Layer 4 narratives |
| `OLLAMA_BASE_URL` | `http://localhost:11434` | Host Backend | Local Ollama server URL |
| `OLLAMA_MODEL` | `qwen2.5vl:7b` | Host Backend | Default Ollama model for `ollama_extractor.py` |
| `HEREDITARY_RISK_API_KEY` | `None` | Standalone Engine | Required `X-API-Key` header when running `hereditary_risk/main.py` standalone (fail-closed HTTP 503 if unset) |
| `HEREDITARY_RISK_HOST` | `127.0.0.1` | Standalone Engine | Bind host for standalone engine server |
| `HEREDITARY_RISK_PORT` | `8001` | Standalone Engine | Bind port for standalone engine server |
| `LOG_LEVEL` | `INFO` | Standalone Engine | Logging verbosity |
| `VITE_API_BASE_URL` | `http://127.0.0.1:8000` | Frontend | Base URL for Axios `apiClient` |

---

## 4. Database Architecture (`backend/app/models/`)

SQLAlchemy 2.0 ORM models target PostgreSQL in production/development (and use an in-memory SQLite engine in `backend/tests/conftest.py`). On startup, `backend/app/main.py` runs `Base.metadata.create_all(bind=engine)` along with idempotent `ALTER TABLE ... ADD COLUMN IF NOT EXISTS` statements.

### Core Tables

| Table | Model Class | Key Columns & Purpose |
| :--- | :--- | :--- |
| `users` | `User` | `id` (UUID PK), `email` (unique), `password_hash`, `full_name`, `date_of_birth`, `gender`, `avatar_url`, `is_placeholder`, `managed_by_user_id` (FK -> `users.id`), `role` (default `'patient'`), `created_at` |
| `reports` | `Report` | `id` (UUID PK), `user_id` (FK -> `users.id`), `original_filename`, `file_mime_type`, `status` (`pending` \| `processing` \| `done` \| `failed`), `created_at`, `extracted_at` |
| `report_results` | `ReportResult` | `id` (UUID PK), `report_id` (FK -> `reports.id`), `raw_test_name`, `value`, `unit`, `reference_range`, `canonical_test_name`, `loinc_code`, `match_score`, `numeric_value`, `abnormality_flag` (`normal` \| `high` \| `low` \| `unknown`), `is_duplicate_same_date`, `extracted_at` |
| `narrative_entities` | `NarrativeEntity` | `id` (UUID PK), `report_id` (FK -> `reports.id`), `entity_text`, `entity_type`, `canonical_name`, `score`, `suppressed`, `extracted_at` |
| `family_relationships` | `FamilyRelationship` | `id` (UUID PK), `user_id` (FK -> `users.id`), `relative_user_id` (FK -> `users.id`), `relationship_type`, `link_group_id`, `share_clinical_data` (bool, default `True`), `created_at` |
| `claim_requests` | `ClaimRequest` | `id` (UUID PK), `placeholder_user_id`, `manager_user_id`, `claimant_user_id`, `status` (`pending` \| `approved` \| `rejected` \| `abandoned` \| `expired`), `created_at`, `resolved_at` |
| `medical_history_records` | `MedicalHistoryRecord` | `id` (UUID PK), `user_id`, `disease_key`, `diagnosis_date`, `record_type` (`confirmed_diagnosis` \| `self_reported` \| `clinical_note`), `status` (`active` \| `managed` \| `in_remission` \| `resolved`), `notes`, `created_by_user_id`, `created_at` |

### Persistence Policy for Hereditary Risk
Hereditary risk assessments (`rule_based_risk_score`, `family_weighted_risk`, `ml_probability_estimate`, SHAP attributions, and narratives) are **computed statelessly on demand** from `ReportResult` and `FamilyRelationship` rows and are not persisted as separate database rows.

---

## 5. Authentication, Authorization & Privacy

### JWT Authentication (`backend/app/dependencies/auth.py`)
- `POST /api/v1/auth/signup` and `POST /api/v1/auth/login` hash/verify passwords via `pwdlib` (`BcryptHasher`) and issue an `HS256` JWT (`sub` = user UUID, `exp` = +7 days) via `create_access_token`.
- `get_current_user` extracts the `Authorization: Bearer <token>` header (with fallback support for raw UUID Bearer tokens or an `X-User-ID` header) and resolves the `User` record.
- `frontend/src/api/client.js` reads `localStorage.getItem('genhealth_user')` and automatically injects `Authorization: Bearer <access_token>`.

### Patient Access Control (`authorize_patient_access`)
Protected endpoints verify access before reading clinical records:
1. `current_user.id == target_patient_id` (owner access), **or**
2. `target_user.is_placeholder == True` and `target_user.managed_by_user_id == current_user.id` (manager access for an unregistered relative's placeholder profile).
3. Otherwise returns HTTP `403 Forbidden` (or `404 Not Found` if target does not exist).

### Family Consent & Profile Claiming
- **Consent Filtering**: In `hereditary_adapter.py`, a relative's `ReportResult` rows are included only if `rel.share_clinical_data == True` or the relative is a managed placeholder owned by the requesting user (`is_placeholder and managed_by_user_id == user_id`).
- **Placeholder Claim Workflow**: When registering with `claim_uuid`, a `ClaimRequest` (`status="pending"`) is created and the frontend gates the claimant to `ClaimantWaitingPage`. Once the manager calls `POST /api/v1/claims/{claim_id}/approve`, credentials are transferred onto the placeholder profile, `is_placeholder` is cleared, any claimant records are repointed, and the temporary claimant user row is removed.

---

## 6. Lab Report Ingestion Pipeline (`backend/app/pipeline/`)

Triggered by `POST /api/v1/reports/ingest` (`orchestrator.run_pipeline`), supporting `image/jpeg`, `image/png`, `image/gif`, `image/webp`, and `application/pdf`:

1. **Stage 1 — Document Extraction**
   - **Local Qwen2.5-VL (`ollama_extractor.py`, default `extractor_type="qwen"`)**: Uses a digital PDF text fast-path when embedded text is available, or optimizes/scales scanned images (max dimension `760px`) for local Ollama vision inference (`OLLAMA_MODEL`, default `qwen2.5vl:7b`).
   - **Cloud Gemini (`gemini_extractor.py`, when `extractor_type="gemini"`)**: Uses the `google-genai` SDK with `gemini-2.5-flash` (and `gemini-2.5-flash-lite` fallback with exponential backoff) to extract `{"tables": [...], "narrative": [...]}`.
2. **Stage 2a — Three-Tier Fuzzy Normalization (`normalizer.py`)**
   - Matches `raw_test_name` against `backend/app/data/lab_lookup.json` using `rapidfuzz.fuzz.token_sort_ratio`:
     - **Tier 1 (Exact Match)**: Lowercased string matches a lookup key directly (`score = 100.0`).
     - **Tier 2 (Short Abbreviations, `len <= 7`)**: Requires score `>= 97` to prevent single-character clinical collisions (e.g., `PCT` vs. `PT`, `PDW-CV` vs. `RDW-CV`).
     - **Tier 3 (Long Names, `len > 7`)**: Accepts score `>= 80`.
   - Parses `numeric_value` (stripping `<`, `>`, `~`), parses `reference_range` (`low - high`, `low to high`, `<high`, `>low`), and computes `abnormality_flag` (`normal`, `high`, `low`, `unknown`).
3. **Deduplication (`deduplication.py`)**
   - Checks both within the current upload batch and against prior reports for the same user on the same calendar date. Matching `(canonical_test_name or raw_test_name, value)` pairs are flagged `is_duplicate_same_date = True` so they remain visible in upload history while being excluded from trend charts and hereditary risk aggregation.
4. **Stage 2b — Biomedical NER (`ner_tagger.py`)**
   - Runs `d4data/biomedical-ner-all` locally on CPU over narrative blocks, retaining `Disease_disorder`, `Sign_symptom`, `Lab_value`, and `Diagnostic_procedure`.
   - **Boilerplate Suppression**: Marks `suppressed = True` if the enclosing sentence contains advisory phrasing (e.g., `"consult"`, `"recommend"`, `"risk of"`, `"may indicate"`) or is a `Disease_disorder` entity in a sentence without any digits.

---

## 7. Hereditary Risk Engine (`backend/hereditary_risk/`)

### Supported Disease Registry (`app/config/diseases.py`)

| Disease Key | Display Name | Category | Heritability Reference ($h^2$) | Primary Rule Biomarkers | ML Features |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `type_2_diabetes` | Type 2 Diabetes | Endocrine & Metabolic | `0.50` (40–60%) | `hba1c`, `fasting_glucose`, `postprandial_glucose`, `triglycerides` | `fasting_glucose`, `fasting_insulin`, `bmi`, `resting_bp`, `age` |
| `dyslipidemia` | Cardiovascular & Coronary Disease Risk (ASCVD) | Cardiovascular & Lipid | `0.55` (49–57%) | `total_cholesterol`, `ldl`, `hdl`, `triglycerides`, `fasting_glucose` | `total_cholesterol`, `fasting_glucose`, `resting_bp`, `age` |
| `hypothyroidism` | Hypothyroidism | Thyroid | `0.63` (60–67%) | `tsh`, `t3`, `t4`, `free_t4` | `tsh`, `t3`, `t4`, `free_t4` |
| `ckd` | Chronic Kidney Disease (CKD) | Renal | `0.35` (30–40%) | `creatinine`, `bun`, `egfr`, `uric_acid` | `creatinine`, `bun`, `hemoglobin`, `fasting_glucose` |
| `anemia` | Anemia (Iron Deficiency / Microcytic) | Hematology | `0.55` (40–70%) | `hemoglobin`, `mcv`, `mch`, `ferritin`, `serum_iron` | `hemoglobin`, `mcv`, `mch`, `mchc` |
| `liver_disease` | Hepatic Dysfunction / NAFLD Risk | Hepatic | `0.40` (30–50%) | `alt`, `ast`, `alp`, `bilirubin_total`, `ggt` | `alt`, `ast`, `alp`, `bilirubin_total`, `albumin` |

### Layer 1 — Normalization (`app/normalization/`)
Maps raw biomarker names and aliases (`aliasing.py`) to canonical keys and coerces numeric strings and units (`value_normalizer.py`) into standardized clinical units.

### Layer 2 — Clinical Rule Engine & Wright Kinship Aggregation (`app/rules/`)
- **Clinical Rules (`clinical_rule_engine.py`, `app/config/thresholds.py`)**: Evaluates each biomarker against guideline-traceable warning and critical cutoffs (ADA 2024, NCEP ATP III / ACC/AHA, ATA/AACE, KDIGO 2023, WHO, ACG 2017) to compute `self_score` ($0.0 - 1.0$) and per-biomarker evidence (`NORMAL`, `WARNING`, `WARNING_LOW`, `CRITICAL`, `CRITICAL_LOW`).
- **Kinship Weights (`app/config/kinship.py`)**: Uses Wright's Coefficient of Relationship ($r$):
  - **1st Degree (`r = 0.50`)**: `father`, `mother`, `parent`, `brother`, `sister`, `sibling`, `full_sibling`, `son`, `daughter`, `child` (`self = 1.00`)
  - **2nd Degree (`r = 0.25`)**: `half_sibling`, `half_brother`, `half_sister`, `grandfather`, `grandmother`, `grandparent`, `grandson`, `granddaughter`, `grandchild`, `uncle`, `aunt`, `nephew`, `niece`
  - **3rd Degree (`r = 0.125`)**: `cousin`, `first_cousin`, `great_grandfather`, `great_grandmother`, `great_grandparent`, `great_grandson`, `great_granddaughter`, `great_grandchild`
  - **Non-Genetic (`r = 0.00`)**: `spouse`, `husband`, `wife`, `partner`, `stepfather`, `stepmother`, `stepbrother`, `stepsister`, `stepchild`, `guardian`, `unknown`
- **Family Weighted Risk (`family_risk.py`)**:
  $$\text{family\_weighted\_risk} = \frac{\sum_{i \in \text{GeneticWithData}} r_i \cdot S_i}{\sum_{i \in \text{GeneticWithData}} r_i}$$
- **Option C — Bayesian Asymmetric Floor Formula**:
  $$\text{genetic\_bump} = (1.0 - S_{\text{self}}) \cdot \left(0.5 \cdot h^2 \cdot R_{\text{fam}}\right)$$
  $$\text{combined\_hereditary\_score} = \max\left(S_{\text{self}},\; S_{\text{self}} + \text{genetic\_bump}\right)$$
  This ensures abnormal personal lab findings are never diluted by healthy family history, while normal personal labs receive an additive predisposition bump scaled by $h^2$ and $R_{\text{fam}}$. Risk labels in `routes.py` map `combined_signal >= 0.60` to `HIGH`, `>= 0.30` to `MODERATE`, and `< 0.30` to `LOW`.

### Layer 3 — ML Inference, Calibration & SHAP (`app/ml/`)
- **Datasets (`datasets/dataset_manifest.py`, `datasets/cache/*.csv`)**: All 6 models are trained exclusively on real public clinical datasets cached locally with MD5 provenance:
  - `type_2_diabetes`: Pima Indians Diabetes Dataset (OpenML ID 37)
  - `dyslipidemia`: Cleveland Heart Disease Dataset (UCI ID 45)
  - `hypothyroidism`: UCI Hypothyroid Disease Dataset (OpenML / UCI ID 38 / 102)
  - `ckd`: Chronic Kidney Disease Dataset (UCI ID 336)
  - `anemia`: Clinical Hematology CBC Anemia Dataset (`anemia.csv`)
  - `liver_disease`: Indian Liver Patient Dataset / ILPD (UCI ID 225)
- **Training & Calibration (`train_models.py`)**:
  - Uses a 3-way stratified split: 60% internal train, 20% validation (for comparing uncalibrated vs. `sigmoid` Platt scaling vs. `isotonic` regression via `CalibratedClassifierCV` on Brier score), and 20% untouched holdout test set for final metrics.
  - Serializes artifacts to `backend/hereditary_risk/app/ml/models/<disease_key>_model.joblib` with `SimpleImputer(strategy="median")` + `XGBClassifier`.
- **Inference & Imputation (`xgb_engine.py`)**:
  - Caches loaded `.joblib` artifacts in `_MODEL_CACHE`.
  - Imputes missing ML features using guideline-referenced `POPULATION_MEDIANS` and tracks `observed_features` vs. `imputed_features` explicitly in the API response.
- **SHAP Explainability (`shap_explainer.py`)**:
  - Unwraps `CalibratedClassifierCV` / `Pipeline` to run `shap.TreeExplainer` on the underlying `XGBClassifier`, returning `top_positive_features`, `top_negative_features`, and `all_feature_contributions` (with tree feature-importance and rule-based fallbacks if SHAP is unavailable).

### Disagreement Detection & Data Sufficiency (`app/api/routes.py`)
- **Rule vs. ML Disagreement**: Flags `rule_ml_disagreement = True` with an explanatory message when `(combined_signal >= 0.50 or rule_score >= 0.60 or family_risk >= 0.60)` coincides with `ml_prob < 0.30`, or when `(combined_signal < 0.30 and rule_score < 0.40 and family_risk < 0.40)` coincides with `ml_prob >= 0.50`.
- **Data Sufficiency Gating**: Classifies each disease evaluation as `SUFFICIENT` (meets `min_required_biomarkers` and `mandatory_anchors`), `FAMILY_PEDIGREE_ONLY` (family evidence present without personal anchor labs), or `INSUFFICIENT_DATA`.

### Layer 4 — Grounded Narrative Synthesis (`app/narrative/gemini_narrative.py`)
Generates a clinical summary containing a mandatory clinical disclaimer using Gemini (when `GEMINI_API_KEY` is configured and `enable_llm=True`), grounded strictly in the Layer 1–3 outputs, or falls back cleanly to a deterministic structured clinical template.

---

## 8. API Reference

### Host Application Endpoints (`backend/app/main.py`)
- `GET /` — Service status & version (`2.0.0`)
- `GET /health` — Health check (`{"status": "ok"}`)

| Router | Prefix | Endpoints |
| :--- | :--- | :--- |
| **Auth** | `/api/v1/auth` | `POST /signup` (optional `claim_uuid`), `POST /login` |
| **Reports** | `/api/v1/reports` | `POST /ingest`, `GET /{report_id}/results`, `GET /users/{user_id}/trend/{canonical_test_name}`, `PUT /{report_id}/results`, `POST /manual`, `GET /users/{user_id}/recent`, `PATCH /{report_id}/name`, `DELETE /{report_id}` |
| **Family** | `/api/v1/family` | `GET /{user_id}`, `GET /{user_id}/tree`, `POST /link`, `POST /placeholder`, `POST /confirm-spouse`, `PATCH /member/{relative_id}`, `PATCH /relationship/{relationship_id}/consent`, `DELETE /{relationship_id}` |
| **Claims** | `/api/v1/claims` | `GET /pending/{user_id}`, `POST /{claim_id}/approve`, `POST /{claim_id}/reject`, `POST /{claim_id}/abandon` |
| **Clinical** | `/api/v1/clinical` | `GET /diseases`, `GET /patient/{user_id}/disease/{disease_key}/recent-measurements`, `GET /patient/{user_id}/disease/{disease_key}/timeline`, `POST /patient/{user_id}/medical-history`, `DELETE /patient/{user_id}/medical-history/{record_id}`, `GET /patient/{user_id}/disease/{disease_key}/family-overview`, `GET /patient/{user_id}/family-history/{canonical_test_name}`, `GET /patient/{user_id}/disease/{disease_id}/summary`, `GET /patient/{user_id}/relative/{relative_id}/disease/{disease_id}/summary` |
| **Hereditary (Host)** | `/api/v1/hereditary-risk` | `GET /diseases`, `GET /patient/{user_id}/assessment`, `POST /patient/{user_id}/assessment` |

### Standalone Hereditary Engine (`backend/hereditary_risk/main.py`, Port `8001`)
Requires `X-API-Key` matching `HEREDITARY_RISK_API_KEY`:
- `POST /api/v1/hereditary-risk/normalize` — Layer 1 biomarker normalization
- `POST /api/v1/hereditary-risk/predict` — Full stateless Layer 1–4 risk assessment

### Isolated ML Model Testing Playground (`backend/hereditary_risk/model_test_server/app.py`, Port `8100`)
Decoupled from production DB and auth; inspects `backend/hereditary_risk/app/ml/models/*.joblib`:
- `GET /` and `GET /playground` — Serves `model-test.html`
- `GET /health`, `GET /api/models`, `GET /api/presets`, `POST /api/predict`, `POST /api/compare`

---

## 9. Frontend Architecture (`frontend/src/`)

### Application Routes (`App.jsx` & `AppShell.jsx`)
- `/login` — `LoginPage` (sign in, registration, optional placeholder profile UUID claiming)
- `/` — `DashboardPage` (patient overview, `HealthScoreWidget`, `DiseaseRiskOverview`, `HereditaryRiskPanel` with `overview`, `signals`, `data_quality`, and `narrative` tabs)
- `/upload` — `UploadPage` (file/PDF upload, `CameraCapture`, `EditableResultTable`, manual entry, `UploadHistory`)
- `/family-tree` — `FamilyTreePage` (generational tree layout, `FamilyTreeNode`, `FamilyTreeConnectors`, `NodeContextCard`, `PendingClaimsBanner`)
- `/doctor-portal` — `DoctorPortalPage` (disease search via `DiseaseAutocompleteSearch`, `DiseaseTimelineView`, `TrendChart`, `RelativeDiseaseCard`, `KinshipBadge`)
- Pending claim gate — `ClaimantWaitingPage` (shown while a registered claimant awaits manager approval)

---

## 10. Clinical Intelligence Design System (`frontend/src/styles/tokens.css`, `index.css`, `src/components/ui/`)

GenHealth 2.0 implements a high-contrast, restrained **Clinical Intelligence** design system using Tailwind CSS v4 (`@custom-variant dark` supporting both `.dark` and `[data-theme="dark"]`) and CSS custom properties.

### Color Tokens

| Role | Token | Light Mode (`:root`) | Dark Mode (`[data-theme="dark"]`, `.dark`) |
| :--- | :--- | :--- | :--- |
| **Canvas Background** | `--bg-canvas` | `#F7F7F5` (Warm off-white) | `#121212` (Obsidian charcoal) |
| **Primary Surface / Card** | `--bg-surface` | `#FFFFFF` | `#1E1E1E` |
| **Secondary / Raised** | `--bg-secondary` / `--bg-surface-raised` | `#FCFCFB` / `#FFFFFF` | `#222222` / `#242424` |
| **Recessed / Subtle** | `--bg-subtle` | `#F4F4F2` | `#181818` |
| **Header Bar Anchor** | `--bg-header` | `#141414` | `#121212` |
| **Text Primary** | `--text-primary` | `#171717` | `#F0F0F0` |
| **Text Secondary / Muted** | `--text-secondary` / `--text-muted` | `#5F6368` / `#858585` | `#A0A0A0` / `#707070` |
| **Brand Accent (Clinical Red)** | `--brand-primary` / `--brand-hover` | `#B4232F` / `#961D28` | `#B4232F` / `#D64550` |
| **Text Accent** | `--text-accent` | `#B4232F` | `#E04855` |
| **Default / Subtle Border** | `--border-default` / `--border-subtle` | `#E3E3DF` / `#E8E7E4` | `#303030` / `#262626` |
| **Normal Status** | `--status-normal` / `-bg` / `-border` | `#247A59` / `#EAF6F0` / `#B8E4D1` | `#48BB78` / `#13241B` / `#1E3D2C` |
| **Warning Status** | `--status-warning` / `-bg` / `-border` | `#9A6500` / `#FFF5DD` / `#FCE1A3` | `#ECC94B` / `#2B2412` / `#4D3F1B` |
| **Critical Status** | `--status-critical` / `-bg` / `-border` | `#B4232F` / `#FCEBED` / `#E8B4B9` | `#E04855` / `#2D1416` / `#522226` |
| **Info Status** | `--status-info` / `-bg` / `-border` | `#2B6CB0` / `#EBF4FF` / `#C3DAFE` | `#63B3ED` / `#142230` / `#233A52` |

### Typography & Geometry
- **UI & Heading Font (`--font-heading`, `--font-body`)**: `'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif` (Google Fonts also preloads `Plus Jakarta Sans` in `frontend/index.html`)
- **Monospace / Lab Numerics (`--font-mono`)**: `'JetBrains Mono', ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace`
- **Radius Scale**: `--radius-xs` (`4px`), `--radius-sm` (`6px`), `--radius-md` (`8px`), `--radius-lg` (`12px`), `--radius-xl` (`14px`), `--radius-full` (`9999px`)

### Shared UI Primitives (`frontend/src/components/ui/`)
- `<Button variant="primary | secondary | outline | ghost | danger | dangerSubtle | teal" size="sm | md | lg" />`
- `<Badge status="normal | warning | critical | high | low | info | neutral | purple | brand | juniper | teal" size="sm | md" dot={boolean} />`
- `<Card radius="sm | md | lg | xl" interactive={boolean}>` with `<CardHeader density="spacious | compact">`, `<CardTitle>`, `<CardDescription>`, `<CardContent>`, `<CardFooter>`
- `<FormField>`, `<Input density="normal | compact" mono={boolean}>`, `<Select>`
- `<Modal isOpen onClose title subtitle icon maxWidth footer>`
- `<EmptyState>`

---

## 11. Failure Modes & Fallbacks

- **Local Ollama Unavailable**: `start.py` logs offline status and the ingestion router/orchestrator supports switching `extractor_type` to `gemini` (`gemini-2.5-flash` with `gemini-2.5-flash-lite` retry fallback).
- **Gemini Offline or `GEMINI_API_KEY` Unset**: Layer 4 `gemini_narrative.py` automatically falls back to `_generate_template_narrative` so risk assessments always return a complete clinical summary and mandatory disclaimer.
- **Missing Biomarkers**: Layer 3 `xgb_engine.py` imputes unmeasured ML features from `POPULATION_MEDIANS` and marks them in `imputed_features`.
- **Missing ML Artifact**: `predict_disease_ml` returns `ml_available=False` and the engine serves Layer 2 rule and family scores without failing.
- **Unrecognized Lab Test Names**: `normalizer.py` retains `raw_test_name` and leaves `canonical_test_name` / `loinc_code` as `None`; Layer 1 appends a warning without crashing.
- **Consent Withheld**: Non-consenting relatives (`share_clinical_data=False` and not a managed placeholder) are excluded before biomarker batch querying.

---

## 12. Test Suites & Verification

### Host Backend Tests (`backend/tests/`)
Configured via `backend/tests/conftest.py` using an in-memory SQLite database and FastAPI `TestClient`:
- `test_auth.py` — Signup, login, bcrypt verification, JWT tokens
- `test_clinical.py` — Doctor Portal disease panels, timelines, medical history
- `test_dashboard_reports.py` — Recent reports, renaming, deleting, editing results
- `test_doctor_portal_e2e.py` — End-to-end clinical workstation workflows
- `test_extractor_routing.py` & `test_ollama_extractor.py` — Qwen2.5-VL vs. Gemini extractor routing and PDF/image handling
- `test_family.py` & `test_family_graph_semantics.py` — Pedigree hierarchy, reciprocal roles, consent toggles
- `test_hereditary_integration.py` — Host-to-engine integration, authorization, and IDOR checks
- `test_ingestion_updates.py` — Normalization, deduplication, manual entries
- `backend/test_canonical_fix.py` — Normalizer regression tests

### Hereditary Risk Engine Tests (`backend/hereditary_risk/tests/`)
- `api/test_routes.py` — Standalone `/normalize` and `/predict` endpoints and `X-API-Key` fail-closed auth
- `unit/` — `test_biomarker_normalizer.py`, `test_clinical_rule_engine.py`, `test_diseases_metadata.py`, `test_extreme_values.py`, `test_family_risk.py`, `test_gemini_narrative.py`, `test_kinship.py`, `test_ml_validation_audit.py`, `test_multigen_kinship.py`, `test_pre_integration_review.py`, `test_real_models.py`, `test_shap_explainer.py`, `test_value_normalizer.py`, `test_xgb_engine.py`
- `model_test_server/test_server.py` — Playground model discovery, presets, prediction, and numerical parity tests
