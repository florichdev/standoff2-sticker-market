# Standoff 2 Sticker Marketplace

[![CI](https://github.com/florichdev/standoff2-sticker-market/actions/workflows/ci.yml/badge.svg)](https://github.com/florichdev/standoff2-sticker-market/actions/workflows/ci.yml)

A Telegram P2P marketplace for Standoff 2 stickers. Sellers publish listings, buyers search the catalog and both parties can chat through the bot without sharing Telegram usernames.

## Demo

![Administration dashboard with fictional data](docs/demo/dashboard.png)

The dashboard uses the project's HTML template with synthetic counts. The menu below is a layout mockup based on the bot's Russian button labels, not a live Telegram session.

![Bot menu mockup](docs/demo/menu.png)

## Listing workflow

```mermaid
flowchart LR
    Seller -->|Creates| Listing
    Admin -->|Moderates| Listing
    Buyer -->|Searches| Catalog
    Listing --> Catalog
    Catalog -->|Contact seller| Chat[Anonymous relay]
    Chat --> Seller
```

The administration panel lets moderators inspect listings and active deals, manage bans and review activity. Telegram Stars are used for listing promotions. Scheduled jobs handle expired listings and channel updates.

## Architecture

The bot, dashboard and business logic live in separate modules.

```
standoff2-sticker-market/
├── alembic/                 # Async database schema migrations
├── src/
│   ├── config.py            # Strictly-typed Pydantic settings & validation
│   ├── data/                # In-memory game weapon and skin catalog verification
│   ├── database/            # Async SQLAlchemy engine, scoped sessions & ORM models
│   ├── handlers/            # Aiogram routers (start, catalog, market, deals, admin)
│   ├── keyboards/           # Dynamic inline & reply keyboards with pagination
│   ├── middlewares/         # Database session lifecycle & error-boundary middleware
│   ├── services/            # Business domain services (deals, notifications, scheduler)
│   ├── states/              # Aiogram FSM (Finite State Machine) states
│   ├── utils/               # Text formatters, Telegram Stars invoice helpers
│   └── web/                 # FastAPI dashboard, admin auth, API endpoints
└── tests/                   # Pytest test suite (system, resilience, referral logic)
```

The aiogram bot handles conversations. The FastAPI dashboard provides moderation tools. PostgreSQL stores application data, with SQLAlchemy for data access and Alembic for migrations.

## 🛠 Tech Stack

* **Language:** Python 3.12
* **Bot Framework:** `aiogram 3.x`
* **Web & API Framework:** `FastAPI`, `Uvicorn`, `Jinja2`
* **Database & ORM:** `PostgreSQL`, `SQLAlchemy 2.0`, `asyncpg`, `Alembic`
* **Validation & Settings:** `Pydantic V2`, `pydantic-settings`
* **Task Scheduling:** `APScheduler`
* **Testing:** `pytest`, `pytest-asyncio`, `httpx`, `starlette.testclient`


## ⚙️ Quick Start

### 1. Clone Repository & Setup Virtual Environment
```bash
git clone https://github.com/florichdev/standoff2-sticker-market.git
cd standoff2-sticker-market

python -m venv .venv
# Linux / macOS
source .venv/bin/activate
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

### 2. Install Dependencies
```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### 3. Configure Environment Variables
Copy `.env.example` to `.env` and fill in your values:
```bash
cp .env.example .env
```

Use a dedicated development bot and PostgreSQL database. Keep local configuration out of version control.

### 4. Run Database Migrations
```bash
alembic upgrade head
```

### 5. Launch the Platform
```bash
# Start bot and FastAPI dashboard simultaneously
python -m src.main
```

## Tests

```bash
python -m pytest -v tests/
```

The suite covers referral logic, deal states and recovery scenarios.

## License

[MIT](LICENSE)
