# Technical Documentation - Will It Rain On My Parade? 🌦️

## Executive Summary

**Will It Rain On My Parade?** is an intelligent weather forecasting web application that uses NASA data to provide accurate weather condition predictions for specific events. The project consists of a Python API (Flask) for meteorological data processing and a Next.js web interface for user interaction.

---

## 🏗️ General Architecture

```
┌─────────────────────────────┐
│        Frontend (web)       │
│  Next.js + React + Tailwind │
│-----------------------------│
│ - Form                      │
│ - Metrics/Charts            │
│ - Download                  │
│ - AI Insights               │
└─────▲───────────────────────┘
  │
  ▼
┌─────────────────────────────┐
│      Next.js API Routes     │
│-----------------------------│
│ /api/geocode                │
│ /api/forecast               │
│ /api/ai/explain-weather     │
│ /api/download               │
└─────▲───────────────────────┘
  │
  ▼
┌─────────────────────────────┐
│        Python Backend       │
│         (Flask)             │
│-----------------------------│
│ /collect                    │
│ - Data Collection           │
│   └── NASA Giovanni API     │
│ - Data Transform            │
│ - Global Prophet Models     │
│ - Forecast                  │
│ - DB Connection (psycopg2)  │
└─────▲───────────────────────┘
  │
  ▼
┌─────────────────────────────┐
│      PostgreSQL Database    │
│-----------------------------│
│ - modelos_treinados         │
│ - previsoes                 │
│ - historico_localizacao     │
└─────────────────────────────┘
             │
             ▼                       
        ┌─────────────────┐
        │   NASA APIs     │
        │   (Giovanni)    │
        └─────────────────┘

External APIs:
- NASA Giovanni (Time Series, via Python Backend)
- DistanceMatrix (Geocoding, via Next.js)
- Groq (AI explanations, via Next.js)
```