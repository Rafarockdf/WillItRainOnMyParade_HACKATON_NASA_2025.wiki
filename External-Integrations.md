### **NASA Giovanni API**

**Endpoint**: `https://api.giovanni.earthdata.nasa.gov/timeseries`

**Authentication**: Bearer Token (configured in `config_env.py`)

**Parameters**:
- `data`: MERRA-2 variable ID
- `location`: `[lat,lon]` 
- `time`: `start/end` (ISO format)

**Rate Limits**: Configured with ThreadPoolExecutor (max 5 workers)

### **DistanceMatrix API**

**Endpoint**: `https://api.distancematrix.ai/maps/api/geocode/json`

**Authentication**: API Key in query param

**Usage**: Address → geographic coordinates conversion

### **Groq API (LLama)**

**Endpoint**: `https://api.groq.com/openai/v1/chat/completions`

**Model**: `llama-3.1-70b-versatile`

**Usage**: Weather explanations generation in natural language

---

