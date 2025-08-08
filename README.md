### Quickstart

1) Create and activate venv (PowerShell):
   py -3.12 -m venv .venv
   .\.venv\Scripts\Activate.ps1

2) Install dependencies:
   pip install -r requirements.txt

3) Run development server (SQLite by default):
   python manage.py migrate
   python manage.py runserver

### Using MariaDB via Docker
- Install Docker Desktop.
- Copy .env.example to .env and adjust secrets.
- Start DB: docker compose up -d
- Ensure .env has DB_* variables; Django will auto-use MySQL backend.
- Apply migrations again.
