# Contractsys

**Web-based rental contract management system** built with Python and Flask. Allows registering clients, creating contracts with file uploads, and viewing all contracts through a web interface.

---

## About this project

This was one of my first projects, written by hand and without AI. I keep the code as it was, mistakes included, to show where I started.

What I would do differently today:

- Require login on `/download/<id>`, which is open to anyone
- Restrict sign-up and show each user only their own contracts
- Validate the name of uploaded files before saving them
- Load the secret key from an environment variable instead of the code
- Turn off Flask debug mode outside development

Because of these points, run it only locally and with fake data.

---

## Features

- Contract registration with client details (name, CPF, email)
- Address registration (location and ZIP code), rent value and move-in date
- File upload linked to contracts (PDF, DOCX, DOC)
- Direct file download from the system
- Full contract listing, sorted by client name or rent value
- Data persistence with SQLite
- Web interface with Flask and Jinja2 templates
- User sign-up, login and logout, with hashed passwords

---

## Tech Stack

| Technology   | Usage                          |
|--------------|--------------------------------|
| Python 3     | Back-end and application logic |
| Flask        | Web framework                  |
| Flask-Login  | Login and user session         |
| SQLite       | Local database                 |
| Jinja2       | Dynamic HTML templates         |
| HTML / CSS   | User interface                 |
| Git / GitHub | Version control                |

---

## Project Structure

```
Contractsys/
├── app.py           # Main routes and application logic
├── database.py      # Table creation and SQLite operations
├── templates/       # HTML templates (Jinja2)
├── static/          # Static files (CSS, images)
├── uploads/         # User-uploaded files (auto-generated)
└── README.md
```

---

## Getting Started

**Requirements:** Python 3.8+ installed

```bash
# 1. Clone the repository
git clone https://github.com/felipebsa/Contractsys.git
cd Contractsys

# 2. Create and activate virtual environment
python -m venv venv

# Windows
venv\Scripts\activate

# Linux / macOS
source venv/bin/activate

# 3. Install dependencies
pip install flask flask-login

# 4. Run the application
python app.py
```

Access at: **http://127.0.0.1:5000**

---

## Available Routes

| Route              | Method     | Description                        |
|--------------------|------------|------------------------------------|
| `/`                | GET        | Home page                          |
| `/registrar`       | GET / POST | Create a user                      |
| `/login`           | GET / POST | Log in                             |
| `/logout`          | GET        | Log out                            |
| `/cadastrar`       | GET / POST | Contract registration form (login required) |
| `/listar`          | GET        | List all contracts (login required). `?order=` takes `alph`, `value_asc` or `value_desc` |
| `/status`          | GET        | Contract status view (login required) |
| `/download/<id>`   | GET        | Download file linked to a contract |

---

## Data Model

```sql
CREATE TABLE contracts (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    client_name TEXT    NOT NULL,
    cpf_client  TEXT    NOT NULL,
    location    TEXT    NOT NULL,
    cep         TEXT,
    rent_value  REAL    NOT NULL,
    entry_date  DATE    NOT NULL,
    email       TEXT,
    file_path   TEXT
);

CREATE TABLE users (
    id            INTEGER PRIMARY KEY AUTOINCREMENT,
    username      TEXT NOT NULL,
    user_password TEXT NOT NULL   -- hashed
);
```

---

## Upcoming Improvements

- [ ] Payment status per contract
- [ ] Search in contract listing
- [ ] Input data validation and protection
