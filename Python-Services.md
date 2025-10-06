### **📦 Python Services**

#### **`collect_api_giovanni.py`**

**Main Functions**:

- **`colect_variables(list_variables, lat, lon, time_start, time_end)`**
  - Collects multiple variables in parallel using ThreadPoolExecutor
  - Integration with NASA Giovanni Time Series API
  - Authentication via Bearer token
  - Returns consolidated DataFrame

- **`call_time_series(lat, lon, time_start, time_end, data)`**
  - Individual request for a specific variable
  - Endpoint: `https://api.giovanni.earthdata.nasa.gov/timeseries`
  - Headers: `Authorization: Bearer {GIOVANNI_TOKEN}`

- **`parse_csv(ts)`**
  - Custom parser for NASA CSV format
  - Extracts metadata from first 13 headers
  - Converts timestamps to datetime

#### **`transform.py`**

**Main Function**:

- **`transform(df_merra, df_merra2)`**
  - Temporal synchronization: adjusts MERRA-2 (-30 minutes)
  - Merges datasets by timestamp
  - Unit conversions:
    - Temperature: Kelvin → Celsius (`TLML - 273.15`)
    - Wind speed: m/s → km/h (`SPEEDLML * 3.6`)
  - Local timezone application based on lat/lon
  - Duplicate column cleanup

#### **`modelos.py`**

**Main Function**:

  - Implements **5 independent Prophet models**:
    - Temperature (`TLML`)
    - Humidity (`QLML`) 
    - Wind speed (`SPEEDLML`)
    - Precipitation (`PRECTOTCORR`)
    - Water vapor (`TQV`)
  - Loads and saves global Prophet models in PostgreSQL (`modelos_treinados` table)
  - Loads and saves forecasts in PostgreSQL (`previsoes` table)

**Database Functions:**
- `save_model(tipo, model_pickle)`: Saves a global Prophet model by type in the database.
- `load_model(tipo)`: Loads a global Prophet model by type from the database.
- `save_forecast(lat, lon, date, forecast_json)`: Saves a forecast for a location and date.
- `load_forecast(lat, lon, date)`: Loads a forecast for a location and date.
  
  **Prophet Configuration**:
  ```python
  Prophet(
      interval_width=0.95,           # 95% confidence interval
      seasonality_mode='multiplicative',
      daily_seasonality=True,        # Daily patterns
      weekly_seasonality=True,       # Weekly patterns
      yearly_seasonality=True        # Annual patterns
  )
  ```

  **Custom Seasonalities**:
  - Monthly: 30.5 days period, fourier_order=5
  - Daily: 24 hours period, fourier_order=10

  **Forecast Horizon**: 2920 periods (≈4 months hourly)

#### **`utils/LatLonToTimeZone.py`**

- **`colect_timezone(lat, lon)`**
  - Determines timezone based on geographic coordinates
  - Returns temporal offset as timedelta
  - Used for timestamp localization

### **🚀 Production Server**

**`run.py`** - Waitress Configuration:
```python
serve(
    app,
    host='127.0.0.1',
    port=8000,
    threads=8,                    # Concurrency
    channel_timeout=12000         # 20min timeout (long operations)
)
```