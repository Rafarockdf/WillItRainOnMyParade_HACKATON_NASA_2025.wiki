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

## 📊 Types and Interfaces

### **Forecast Types** (`types/forecast.ts`)

```typescript
interface RawForecastAPIResponse {
  data: {
    forecast: Record<string, {
      predicted: number;
      interval_90: [number, number];
      series?: number[] | SeriesObject;
      unit?: string;
    }>;
    location: { lat: number; lon: number };
    timestamp: string;
  };
  status?: string;
}

interface NormalizedForecast {
  metrics: Record<string, MetricData>;
  location: { lat: number; lon: number };
  timestamp: string;
}

interface MetricData {
  predicted: number;
  interval_90: [number, number];
  unit?: string;
  series?: number[];
}
```

### **Form Types**

```typescript
interface EventDataStored {
  form: {
    cidade: string;
    rua: string;
    numero: string;
    cep: string;
    pais: string;
    estado: string;
    date: string;
    hour: string;
  };
  location?: {
    lat?: number;
    lng?: number;
    formattedAddress?: string;
  };
  savedAt: number;
}
```

---

## ⚙️ Configuration and Environment

### **Python (.env)**

```env
# NASA Giovanni API
GIOVANNI_TOKEN=your_nasa_token_here

# Timezone API (if used)
TIMEZONE_API_KEY=your_timezone_key
```

### **Next.js (.env.local)**

```env
# Geocoding
DISTANCE_MATRIX_KEY=your_distancematrix_key

# Forecast API
FORECAST_API_BASE_URL=http://127.0.0.1:8000/collect

# AI Explanations  
GROQ_API_KEY=your_groq_key
GROQ_BASE_URL=https://api.groq.com/openai/v1
GROQ_MODEL=llama-3.1-70b-versatile
```

---

## 🚀 Deploy and Execution

### **Python API**

```bash
cd data/
python run.py
# Server: http://127.0.0.1:8000
# Timeout: 20 minutes
# Threads: 8
```

### **Next.js Frontend**

```bash
cd web/app/
npm install
npm run dev
# Development: http://localhost:3000

npm run build && npm start  
# Production: http://localhost:3000
```

### **Python Dependencies**

```
Flask
pandas
requests
concurrent.futures
tqdm
prophet
waitress
```

### **Next.js Dependencies**

```json
{
  "dependencies": {
    "next": "^14.0.0",
    "react": "^18.0.0",
    "react-hook-form": "^7.0.0",
    "@hookform/resolvers": "^3.0.0",
    "zod": "^3.0.0",
    "lucide-react": "^0.200.0",
    "clsx": "^2.0.0",
    "tailwindcss": "^3.0.0"
  }
}
```
