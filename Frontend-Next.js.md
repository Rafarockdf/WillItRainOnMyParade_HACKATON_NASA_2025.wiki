### **📂 Frontend Structure**

```
web/app/src/
├── app/                          # App Router Next.js 14
│   ├── page.tsx                  # Homepage with form
│   ├── layout.tsx                # Global layout
│   ├── globals.css               # Global styles and themes
│   ├── forecast/
│   │   └── page.tsx              # Results page
│   ├── about/
│   │   ├── page.tsx              # About page
│   │   └── contact/
│   │       └── page.tsx          # Contact page
│   └── api/                      # Next.js API Routes
│       ├── geocode/
│       │   └── route.ts          # Geocoding
│       ├── forecast/
│       │   └── route.ts          # Proxy to Python API
│       ├── download/
│       │   └── route.ts          # CSV download generation
│       └── ai/
│           └── explain-weather/
│               └── route.ts      # AI explanations
├── components/                   # React Components
│   ├── ForecastForm.tsx          # Main form
│   ├── Navbar.tsx                # Navigation
│   ├── AnimatedButton.tsx        # Animated button
│   ├── Chart.tsx                 # Charts
│   ├── WaetherCard.tsx           # Weather cards
│   ├── Skeleton.tsx              # Loading states
│   ├── ui/                       # Base UI components
│   │   ├── Card.tsx              # Card wrapper
│   │   └── Badge.tsx             # Badges
│   └── forecast/                 # Specific components
│       ├── MetricSelector.tsx    # Metrics selector
│       ├── DetailedMetric.tsx    # Detailed display
│       ├── MiniSparkline.tsx     # Mini chart
│       └── metricsConfig.tsx     # Metrics configuration
├── services/
│   └── locationService.ts        # Geocoding service
├── lib/
│   ├── cx.ts                     # CSS classes utility
│   └── buildWeatherPrompt.ts     # AI prompt construction
├── provider/
│   └── ThemeProvider.tsx         # Theme management
└── types/
    └── forecast.ts               # TypeScript typings
```

### **🛣️ Next.js Routes (App Router)**

#### **`/` (Homepage)**

**Component**: `app/page.tsx`

**Features**:
- **Animated hero section** with scroll reveal
- **Inline form** that appears progressively
- **Smooth transitions** between states
- **Auto-scroll** to form

**States**:
- Initial: Hero visible, form hidden
- Scroll: Hero fade out, form fade in
- Filling: Real-time progress bar

#### **`/forecast` (Results)**

**Component**: `app/forecast/page.tsx`

**Features**:
- **Loading states** with skeletons
- **Interactive metrics selector**
- **Detailed visualization** by metric
- **AI explanations** with toggle show/hide
- **CSV data download** with confirmation modal
- **Temporal charts** (Using Plotly.js)
- **Informative badges** (location, date, source)

**Data Used**:
- `sessionStorage.eventData`: Event information
- `sessionStorage.forecastData`: Forecast data

**Download Feature**:
The forecast page includes a centralized CSV download functionality that combines NASA metadata with forecast predictions:

**Download Flow**:
1. User clicks the "Download CSV" button (centrally positioned)
2. Confirmation modal appears with detailed information about file contents
3. User can review what will be downloaded:
   - NASA variables data (MERRA-2)
   - Weather forecasts for the event
   - Location and date information
   - Confidence metrics and intervals
4. User chooses "Cancel" or "Download CSV"
5. On confirmation, file is generated and downloaded automatically

**File Contents**:
- **NASA Variables**: Complete metadata from `info.csv` including variable codes, descriptions, units, and data source links
- **Forecast Data**: All meteorological predictions with confidence intervals
- **Event Details**: Location coordinates, formatted address, and event timing
- **Format**: CSV with estimated size of 10-50 KB

**Technical Implementation**:
```typescript
const handleDownload = () => {
  setShowDownloadModal(true); // Show confirmation modal
};

const handleDownloadConfirm = async () => {
  // Fetch data from sessionStorage
  // POST to /api/download route
  // Generate and download CSV file
};
```

**UI Components**:
- **Download Button**: Emerald-themed with download icon, positioned centrally alongside AI explanation button
- **Confirmation Modal**: Dark/light theme compatible modal with backdrop blur
- **Progress States**: Button disabled states and error handling

### **🔌 Next.js API Routes**

#### **`/api/geocode`**

**File**: `app/api/geocode/route.ts`

**Methods**: `GET`, `POST`

**Description**: Converts addresses to geographic coordinates using DistanceMatrix API.

**POST Payload**:
```json
{
  "cidade": "São Paulo",
  "rua": "Avenida Paulista", 
  "numero": "1000",
  "cep": "01310-100",
  "pais": "Brasil",
  "estado": "SP"
}
```

**GET Payload** (query params):
```
?cidade=São Paulo&rua=Avenida Paulista&numero=1000&pais=Brasil
```

**Success Response**:
```json
{
  "lat": -23.5505,
  "lng": -46.6333,
  "address": "Av. Paulista, 1000 - Bela Vista, São Paulo - SP, Brasil"
}
```

**Validations**:
- Minimum input: 2 filled fields (city + country recommended)
- Support for `rawAddress` for complete address
- Field name normalization (cep/postalCode, cidade/city)

**Status Codes**:
- `200`: Successful geocoding
- `404`: Coordinates not found
- `422`: Insufficient data
- `424`: External API failure

#### **`/api/forecast`**

**File**: `app/api/forecast/route.ts`

**Method**: `POST`

**Description**: Smart proxy to Python API with fallback to mock data.

**Payload**:
```json
{
  "lat": -23.5505,
  "lon": -46.6333,        // or "lng"
  "datetime": "2024-05-01 18:00:00"
  // or
  "date": "2024-05-01",
  "hour": "18:00"
}
```

**Fallback Logic**:
1. **Primary**: Attempts Python API (`FORECAST_API_BASE_URL`)
2. **Fallback**: Mock data if API unavailable
3. **Identification**: `source` field indicates origin ("backend" or "mock-*")

**URL Configuration**:
- Automatic endpoint detection (`/collect`, `/forecast`, `/predict`)
- Smart base route concatenation

**Mock Data**:
```json
{
  "data": {
    "forecast": {
      "temperature": { 
        "predicted": 25, 
        "interval_90": [20, 30], 
        "series": [25, 26, 27, 26, 25, 24],
        "unit": "°C" 
      },
      // ... other metrics
    }
  },
  "source": "mock-fallback-backend-error"
}
```

#### **`/api/ai/explain-weather`**

**File**: `app/api/ai/explain-weather/route.ts`

**Method**: `POST`

**Description**: Weather explanations generation via Groq API (Llama).

**Payload**:
```json
{
  "lat": -23.5505,
  "lng": -46.6333,
  "address": "São Paulo, SP",
  "date": "2024-05-01",
  "hour": "18:00"
}
```

**Groq Configuration**:
- **Model**: `llama-3.1-70b-versatile` (configurable)
- **Base URL**: `https://api.groq.com/openai/v1`
- **System Prompt**: "Specialist meteorologist AI"
- **Language**: Explanations in English

**Response**:
```json
{
  "explanation": "Based on the weather data for São Paulo on May 1st at 6 PM, you can expect..."
}
```

**Error Handling**:
- Groq HTTP status propagation
- Detailed logs for debugging
- Fallback to "No AI response"