# SmartRoute 2.0

**AI-Powered Last-Mile Delivery Intelligence Platform for Indian Logistics**

> HackHustle 2.0 Submission

[![FastAPI](https://img.shields.io/badge/Backend-FastAPI-009688)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/Frontend-React_18-61DAFB)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Bundler-Vite_5-646CFF)](https://vitejs.dev/)
[![TailwindCSS](https://img.shields.io/badge/Styling-Tailwind_CSS-38B2AC)](https://tailwindcss.com/)

---

## The Problem

India's logistics sector spends **13.5% of GDP** (vs 8% globally), with **last-mile delivery accounting for 53% of total shipping costs**. Tier 2-3 cities see **22.5% Return-to-Origin (RTO) rates** due to incomplete or ambiguous addresses — costing the industry over INR 200 per failed delivery attempt.

## What SmartRoute Does

SmartRoute 2.0 uses AI-powered address intelligence to:

1. **Score Addresses (0-100)** — Rule-based heuristic engine evaluates completeness, landmarks, PIN code validity, and structure
2. **Suggest Corrections** — Automatically fills missing components (house numbers, landmarks, PIN codes)
3. **Cluster Deliveries** — Groups orders by geography using KMeans for optimized routing
4. **Visualize on Map** — Interactive MapLibre-powered map with risk-colored delivery markers
5. **Show Business Impact** — Real-time ROI dashboard with cost savings, failure reduction, and efficiency metrics

## Architecture

```
+--------------------------------------------------+
|                  React Frontend                   |
|   Vite + TailwindCSS + Framer Motion + MapLibre  |
+------------------+-------------------------------+
                   |  REST API
+------------------v-------------------------------+
|                 FastAPI Backend                    |
|  +--------------+ +-----------+ +-------------+  |
|  |AddressScorer | | Clustering| |DataGenerator|  |
|  |  (0-100)     | |  (KMeans) | | (400 orders)|  |
|  +--------------+ +-----------+ +-------------+  |
+--------------------------------------------------+
```

## Repository Structure

```
SmartRoute/
├── README.md
├── render.yaml              # Render deployment blueprint
├── .gitignore
├── backend/
│   ├── main.py              # FastAPI app with endpoints
│   ├── address_scorer.py    # AddressIQ scoring engine (0-100)
│   ├── clustering.py        # KMeans geographic clustering
│   ├── data_generator.py    # Demo order generator (Bengaluru)
│   ├── requirements.txt     # Python dependencies
│   ├── vercel.json          # Vercel serverless config
│   └── api/
│       └── index.py         # Vercel entry point
└── frontend/
    ├── index.html
    ├── package.json
    ├── vite.config.js
    ├── tailwind.config.js
    ├── postcss.config.js
    ├── .env.example
    └── src/
        ├── App.jsx
        ├── main.jsx
        ├── index.css
        ├── config.js
        ├── components/
        │   ├── Navbar.jsx
        │   ├── AddressInput.jsx
        │   ├── MetricsDashboard.jsx
        │   ├── MapView.jsx
        │   ├── AIInsightCard.jsx
        │   └── BeforeAfterPanel.jsx
        └── demo/
            ├── DemoContext.jsx
            └── demoData.js
```

## Quick Start

### Backend

```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Open **http://localhost:5173** in your browser.

## Tech Stack

| Component | Technology |
|-----------|------------|
| Backend | FastAPI + Uvicorn |
| Frontend | React 18 + Vite 5 |
| Styling | TailwindCSS + Framer Motion |
| Maps | MapLibre GL |
| Charts | Recharts |
| Clustering | scikit-learn (KMeans) |
| Deployment | Render (backend) + Vercel (frontend) |

## Key Metrics (Demo)

| Metric | Value |
|--------|-------|
| Address Quality Improvement | +35 points avg |
| Delivery Failure Reduction | 70% fewer RTOs |
| Cost Savings per Trip | INR 120 |
| Orders Processed | 400 (Bengaluru demo) |

## Deployment

- **Backend**: Deployed on Render (see `render.yaml`)
- **Frontend**: Deployed on Vercel
- Set `ALLOWED_ORIGINS` env var on backend for CORS

## License

MIT License

---

*Built for HackHustle 2.0*
