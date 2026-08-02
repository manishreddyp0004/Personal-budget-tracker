# Budget Tracker

A Flask-based budget tracking web application for managing income, expenses, and receipt-based expense capture in one place.

## Overview

This project helps users track income and expenses, view balances on a dashboard, filter records by date range, and upload receipts for OCR-based expense extraction. It uses a lightweight SQLite database and a responsive front end built with HTML, CSS, and JavaScript.

## Features

- User registration and login with session-based authentication
- Income and expense tracking
- Dashboard with total income, total expense, and net balance
- Date range filtering for financial records
- Expense receipt upload and OCR text extraction
- Category-wise data views for income and expenses
- Responsive interface for desktop and mobile use

## Tech Stack

- Backend: Python, Flask
- Frontend: HTML, CSS, JavaScript
- Database: SQLite
- OCR: OCR.space API
- Version Control: Git

## Project Structure

- `app.py` - Main Flask application and routes
- `utilities.py` - Helper functions for parsing receipt text
- `templates/` - HTML templates for all pages
- `static/` - Static assets and uploaded files
- `requirements.txt` - Python dependencies

## Local Setup

1. Clone the repository.
2. Create and activate a virtual environment.
3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Set environment variables if needed:

```bash
SECRET_KEY=your_secret_key
OCR_SPACE_API_KEY=your_ocr_space_key
```

5. Run the app:

```bash
python app.py
```

## Notes

- The app uses SQLite, so the database is stored locally in `database.db`.
- Uploaded receipt files are saved in `static/uploads/`.
- If no OCR key is provided, the app falls back to the demo OCR.space key.

## Deployment

This project can be deployed on Render as a Web Service.

Build command:

```bash
pip install -r requirements.txt
```

Start command:

```bash
bash -lc 'python -c "from app import init_db; init_db()" && gunicorn app:app --bind 0.0.0.0:$PORT'
```

Use `SECRET_KEY` in the Render environment variables, and add `OCR_SPACE_API_KEY` only if you want to use your own OCR.space account.