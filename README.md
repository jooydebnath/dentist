# Dentist — Django Website

A Django web project (`dentist` project, `website` app) with static assets and a local SQLite database.

## Tech

Python · Django (via Pipenv) · SQLite · HTML templates + static files

## Run locally

```bash
pipenv install
pipenv shell

python manage.py migrate
python manage.py runserver      # http://127.0.0.1:8000/
```

Optional: `python manage.py createsuperuser` for `/admin/`, and `python manage.py collectstatic` before deploying static files.

## Project structure

```
dentist/     Project settings and root URLs
website/     Main app (pages and views)
static/      Static assets (CSS/JS/images)
db.sqlite3   Local SQLite database
manage.py    Django CLI entrypoint
```

## License

Personal project — all rights reserved.
