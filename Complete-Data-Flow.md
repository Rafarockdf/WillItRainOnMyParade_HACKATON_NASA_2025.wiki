## 🔄 Complete Data Flow

### **1. Form Submission**

```
[ForecastForm] 
    → Zod validation 
    → POST /api/geocode 
    → sessionStorage.eventData
    → POST /api/forecast 
    → sessionStorage.forecastData
    → navigate("/forecast")
```

### **2. Backend Processing**

```
[Next.js /api/forecast] 
    → POST Python-API/collect
        → colect_variables() [NASA Giovanni]
        → transform() [normalization]
        → modelo() [Prophet ML]
    → JSON response
```

### **3. Results Visualization**

```
[/forecast page]
    → load sessionStorage
    → MetricSelector interaction
    → DetailedMetric display  
    → AI explanation (optional)
    → CSV download (optional)
        → Confirmation modal
        → POST /api/download
        → File generation & download
    → MiniSparkline charts
```