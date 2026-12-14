# ⚽ Football Club Squad & Finance Manager

A web-based application for managing football clubs, squads, player
contracts, transfers, sponsorships, and financial records using a
relational database.

This project was developed for a **Database Management course**. It
combines **Microsoft SQL Server** with a **Python/Django web interface**.

## Project Objective

Managing player, contract, and financial information across separate
files can make it difficult to keep club records consistent and
up to date.

This project brings these records together in a relational database.
Users can select a club and season, view and manage records, and access
reports through a web interface.

## Technologies

| Technology | Purpose |
|---|---|
| Microsoft SQL Server | Relational database |
| T-SQL | Tables, constraints, queries, views, and triggers |
| Python | Application programming language |
| Django | Web framework and database operations |
| HTML, CSS, and JavaScript | User interface |
| Microsoft ODBC Driver | Connection between Django and SQL Server |

## Database Schema

The project contains eight core domain tables:

| Table | Description | Rows |
|---|---|---:|
| `Clubs` | Club name, city, founding year, and budget | 18 |
| `Players` | Player identity, club, position, and market value | 517 |
| `Contracts` | Player contracts, dates, and salaries | 517 |
| `TechnicalStaff` | Club technical staff records | 18 |
| `Stadiums` | Stadium names, cities, and capacities | 18 |
| `Sponsorships` | Sponsorship agreements and amounts | 55 |
| `Transfers` | Player transfer records | 154 |
| `FinancialTransactions` | Club income and expense records | 216 |
| **Total** | | **1,513** |

These counts describe the **20 November 2026 data snapshot** included
in the repository. Row counts in a running database may change as
records are added or removed.

The application also uses additional Django authentication, session,
and helper tables. A separate `DatabaseChangeLog` table stores
database-level audit records.

## Entity–Relationship Diagram

![Club Squad and Finance Management E-R Diagram](docs/club-er-diagram.svg)

The diagram shows the eight core domain tables and their relationships.

## Main Relationships

| Relationship | Description |
|---|---|
| `Clubs` → `Players` | One club can have many players. |
| `Players` → `Contracts` | One player can have multiple contract records. |
| `Clubs` → `Contracts` | One club can have many player contracts. |
| `Clubs` → `TechnicalStaff` | One club can have multiple technical staff records. |
| `Clubs` → `Stadiums` | One club can have at most one stadium record. |
| `Clubs` → `Sponsorships` | One club can have multiple sponsorship agreements. |
| `Clubs` → `FinancialTransactions` | One club can have many income and expense records. |
| `Players` → `Transfers` | One player can have multiple transfer records. |
| `Clubs` → `Transfers` | Transfer records refer to source and destination clubs. |

When a transfer's source club is not registered in the system, its name
can be stored as text.

## Database Features

The database includes:

- **Primary keys** for the core tables.
- **Foreign keys** connecting related records.
- **Unique constraints** for selected fields.
- **Default values** for selected fields.
- SQL queries and **views** for reporting.
- **Triggers** for tracking contract and sponsorship changes.
- Application-level validation for selected business rules.

### Reporting Views

| View | Description |
|---|---|
| `vw_ClubFinancialSummary` | Recorded income, expenses, and net movement by club and season |
| `vw_ClubSquadSummary` | Player count, goalkeeper count, total market value, and average age by club |
| `vw_ContractAlerts` | Active-marked contracts that have expired or are approaching their end date |

### Database Audit Triggers

| Trigger | Description |
|---|---|
| `trg_Contracts_Audit` | Tracks inserts, updates, and deletes on contract records. |
| `trg_Sponsorships_Audit` | Tracks inserts, updates, and deletes on sponsorship records. |

The triggers write changes to the `DatabaseChangeLog` table. This
database-level log is separate from the application's own change history.

## Application Features

- Club and season selection.
- Club dashboard and summary information.
- Player, contract, staff, stadium, and sponsorship management.
- Financial income and expense records.
- Search, sorting, and pagination.
- CSV export for record lists.
- Player detail pages.
- Contract renewal workflows.
- Permanent transfer workflows between registered clubs.
- Cancellation of application-managed transfers when the required
  conditions are met.
- Season squad selection and basic eligibility checks.
- Database reports and audit-history screens.
- User roles and club-scoped access.

The squad eligibility screen provides a **preliminary check**. Missing
eligibility information and estimated classifications do not replace
official federation verification.

## Data Sources

Squad information was compiled using Transfermarkt screenshots. Sources
used for the contract end dates of players at the four major clubs are
listed in the following document:

- [Contract sources](docs/contract-sources.md)
- [Database snapshot and verification notes](docs/database-update-2026-11-20.md)

Source coverage varies across financial and contract fields. The dataset
should not be treated as an official financial or accounting registry.

## Project Structure

