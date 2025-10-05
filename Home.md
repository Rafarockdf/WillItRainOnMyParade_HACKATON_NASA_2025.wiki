# Technical Documentation - Will It Rain On My Parade? 🌦️

## Executive Summary

**Will It Rain On My Parade?** is an intelligent weather forecasting web application that uses NASA data to provide accurate weather condition predictions for specific events. The project consists of a Python API (Flask) for meteorological data processing and a Next.js web interface for user interaction.

---

## 🏗️ General Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │   Next.js API   │    │   Python API    │
│   (Next.js)     │◄──►│   Routes        │◄──►│   (Flask)       │
│                 │    │                 │    │                 │
│ - Form          │    │ - /api/geocode  │    │ - /collect      │
│ - Visualization │    │ - /api/forecast │    │                 │
│ - AI Insights   │    │ - /api/ai/*     │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                                │                       │
                                ▼                       ▼
                    ┌─────────────────┐    ┌─────────────────┐
                    │ DistanceMatrix  │    │   NASA APIs     │
                    │ API (Geocoding) │    │   (Giovanni)    │
                    └─────────────────┘    └─────────────────┘
```