# 🚀 OnboardFlow - Customer Onboarding & Implementation SaaS Platform

[![CI/CD Pipeline](https://github.com/SasiniSiriwardhana/onboard-flow/actions/workflows/ci-cd.yml/badge.svg)](https://github.com/SasiniSiriwardhana/onboard-flow/actions/workflows/ci-cd.yml)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.110.0-009688.svg?logo=fastapi)](https://fastapi.tiangolo.com)
[![Python](https://img.shields.io/badge/Python-3.11-blue.svg?logo=python)](https://python.org)
[![Oracle Database](https://img.shields.io/badge/Database-Oracle%20XE%20Thin%20Mode-F80000.svg?logo=oracle)](https://www.oracle.com/database/)
[![Flask](https://img.shields.io/badge/Frontend-Flask%20Templates-000000.svg?logo=flask)](https://flask.palletsprojects.com/)
[![Tailwind CSS + DaisyUI](https://img.shields.io/badge/Styling-Tailwind%20%2B%20DaisyUI-38B2AC.svg?logo=tailwind-css)](https://daisyui.com/)
[![HTMX + Alpine.js](https://img.shields.io/badge/Reactive-HTMX%20%2B%20Alpine.js-336699.svg)](https://htmx.org/)

OnboardFlow is an enterprise-grade Customer Onboarding & SaaS Implementation Management System designed to accelerate customer time-to-value, automate milestone tracking, streamline multi-party compliance signoffs, and provide real-time executive visibility into project velocity.

---

## 🏛️ System Architecture

```
                                    +-----------------------------------------+
                                    |         User Browser / Client           |
                                    |  (Tailwind CSS + DaisyUI + Alpine.js)   |
                                    +--------------------+--------------------+
                                                         |
                                                  HTMX / Fetch
                                                         |
                                                         v
                                    +-----------------------------------------+
                                    |         Flask Frontend Layer            |
                                    |        (Port 5000 - Jinja SSR)          |
                                    +--------------------+--------------------+
                                                         |
                                                  Async REST API
                                                         |
                                                         v
                                    +-----------------------------------------+
                                    |         FastAPI Backend Engine          |
                                    |       (Port 8000 - Python 3.11)         |
                                    +--------------------+--------------------+
                                                         |
                                               SQLAlchemy ORM + Thin
                                                         |
                                                         v
                                    +-----------------------------------------+
                                    |         Oracle Database (XE)            |
                                    |     (Port 1521 - Relational Engine)     |
                                    +-----------------------------------------+
```
---
## Key Features
- **Separate Admin & Client Portals**: Role-based authentication (`/admin/login` and `/login`) with scoped data access.
- **Admin Overview**: Track project-by-project progress across all clients, manage onboarding workflows, and update task statuses.
- **Client Portal (View-Only)**: Clients can view their own project progress, create new projects, and submit new requirements/tasks without editing existing milestones.
- **Task Management**: Kanban & Table views with priority and project filtering.
- **Documents & Reports**: File management and onboarding progress analytics.
---
## Screenshots
### 1. Login (Admin & Client Portals)
<img width="1917" height="912" alt="Screenshot 2026-12-16 224737" src="https://github.com/user-attachments/assets/9d0e0e29-6abb-4c97-993d-1224cac65ae4" />

### 2. Dashboard
<img width="1917" height="925" alt="Screenshot 2026-12-16 224811" src="https://github.com/user-attachments/assets/21d0efd2-3cf9-44c4-8fbe-2d23cbfabc6b" />

### 3. Client Registration
<img width="1917" height="918" alt="Screenshot 2026-12-16 224909" src="https://github.com/user-attachments/assets/c1f68f6a-c24e-4b0c-bc5e-9aea6463d0ba" />

### 4. Task Management
<img width="1905" height="921" alt="Screenshot 2026-12-16 225009" src="https://github.com/user-attachments/assets/2d70f563-5cf5-4a1d-903e-25ca7c92c031" />

### 5. Documents
<img width="1917" height="916" alt="Screenshot 2026-12-16 225050" src="https://github.com/user-attachments/assets/021f3b94-2437-4bac-a4dc-d74887ebf1fd" />

### 6. Reports
<img width="1917" height="917" alt="Screenshot 2026-12-16 225111" src="https://github.com/user-attachments/assets/7d35f2ad-a954-4e80-a928-8382b2d720f5" />

### 7. Backend API Documentation (Swagger UI)
<img width="1912" height="915" alt="Screenshot 2026-12-16 225721" src="https://github.com/user-attachments/assets/84f320b6-fbe0-4c67-8592-dba9ca960907" />

---
## Quick Start
```bash
# Activate virtual environment
.\venv\Scripts\activate
# Run both Backend (port 8000) and Frontend (port 5000)
python run.py --all

  

  
Client Portal: http://localhost:5000/login

  
Admin Portal: http://localhost:5000/admin/login

  
API Docs: http://localhost:8000/docs

# 5. Merge Phase 9 (Testing & Deployment)
git merge feature/testing-deployment -m "Merge branch 'feature/testing-deployment' into main"
git push origin main
```

---


