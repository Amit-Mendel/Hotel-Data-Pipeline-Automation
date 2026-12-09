# End-to-End Hotel Reservation Data Pipeline & QA Automation

An end-to-end project that combines **data engineering**, **QA automation** and **business intelligence**:

1. **Ingest:** load ~36K hotel reservations from CSV into Microsoft SQL Server.
2. **Audit:** a Selenium bot logs into a demo hotel booking site, searches each room type, and compares the live site price with the average price in SQL.
3. **Visualize:** results and reservation trends are explored in a Tableau dashboard.

## Tech Stack

| Area | Tools |
|---|---|
| Language | Python 3.12 |
| Data engineering | Pandas, SQLAlchemy, PyODBC |
| Database | Microsoft SQL Server (Express) |
| QA automation | Selenium WebDriver, webdriver-manager |
| BI | Tableau Desktop |
| Config & secrets | python-dotenv (`.env`, not committed) |

## Repository Structure

```text
├── ReservationToSQL.py     # DataBaseManager: connect, upload CSV, run queries, save results
├── HotelAutomation.py      # Selenium QA bot + main audit flow
├── HotelReservations.csv   # Raw reservations dataset
├── Book1.twbx              # Tableau packaged workbook
├── requirements.txt        # Python dependencies
├── .env.example            # Template for local configuration
└── .gitignore              # Keeps .env, caches and local files out of git
```

## How It Works

**`ReservationToSQL.py`** reads `HotelReservations.csv` and writes it to the `reservations` table (replacing it on each run).

**`HotelAutomation.py`**:
1. Reads the average price per room type from `reservations`.
2. Opens Chrome, logs into the [Adactin demo hotel app](https://adactinhotelapp.com/) and finds the available locations.
3. For each room type, searches a 1-night stay two days from today and reads the price per night.
4. Builds a report (SQL price, site price, variance) and saves it to the `QA_Audit_Results` table.

If a single search fails, the bot logs it and moves on. The browser is always closed at the end.

## Setup

**Prerequisites:** Python 3.12, SQL Server with [ODBC Driver 17](https://learn.microsoft.com/sql/connect/odbc/download-odbc-driver-for-sql-server), and Google Chrome.

```bash
git clone https://github.com/Amit-Mendel/Hotel-Data-Pipeline-Automation
cd Hotel-Data-Pipeline-Automation
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and set your SQL Server name:

```ini
DB_SERVER=YOUR_PC\SQLEXPRESS
DB_NAME=Hotel Project
```

`.env.example` already includes a shared test account for the Adactin demo site, so the bot runs as is. If the login fails, the account may have expired from inactivity: register a free account at [adactinhotelapp.com](https://adactinhotelapp.com/) and update `SITE_USER` / `SITE_PASS`.

The connection uses Windows authentication (`trusted_connection=yes`), so no DB password is needed.

## Run

```bash
python ReservationToSQL.py   # 1. load the CSV into SQL Server
python HotelAutomation.py    # 2. run the QA price audit
```

Then open `Book1.twbx` in Tableau to explore the data.
