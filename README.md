# smd-app

Personal finance ledger for the command line: balances, spending and monthly reports from a CSV file.

## Run it

    uv run ledger balance
    uv run ledger spending

## Run it with Docker

1. Copy `.env.example` to `.env` and choose your own password:

       cp .env.example .env

2. Start the database, the API and the web page:

       docker compose up --build

3. Open the page at http://localhost:8080. The API is at http://localhost:8000/api.

4. Load the CSV file into PostgreSQL (use the password from `.env`):

       DATABASE_URL=postgresql://ledger:<password>@localhost:5432/ledger uv run ledger import

Stop everything with `docker compose down`. The data stays in the volume `pgdata`; `docker compose down -v` deletes it.

## Roadmap

- Monthly report of income and spending
- A database instead of a CSV file
- A web API and a dashboard

## Author

Pedro Dreyer (PedroJDre)
