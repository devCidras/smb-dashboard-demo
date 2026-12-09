<h1 align="center">📊 SMB Sales, Stock & Orders Dashboard</h1>

<p align="center">
  A lightweight, self-hosted dashboard that shows a small business<br>
  how it's doing (revenue, best sellers, stuck orders, low stock) on one page.
</p>

<p align="center">
  <a href="https://smb-dashboard-demo.onrender.com/"><b>🚀 Live demo</b></a> ·
  <a href="#run-it-yourself">Run it yourself</a> ·
  <a href="#how-its-built">How it's built</a>
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white">
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white">
  <img alt="Chart.js" src="https://img.shields.io/badge/Chart.js-FF6384?logo=chartdotjs&logoColor=white">
  <img alt="pytest" src="https://img.shields.io/badge/pytest-9%20tests-0A9EDC?logo=pytest&logoColor=white">
</p>

<p align="center">
  <img src="sample-output/dashboard-screenshot.png" width="860" alt="Dashboard with KPI cards, revenue trend, top products and stock alerts">
</p>

> [!NOTE]
> The live demo runs on a free tier and sleeps after inactivity, so the first load can take 30–50 seconds.

## The problem

A small business (in this demo, a furniture and electronics store) has its sales, stock and orders in a database or spreadsheet, but the owner has no single place to see how things are going: the revenue trend, which products sell, which orders are stuck, what's about to run out. So someone builds a pivot table by hand, or the owner asks "how's this month looking?" and waits.

## The solution

A web dashboard that reads directly from the business's own database and shows, on one page:

| | |
|---|---|
| 💶 **KPI cards** | Revenue, number of orders, units sold, average order value, and a live count of products needing reorder |
| 📈 **Monthly revenue trend** | Is the business growing or shrinking? |
| 🏆 **Top 5 products** | By revenue: what actually drives the numbers |
| 🚚 **Orders by status** | Delivered, shipped, pending and cancelled at a glance |
| 🗺️ **Revenue by region** | Where the money comes from |
| ⚠️ **Stock alerts** | Every product at or below its reorder level, flagged before it becomes a stockout |

Revenue only counts **delivered and shipped** orders. Pending and cancelled orders are left out of the realized-revenue figures, which is the rule a real business owner actually wants.

## How it's built

```
seed_data.py  →  data/dashboard.db (SQLite)
                       ↓
                  app/db.py    SQL queries: revenue, stock, orders
                       ↓
                  app/main.py  FastAPI: renders the page + a small JSON API
                       ↓
              app/templates/dashboard.html + Chart.js (charts, in the browser)
```

- **`app/db.py`**: all the reporting logic is plain SQL against SQLite. Porting to MySQL or Postgres is a small, contained change (swap the connection layer and the one SQLite-specific `strftime` call used for monthly grouping), not a rewrite.
- **`app/main.py`**: FastAPI serves the page and also exposes the same data as JSON, in case it needs to feed another tool later:

  | Endpoint | Returns |
  |---|---|
  | `/api/summary` | KPI totals |
  | `/api/monthly-revenue` | Revenue per month |
  | `/api/top-products` | Top 5 products by revenue |
  | `/api/stock-alerts` | Products at or below reorder level |

- **No client-side framework**: server-rendered HTML plus Chart.js from a CDN, so it's fast, simple to host and easy for another developer to maintain.

## Run it yourself

```bash
python -m venv .venv
.venv\Scripts\activate        # or: source .venv/bin/activate
pip install -r requirements.txt

python seed_data.py                        # optional: creates data/dashboard.db with demo data
uvicorn app.main:app --reload --port 8000
```

Then open <http://127.0.0.1:8000/>.

The app seeds the database on startup if `data/dashboard.db` doesn't exist yet, so running `seed_data.py` by hand is optional. That's also what lets it run on a host with an ephemeral disk without a manual setup step.

### Deploying (e.g. Render free tier)

The repository includes a [`render.yaml`](render.yaml) blueprint. To set it up by hand:

| | |
|---|---|
| Build command | `pip install -r requirements.txt` |
| Start command | `uvicorn app.main:app --host 0.0.0.0 --port $PORT` |

No environment variables or database setup needed.

## Tests

```bash
pytest
```

9 tests covering the SQL query layer (revenue, stock, status and region aggregation against a seeded in-memory database) and the HTTP layer (page renders, JSON endpoints, and dashboard data being safely escaped before it's embedded in the page).

## Adaptable to your data

This demo runs on synthetic data. For real use it connects to your existing database (MySQL, Postgres, or an Excel/CSV export processed on a schedule), and the KPIs, charts and alert thresholds are built around what you actually need to see: customer segments, delivery times, margin by product, multi-store comparisons, a scheduled email digest, login-protected access, and so on.

---

<p align="center">
  <sub>Built by <a href="https://github.com/devCidras">Gonçalo Cidras</a> · Python · FastAPI · SQLite · Jinja2 · Chart.js</sub>
</p>
