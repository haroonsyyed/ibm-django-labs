# Class-based and Generic Views

**Course:** IBM – Django Application Development with SQL and Databases · Module 4 (Consolidate and Deploy) · Lab 1

The **onlinecourse** app refactored from function-based views to class-based and generic views.

## What's here
- `onlinecourse/views.py`
  - `CourseListView` (`generic.ListView`) – popular courses
  - `CourseDetailsView` (`generic.DetailView`) – a single course
  - `EnrollView` (`View` with a `post` method) – enrolls in a course
  - The earlier function-based versions are kept as comments for comparison

## What I learned
- The difference between function-based and class-based views
- Using Django's generic views to remove repeated code
- Customizing them with `template_name` and `get_queryset()`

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
