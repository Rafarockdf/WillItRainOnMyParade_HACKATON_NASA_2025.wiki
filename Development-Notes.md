### **Architectural Decisions**

1. **Backend/Frontend Separation**: Allows independent scalability
2. **Next.js API Routes**: Proxy pattern for credential security
3. **SessionStorage**: Temporary, non-persistent data
4. **Prophet ML**: Robust for meteorological time series
5. **Tailwind CSS**: Utility-first for rapid development
6. **TypeScript**: Type safety throughout application

### **Trade-offs**

- **Performance vs Simplicity**: Prophet single-threaded, but reliable
- **Mock vs Real Data**: Fallback ensures always functional demonstration
- **Client State vs Server State**: SessionStorage for rapid prototyping
- **CSS Variables vs Tailwind**: Hybrid for thematic flexibility

### **Conventions**

- **Naming**: camelCase (JS/TS), snake_case (Python), kebab-case (CSS)
- **Commits**: Conventional Commits
- **Components**: PascalCase with JSDoc
- **APIs**: RESTful with standard JSON response

---

*Documentation for NASA Hackathon 2025 - Will It Rain On My Parade? 🌦️*