# ResolvePrint ERP

> Modern ERP platform for printer outsourcing companies — built to replace spreadsheets with a scalable, multi-tenant solution.

![Python](https://img.shields.io/badge/Python-3.11-blue?style=flat-square)
![Django](https://img.shields.io/badge/Django-4.2-green?style=flat-square)
![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178C6?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-lightgrey?style=flat-square)

---

## Overview

ResolvePrint is a full-stack ERP system designed specifically for companies that manage printer fleets for corporate clients (outsourcing model). It centralizes contract management, service orders, consumable tracking, technician scheduling, billing, and reporting — all in a single multi-tenant platform.

**Problem it solves:** Most printer outsourcing companies in Brazil still rely on Excel spreadsheets and WhatsApp to manage their operations. ResolvePrint replaces that chaos with a structured, auditable, and scalable system.

---

## Key Features

### 📋 Contract Management
- Create and manage client contracts with SLA definitions
- Track contract start/end dates and renewal alerts
- Associate printer fleets per contract

### 🔧 Service Orders (OS)
- Open, assign, and close service orders
- Link OS to contracts, printers, and technicians
- Track status history and resolution time

### 🖨️ Consumable Tracking
- Monitor toner, drum, and part consumption per printer
- Automated low-stock alerts
- Consumption history and cost analysis per client

### 👨‍🔧 Technician Management
- Register field technicians with skill profiles
- Assign OS based on availability and location
- Track performance and resolution metrics

### 💰 Billing Module
- Generate invoices based on contract terms and consumed resources
- Monthly billing cycle automation
- Export-ready financial reports

### 📊 Analytics Dashboard
- Real-time KPIs: open OS, SLA compliance, monthly revenue
- Charts for consumable spend, technician productivity, client profitability
- Filterable by date range, client, and technician

### 🏢 Multi-Tenant Architecture
- Fully isolated data per company (tenant)
- Single deployment supports multiple outsourcing companies
- Tenant-aware API with scoped authentication

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python 3.11, Django 4.2, Django REST Framework |
| Frontend | React 18, TypeScript, Vite |
| Database | PostgreSQL 15 |
| Cache / Queue | Redis |
| Auth | JWT (SimpleJWT) |
| Containerization | Docker, Docker Compose |
| Reverse Proxy | Nginx |
| Tunnel / Deploy | Cloudflare Tunnels |

---

## Architecture

```
┌─────────────────────────────────────────────┐
│                   Nginx                      │
│         (reverse proxy + static files)       │
└────────────┬────────────────┬───────────────┘
             │                │
     ┌───────▼──────┐  ┌──────▼──────┐
     │  React + TS  │  │  Django API  │
     │   (Vite)     │  │  (DRF + JWT) │
     └──────────────┘  └──────┬───────┘
                              │
              ┌───────────────┼──────────────┐
              │               │              │
       ┌──────▼─────┐  ┌──────▼─────┐  ┌────▼────┐
       │ PostgreSQL  │  │   Redis    │  │Celery   │
       │  (main db) │  │(cache/sess)│  │(tasks)  │
       └────────────┘  └────────────┘  └─────────┘
```

---

## Getting Started

### Prerequisites

- Docker 24+
- Docker Compose v2

### Running locally

```bash
# Clone the repository
git clone https://github.com/yourusername/resolveprint.git
cd resolveprint

# Copy environment variables
cp .env.example .env

# Build and start all services
docker compose up --build

# Run migrations
docker compose exec backend python manage.py migrate

# Create a superuser
docker compose exec backend python manage.py createsuperuser
```

The app will be available at `http://localhost:3000`  
The API will be available at `http://localhost:8000/api/`  
Django Admin at `http://localhost:8000/admin/`

---

## API Overview

The REST API follows standard conventions with JWT authentication.

```
POST   /api/auth/token/          # Obtain JWT token
POST   /api/auth/token/refresh/  # Refresh JWT token

GET    /api/contracts/           # List contracts
POST   /api/contracts/           # Create contract

GET    /api/service-orders/      # List service orders
POST   /api/service-orders/      # Create service order
PATCH  /api/service-orders/{id}/ # Update OS status

GET    /api/consumables/         # List consumable stock
GET    /api/billing/invoices/    # List invoices
GET    /api/dashboard/kpis/      # Dashboard metrics
```

Full API documentation available via Swagger UI at `/api/docs/` when running locally.

---

## Multi-Tenancy

Each tenant (outsourcing company) has fully isolated data. Tenant resolution is handled via subdomain or request header, with middleware enforcing data scoping at the ORM level. No cross-tenant data leakage is possible by design.

---

## Project Structure

```
resolveprint/
├── backend/
│   ├── config/          # Django settings, URLs, WSGI
│   ├── apps/
│   │   ├── tenants/     # Multi-tenant logic
│   │   ├── contracts/   # Contract management
│   │   ├── orders/      # Service orders
│   │   ├── consumables/ # Consumable tracking
│   │   ├── technicians/ # Technician profiles
│   │   ├── billing/     # Invoice generation
│   │   └── dashboard/   # KPI endpoints
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   ├── components/
│   │   ├── hooks/
│   │   └── services/    # API client (axios)
│   └── package.json
├── nginx/
│   └── nginx.conf
├── docker-compose.yml
└── .env.example
```

---

## Screenshots

> *(Add screenshots of your dashboard, service order list, and billing module here)*

---

## Roadmap

- [ ] Mobile app (React Native)
- [ ] WhatsApp notifications via Twilio
- [ ] PDF invoice export
- [ ] Public client portal (read-only OS tracking)
- [ ] QR code per printer for quick OS opening

---

## About the Developer

Built by a full-stack developer specializing in **Python / Django / DRF / React / TypeScript / Docker / Nginx**.  
Available for freelance projects on [Upwork](https://www.upwork.com) and [Workana](https://www.workana.com).

Open to:
- Full-stack web application development
- REST API design and implementation
- Legacy system modernization
- ERP / SaaS product development

---
