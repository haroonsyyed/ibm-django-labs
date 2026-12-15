# IBM Django Labs

Hands-on labs from IBM's **Django Application Development with SQL and Databases** course (part of the IBM Full Stack Software Developer certificate on Coursera).

The labs build up step by step: from using Django's ORM on its own, to a full web app with views and templates, then class-based views, user authentication and Bootstrap styling. Most of them grow the same **onlinecourse** app (instructors, learners, courses, lessons, enrollments).

**Tech:** Python · Django · Django ORM · PostgreSQL · SQLite · HTML templates · Bootstrap · Docker

---

## Module 2 – ORM: Bridging the Real World and the Relational Model
Using Django's ORM as a standalone tool (no web server) against PostgreSQL.

| Lab | Folder | What it covers |
|---|---|---|
| Create Your First Django Model | [`M2-Projects/lab1_template`](M2-Projects/lab1_template) | A `User` model, migrations, creating and querying objects |
| Standalone ORM Project Template | [`M2-Projects/ormtemplate`](M2-Projects/ormtemplate) | Minimal reusable setup for using the ORM outside a web project |
| CRUD on Django Model Objects | [`M2-Projects/lab2_template`](M2-Projects/lab2_template) | Model inheritance (`Instructor`/`Learner` extend `User`); create, read, update, delete |
| Query Spanning Relationships | [`M2-Projects/lab3_template`](M2-Projects/lab3_template) | One-to-one, `ForeignKey`, many-to-many, `Enrollment` as a "through" model, `__` lookups |

## Module 3 – Full-stack Django Development
Turning models into a web app: views, URLs, templates and the admin site.

| Lab | Folder | What it covers |
|---|---|---|
| First Django App + Docker | [`M3-Projects/firstproject`](M3-Projects/firstproject) | Project/app setup, views and URL routing, a `Dockerfile` (deployed to IBM Cloud Code Engine) |
| Django Admin | [`M3-Projects/lab2_template`](M3-Projects/lab2_template) | Registering models, customizing admin forms, inline lesson editing |
| Views and Templates | [`M3-Projects/lab3_template`](M3-Projects/lab3_template) | Function-based views (popular courses, enroll, course details), templates, POST + redirect |

## Module 4 – Consolidate and Deploy Your Django App
Cleaner views, user accounts and a styled front end.

| Lab | Folder | What it covers |
|---|---|---|
| Class-based and Generic Views | [`M4-Projects/lab1_template`](M4-Projects/lab1_template) | Refactoring to `ListView`, `DetailView` and a `View` with `post()` |
| Django Authentication | [`M4-Projects/lab2_template`](M4-Projects/lab2_template) | Registration, login and logout with Django's built-in auth |
| Bootstrap Integration | [`M4-Projects/lab3_template`](M4-Projects/lab3_template) | Bootstrap navbar, styled forms and course cards |

## Module 5 – Projects
| Project | Folder | What it covers |
|---|---|---|
| Customer360 (practice project) | [`M5-Projects/customer360`](M5-Projects/customer360) | Customers and their interactions by channel and direction; a 30-day summary using `annotate()` + `Count` |
| **Final project:** Online course app with exams | [separate repo ↗](https://github.com/haroonsyyed/tfjzl-final-cloud-app-with-database) | Adds `Question`, `Choice` and `Submission` models, exam submission, automatic grading and a results page |

---

## Running a lab
Each lab folder has its own README with exact steps. In general:

```bash
cd <lab-folder>
python3 -m venv djangoenv
source djangoenv/bin/activate
pip install -r requirements.txt   # or: pip install django (and psycopg2-binary for Module 2)
python3 manage.py migrate
python3 manage.py runserver       # Module 2 labs run as scripts instead, e.g. python3 test.py
```

- **Module 2** labs need a local PostgreSQL server.
- **Modules 3–5** use SQLite, so they run with no database setup.
- Virtual environments and local databases are not committed (see `.gitignore`).

## Note
The `SECRET_KEY` values in these settings files are the course's development defaults. These labs aren't meant for production deployment.
