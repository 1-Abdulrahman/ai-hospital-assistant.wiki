This guide follows the repo’s Docker‑first workflow.

## Prerequisites

- Docker + Docker Compose
- Python 3.13
- Node.js 18+ (only if running UI locally outside Docker)

## Large Model Files

This repository uses Git LFS to store large NLP model files.

Before cloning or pulling the repository, install Git LFS:

```bash
sudo apt update
sudo apt install git-lfs -y
git lfs install
```
---

## Quick Start (Docker)

### 1) Clone
```bash
git clone https://github.com/1-Abdulrahman/ai-hospital-assistant.git
cd ai-hospital-assistant
```

### 2) Backend environment
Copy the example file:
```bash
cp company/.env.example company/backend/.env
```

### 3) Create backend venv
```bash
cd company/backend
python3.13 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cd ../..
```

### 4) Start everything
```bash
./tools/start_backend_local_with_docker_hospital_portal.sh
```

This will:
- Start **FHIR** + **MailHog**
- Start **Hospital UI** + **Portal UI**
- Run **DB migrations**
- Run **FastAPI backend** locally with reload

---

## Optional flags

```bash
./tools/start_backend_local_with_docker_hospital_portal.sh --help
```

Common flags:
- `--seed-db` → seed backend DB
- `--seed-fhir` → seed FHIR records
- `--rebuild-hospital-ui` → rebuild hospital UI
- `--portal-mock` → portal UI mock mode
- `--no-hospital-ui` / `--no-portal-ui`