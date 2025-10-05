
### **Authentication**

- NASA Giovanni: Server-side Bearer Token
- DistanceMatrix: Server-side API Key
- Groq: Server-side API Key
- **No** credentials exposed in frontend

### **Validation**

- **Backend**: Python type validation + try/catch
- **Frontend**: Zod schema + zodResolver
- **API Routes**: Payload validation + status codes

### **CORS**

- Next.js API Routes: Same-origin automatically
- Python Flask: Not configured (localhost only)

---