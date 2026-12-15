# Query Spanning Relationships

**Course:** IBM – Django Application Development with SQL and Databases · Module 2 (ORM) · Lab 4

Queries that follow relationships between models: courses ↔ instructors (many-to-many) and learners ↔ courses through an `Enrollment` model.

## What's here
- `related_objects/models.py` – `User`, `Instructor`, `Learner`, `Course`, `Lesson`, `Enrollment`
- `write.py` – populates the database
- `read_course_instructors.py` – e.g. `Course.objects.filter(instructors__first_name='Yan')`
- `read_enrollments.py` – learners and courses through enrollments
- `update.py` – updates related objects

## What I learned
- One-to-one, many-to-one (`ForeignKey`) and many-to-many relationships
- Following relationships in queries with `__` (double-underscore) lookups
- Using a "through" model (`Enrollment`) to store extra data on a relationship

## How to run
Requires a local PostgreSQL server (database `postgres` on `localhost`; check `settings.py` for the user and password).

```bash
python3 -m venv djangoenv
source djangoenv/bin/activate
pip install django psycopg2-binary
python3 manage.py makemigrations
python3 manage.py migrate
python3 write.py
python3 read_course_instructors.py
python3 read_enrollments.py
```
