### **Python API**

- **Timeout**: 20 minutes for long operations
- **Concurrency**: 8 Waitress threads + 5 ThreadPoolExecutor workers
- **Cache**: Not implemented (future: Redis)
- **ML Horizon**: 2920 hourly periods (≈4 months)
- **Database Optimization**: Prophet models and forecasts are stored and loaded directly from PostgreSQL, reducing redundant computation and improving scalability.
### **Next.js Frontend**

- **Bundle Size**: Optimized with Tree Shaking
- **Images**: Next.js Image Optimization
- **Caching**: 
  - API Routes: `cache: "no-store"`
  - SessionStorage: Auto-save debounced 300ms
- **Loading States**: Skeleton screens for UX

### **External APIs**

- **NASA Giovanni**: Rate limit via ThreadPoolExecutor
- **DistanceMatrix**: Pay-per-request
- **Groq**: Token-based billing

---