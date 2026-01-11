# Yuksalish School Bot (Django + DRF)

A production-ready Django application with Django REST Framework and bot integration for Yuksalish School. This repository contains the backend API, admin, and bot components required to manage school data and interact with users (students, teachers, parents) through an automated bot interface.

This README provides installation, development, testing, deployment, and contribution instructions suitable for immediate copy-and-paste into the repository.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Local Setup](#local-setup)
  - [Clone & Virtual Environment](#clone--virtual-environment)
  - [Install Dependencies](#install-dependencies)
  - [Environment Variables](#environment-variables)
  - [Database Setup & Migrations](#database-setup--migrations)
  - [Create Superuser](#create-superuser)
  - [Run Development Server](#run-development-server)
  - [Run Bot (Polling or Webhook)](#run-bot-polling-or-webhook)
- [Docker (optional)](#docker-optional)
- [Testing](#testing)
- [Linting & Formatting](#linting--formatting)
- [Security & Secrets](#security--secrets)
- [Deployment](#deployment)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

---

## Project Overview

This project implements a backend API and bot integration for Yuksalish School. The API is built with Django and Django REST Framework (DRF). A bot component (Telegram/other) is integrated to automate notifications, accept commands, and deliver schedules or messages to users. The repo is organized for maintainability, testability, and production readiness.

---

## Features

- RESTful API endpoints (Django REST Framework)
- Admin interface for managing students, teachers, schedules, and messages
- Bot integration (e.g., Telegram) for notifications and user interaction
- Authentication (token/session/JWT configurable)
- Permission and role-based access (student, teacher, parent, admin)
- Background task support (Celery recommended) for scheduled notifications
- Docker configuration for easier development and deployment

---

## Tech Stack

- Language: Python
- Web framework: Django
- API: Django REST Framework (DRF)
- Task queue (recommended): Celery + Redis
- Database: PostgreSQL (recommended), SQLite for quick local setup
- Bot: python-telegram-bot / aiogram (replace with actual library used)
- Optional: Docker & Docker Compose

---

## Prerequisites

- Python 3.9+ (3.10/3.11 recommended)
- pip
- Git
- PostgreSQL (for production) or SQLite (for local dev)
- Redis (if using Celery)
- Optional: Docker & Docker Compose

---

## Local Setup

### Clone & Virtual Environment

```bash
git clone https://github.com/IskandarovFirdavs/Yuksalish-school-bot-Django-Django-DRF.git
cd Yuksalish-school-bot-Django-Django-DRF
python -m venv .venv
# macOS / Linux
source .venv/bin/activate
# Windows (PowerShell)
.venv\Scripts\Activate.ps1
```

### Install Dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

If a `requirements.txt` is not present, install core packages:

```bash
pip install django djangorestframework
# and any bot libraries, Celery, Redis client, etc.
```

### Environment Variables

Create a `.env` file in the project root (do not commit `.env`). Example variables:

```
DJANGO_SECRET_KEY=your-secret-key
DJANGO_DEBUG=True
DATABASE_URL=postgres://user:password@localhost:5432/dbname
DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1
TELEGRAM_BOT_TOKEN=your_telegram_bot_token
REDIS_URL=redis://localhost:6379/0
CELERY_BROKER_URL=redis://localhost:6379/1
```

A sample `.env.example` with placeholders should be kept in the repository.

### Database Setup & Migrations

For SQLite (quick start), ensure `DATABASES` in settings uses `sqlite3`. Then:

```bash
python manage.py migrate
```

For PostgreSQL, ensure `DATABASE_URL` is set and run:

```bash
python manage.py migrate
```

### Create Superuser

```bash
python manage.py createsuperuser
```

### Run Development Server

```bash
python manage.py runserver
# API browsable at http://127.0.0.1:8000/api/
# Admin at http://127.0.0.1:8000/admin/
```

### Run Bot (Polling or Webhook)

If the bot runs as a separate process, start it with the project's management command or script (example):

```bash
# Example: a management command that starts polling
python manage.py runbot
```

Or run the bot script directly:

```bash
python bot/run_bot.py
```

For webhook mode, configure your webhook URL and use a reverse proxy (ngrok for local testing) and ensure your Django view handles webhook requests.

If using Celery to schedule notifications:

```bash
# Start Celery worker
celery -A project_name worker -l info

# Start Celery beat (scheduling)
celery -A project_name beat -l info
```

Adjust commands to match the project layout.

---

## Docker (optional)

A Docker configuration is useful for consistent local/dev/prod environments.

Build and run with Docker Compose:

```bash
docker-compose up --build
```

Common services:
- web (Django app)
- db (PostgreSQL)
- redis (Celery broker)
- worker (Celery worker)
- nginx (reverse proxy, optional)

Check `docker-compose.yml` for exact service names and ports.

---

## Testing

Run the test suite with Django's test runner or pytest if configured:

```bash
# Django default
python manage.py test

# pytest (if configured)
pytest
```

Aim for unit tests on models, serializers, views, and integration tests for API endpoints. Add tests for bot command handling and background tasks.

---

## Linting & Formatting

Recommended tools and commands:

```bash
# Linting with flake8
flake8 .

# Formatting with black
black .

# Type checks (if using mypy)
mypy .
```

Consider pre-commit hooks with `pre-commit` to enforce formatting and linting.

---

## Security & Secrets

- Keep `DJANGO_SECRET_KEY` and bot tokens out of source control.
- Set `DEBUG=False` in production.
- Use HTTPS and configure `SECURE_*` Django settings.
- Limit admin access and use strong passwords / 2FA.
- Regularly run `pip list --outdated` and `pip-audit` / `safety` checks.

---

## Deployment

General deployment steps:

1. Use a production-ready database (PostgreSQL) and configure `DATABASES`.
2. Configure `ALLOWED_HOSTS` and environment variables.
3. Collect static files:
   ```bash
   python manage.py collectstatic --noinput
   ```
4. Use Gunicorn or uWSGI behind Nginx:
   ```bash
   gunicorn project_name.wsgi:application --bind 0.0.0.0:8000
   ```
5. Use systemd or process manager (supervisord, Honcho) to run:
   - Django web server (Gunicorn)
   - Celery worker(s)
   - Celery beat (if scheduled tasks)
   - Bot process (if separate)
6. Configure HTTPS with Let's Encrypt via Certbot or your cloud provider.
7. Monitor with logging, Sentry, or similar.

CI/CD: configure GitHub Actions/GitLab CI to run tests, lint, and deploy on main branch merges.

---

## Project Structure

Example structure (adjust to actual project layout):

```
.
├─ .env.example
├─ Dockerfile
├─ docker-compose.yml
├─ manage.py
├─ requirements.txt
├─ project_name/
│  ├─ settings.py
│  ├─ urls.py
│  ├─ wsgi.py
│  ├─ asgi.py
│  └─ ...
├─ apps/
│  ├─ users/
│  ├─ schedule/
│  ├─ notifications/
│  ├─ bot/
│  └─ ...
├─ tests/
└─ README.md
```

---

## Contributing

- Fork the repository and create a branch for your feature or bugfix: `git checkout -b feat/your-feature`
- Keep commits small and focused with clear messages.
- Open a pull request describing the change and relevant context.
- Ensure tests pass and linters are clean before merging.

---

## Contact

Repository: [Yuksalish-school-bot-Django-Django-DRF](https://github.com/IskandarovFirdavs/Yuksalish-school-bot-Django-Django-DRF)  
Owner: IskandarovFirdavs

For questions, feature requests, or issues, open an issue in the repository.
