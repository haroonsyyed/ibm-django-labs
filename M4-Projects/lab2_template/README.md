# Django Authentication

**Course:** IBM – Django Application Development with SQL and Databases · Module 4 (Consolidate and Deploy) · Lab 2

User accounts added to the **onlinecourse** app: registration, login and logout.

## What's here
- `onlinecourse/views.py` – `registration_request`, `login_request`, `logout_request`, plus the class-based course views
- `onlinecourse/templates/onlinecourse/` – `user_registration.html`, `user_login.html`, `course_list.html`, `course_detail.html`

## What I learned
- Django's built-in authentication (`authenticate`, `login`, `logout`)
- Creating users from a registration form
- Showing different content to logged-in and anonymous users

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
