# Student Registration System (Flask CRUD App)

A simple Flask-based CRUD (Create, Read, Update, Delete) application for
managing student registrations, using SQLite as the database.

## Project Structure

student-registration/
│
├── app.py                  # Main Flask application (routes, models, logic)
├── templates/
│   └── index.html          # UI template (form + student table)
└── instance/
    └── example.db          # SQLite database (auto-created on first run)

## Features

- Create: Register new students (name, email, course, age)
- Read: View all registered students in a table
- Update: Edit existing student details
- Delete: Remove a student record
- Flash messages for success/error feedback
- SQLite database auto-created on startup

## Requirements

- Python 3.8+
- Flask
- Flask-SQLAlchemy

## Installation

1. Clone or download the project files.

2. Create and activate a virtual environment (recommended):

   python -m venv venv
   source venv/bin/activate      # On Windows: venv\Scripts\activate

3. Install dependencies:

   pip install flask flask-sqlalchemy

## Running the App

python app.py

The app will start on: http://127.0.0.1:5000/

The SQLite database (instance/example.db) is created automatically the
first time you run the app — no manual setup needed.

## Configuration Notes

- SECRET_KEY: Set in app.py via app.config['SECRET_KEY']. Used for
  session handling and flash messages. Replace the placeholder value
  with a strong, random secret key before deploying to production.
  Example of generating one:

    python -c "import secrets; print(secrets.token_hex(16))"

- Database location: SQLite file is stored at instance/example.db,
  relative to the app's base directory.

## Usage

1. Open http://127.0.0.1:5000/ in your browser.
2. Fill out the form to register a new student.
3. View all registered students in the table below the form.
4. Click Edit to update a student's details.
5. Click Delete to remove a student (confirmation required).

## Security Notes

- Change the default SECRET_KEY before deploying.
- Do not run with debug=True in production.
- Consider adding input validation and CSRF protection (e.g., Flask-WTF)
  for production use.

## License

Free to use and modify for learning and development purposes.
