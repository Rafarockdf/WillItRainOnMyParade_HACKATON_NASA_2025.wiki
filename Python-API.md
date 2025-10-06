---

## 🐍 Python API (Backend)

### **📍 Project Structure**

```
data/
├── app/
│   ├── __init__.py                     # Factory pattern Flask app
│   ├── config.py                       # Main configurations
│   ├── config_env.py                   # Environment variables
│   ├── mapeamento_pontos_coletaveis.py # NASA variables mapping
│   ├── api/
│   │   └── routes.py                   # API endpoints
│   ├── services/
│   │   ├── collect_api_giovanni.py     # NASA Giovanni data collection
│   │   ├── transform.py                # Data transformation
│   │   ├── modelos.py                  # Prophet ML models
│   │   ├── store_forecast.py                  # Prophet ML models
│   │   └── load.py                     # DB loading (future)
│   └── utils/
│       ├── LatLonToTimeZone.py         # Timezone conversion
│       └── collect_last_date_last_update_giovanni.py
│── sql/
│    │──db.sql
│
├── run.py                              # Production server
└── api/
    └── api_dados_nasa.py               # Legacy
```

### **🌐 Python API Routes**

#### **POST `/collect`**

**Description**: Main endpoint that executes the entire meteorological data pipeline.

**Payload**:
```json
{
  "lat": -23.5505,
  "lon": -46.6333,
  "datetime": "2024-05-01 18:00:00"
}
```

**Parameters**:
- `lat` (float): Location latitude
- `lon` (float): Location longitude
- `datetime` (string): Event date/time in "YYYY-MM-DD HH:MM:SS" format

**Processing Pipeline**:
1. **Data Collection**: Fetches MERRA-2 variables from NASA Giovanni
2. **Transformation**: Processes and normalizes collected data
3. **Database Interaction**: Loads and saves global Prophet models and forecasts in PostgreSQL
4. **Modeling**: Applies Prophet model for temporal prediction (using global models)
5. **Response**: Returns structured JSON forec

**NASA Variables Collected**:

| **List 1 (MERRA)**                | **List 2 (MERRA-2)**              |
|------------------------------------|-------------------------------------|
| `M2I1NXLFO_5_12_4_QLML`           | `M2T1NXFLX_5_12_4_PRECTOTCORR`     |
| `M2I1NXLFO_5_12_4_TLML`           | `M2T1NXSLV_5_12_4_TQV`             |
| `M2I1NXLFO_5_12_4_SPEEDLML`       |                                     |

**Structured Response**:
```json
{
  "message": "Data processed successfully!",
  "parameters_received": {
    "lat": -23.5505,
    "lon": -46.6333,
    "time_start": "2024-05-01 18:00:00"
  },
  "data": {
    "location": { "lat": -23.5505, "lon": -46.6333 },
    "timestamp": "2024-05-01 18:00:00",
    "forecast": {
      "temperature": {
        "predicted": 25.3,
        "interval_90": [22.1, 28.5],
        "series": {
          "timestamp": ["2024-05-01 00:00:00", "..."],
          "values": [24.2, 24.8, 25.3, 25.9, 26.1]
        }
      },
      "humidity": {
        "predicted": 0.65,
        "interval_90": [0.55, 0.75],
        "series": { /* ... */ }
      },
      "wind_speed": {
        "predicted": 12.5,
        "interval_90": [8.2, 18.3],
        "series": { /* ... */ }
      },
      "rain": {
        "predicted": 0.002,
        "interval_90": [0.0, 0.008],
        "series": { /* ... */ }
      },
      "water_vapor": {
        "predicted": 28.7,
        "interval_90": [20.1, 35.2],
        "series": { /* ... */ }
      }
    }
  }
}
```

**Status Codes**:
- `200`: Successful prediction
- `400`: Invalid payload data
- `500`: Internal processing error