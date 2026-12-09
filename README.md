# smd-app

Personal finance ledger for the command line: balances, spending and monthly reports from a CSV file.

## Run it

    uv run ledger balance
    uv run ledger spending

## Run it with Docker

1. Copy the example settings and choose a password of your own (letters and numbers only) in `.env`:

       cp .env.example .env

2. Build and start the API, PostgreSQL and the page:

       docker compose up --build

   - The page: http://localhost:8080
   - The API: http://localhost:8000/api (documentation at http://localhost:8000/docs)

3. The database starts empty. To load the CSV file, run the import on your laptop against PostgreSQL, with the password of `.env`:

       DATABASE_URL=postgresql+psycopg://ledger:<password>@localhost:5432/ledger uv run ledger import

`docker compose down` stops the application and keeps the data in the volume `pgdata`; `docker compose down -v` deletes it.

## Roadmap

- Monthly report of income and spending
- A database instead of a CSV file
- A web API and a dashboard

## Author

@JavIregui
