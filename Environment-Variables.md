The backend environment template is:

```
company/.env.example
```

Key values:

- `HOSPITAL_ORIGIN` (default `http://localhost:3000`)
- `PORTAL_ORIGIN` (default `http://localhost:3001`)
- `DATABASE_URL` (SQLite default)
- `JWT_SECRET`, `JWT_ALG`, `JWT_ACCESS_TOKEN_TTL_SECONDS`
- `OTP_SECRET`, `OTP_TTL_SECONDS`, `OTP_MAX_ATTEMPTS`
- `FHIR_BASE_URL` + timeouts
- SMTP settings for MailHog
- `APP_NAME`, `APP_VERSION`, `APP_ENV`
- Demo admin passwords

---

## Notes
- Copy `company/.env.example` into `company/backend/.env` for local use.
- Adjust values if you run services on different ports.