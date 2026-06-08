# Backend Setup

This document tracks the backend foundation setup for Nagrik Navigator.

---

# Backend Technology Stack

| Category              | Technology          |
| --------------------- | ------------------- |
| Language              | Python 3.12+        |
| Framework             | FastAPI             |
| Validation            | Pydantic            |
| Settings Management   | Pydantic Settings   |
| ORM                   | SQLAlchemy          |
| Database              | PostgreSQL          |
| Migrations            | Alembic             |
| Authentication        | JWT                 |
| Password Hashing      | Passlib             |
| Environment Variables | Python Dotenv       |
| Cache                 | Redis               |
| Background Jobs       | Celery              |
| HTTP Client           | HTTPX               |
| Search Engine         | OpenSearch (Future) |
| Object Storage        | MinIO (Future)      |

---

# Environment Setup

## Navigate to Backend

```bash
cd backend
```

---

## UV Installation

Verify UV:

```bash
uv --version
```

Output:

```text
uv 0.11.17
```

---

## Virtual Environment

Create:

```bash
uv venv
```

Output:

```text
Creating virtual environment at: .venv
```

Activate:

```powershell
.venv\Scripts\activate
```

---

## Initialize Project

```bash
uv init
```

Output:

```text
Initialized project `backend`
```

---

# Installed Dependencies

## Core Framework

```bash
uv add fastapi
uv add uvicorn
```

Installed:

* FastAPI
* Uvicorn

---

## Configuration

```bash
uv add python-dotenv
uv add pydantic-settings
```

Installed:

* python-dotenv
* pydantic-settings

---

## Database

```bash
uv add psycopg[binary] sqlalchemy
uv add alembic
uv add asyncpg
```

Installed:

* PostgreSQL Driver (psycopg)
* SQLAlchemy
* Alembic
* AsyncPG

---

## Authentication & Security

```bash
uv add python-jose[cryptography]
uv add passlib[bcrypt]
uv add email-validator
```

Installed:

* JWT Support
* Cryptography
* Password Hashing
* Email Validation

---

## Infrastructure

```bash
uv add redis celery httpx python-multipart
```

Installed:

* Redis
* Celery
* HTTPX
* Python Multipart

---

## Future Services

```bash
uv add opensearch-py minio
```

Installed:

* OpenSearch Client
* MinIO Client

---

# Development Dependencies

## Testing

```bash
uv add --dev pytest
uv add --dev pytest-asyncio
uv add --dev pytest-cov
```

Installed:

* Pytest
* Pytest Asyncio
* Pytest Coverage

---

## API Testing

```bash
uv add --dev httpx
```

Installed:

* HTTPX Test Client

---

## Load Testing

```bash
uv add --dev locust
```

Installed:

* Locust

---

## Code Quality

```bash
uv add --dev ruff
uv add --dev black
uv add --dev isort
uv add --dev mypy
uv add --dev pre-commit
```

Installed:

* Ruff
* Black
* isort
* MyPy
* Pre-Commit

---

## Security Scanning

```bash
uv add --dev bandit
uv add --dev safety
```

Installed:

* Bandit
* Safety

---

# Future Integrations (Not Required For Phase 1)

Installed but not used currently:

```text
grpcio
grpcio-tools

graphene
strawberry-graphql

langchain
langgraph

openai

transformers
```

These will be introduced later during:

* AI Recommendation Engine
* GraphQL APIs
* gRPC Services
* LLM Integrations

---

# Current Backend Structure

```text
backend/

├── .venv/
├── .python-version
├── pyproject.toml
├── uv.lock
└── README.md
```

---

# Next Phase

Database Foundation Setup

* Environment Configuration
* Pydantic Settings
* SQLAlchemy Async Engine
* Session Management
* Base Model
* Alembic Configuration
* PostgreSQL Connection Testing

---


