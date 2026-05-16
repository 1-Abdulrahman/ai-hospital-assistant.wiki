Backend routes are defined in:

```
company/backend/app/api/routes/
```

Routers are registered in:

```
company/backend/app/main.py
```

---

## Routers

### Health
- `/health`

### Auth
- `/auth/login`

### OTP
- OTP generation + verification workflows

### Scheduling
- list slots
- book appointments

### Chat
Chat orchestration endpoints for the hospital assistant:

- `/chat/message`
- `/chat/direct/start`
- `/chat/renewal/request`
- `/chat/reset`
- `/chat/selection`
- `/chat/continuity/identify`
- `/chat/confirm`
- `/chat/renewal/identify`

### Portal
Portal-specific endpoints for admin workflows.

---

## Response style
Most endpoints return JSON objects with:

- `ok`
- `reasonCode`
- `message`
- domain payload

Errors are standardized with:

- `message`
- `reasonCode`
- optional `details`