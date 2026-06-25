# flask-deployment

A simple Flask app with two routes and a clean responsive UI, configured for Azure App Services.

## Files

- `app.py` — Flask application with `/` and `/about` routes
- `requirements.txt` — app dependencies
- `Procfile` — Azure App Service process startup command
- `runtime.txt` — Python runtime version for Azure
- `templates/` — HTML templates for home and about pages
- `static/style.css` — responsive UI styling

## Run locally

1. Create a virtual environment:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Start the app:
   ```bash
   python app.py
   ```
4. Open `http://localhost:5000`

## Deploy to Azure App Services

1. Create an Azure Web App for Linux.
2. Push this repo to the app's deployment source.
3. Ensure Azure uses the `runtime.txt` Python version.
4. Azure will use `Procfile` to start `gunicorn app:app`.
