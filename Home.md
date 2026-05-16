# AI Hospital Assistant Wiki

Welcome to **AI Hospital Assistant** — an end‑to‑end AI‑assisted healthcare platform that includes:

- **Hospital UI** for clinicians and staff  
- **Company Portal UI** for administrative users  
- **FastAPI Backend** with NLP + FHIR integration  

This wiki is for **users and developers** and covers setup, architecture, workflows, and key modules.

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