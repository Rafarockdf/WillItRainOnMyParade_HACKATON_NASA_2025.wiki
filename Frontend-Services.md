### **🔧 Frontend Services**

#### **`locationService.ts`**

**Main Function**:
```typescript
async function geocodeAddress(input: GeocodeInput): Promise<GeocodeResult>
```

**Types**:
```typescript
interface GeocodeInput {
  cidade?: string;
  pais?: string;
  numero?: string;
  rua?: string;  
  codigoPostal?: string;
  rawAddress?: string;
}

interface GeocodeResult {
  address: string;
  formattedAddress?: string;
  lat?: number;
  lng?: number;
  raw: GeocodeAPIResult;
}
```

**Features**:
- **DistanceMatrix Integration**: External API for geocoding
- **Smart construction**: Addresses from components
- **Fallbacks**: rawAddress when components insufficient
- **Validation**: Required status and coordinates

---