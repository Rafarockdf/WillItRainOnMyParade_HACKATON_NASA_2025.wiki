# Documentação Técnica - Will It Rain On My Parade? 🌦️

## Sumário Executivo

O **Will It Rain On My Parade?** é uma aplicação web de previsão meteorológica inteligente que utiliza dados da NASA para fornecer previsões precisas de condições climáticas para eventos específicos. O projeto consiste em uma API Python (Flask) para processamento de dados meteorológicos e uma interface web Next.js para interação do usuário.

---

## 🏗️ Arquitetura Geral

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │   Next.js API   │    │   Python API    │
│   (Next.js)     │◄──►│   Routes        │◄──►│   (Flask)       │
│                 │    │                 │    │                 │
│ - Formulário    │    │ - /api/geocode  │    │ - /collect      │
│ - Visualização  │    │ - /api/forecast │    │                 │
│ - IA Insights   │    │ - /api/ai/*     │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                                │                       │
                                ▼                       ▼
                    ┌─────────────────┐    ┌─────────────────┐
                    │ DistanceMatrix  │    │   NASA APIs     │
                    │ API (Geocoding) │    │   (Giovanni)    │
                    └─────────────────┘    └─────────────────┘
```