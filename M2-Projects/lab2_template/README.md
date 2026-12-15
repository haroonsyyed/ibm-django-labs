# CRUD on Django Model Objects

**Course:** IBM – Django Application Development with SQL and Databases · Module 2 (ORM) · Lab 3

Create, read, update and delete (CRUD) operations on a small online-course data model.

## What's here
- `crud/models.py` – `User`, `Instructor`, `Learner`, `Course`, `Lesson`, `Enrollment`
- `write.py` – creates instructors, learners and courses
- `read_instructors.py`, `read_learners.py`, `read_courses.py` – query them with `all()`, `filter()`, `exclude()` and `get()`

## What I learned
- Model inheritance (`Instructor` and `Learner` extend `User`)
- Saving objects and running filtered queries with the ORM
- Updating and deleting records

## How to run
Requires a local PostgreSQL server (database `postgres` on `localhost`; check `settings.py` for the user and password).

```bash
python3 -m venv djangoenv
source djangoenv/bin/activate
pip install django psycopg2-binary
python3 manage.py makemigrations
python3 manage.py migrate
python3 write.py
python3 read_instructors.py
python3 read_learners.py
python3 read_courses.py
```
