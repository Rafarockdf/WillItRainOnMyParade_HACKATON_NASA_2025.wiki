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

---