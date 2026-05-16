Database models live in:

```
company/backend/app/db/models.py
```

The backend uses **SQLAlchemy** ORM.

---

## Tables

### `tenants`
Represents top‑level organizations.

- `id` (string)
- `name`

---

### `portal_users`
Portal users (company_admin / tenant_admin).

- `id`
- `tenant_id`
- `email`
- `password_hash`
- `role`
- `is_active`

---

### `otp_records`
OTP verification records for patient authentication.

- `id`
- `tenant_id`
- `session_id`
- `patient_key_hash`
- `email`
- `otp_hash`
- `expires_at`
- `attempts`
- `verified`

---

### `events`
Audit trail of system actions.

- `id`
- `ts_utc`
- `tenant_id`
- `session_id`
- `correlation_id`
- `actor_type`
- `event_type`
- `outcome`
- `reason_code`
- `payload_json`

---

### `idempotency_keys`
Prevents duplicate writes (booking).

- `key`
- `tenant_id`
- `session_id`
- `request_hash`
- `result_json`

---

### `assistant_sessions`
Tracks conversational state of AI assistant.

Contains:
- selection states
- continuity of care
- renewal context
- clarification flow
- timestamps

---

## Seeding
`company/backend/app/db/seed.py`  
Used to seed demo tenants and portal users.