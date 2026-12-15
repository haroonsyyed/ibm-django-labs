# First Django App, Deployed with Docker

**Course:** IBM – Django Application Development with SQL and Databases · Module 3 (Full-stack Django) · Lab 1

My first full Django web project: one app with two views, packaged in a Docker container.

## What's here
- `firstapp/views.py` – `index` (a welcome page) and `get_date` (shows today's date)
- `firstapp/urls.py` – maps `/firstapp/` and `/firstapp/date`
- `Dockerfile` – builds a container that runs the app on port 8000

## What I learned
- Creating a Django project and app, and registering the app
- Writing views and mapping them to URLs
- Containerizing a Django app with Docker (deployed to IBM Cloud Code Engine in the course)

## How to run
```bash
python3 -m venv djangoenv
source djangoenv/bin/activate
pip install -r requirements.txt
python3 manage.py makemigrations
python3 manage.py migrate
python3 manage.py runserver
```
Then open http://127.0.0.1:8000/firstapp/

### With Docker
```bash
docker build -t firstproject .
docker run -p 8000:8000 firstproject
```
