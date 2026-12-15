# AutoApi

A minimal Django REST Framework experiment with a single `Car` model, built as part of a Python/Django learning course.

## About this project
`AutoApi` is a very small backend API created as a course exercise ("Uyga Vazifa" / homework). It contains a single model (`Car`) with fields for model, max speed, color, production year, and car brand. It represents an early, minimal experiment with Django REST Framework.

Preserved as part of my learning journey. This project is not intended as a production product.

## Tech stack
- Python
- Django
- Django REST Framework (DRF)
- SQLite (development database)

## Models
- `Car` — model, max_speed, color, production_year, marka_car

## API endpoints
API routes are mounted under `api/v1/`:
- `GET/POST /api/v1/` — list/create cars
- `GET/PUT/DELETE /api/v1/<pk>/` — car detail

## Getting started
The project code lives inside the `Uyga Vazifa/auto/` folder.

```bash
git clone https://github.com/kamronnnn/AutoApi.git
cd AutoApi
cd "Uyga Vazifa/auto"

python -m venv venv
source venv/bin/activate
pip install django djangorestframework
python manage.py migrate
python manage.py runserver
```

> Note: single-commit course snapshot; no `requirements.txt` or `.gitignore` included. Install Django and DRF manually.

---
*Early experiment — part of a Python/Django backend progression. Original repository name preserved.*