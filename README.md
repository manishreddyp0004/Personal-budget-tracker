# Budget Tracker — Deploying to Render

This repository contains a small Flask app (`app.py`). Follow these steps to deploy on Render.

1. Ensure your repo is pushed to GitHub (or connect your Git provider to Render).

2. In Render create a new **Web Service** and connect the repository/branch.

3. Set the **Build Command** to:

```
pip install -r requirements.txt
```

4. Set the **Start Command** to:

```
bash -lc 'python -c "from app import init_db; init_db()" && gunicorn app:app --bind 0.0.0.0:$PORT'
```

5. Add environment variables in Render:
- `SECRET_KEY` — a strong secret for Flask sessions
- `OCR_SPACE_API_KEY` — (optional) your OCR.space API key; if not set, the demo key `helloworld` will be used

Notes:
- SQLite (`database.db`) is stored on the instance filesystem which is ephemeral on Render. For production use, switch to a managed database (Postgres) and update the app to use it.
- After the first deploy you can watch logs in Render to confirm the service started successfully.

If you want, I can: add a Procfile, convert the app to use Postgres + SQLAlchemy, or create a `render.yaml` for Infrastructure-as-Code.