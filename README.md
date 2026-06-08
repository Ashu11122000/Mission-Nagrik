# Nagrik Navigator

Your Path. Our Guidance.

A modern guidance platform that helps Indian citizens discover opportunities, navigate services, make informed decisions, and receive personalized action plans for education, careers, government schemes, jobs, scholarships, and future growth.

---

# Vision

Most platforms provide information.

Nagrik Navigator provides guidance.

Instead of forcing users to search through thousands of websites, schemes, jobs, scholarships, and resources, Royal Navigator answers one simple question:

"Given my situation, what should I do next?"

The platform will eventually become a unified decision-support system for:

* Education
* Careers
* Jobs
* Government Schemes
* Scholarships
* Healthcare Guidance
* Financial Literacy
* Income Growth
* Small Business Support

Version 1 focuses on:

* User Profiles
* Career Roadmaps
* Scholarships
* Government Schemes
* Jobs
* Personalized Dashboard

AI recommendations will be added in future versions.

---

# Tech Stack

## Frontend

| Category         | Technology      |
| ---------------- | --------------- |
| Framework        | Next.js         |
| Language         | TypeScript      |
| UI               | React           |
| Styling          | Tailwind CSS    |
| Components       | ShadCN UI       |
| Forms            | React Hook Form |
| Validation       | Zod             |
| State Management | Zustand         |
| Data Fetching    | TanStack Query  |
| Icons            | Lucide React    |
| Charts           | Recharts        |
| Maps             | React Leaflet   |

---

## Backend

| Category         | Technology |
| ---------------- | ---------- |
| Framework        | FastAPI    |
| Language         | Python     |
| ORM              | SQLAlchemy |
| Validation       | Pydantic   |
| Migration        | Alembic    |
| Authentication   | JWT        |
| Password Hashing | Passlib    |

---

## Database

| Category | Technology          |
| -------- | ------------------- |
| Database | PostgreSQL          |
| Cache    | Redis (Future)      |
| Search   | OpenSearch (Future) |
| Storage  | MinIO (Future)      |

---

# Brand Colors

## Core Theme

| Name           |   Hex     |
| -------------- | --------- |
| Midnight Black | #0F0A05 |
| Dark Espresso  | #1B1208 |
| Premium Brown  | #2D1B0F |
| Rich Mocha     | #3B2415 |
| Royal Gold     | #D4A44A |
| Luxury Gold    | #F2C879 |
| Champagne Gold | #F8D98B |
| Ivory White    | #F8F8F8 |
| Soft Gray      | #C9C9C9 |
| Muted Gray     | #8A8A8A |

---

# Development Roadmap

## Phase 1 — Environment Setup

Install:

* VS Code
* Git
* Node.js LTS
* Python 3.13+
* PostgreSQL
* Docker Desktop
* DBeaver

Recommended VS Code Extensions:

* ESLint
* Prettier
* Python
* Pylance
* GitLens
* Docker
* Tailwind CSS IntelliSense
* Error Lens

---

# Development Environment Verification

The project was initialized and verified on the following environment.

## System Information

### Git

```bash
git --version
```

Output:

```text
git version 2.53.0.windows.1
```

### Node.js

```bash
node -v
```

Output:

```text
v22.19.0
```

### NPM

```bash
npm -v
```

Output:

```text
11.14.1
```

### Python

```bash
python --version
```

Output:

```text
Python 3.14.3
```

### PostgreSQL

```bash
psql --version
```

Output:

```text
psql (PostgreSQL) 18.1
```

### Docker

```bash
docker --version
```

Output:

```text
Docker version 29.3.0, build 5927d80
```

---

# Redis Verification

Redis was successfully pulled and started using Docker.

Command:

```bash
docker run -d --name my-redis -p 6379:6379 redis
```

Output:

```text
Status: Downloaded newer image for redis:latest
3b6241a6e8fb671939cab759529bd14c95a22f452ef568d63d754e6e38566bc5
```

Redis Port:

```text
6379
```

Container Name:

```text
my-redis
```

---

# Project Initialization

Created root workspace:

```bash
mkdir Nagrik-Navigator
```

Entered workspace:

```bash
cd Nagrik-Navigator
```

Created project folders:

```bash
mkdir frontend backend docs infrastructure database scripts
```

Opened project in VS Code:

```bash
code .
```

---

# Git Repository Initialization

Initialized Git repository:

```bash
git init
```

Output:

```text
Initialized empty Git repository in C:/Users/Ashish/Nagrik-Navigator/.git/
```

---

# GitHub Repository

Repository:

```text
https://github.com/Ashu11122000/Mission-Nagrik.git
```

Remote added:

```bash
git remote add origin https://github.com/Ashu11122000/Mission-Nagrik.git
```

Verify:

```bash
git remote -v
```

Output:

```text
origin  https://github.com/Ashu11122000/Mission-Nagrik.git (fetch)
origin  https://github.com/Ashu11122000/Mission-Nagrik.git (push)
```

---

# Initial Commit

Added project files:

```bash
git add .
```

Committed:

```bash
git commit -m "Created .gitignore file in root folder"
```

Output:

```text
[master (root-commit) fc740f0]
Created .gitignore file in root folder
```

---

# Main Branch Setup

Renamed branch:

```bash
git branch -M main
```

Pushed to GitHub:

```bash
git push origin main
```

Output:

```text
[new branch] main -> main
```

---

# Current Project Structure

```text
Nagrik-Navigator/

├── frontend/
├── backend/
├── docs/
├── infrastructure/
├── database/
└── scripts/
```

---

# Current Status

- Git Installed

- Node.js Installed

- NPM Installed

- Python Installed

- PostgreSQL Installed

- Docker Installed

- Redis Running

- GitHub Repository Connected

- Project Workspace Created

- Initial Commit Pushed

- Ready for Frontend Setup (Next.js)

- Ready for Backend Setup (FastAPI)
