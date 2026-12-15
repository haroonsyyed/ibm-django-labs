# Views and Templates

**Course:** IBM – Django Application Development with SQL and Databases · Module 3 (Full-stack Django) · Lab 3

The first version of the **onlinecourse** app, built with function-based views and HTML templates.

## What's here
- `onlinecourse/views.py`
  - `popular_course_list` – the 10 courses with the most enrollments
  - `enroll` – POST endpoint that adds an enrollment and redirects to the course page
  - `course_details` – a course and its lessons (404 if it doesn't exist)
- `onlinecourse/templates/onlinecourse/` – `course_list.html`, `course_detail.html`

## What I learned
- Writing function-based views that query models and render templates
- Passing data to templates through a context and using template tags and loops
- Handling POST requests and redirecting with `reverse()`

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
