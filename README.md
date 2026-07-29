# Django Polls App

A simple Django project demonstrating a basic polls application.

## Project Structure

- `manage.py` - Django project management script.
- `config/` - Project configuration package.
  - `settings.py` - Django settings.
  - `urls.py` - Root URL configuration.
  - `wsgi.py` / `asgi.py` - Deployment interfaces.
- `polls/` - Polls application.
  - `models.py` - Data models for polls and choices.
  - `views.py` - Request handlers.
  - `urls.py` - App-specific routes.
  - `templates/polls/` - HTML templates for index, detail, and results.
  - `tests.py` - App tests.
- `db.sqlite3` - SQLite database file.

## Setup

1. Create and activate a virtual environment.

   ```bash
   python -m venv .env
   source .env/Scripts/activate
   ```

2. Install dependencies.

   ```bash
   pip install django
   ```

3. Apply migrations.

   ```bash
   python manage.py migrate
   ```

4. Run the development server.

   ```bash
   python manage.py runserver
   ```

5. Open your browser at `http://127.0.0.1:8000/`.

## Usage

- Create polls in the Django admin.
- Visit the polls app routes to view available polls, vote, and see results.

## Notes

- This project uses SQLite by default.
- If you add additional dependencies, record them in `requirements.txt`.
- `db.sqlite3` is included by default; you may want to remove it from version control or add a separate database configuration for production.
