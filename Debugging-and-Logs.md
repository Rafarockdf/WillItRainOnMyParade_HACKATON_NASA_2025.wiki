### **Python API Logs**

```python
# routes.py
print('Success')  
print(date, lon, lat)  
print('Entered...')
print('Success without model')
print('Success with model') 

# modelos.py
print('entered')
print(df_completed.head(1))
print('Step1', 'Step2', ..., 'Success1', 'Success2', 'Success3')
print("Starting model training...")
print("Training completed!")
print("Making predictions...")
print("Predictions generated!")
```

### **Next.js API Logs**

```typescript
// geocode/route.ts
console.log("[POST /api/geocode]");
console.error("POST /api/geocode error:", e);

// forecast/route.ts  
console.log('[POST /api/forecast] request-id:', h.get('x-request-id'));
console.warn('FORECAST_API_BASE_URL missing. Returning MOCK fallback.');
console.log('[forecast-proxy] base="' + base + '" finalUrl="' + url.toString() + '"');

// ai/explain-weather/route.ts
console.error("❌ Groq Error:", errorText);
console.error("Internal error:", error);
```

### **Frontend Debug**

```typescript
// locationService.ts
console.log("[geocodeAddress] status:", data.status, "items:", candidates.length, "lat?", lat, "lng?", lng);

// ForecastForm.tsx  
// Auto-save to sessionStorage with silent try/catch

// forecast/page.tsx
// Type validation with isStoredEventData()