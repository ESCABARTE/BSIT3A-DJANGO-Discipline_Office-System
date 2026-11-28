# Discipline Office Management System

## Previous Points

- Built as a Django-based disciplinary office management system.
- Supports student information, violations, disciplinary cases, apology letters, meetings, reports, and role-based access.
- Uses Python/Django with HTML, CSS, JavaScript, SQLite, Django ORM, Pytest, and OpenPyXL.
- Developed as a BSIT capstone project for educational institution disciplinary office processes.

## Authors

- **Agus, Ralph Romeo**
- **Fernandez, Christopher**
- **Escabarte, Mark Gil**

A Django-based web application for managing student disciplinary records, violations, cases, meetings, apology letters, and user access in an educational institution.

## Features

- Student information management
- Violation recording and categorization
- Disciplinary case tracking and status updates
- Apology letter submission and review
- Meeting scheduling and management
- Dashboard summaries and reports
- Role-based authentication and access control
- Excel-related document/report support through OpenPyXL

## Tech Stack

| Component | Technology |
| --- | --- |
| Backend | Python, Django 5.0 |
| Frontend | HTML, CSS, JavaScript, Bootstrap |
| Database | SQLite for local development |
| ORM | Django ORM |
| Testing | Pytest |
| Reporting | OpenPyXL |

## Project Structure

```text
apps/
├── core/         # Shared application components
├── users/        # User accounts and access management
├── info/         # Student and institutional information
└── discipline/   # Violations, cases, letters, meetings, and reports
mysite/           # Django project configuration
static/           # CSS, JavaScript, and third-party assets
templates/        # Django HTML templates
SQL/              # Database-related SQL resources
manage.py         # Django command-line utility
```

## Prerequisites

- Python 3.10 or newer
- `pip`
- `venv` (recommended)

> The project uses SQLite by default, so MySQL or MariaDB is not required for local setup.

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/ESCABARTE/BSIT3A-DJANGO-Discipline_Office-System.git
cd BSIT3A-DJANGO-Discipline_Office-System
```

### 2. Create and activate a virtual environment

**Windows:**

```bash
python -m venv .venv
.venv\Scripts\activate
```

**Linux/macOS:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Apply database migrations

```bash
python manage.py migrate
```

### 5. Create an administrator account

```bash
python manage.py createsuperuser
```

Follow the prompts to create the administrator username, email, and password.

### 6. Start the development server

```bash
python manage.py runserver
```

Open <http://127.0.0.1:8000/> in a browser. Administrative users can access Django's admin interface at <http://127.0.0.1:8000/admin/>.

## Running Tests

Run the test suite with:

```bash
pytest
```

## Usage

After signing in, authorized users can:

- Manage student records
- Add or categorize violations
- Monitor disciplinary cases
- Submit and review apology letters
- Schedule disciplinary meetings
- View dashboard summaries and reports
- Manage user accounts and role-based permissions

The features available to a user depend on that user's assigned role.

## Database

The repository includes a local `db.sqlite3` database and SQL resources in `SQL/`. Django uses SQLite by default through `mysite/settings.py`.

Before deploying or moving to another environment, run migrations and configure the database and environment-specific settings appropriately.

## Security Notes

The current settings are intended for development and include development-oriented values. Before production deployment:

- Replace the Django `SECRET_KEY` with an environment-managed secret
- Set `DEBUG = False`
- Configure an appropriate `ALLOWED_HOSTS` value
- Configure HTTPS and secure cookies
- Add database credentials and backups
- Restrict media and static file access as needed
- Avoid committing real student or sensitive records to the repository

## Project Status

This repository is a BSIT capstone project developed for the management of disciplinary office processes in an educational institution.

## License

No license has been specified for this repository. All rights remain with the project authors unless a license is added.
