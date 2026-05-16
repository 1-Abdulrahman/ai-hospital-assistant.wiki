There are two docker-compose stacks:

## 1) Company stack (`company/docker-compose.yml`)
- **backend** (FastAPI)
- **portal-ui** (Vite + React)
- **mailhog** (SMTP + inbox UI)

## 2) Hospital stack (`hospital/docker-compose.yml`)
- **hospital-ui** (Vite + React)
- **fhir** (HAPI FHIR)

---

## GPU / NLP support
The backend container reserves GPU resources for NLP when available.

---

## Recommended startup
Use the provided script:

```bash
./tools/start_backend_local_with_docker_hospital_portal.sh
```

This orchestrates:
- FHIR and MailHog containers
- Hospital UI + Portal UI
- Backend migrations and uvicorn