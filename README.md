# 🛒 Price Tracker

An automated e-commerce price tracking system. It scrapes product prices on a daily schedule, stores price history in MongoDB, detects significant price drops, emails alerts, and shows everything in an interactive Streamlit dashboard.

**Tech stack:** Python · BeautifulSoup · Requests · MongoDB (Atlas) · Pandas · Streamlit · Plotly · APScheduler · Docker · pytest

---

## ✨ Features

- **Web scraping** of two sources:
  - [Books to Scrape](https://books.toscrape.com): HTML scraping with BeautifulSoup across catalogue pages
  - [Fake Store API](https://fakestoreapi.com): JSON product data over REST
- **Polite, resilient scraping**: a shared base scraper with a rate limiter (random delay between requests), automatic retries, and rotating user agents
- **Data cleaning**: normalizes price strings, availability, and product fields before saving
- **Price history in MongoDB**: products are upserted, and every run stores a price snapshot tagged with a job ID
- **Price-drop detection**: compares each product's latest price with its previous snapshot and flags drops above a configurable threshold (default 10%)
- **Email alerts**: sends HTML price-drop emails through Gmail SMTP
- **Daily scheduler**: APScheduler runs the full scrape → analyze → alert pipeline every day at 8:00 AM UTC
- **Interactive dashboard** with four pages:
  - 📊 **Overview**: key metrics and recent activity
  - 📦 **Catalog**: browse and filter tracked products
  - 📈 **Trends**: price history charts per product
  - 🔥 **Deals**: biggest recent price drops
- **Docker & Railway ready** for deployment

---

## 🏗️ Architecture

```
          ┌──────────────────┐
          │  APScheduler     │  daily @ 08:00 UTC
          └────────┬─────────┘
                   ▼
┌───────────────────────────────────┐
│ Scrapers (books, fakestore)       │  rate limiter · retry · user agents
└────────────────┬──────────────────┘
                 ▼
┌───────────────────────────────────┐
│ Processing: cleaner → analyzer    │  price-drop detection
└────────────────┬──────────────────┘
                 ▼
┌───────────────────────────────────┐       ┌──────────────────┐
│ MongoDB: products · price_history │──────▶│ Streamlit        │
│          alerts                   │       │ dashboard        │
└────────────────┬──────────────────┘       └──────────────────┘
                 ▼
        📧 Email alerts (Gmail SMTP)
```

---

## 📁 Project Structure

```
price-tracker/
├── alerts/              # Email alert sender + HTML template
├── dashboard/           # Streamlit app (views, pages, charts, filters)
├── database/            # MongoDB connection, document models, repositories
├── processing/          # Cleaning, price analysis, alert engine
├── scheduler/           # Scrape job + daily APScheduler runner
├── scrapers/            # Base scraper, site scrapers, middleware
├── scripts/             # Seed data, simulate price history, test alerts
├── tests/               # pytest suite (scrapers, processing, database)
├── Dockerfile
├── docker-compose.yml   # dashboard + scheduler services
├── railway.toml         # Railway deployment config
└── requirements.txt
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.11+
- A MongoDB database (a free [MongoDB Atlas](https://www.mongodb.com/atlas) cluster works)
- A Gmail account with an [App Password](https://support.google.com/accounts/answer/185833) (only needed for email alerts)

### 1. Clone and install

```bash
git clone https://github.com/mythiliarumugm-boop/price-tracker.git
cd price-tracker
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Configure environment variables

```bash
cp .env.example .env
```

Then edit `.env`:

| Variable | Description |
|---|---|
| `MONGODB_URI` | MongoDB connection string |
| `DB_NAME` | Database name (default `price_tracker`) |
| `EMAIL_SENDER` | Gmail address that sends alerts |
| `EMAIL_PASSWORD` | Gmail App Password |
| `EMAIL_RECEIVER` | Address that receives alerts |
| `SCRAPE_DELAY_MIN` / `SCRAPE_DELAY_MAX` | Random delay range between requests (seconds) |
| `PRICE_DROP_THRESHOLD` | Minimum drop (%) that triggers an alert |
| `ENV` | `development` or `production` |

### 3. Load data

```bash
python scripts/seed_data.py        # run an initial scrape and fill MongoDB
python scripts/simulate_prices.py  # optional: generate 30 days of price history for charts
```

### 4. Run the dashboard

```bash
streamlit run dashboard/app.py
```

Open http://localhost:8501.

### 5. Run the scheduler

```bash
python scheduler/runner.py
```

This runs the full pipeline every day at 8:00 AM UTC. To run one job right away:

```bash
python -c "from scheduler.jobs import run_scrape_job; run_scrape_job()"
```

---

## 🐳 Docker

```bash
docker compose up --build
```

This starts two services, the **dashboard** (port 8501) and the **scheduler**, both reading settings from your `.env`.

---

## 🧪 Testing

```bash
pytest --cov=. --cov-report=term-missing
```

The tests use `mongomock` and `responses`, so they don't need a real database or network connection.

To check email delivery:

```bash
python scripts/test_alert.py
```

---

## 🗄️ Data Model

| Collection | Contents |
|---|---|
| `products` | One document per product: title, source, URL, image, current price, availability |
| `price_history` | A price snapshot per product per scrape job |
| `alerts` | Price-drop events (price before/after, drop %) |

---

## 🛣️ Roadmap

- [ ] Add more real retail sources
- [ ] Per-user watchlists and custom alert thresholds
- [ ] Price prediction with a simple time-series model
- [ ] CI pipeline with GitHub Actions

---

## 📄 License

MIT. See [LICENSE](LICENSE).

## 🙏 Acknowledgments

Originally based on [Narahari2364/price-tracker](https://github.com/Narahari2364/price-tracker).
