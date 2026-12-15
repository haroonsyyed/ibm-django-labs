# Create Your First Django Model

**Course:** IBM – Django Application Development with SQL and Databases · Module 2 (ORM) · Lab 1

My first Django model: a `User` model stored in PostgreSQL through the ORM.

## What's here
- `orm/models.py` – the `User` model (first name, last name, date of birth)
- `settings.py` – Django settings pointing at PostgreSQL
- `test.py` – clears the table, creates a test user, and reads it back

## What I learned
- Defining a model class and its fields
- Turning models into tables with `makemigrations` and `migrate`
- Creating, saving and querying objects through the ORM instead of SQL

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