```text
.
├── clubs/
│   ├── management/          # Django management commands
│   ├── migrations/          # Django migration files
│   ├── static/              # CSS and JavaScript files
│   ├── templates/           # HTML templates
│   ├── forms.py             # Forms and validation rules
│   ├── models.py            # Database models
│   ├── services.py          # Application workflows
│   ├── tests.py             # Application tests
│   ├── urls.py              # Application routes
│   └── views.py             # Page and request handling
├── config/
│   ├── settings.example.py  # Example Django settings
│   ├── urls.py              # Main URL configuration
│   └── wsgi.py
├── database/
│   ├── 01_create_database.sql
│   ├── 02_create_tables.sql
│   ├── 03_sample_data.sql
│   ├── 04_constraints.sql
│   ├── 05_queries.sql
│   ├── 06_views.sql
│   ├── 07_triggers.sql
│   ├── 08_verify_features.sql
│   └── tables/              # Alternative individual table scripts
├── docs/
│   ├── club-er-diagram.svg
│   ├── contract-sources.md
│   ├── database-features.md
│   └── database-update-2026-11-20.md
├── manage.py
├── requirements.txt
└── README.md
```

## Installation

### Requirements

- Python 3.12 or newer.
- Microsoft SQL Server.
- SQL Server Management Studio or another tool capable of running the
  supplied SQL scripts.
- Microsoft ODBC Driver 17 or 18 for SQL Server.
- Permission to create a database and its tables.

### 1. Clone the Repository

```powershell
git clone https://github.com/bayazitm/fc-squad-and-finance-manager.git
cd fc-squad-and-finance-manager
```

### 2. Set Up the Database

For a **new database installation**, execute the following scripts in
order:

| Order | File | Purpose |
|---:|---|---|
| 1 | `database/01_create_database.sql` | Creates the database. |
| 2 | `database/02_create_tables.sql` | Creates the eight core tables. |
| 3 | `database/03_sample_data.sql` | Loads the data snapshot. |
| 4 | `database/04_constraints.sql` | Adds foreign keys, unique rules, and defaults. |
| 5 | `database/05_queries.sql` | Runs optional example queries. |
| 6 | `database/06_views.sql` | Creates the reporting views. |
| 7 | `database/07_triggers.sql` | Creates the audit table and triggers. |
| 8 | `database/08_verify_features.sql` | Runs optional database feature checks. |

Check each step for errors before continuing.

The individual scripts in `database/tables/` are an alternative to
`02_create_tables.sql`. Do not run both options.

The database scripts are not intended to be repeatedly executed on an
existing populated database. Do not reload the sample data into a
database that already contains the project records.

### 3. Create a Python Environment

Run the following commands in PowerShell from the project directory:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

### 4. Configure Django

For a first-time installation, copy the example settings file:

```powershell
Copy-Item config/settings.example.py config/settings.py
```

Edit `config/settings.py` to match your SQL Server host and ODBC driver.

The example settings use `localhost`, Windows Authentication, and
ODBC Driver 17 by default.

If you already have a working installation, do not overwrite your
existing `config/settings.py`.

### 5. Run the Application

```powershell
.\.venv\Scripts\python.exe manage.py check
.\.venv\Scripts\python.exe manage.py migrate
.\.venv\Scripts\python.exe manage.py runserver
```

Open the following address in your browser:

```text
http://127.0.0.1:8000/
```

Django migrations create the authentication, session, and application
helper tables. The eight core domain tables are created using the SQL
scripts.

### Local Demo and User Login

Local demo mode is enabled in the example settings. It is intended for
password-free access over a loopback connection with `DEBUG=True`.

To use normal login, set `TOUCHLINE_LOCAL_DEMO` to `False` in
`config/settings.py`. Then create the role groups and an administrator
account:

```powershell
.\.venv\Scripts\python.exe manage.py setup_roles
.\.venv\Scripts\python.exe manage.py createsuperuser
```

## Usage

1. Start the application and open it in your browser.
2. Select a club and season.
3. Open players, contracts, transfers, or another section from the menu.
4. Use search and filters to find records.
5. Add or edit records if your account has permission.
6. Open the reports screen to view database reports.
7. Open database history to inspect changes recorded by the triggers.

The relevant SQL view and trigger scripts must be applied before using
the database reports and database-history screens.

## Financial Data

Financial screens use the recorded movements in
`FinancialTransactions`. A contract, transfer, or sponsorship amount
does not automatically represent a completed payment.

The core tables do not include a currency field for each monetary
record. Values in different or unspecified currencies should not be
combined.

## Tests and Verification

Django application tests are located in `clubs/tests.py`. An optional
SQL script is also provided for checking the database features:

```text
database/08_verify_features.sql
```

Before using or demonstrating the project, verify the installation and
main workflows against the SQL Server environment being used.

For more details, see:

- [Database features and verification](docs/database-features.md)

## Author

**Mustafa Emin Bayazıt**

[GitHub: @bayazitm](https://github.com/bayazitm)
