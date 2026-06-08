# AGENTS.md

## Project Overview

This repository is a small Django API demo project.

- Django project package: `config`
- Main app package: `users`
- User routes are mounted under `v1/users/`
- CORS test endpoint: `test_cors/`
- Templates live in `templates/`
- Static files live in `static/`
- Locale files live in `locale/`
- Runtime logs are written to `logs/`

## Environment

Use the existing virtual environment when available:

```powershell
.\.venv\Scripts\activate
```

Install dependencies with:

```powershell
pip install -r requirements.txt
```

Dependencies currently include Django, django-cors-headers, django-redis, python-dotenv, and pymysql.

## Configuration Notes

`config/settings.py` loads `.env` from the repository root with `python-dotenv`.

The default database backend is MySQL, not SQLite. Expected environment variables are:

- `DB_HOST`, default `127.0.0.1`
- `DB_PORT`, default `3306`
- `DB_USER`, default `root`
- `DB_PASSWORD`, default `root`
- `DB_NAME`, default `demo`

Redis is configured through `django-redis` at `redis://127.0.0.1:6379/0` and `redis://127.0.0.1:6379/1`.

Do not commit real secrets. If touching settings, prefer moving secrets to `.env` instead of adding new hard-coded credentials.

## Common Commands

Run the development server:

```powershell
python manage.py runserver 0.0.0.0:8082
```

Create migrations:

```powershell
python manage.py makemigrations
```

Apply migrations:

```powershell
python manage.py migrate
```

Run tests:

```powershell
python manage.py test
```

Run Django system checks:

```powershell
python manage.py check
```

## Development Guidelines

- Keep changes focused and avoid unrelated refactors.
- Follow the existing Django structure: project-level code in `config`, app code in `users`.
- Add new URL patterns through the relevant app `urls.py`, then include them from `config/urls.py` only when needed.
- Use Django views, models, migrations, and tests in their standard locations.
- Add or update tests in `users/tests.py` or a `tests/` package when behavior changes.
- Keep generated files such as `__pycache__/`, logs, local databases, and virtual environments out of version control.
- Preserve the current Windows/PowerShell command style in docs for this repository.

## Verification

Before finishing code changes, run the narrowest relevant checks. Prefer:

```powershell
python manage.py check
python manage.py test
```

If MySQL or Redis is unavailable locally, report that clearly instead of silently skipping failures.
