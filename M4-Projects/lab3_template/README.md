# Bootstrap Integration

**Course:** IBM – Django Application Development with SQL and Databases · Module 4 (Consolidate and Deploy) · Lab 3

The **onlinecourse** app restyled with Bootstrap: a navbar, styled login and registration forms, and course cards.

## What's here
- `onlinecourse/templates/onlinecourse/` – Bootstrap versions of `course_list.html`, `course_detail.html`, `user_login.html`, `user_registration.html`
- `onlinecourse/views.py` – class-based course views plus authentication views

## What I learned
- Adding Bootstrap to Django templates
- Building a responsive navbar that changes for logged-in users
- Laying out content with Bootstrap cards and grid

## How to run
```bash
python3 -m venv djangoenv
source djangoenv/bin/activate
pip install -r requirements.txt
python3 manage.py makemigrations
python3 manage.py migrate
python3 manage.py runserver
```
Then open http://127.0.0.1:8000/onlinecourse/
