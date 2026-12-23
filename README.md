<div align="center">

# MailRadar

**Ethical, self-hostable developer outreach intelligence platform with strict provenance, SSRF hardening, and mandatory human-in-the-loop approval.**

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg?style=flat-square)](LICENSE)
[![CI](https://github.com/ashishsinghbora/MailRadar/actions/workflows/ci.yml/badge.svg)](https://github.com/ashishsinghbora/MailRadar/actions/workflows/ci.yml)
[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white)](pyproject.toml)
[![Next.js](https://img.shields.io/badge/Next.js-15.5-000000?style=flat-square&logo=next.js&logoColor=white)](apps/web/package.json)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)](docker-compose.yml)

[Architecture](ARCHITECTURE.md) • [Quick Start](#installation--quick-start) • [CLI](#cli-usage) • [Docker](#docker-compose-deployment) • [Security](#security--compliance) • [Privacy](PRIVACY.md)

</div>

---

> [!WARNING]
> **Known build issue (`apps/web`):** The root `.gitignore` currently contains bare `lib/` (Python rule), which prevented `apps/web/src/lib/` from being committed. As a result, `npm run build` in `apps/web` fails with `Module not found: Can't resolve '@/lib/api'`. Backend tests pass on `main` after fixing `backend/core/ssrf.py`.

---

## Overview

**MailRadar** helps developers and open-source teams discover relevant repositories, inspect permitted documentation, extract explicitly published maintainer contacts with verbatim provenance, verify DNS/MX deliverability, and manage collaboration outreach behind a **mandatory human approval gate**.

---

## Architecture

```mermaid
flowchart TD
    subgraph Clients["Clients"]
        Web["Next.js 15.5 Dashboard\n(apps/web)"]
        CLI["Typer CLI\n(apps/cli)"]
    end

    subgraph Backend["FastAPI Backend (backend/)"]
        API["REST API v1\n(JWT Auth & Audit Log)"]
        SSRF["SSRF Guard\n(backend/core/ssrf.py)"]
        Discovery["Discovery Engine\n(GitHub & Website Adapters)"]
        Extract["Extraction & Verification\n(Regex, Provenance, DNS/MX)"]
        Suppress["Suppression Gate\n(Global & Org Opt-Out)"]
        Campaign["Campaign & Approval Queue\n(Human Gate, Templates)"]
        Providers["Delivery Providers\n(Sandbox default / SMTP)"]
    end

    subgraph Storage["Persistence"]
        DB[("PostgreSQL 16 / SQLite\nSQLAlchemy 2.0 + Alembic")]
        Redis[("Redis 7 (Compose)")]
    end

    Web --> API
    CLI --> API
    API --> Discovery
    Discovery --> SSRF
    Discovery --> Extract
    Extract --> DB
    API --> Campaign
    Campaign --> Suppress
    Campaign --> Providers
    API --> DB
```

See [ARCHITECTURE.md](ARCHITECTURE.md) for deep design details.

---

## Technology Stack

| Layer | Technology | Implementation |
| :--- | :--- | :--- |
| Web Dashboard | Next.js `^15.5.31`, React `18.3`, TypeScript `5.6`, Tailwind CSS `3.4`, Framer Motion, Lucide | `apps/web/` |
| Backend API | Python `>=3.11`, FastAPI, Pydantic v2, SQLAlchemy `2.0`, Alembic | `backend/` |
| CLI | Typer, Rich | `apps/cli/main.py` (`mailradar` script) |
| Database / Queue | PostgreSQL 16 (prod), SQLite (dev/test), Redis 7 | `migrations/`, `docker-compose.yml` |
| Parsing & Auth | HTTPX, BeautifulSoup4, `pyjwt`, `passlib[bcrypt]`, `cryptography` | `backend/discovery/`, `backend/core/` |
| Delivery | Sandbox (default safe mode), SMTP | `backend/providers/` |
| Testing | pytest, pytest-asyncio, FastAPI TestClient | `tests/` |

---

## Project Structure

```text
MailRadar/
├── .github/workflows/ci.yml    # Backend pytest & frontend build workflows
├── apps/
│   ├── cli/                    # Typer CLI entrypoint
│   └── web/                    # Next.js 15.5 dashboard
├── backend/                    # FastAPI app, discovery, extraction, SSRF guard, campaigns, providers
├── migrations/                 # Alembic migrations
├── scripts/                    # Helper scripts
├── tests/                      # Unit & integration pytest suites
├── docker-compose.yml          # PostgreSQL, Redis, backend, frontend
├── Dockerfile.backend
├── Dockerfile.frontend
├── mailradar-cli               # One-command CLI wrapper
├── mailradar-web               # One-command web + API launcher
├── Makefile
└── pyproject.toml
```

---

## Installation & Quick Start

### One-Command Launchers

```bash
# Web dashboard (http://localhost:3000) + FastAPI backend (http://localhost:8000/docs)
./mailradar-web   # or: make web

# CLI diagnostics
./mailradar-cli doctor
```

### Manual Backend Setup

```bash
git clone https://github.com/ashishsinghbora/MailRadar.git
cd MailRadar
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
cp .env.example .env
alembic upgrade head
uvicorn backend.api.main:app --host 0.0.0.0 --port 8000 --reload
```

### Manual Frontend Setup

```bash
cd apps/web
npm ci
npm run dev
```

*(Requires restoring the gitignored `apps/web/src/lib/` directory to build; see warning above.)*

---

## CLI Usage

```bash
./mailradar-cli doctor
mailradar config init
mailradar discover github "distributed consensus" --limit 5
mailradar projects list
mailradar projects show <project_id>
mailradar contacts list
mailradar contacts show <contact_id>
mailradar contacts sources <contact_id>
mailradar contacts export --format csv
mailradar campaign create "Mesh Maintainers Outreach"
mailradar campaign preview <campaign_id>
mailradar campaign approve <recipient_id>
mailradar campaign status <campaign_id>
mailradar suppression list
```

---

## Docker Compose Deployment

```bash
docker compose up --build -d
docker compose logs -f backend
```

Services: Web (`:3000`), Backend API & Swagger (`:8000/docs`), PostgreSQL (`:5432`), Redis (`:6379`).

---

## Security & Compliance

- **SSRF protection (`backend/core/ssrf.py`):** Blocks private RFC 1918 subnets, loopback, link-local / cloud metadata (`169.254.169.254`), multicast, reserved ranges, RFC 6052 NAT64, **and IPv4-mapped IPv6 addresses (`::ffff:127.0.0.1`)**. Also rejects embedded URL credentials and non-HTTP(S) schemes.
- **Dependency security:** `apps/web` upgraded to `next@^15.5.31` (0 critical Dependabot alerts).
- **Mandatory human approval & suppression:** Bulk unattended sending is blocked; suppression lists are checked before dispatch.
- **Credential protection:** Provider API keys/tokens encrypted at rest via Fernet.
- See [SECURITY.md](SECURITY.md) and [PRIVACY.md](PRIVACY.md).

---

## Testing

```bash
pytest -v
```

Covers SSRF boundaries, extraction/provenance, verification, suppression, template rendering, CLI commands, REST API integration, and campaign approval lifecycle.

---

## Documentation & License

- [ARCHITECTURE.md](ARCHITECTURE.md) • [DEVELOPMENT.md](DEVELOPMENT.md) • [ROADMAP.md](ROADMAP.md) • [CHANGELOG.md](CHANGELOG.md) • [CONTRIBUTING.md](CONTRIBUTING.md) • [SECURITY.md](SECURITY.md) • [PRIVACY.md](PRIVACY.md)

Licensed under the [Apache License 2.0](LICENSE).
