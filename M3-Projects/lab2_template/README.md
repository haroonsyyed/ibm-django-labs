# Django Admin Site

**Course:** IBM – Django Application Development with SQL and Databases · Module 3 (Full-stack Django) · Lab 2

Registering and customizing models in Django's built-in admin site.

## What's here
- `adminsite/models.py` – `Instructor`, `Learner`, `Course`, `Lesson`, `Enrollment`, `Question`, `Choice`, `Submission`
- `adminsite/admin.py` – custom `CourseAdmin` (with lessons edited inline via `LessonInline`) and `InstructorAdmin`

## What I learned
- Creating a superuser and using the admin site to manage data
- Customizing which fields show on admin forms
- Inline editing of related objects (add lessons directly on a course's page)

## How to run
```bash
python3 -m venv djangoenv
source djangoenv/bin/activate
pip install -r requirements.txt
python3 manage.py makemigrations
python3 manage.py migrate
python3 manage.py runserver
```
Then open http://127.0.0.1:8000/admin/

Create an admin account first with `python3 manage.py createsuperuser`.
