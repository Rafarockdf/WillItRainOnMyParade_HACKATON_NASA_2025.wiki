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