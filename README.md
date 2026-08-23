# ⚡ Stay Stream — AI-Powered Customer Retention Intelligence Platform

![Python](https://img.shields.io/badge/Python-3.14-blue?style=for-the-badge&logo=python)
![XGBoost](https://img.shields.io/badge/XGBoost-3.4.1-orange?style=for-the-badge)
![FastAPI](https://img.shields.io/badge/FastAPI-0.141-green?style=for-the-badge&logo=fastapi)
![React](https://img.shields.io/badge/React-19.2-61dafb?style=for-the-badge&logo=react)
![SHAP](https://img.shields.io/badge/Explainable_AI-SHAP-purple?style=for-the-badge)
![Security](https://img.shields.io/badge/Cybersecurity-Hardened-red?style=for-the-badge)

---

## 📌 Executive Overview

**Stay Stream** is an enterprise-grade Customer Retention Intelligence Platform engineered to predict customer attrition, diagnose root-cause friction drivers using dynamic Explainable AI (SHAP), and synthesize prioritized, high-ROI retention interventions.

Designed with a cinematic **dark red + charcoal aesthetic**, Stay Stream gives customer success, product, and finance teams real-time visibility into portfolio Monthly Recurring Revenue (MRR) at risk, actionable customer dossiers, and live What-If retention scenario modeling.

---

## 🚀 Key Platform Capabilities

### 1. Calibrated Machine Learning Engine
- Multi-model evaluated architecture: **Calibrated XGBoost Classifier** benchmarked against HistGradientBoosting, Random Forest, and Logistic Regression.
- **Held-Out Test Set Performance**:
  - **ROC-AUC**: `99.44%`
  - **PR-AUC**: `98.90%`
  - **Recall (Sensitivity)**: `94.39%`
  - **Precision**: `94.39%`
  - **F1-Score**: `94.39%`
  - **Overall Accuracy**: `96.81%`
- Zero data leakage: imputers, standardizers, and encoders fitted strictly on training splits.

### 2. Dynamic Explainable AI (SHAP Waterfall)
- In-memory cached `shap.TreeExplainer` providing sub-millisecond feature-level attributions.
- Deconstructs every prediction into **Risk Accelerators** (positive SHAP factors) and **Protective Retention Drivers** (negative SHAP factors).

### 3. Smart Retention Intelligence & ROI Engine
- Automatically generates personalized retention packages factoring in customer spend, contract volatility, satisfaction ratings, and root friction points.
- Computes **Estimated Financial ROI** (annual revenue protected vs cost of incentive).

### 4. Interactive What-If Retention Simulator
- Real-time simulation sliders for rate discounts, contract upgrades, 24/7 tech support, and cybersecurity bundles.
- Live calculation of risk probability reduction and ARR protected.

### 5. Secure Batch Prediction Center
- Drag-and-drop CSV batch scanning with progress telemetry.
- Protected against **CSV Spreadsheet Formula Injection**, decompression/memory bombs (strict 5MB limit, 5,000 row cap), and malicious extensions.
- Instant export of formula-injection-safe CSV reports.

### 6. Relational Database Architecture (SQLAlchemy)
- Structured relational entities for `Customers`, `Predictions`, `Explanations`, `RetentionRecommendations`, `ModelMetrics`, and `AuditLogs`.
- SQL injection immunity via 100% parameterized queries.

### 7. Comprehensive Cybersecurity Defenses
- **SQL Injection**: Parameterized ORM queries with allow-listed sorting/filtering.
- **CSV Formula Injection**: Sanitization of dangerous prefix characters (`=`, `+`, `-`, `@`, `\t`, `\r`).
- **File Upload Guard**: Strict MIME checks, 5MB file ceiling, filename sanitization, and path traversal elimination.
- **Rate Limiting**: Sliding-window rate limiter (180 req/min per IP).
- **Security Headers**: CSP, X-Content-Type-Options: nosniff, X-Frame-Options: DENY, Referrer-Policy.
- **Safe Error Masking**: Sanitized production error responses without exposing server traces.

---

## 🏗️ System Architecture

```
stay-stream/
├── ChurnShield/
│   ├── backend/
│   │   ├── app/
│   │   │   ├── core/           # Config, database engine, security middleware
│   │   │   ├── models/         # SQLAlchemy DB models (Customers, Predictions, etc.)
│   │   │   ├── schemas/        # Pydantic v2 API schemas
│   │   │   ├── ml/             # Predictor engine, cached SHAP explainer, retention engine
│   │   │   ├── routes/         # Predict, Bulk, Customers, Analytics, Retention, Model Diagnostics
│   │   │   └── main.py         # FastAPI app with CORS, security headers & lifespan
│   │   └── stay_stream.db      # SQLite relational database
│   ├── ml/
│   │   ├── dataset/            # train.csv, validation.csv, test.csv
│   │   ├── train_pipeline.py   # Multi-model benchmarking, SHAP computation & metadata generator
│   │   └── saved_model/        # best_model.pkl, preprocessor.pkl, model_metadata.json
│   └── frontend/
│       ├── src/
│       │   ├── components/     # Sidebar, Header, RiskBadge, CustomerModal
│       │   ├── pages/          # Executive Dashboard, Directory, Studio, Bulk, Retention, Diagnostics, Security
│       │   ├── services/       # Centralized Axios API service layer
│       │   ├── styles/         # Dark red + charcoal design system (index.css)
│       │   └── App.jsx         # Main application controller
│       ├── vite.config.js      # Vite build & proxy config
│       └── package.json
├── requirements.txt            # Python dependencies
└── test_backend_suite.py       # Full automated backend & security verification suite
```

---

## ⚡ Quickstart & Running Locally

### 1. Prerequisites
- Python 3.10+ (Python 3.11 / 3.12 / 3.14 supported)
- Node.js 18+ and npm

### 2. Install Backend Dependencies
```bash
python -m pip install -r requirements.txt
python -m pip install fastapi uvicorn xgboost shap sqlalchemy requests
```

### 3. (Optional) Retrain / Benchmark ML Pipeline
```bash
python ChurnShield/ml/train_pipeline.py
```

### 4. Launch FastAPI Backend
```bash
cd ChurnShield/backend
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```
Backend API will be live at `http://127.0.0.1:8000` (API Docs: `http://127.0.0.1:8000/docs`).

### 5. Launch React Frontend
```bash
cd ChurnShield/frontend
npm install
npm run dev
```
Access the Stay Stream web application at `http://localhost:5173`.

### 6. Run Automated Test Suite
```bash
python test_backend_suite.py
```

---

## 🛡️ Cybersecurity Telemetry & Compliance
Stay Stream enforces defensive engineering at all layers:
- Parameterized ORM queries (Immune to `' OR '1'='1`)
- Formula injection defense for exported spreadsheets
- Strict file payload validation
- Continuous security audit log stream
