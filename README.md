# Naβ iPlatform

A Django web app for assessing health status from images of the eye. Users upload an eye image, the app runs a computer vision analysis on it, and the results can be reviewed by a doctor.

Presented at the Medical Innovation Expo 2025, Academic City University.

## Features

- Patient and doctor accounts
- Eye image upload and OpenCV-based analysis
- Patient and doctor dashboards

## Stack

Python 3.10, Django 4.2, OpenCV, NumPy, Pillow

## Running locally

```bash
python -m venv venv
venv\Scripts\activate        # macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Then open http://127.0.0.1:8000. On Windows, `launch.bat` starts the server and opens the browser.

## Note on data

The database and all uploaded images have been removed from this repository. Run `migrate` to create a fresh database.
