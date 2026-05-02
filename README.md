# Warehouse Optimization System

A demo warehouse operations app with a FastAPI backend, MongoDB storage, and a React dashboard for inventory, orders, picking routes, alerts, analytics, and layout optimization.

## Prerequisites

- Python 3.10+
- Node.js 18+
- MongoDB running locally on `mongodb://localhost:27017`

## Backend

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
python -m uvicorn backend.server:app --reload --app-dir ..
```

The API will run at `http://localhost:8000`. On startup it seeds demo inventory, orders, and alerts if the database is empty.

Useful backend environment variables:

```text
MONGO_URL=mongodb://localhost:27017
DB_NAME=warehouse
CORS_ORIGINS=http://localhost:3000
ALLOW_FORCE_SEED=false
```

## Frontend

Open a second terminal:

```powershell
cd frontend
npm install
Copy-Item .env.example .env
npm start
```

The app will run at `http://localhost:3000`. If `REACT_APP_BACKEND_URL` is not set, the frontend defaults to `http://localhost:8000`.

## Tests

The backend tests are API-level tests and require a running backend:

```powershell
$env:REACT_APP_BACKEND_URL="http://localhost:8000"
python -m pytest backend\tests
```

The frontend production build can be checked with:

```powershell
cd frontend
npm run build
```

## Demo Login

Use any display name and one of these roles:

- `Admin`
- `Manager`
- `Staff`

`Staff` can access operational pages but cannot access analytics or edit inventory.
