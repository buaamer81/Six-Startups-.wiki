quanthawk-backend/
│
├─ app/
│  ├─ __init__.py
│  ├─ main.py            # FastAPI app + routers
│  ├─ config.py          # Settings (API keys, etc.)
│  ├─ schemas.py         # Pydantic models
│  ├─ models.py          # (DB models later, stub for now)
│  ├─ services/
│  │   ├─ __init__.py
│  │   ├─ risk.py        # Risk & position sizing
│  │   ├─ signals.py     # Signal engine (stub, rule-based)
│  │   ├─ broker.py      # Broker execution wrapper (stub)
│  └─ routers/
│      ├─ __init__.py
│      ├─ signals.py     # /signals endpoints
│      ├─ risk.py        # /risk endpoints
│      └─ orders.py      # /orders endpoints
│
├─ .env                  # Your secrets (not committed)
├─ requirements.txt
└─ README.md
