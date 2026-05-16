The repo is organized as a multi‑service system.

```
ai-hospital-assistant/
├── company/
│   ├── backend/        # FastAPI backend + NLP
│   └── portal-ui/      # Company admin portal (React)
├── hospital/
│   └── ui/             # Hospital-facing UI (React)
├── docs/
├── tools/
└── README.md
```

## Core Services

- **Backend API**: FastAPI app (company/backend)
- **Hospital UI**: Vite + React app (hospital/ui)
- **Company Portal UI**: Vite + React app (company/portal-ui)
- **FHIR Server**: HAPI FHIR (Docker service)
- **MailHog**: local email testing service

---

## Runtime Ports

| Service | Port |
|--------|------|
| Backend API | 8000 |
| Hospital UI | 3000 |
| Company Portal UI | 3001 |
| FHIR | 8080 |
| MailHog UI | 8025 |