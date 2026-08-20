# Library Book Management System

M.Sc. Computer Science Mini Project — a complete, offline-capable college
library management system.

## Technology Stack

- **Backend:** Python 3.10, Django 4.2 LTS
- **Database:** SQLite3
- **Frontend:** HTML5, Pure CSS3 (no Bootstrap/Tailwind), Vanilla JavaScript (no jQuery)

No CDN links are used anywhere — all CSS, JS, and static assets are served
locally, so the project runs fully offline on a Windows 7 lab computer.

## Features

- Admin authentication (login/logout, session management, password validation)
- Dashboard with live stats: total/available/issued/returned books, total
  students, books due today
- Book management: add, view, edit, delete, search, filter by category/author
- Student management: add, view, edit, delete, search
- Issue & return workflow with availability checks
- Automatic fine calculation (Rs. 2/day late, configurable in settings.py)
- Full borrow history per student
- Pagination, confirmation-before-delete, responsive/mobile layout

## Setup Instructions

1. Install Python 3.10+ and create a virtual environment (recommended):
   ```
   python -m venv venv
   venv\Scripts\activate        (Windows)
   source venv/bin/activate     (macOS/Linux)
   ```

2. Install dependencies:
   ```
   pip install -r requirements.txt
   ```

3. Apply database migrations:
   ```
   python manage.py makemigrations
   python manage.py migrate
   ```

4. Create an admin account:
   ```
   python manage.py createsuperuser
   ```

5. Run the development server:
   ```
   python manage.py runserver
   ```

6. Open your browser at `http://127.0.0.1:8000/` and log in with the
   superuser account you created. The Django admin panel is also available
   at `http://127.0.0.1:8000/admin/`.

## Project Structure

```
BookManagementSystem/
    manage.py
    requirements.txt
    README.md
    BookManagementSystem/      # Project settings, urls, wsgi/asgi
    library/                   # App: models, views, forms, urls, admin
    templates/                 # All HTML templates (base + pages)
    static/
        css/style.css           # Pure CSS, single stylesheet
        js/script.js             # Vanilla JS, single script
        images/
```

## Notes for Viva

- All business logic (fine calculation, availability checks) lives in
  `library/models.py` and `library/views.py`, with comments explaining each step.
- `library/forms.py` uses Django ModelForms for validation and CSRF-safe
  rendering.
- The fine rate (Rs. 2/day) and default borrow period (14 days) are
  configured as `FINE_PER_DAY` and `BORROW_DAYS` in `settings.py`.
- Run the included tests with:
  ```
  python manage.py test
  ```
