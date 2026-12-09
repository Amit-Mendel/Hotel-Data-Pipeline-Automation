# Hotel Reservations Pipeline & QA Automation

A project that combines data and QA. It loads about 36,000 hotel reservations from CSV into SQL Server. Then a Selenium bot checks the prices on a demo hotel booking site and compares them with the prices in the data. I analyzed the results and the reservation trends in Tableau.

**Stack:** Python, Pandas, SQLAlchemy, SQL Server, Selenium, Tableau

## How it works

`ReservationToSQL.py` reads the CSV file and loads it into a `reservations` table in SQL Server.

`HotelAutomation.py` calculates the average price for each room type from the database. Then it opens Chrome, logs into the [Adactin](https://adactinhotelapp.com/) demo site and runs a search for each room type. It compares the site price with the price from the data and saves the report to the `QA_Audit_Results` table. If a search fails, the bot logs it and moves on to the next one.

The Tableau dashboard is in `Book1.twbx`.

## Running it

You need Python, SQL Server (with ODBC Driver 17) and Chrome.

```bash
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and change `DB_SERVER` to the name of your SQL Server. The file already includes a test account for the Adactin site. If it has expired, you can register a new account on the site for free.

```bash
python ReservationToSQL.py
python HotelAutomation.py
```
