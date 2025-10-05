## 🐍 API Python (Backend)

### **📍 Estrutura do Projeto**

```
data/
├── app/
│   ├── __init__.py                     # Factory pattern Flask app
│   ├── config.py                       # Configurações principais
│   ├── config_env.py                   # Variáveis de ambiente
│   ├── mapeamento_pontos_coletaveis.py # Mapeamento de variáveis NASA
│   ├── api/
│   │   └── routes.py                   # Endpoints da API
│   ├── services/
│   │   ├── collect_api_giovanni.py     # Coleta dados NASA Giovanni
│   │   ├── transform.py                # Transformação de dados
│   │   ├── modelos.py                  # Modelos Prophet ML
│   │   └── load.py                     # Carregamento para BD (futuro)
│   └── utils/
│       ├── LatLonToTimeZone.py         # Conversão timezone
│       └── collect_last_date_last_update_giovanni.py
├── run.py                              # Servidor de produção
└── api/
    └── api_dados_nasa.py               # Legado
```

### **🌐 Rotas da API Python**

#### **POST `/collect`**

**Descrição**: Endpoint principal que executa toda a pipeline de dados meteorológicos.

**Payload**:
```json
{
  "lat": -23.5505,
  "lon": -46.6333,
  "datetime": "2024-05-01 18:00:00"
}
```

**Parâmetros**:
- `lat` (float): Latitude da localização
- `lon` (float): Longitude da localização  
- `datetime` (string): Data/hora do evento no formato "YYYY-MM-DD HH:MM:SS"

**Pipeline de Processamento**:
1. **Coleta de Dados**: Busca variáveis MERRA-2 da NASA Giovanni
2. **Transformação**: Processa e normaliza os dados coletados
3. **Modelagem**: Aplica modelo Prophet para previsão temporal
4. **Resposta**: Retorna previsão estruturada em JSON

**Variáveis NASA Coletadas**:

| **Lista 1 (MERRA)**                | **Lista 2 (MERRA-2)**              |
|------------------------------------|-------------------------------------|
| `M2I1NXLFO_5_12_4_QLML`           | `M2T1NXFLX_5_12_4_PRECTOTCORR`     |
| `M2I1NXLFO_5_12_4_TLML`           | `M2T1NXSLV_5_12_4_TQV`             |
| `M2I1NXLFO_5_12_4_SPEEDLML`       |                                     |

**Resposta Estruturada**:
```json
{
  "message": "Data processed successfully!",
  "parameters_received": {
    "lat": -23.5505,
    "lon": -46.6333,
    "time_start": "2024-05-01 18:00:00"
  },
  "data": {
    "location": { "lat": -23.5505, "lon": -46.6333 },
    "timestamp": "2024-05-01 18:00:00",
    "forecast": {
      "temperature": {
        "predicted": 25.3,
        "interval_90": [22.1, 28.5],
        "series": {
          "timestamp": ["2024-05-01 00:00:00", "..."],
          "values": [24.2, 24.8, 25.3, 25.9, 26.1]
        }
      },
      "humidity": {
        "predicted": 0.65,
        "interval_90": [0.55, 0.75],
        "series": { /* ... */ }
      },
      "wind_speed": {
        "predicted": 12.5,
        "interval_90": [8.2, 18.3],
        "series": { /* ... */ }
      },
      "rain": {
        "predicted": 0.002,
        "interval_90": [0.0, 0.008],
        "series": { /* ... */ }
      },
      "water_vapor": {
        "predicted": 28.7,
        "interval_90": [20.1, 35.2],
        "series": { /* ... */ }
      }
    }
  }
}
```

**Códigos de Status**:
- `200`: Sucesso na previsão
- `400`: Dados inválidos no payload
- `500`: Erro interno de processamento