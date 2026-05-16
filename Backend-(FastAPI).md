The backend lives in:

```
company/backend/
```

Key entrypoint:
```
company/backend/app/main.py
```

## Features

- Authentication
- Scheduling
- Chat / NLP inference
- Integrations & FHIR
- Portal endpoints

## Routers registered
The backend includes the following routers:

- `health`
- `integrations`
- `auth`
- `portal`
- `otp`
- `scheduling`
- `chat`

These are mounted in `app/main.py`.

---

## Project layout (backend)

- `app/api/routes/*` → REST endpoints
- `app/modules/*` → core modules (NLP, integrations, FHIR, etc.)
- `app/db/*` → database models & seeding
- `app/services/*` → internal services

---

## Running tests

```bash
cd company/backend
source .venv/bin/activate
pytest
```