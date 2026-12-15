# Customer360 – Practice Project

**Course:** IBM – Django Application Development with SQL and Databases · Module 5 · Practice Project

A small customer-relationship app: store customers, log every interaction with them, and see a summary of recent activity.

## Features
- Add customers (name, email, phone, address, social media)
- Log interactions per customer by **channel** and **direction** (inbound / outbound) with a summary note
- **Summary page:** interactions from the last 30 days, counted by channel and direction (`values()` + `annotate(Count(...))`)

## What's here
- `customer360/models.py` – `Customer`, `Interaction` (with choice fields)
- `customer360/views.py` – `index`, `create_customer`, `interact`, `summary`
- `customer360/templates/` – `base.html`, `index.html`, `add.html`, `interact.html`, `summary.html`

## What I learned
- Designing two related models with a `ForeignKey`
- Handling form submissions in views
- Aggregating data with `annotate()` and `Count`
- Template inheritance with a shared `base.html`

## How to run
```bash
python3 -m venv djangoenv
source djangoenv/bin/activate
pip install django
python3 manage.py makemigrations
python3 manage.py migrate
python3 manage.py runserver
```
Then open http://127.0.0.1:8000/
