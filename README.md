# OrderFlow

OrderFlow is a small order-integration console with a responsive browser UI, a FastAPI backend, a SQLite order database, and a background order worker.

## What it does

- Loads a live product catalog from DummyJSON over HTTPS.
- Validates and normalizes upstream JSON, with a five-second timeout and bounded response size.
- Accepts orders through a validated API and saves them to SQLite before acknowledging them.
- Processes orders asynchronously, checks live stock, and records completion or a visible failure.
- Re-queues orders left in progress if the application restarts.

The public demo catalog does not require credentials. The upstream URL is fixed by the server; request data cannot select a host or URL.

## Run locally

Python 3.10+ is recommended.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m uvicorn app.main:app --reload
```

Run each command separately from the project folder. These commands use the virtual environment directly, so activating it is optional.

Open <http://127.0.0.1:8000>. The database is created at `data/orders.db` on first run. Set `ORDER_DB_PATH` to use another database path.

The app needs outbound internet access to load products and process orders. If the external service is unavailable, the UI shows the error and the order workflow records a failure instead of reporting success.

## Troubleshooting

- If you prefer to activate the virtual environment, run `.\.venv\Scripts\Activate.ps1` by itself. If PowerShell blocks it, run `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process` as a separate command, then activate it. The prompt should show `(.venv)`.
- If the app says port 8000 is already in use, stop the other server with `Ctrl+C` in its terminal before starting this one.
- This app exposes `/api/products`, `/api/orders`, and `/api/summary`. Requests to `/api/v1/items`, `/api/v1/categories`, or `/api/v1/summary` are not made by this project's dashboard; they usually come from another or stale browser page. Open <http://127.0.0.1:8000> and hard-refresh it with `Ctrl+Shift+R`. The interactive API documentation at <http://127.0.0.1:8000/docs> lists the routes served by this app.

## API

- `GET /api/products` — live upstream catalog
- `POST /api/orders` — queue an order; JSON body: `{"product_id": 1, "quantity": 1}`
- `GET /api/orders` — recent persisted orders and workflow status
- `GET /api/summary` — order counts by status
- `GET /docs` — interactive API documentation

## Tests

```powershell
python -m unittest discover -s tests -v
```
