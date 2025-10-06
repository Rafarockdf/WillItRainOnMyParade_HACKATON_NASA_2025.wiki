## ⚙️ Configuration and Environment

### **Python (.env)**

```env
# NASA Giovanni API
GIOVANNI_TOKEN=your_nasa_token_here

# Timezone API (if used)
TIMEZONE_API_KEY=your_timezone_key

# Database (PostgreSQL)
DB_HOST=your_db_host
DB_PORT=your_db_port
DB_NAME=your_db_name
DB_USER=your_db_user
DB_PASSWORD=your_db_password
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