# Azure Web App Python Deployment

This project contains a simple Flask app and a GitHub Actions workflow to deploy it to Azure Web App.

## Project structure

- app.py - Flask application entry point
- requirements.txt - Python dependencies
- startup.sh - Startup script for Azure Web App
- .github/workflows/deploy.yml - CI/CD deployment workflow

## Azure setup

1. Create an Azure Web App:
   - `az webapp create --resource-group <resource-group> --plan <app-service-plan> --name <app-name> --runtime "PYTHON|3.11"`
2. Create a service principal and store its credentials as a GitHub secret named `AZURE_CREDENTIALS`.
3. In GitHub repository variables, create:
   - `AZURE_WEBAPP_NAME`
   - `AZURE_RESOURCE_GROUP`

## GitHub Actions

The workflow runs on pushes to `main` and can also be triggered manually.

## Local run

```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
python app.py
```
