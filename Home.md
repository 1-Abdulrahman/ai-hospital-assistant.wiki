# AI Hospital Assistant Wiki

Welcome to the **AI Hospital Assistant** wiki — an end‑to‑end AI‑assisted healthcare platform that includes:

- **Hospital UI** for clinicians and staff
- **Company Portal UI** for administrative users
- **Backend API (FastAPI)** with AI/NLP features and FHIR integration

This repository is a **multi‑service system** with **Docker‑first** workflows.

## Quick Links
- Getting Started
- Architecture Overview
- Services & Ports
- Environment Variables
- Backend (FastAPI)
- Hospital UI
- Company Portal UI
- Developer Workflow & Scripts

---

## System Components (High Level)

- **Backend API** (FastAPI) with authentication, scheduling, chat, and integrations
- **FHIR Server** (HAPI FHIR)
- **MailHog** for email testing
- **Hospital UI** (Vite + React)
- **Company Portal UI** (Vite + React)

---

## Local Service URLs

| Service | URL |
|--------|-----|
| Backend API | http://localhost:8000 |
| Hospital UI | http://localhost:3000 |
| Company Portal UI | http://localhost:3001 |
| FHIR Server | http://localhost:8080/fhir/metadata |
| MailHog UI | http://localhost:8025 |