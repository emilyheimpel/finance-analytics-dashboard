# FinGuard – Secure Personal Finance Analytics Dashboard

A web-based personal finance dashboard that lets users explore their income
and spending through an interactive transaction table and charts, with
fintech security practices in mind (authentication, per-user data access,
OWASP Top 10 protections, flagging of unusual transactions).

IU portfolio project – DLBITPEWP01_E (Project: Getting started in Web Programming)

## Tech stack
- **Frontend:** HTML5, CSS3, Bootstrap 5, JavaScript (Fetch API), DataTables.js, Chart.js
- **Backend:** Python, Flask
- **Database:** SQLite

### Why SQLite instead of PostgreSQL/MySQL?
SQLite is a fully relational database (tables, foreign keys, joins, GROUP BY)
but stores everything in a single file and needs no separate database server.
This means the project can be set up and run by anyone, including the examiner,
without installing or configuring a database server. For a single-user
local prototype, it offers everything the project needs.

## Setup
1. Clone the repository
   `git clone https://github.com/emilyheimpel/finance-analytics-dashboard.git`
2. Create and activate a virtual environment
   `python3 -m venv venv`
   `source venv/bin/activate` (Windows: `venv\Scripts\activate`)
3. Install dependencies
   `pip install -r requirements.txt`
4. Start the app
   `flask run`
5. Open http://127.0.0.1:5000

Database setup and demo credentials will be added during development.

## Project structure
- `app.py` – Flask application and routes
- `static/` – CSS, JavaScript
- `templates/` – HTML pages
- `docs/` – wireframe, architecture diagram, ERD
- `requirements.txt` – Python dependencies

## Status
Phase 2 (development) in progress.
