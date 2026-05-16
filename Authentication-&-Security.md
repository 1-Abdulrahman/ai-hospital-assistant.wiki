Auth is implemented in:

```
company/backend/app/core/security.py
company/backend/app/api/routes/auth.py
```

---

## Passwords
- Passwords are **hashed with bcrypt**
- Verification uses `passlib`

---

## JWT Access Tokens

Tokens include:

- `sub` (user id)
- `tenantId`
- `email`
- `role`
- `iat`, `exp`

JWT configuration comes from env:

- `JWT_SECRET`
- `JWT_ALG`
- `JWT_ACCESS_TOKEN_TTL_SECONDS`

---

## Login Flow

`POST /auth/login`:

1) Resolve user
2) Validate password
3) Issue JWT token
4) Respond with token + tenant + role

---

## Token Validation
JWT decoding throws custom errors:

- `TOKEN_EXPIRED`
- `INVALID_TOKEN`

---

## Rate Limiting / CORS
- CORS is enabled for hospital + portal origins
- Correlation IDs and headers are enforced

---

## Key Files
- `core/security.py`
- `api/routes/auth.py`