# Standalone Django ORM Project Template

**Course:** IBM – Django Application Development with SQL and Databases · Module 2 (ORM) · Lab 2

A minimal, reusable template for using Django's ORM **without** a web server — just models, a settings file and plain Python scripts talking to PostgreSQL.

## What's here
- `settings.py` – minimal Django settings (database connection, installed app)
- `standalone/models.py` – a placeholder `Test` model to build on
- `test.py` – sets up Django and runs a quick check that the database works

## What I learned
- How Django's ORM can be used on its own, outside a web project
- The minimum settings Django needs (`INSTALLED_APPS`, `DATABASES`, `SECRET_KEY`)
- Connecting Django to PostgreSQL

## How to run
Requires a local PostgreSQL server (database `postgres` on `localhost`; check `settings.py` for the user and password).

```bash
python3 -m venv djangoenv
source djangoenv/bin/activate
pip install django psycopg2-binary
python3 manage.py makemigrations
python3 manage.py migrate
python3 test.py
```
