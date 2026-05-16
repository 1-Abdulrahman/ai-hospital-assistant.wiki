FHIR access is implemented in:

```
company/backend/app/modules/fhir_gateway/
```

The backend talks to a **HAPI FHIR server** (Docker) via an internal client.

---

## FHIR Client Responsibilities

The `FhirClient` provides high‑level helpers for:

- Patient lookup / creation
- Schedule & slot search
- Appointment creation
- Continuity signals
- Medication renewals
- Task creation for refills

---

## Config
FHIR base URL and timeouts are loaded from env:

- `FHIR_BASE_URL`
- `FHIR_TIMEOUT_CONNECT`
- `FHIR_TIMEOUT_READ`

---

## Key Operations

### Patient
- Search by tenant-scoped patient key
- Ensure patient exists (create if missing)
- Attach email if missing

### Scheduling
- Search schedules by tenant + specialty
- Search slots
- Search booked appointments
- Create appointments
- Update slot status (busy/free)

### Medication Renewals
- Read active MedicationRequest bundle
- Create FHIR Task for refill

---

## Error Handling
FHIR errors are translated into domain‑specific reason codes.  
Common reasons:

- `FHIR_UNAVAILABLE`
- `FHIR_TIMEOUT`
- `INVALID_REQUEST`
- `PATIENT_NOT_FOUND`
- `APPOINTMENT_CONFLICT`
- `SLOT_NO_LONGER_AVAILABLE`

---

## Key Modules
- `client.py` — core FHIR client
- `mappers.py` — DTO mapping
- `schemas.py` — DTO definitions
- `seed.py` — demo data seeding