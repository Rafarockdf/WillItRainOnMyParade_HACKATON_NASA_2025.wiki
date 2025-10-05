### **🧩 React Components**

#### **`ForecastForm.tsx`**

**Props**:
```typescript
interface ForecastFormProps {
  onSuccess?: (data: EventDataStored) => void;
  className?: string;
  compact?: boolean;
}
```

**Features**:
- **Validation**: Zod schema with zodResolver
- **Progress tracking**: 8 fields with visual bar
- **Auto-save**: Debounced (300ms) to sessionStorage
- **Smart fields**:
  - ZIP with automatic mask
  - Date/time with validators
  - Inputs with contextual icons
- **Visual states**: Idle, Error, Success per field
- **Helper buttons**: Clear, Sample data
- **Submit flow**: Geocode → Forecast → Navigation

**Validation Schema** (`_schemas/auth-schema.ts`):
```typescript
export const signUpSchema = z.object({
  cidade: z.string().min(1, "City required"),
  rua: z.string().min(1, "Street required"), 
  numero: z.string().min(1, "Number required"),
  cep: z.string().regex(/^\d{5}-?\d{3}$/, "Invalid ZIP"),
  pais: z.string().min(1, "Country required"),
  estado: z.string().min(1, "State required"),
  date: z.string().min(1, "Date required"),
  hour: z.string().regex(/^([01]?[0-9]|2[0-3]):[0-5][0-9]$/, "Invalid time")
});
```

#### **`MetricSelector.tsx`**

**Props**:
```typescript
interface MetricSelectorProps {
  metrics: Record<string, any>;
  current: string | null;
  onSelect: (metric: string) => void;
}
```

**Features**:
- **Interactive pills** for metric selection
- **Contextual icons** by metric type
- **Visual states**:
  - Active: blue with white text
  - Inactive: gray with hover effects
- **Dark mode**: Tailwind classes with `!important`
- **Configuration**: Icons and labels via `metricsConfig.tsx`

**Design System**:
```css
/* Active Button */
!bg-blue-600 !text-white !border-blue-600 shadow 
dark:!bg-blue-500 dark:!border-blue-500

/* Inactive Button */  
!bg-gray-100 !border-gray-200 !text-gray-700 
dark:!bg-gray-700 dark:!border-gray-600 dark:!text-gray-200
```

#### **`DetailedMetric.tsx`**

**Props**:
```typescript
interface DetailedMetricProps {
  name: string;
  metric: {
    predicted: number;
    interval_90: [number, number];
    unit?: string;
    series?: number[] | { timestamp: string[], values: number[] };
  };
}
```

**Features**:
- **Main statistics**: Prediction, confidence interval, unit
- **Responsive grid**: Organized statistics
- **Smart formatting**: Numbers with appropriate precision
- **Visual indicators**: Cards with thematic colors

#### **`MiniSparkline.tsx`**

**Props**:
```typescript
interface MiniSparklineProps {
  values: number[];
  width?: number;
  height?: number;
  color?: string;
}
```

**Features**:
- **SVG Polyline**: Lightweight and responsive rendering
- **Auto normalization**: Scales to container height
- **Gradient**: Configurable colored stroke
- **Responsive**: Adapts to parent container

#### **Base UI Components**

**`Card.tsx`**:
```typescript
interface CardProps {
  title?: string;
  footer?: string;
  children: React.ReactNode;
  className?: string;
}
```

**`Badge.tsx`**:
```typescript
interface BadgeProps {
  children: React.ReactNode;
  tone?: 'default' | 'info' | 'success' | 'warning' | 'danger';
  className?: string;
}
```

**`AnimatedButton.tsx`**:
```typescript
interface AnimatedButtonProps {
  label: string;
  disabled?: boolean;
  onAction: () => Promise<void>;
}
```

### **🎨 Theme System**

#### **`ThemeProvider.tsx`**

**Features**:
- **Dual mode**: data-theme attribute + dark class
- **Persistence**: localStorage with system fallback
- **Tailwind sync**: Applies `dark` class for compatibility
- **Toggle button**: Integrated UI in navbar

**States**:
- `null`: Auto (system)
- `"light"`: Forced light theme
- `"dark"`: Forced dark theme

#### **`globals.css`** - Design System

**CSS Variables** (themes):
```css
[data-theme="light"] {
  --background: #ffffff;
  --foreground: #000000;
  --background-secondary: #f2f2f2;
  --accent: #3B82F6;
  --border: #E5E7EB;
}

[data-theme="dark"] {
  --background: #111315;
  --foreground: #ECEDEE;
  --background-secondary: #1B1F22;
  --accent: #3B82F6;
  --border: #242A30;
}
```

**CSS Components**:
- `.card`: Containers with hover effects
- `.btn-primary` / `.btn-outline`: Standardized buttons
- `.badge-*`: Status indicators
- Skeleton loading animations
- Custom scrollbar

**Tailwind Config**:
```javascript
{
  darkMode: ['class', '[data-theme="dark"]'],
  // Dual support: class + data-theme
}
```