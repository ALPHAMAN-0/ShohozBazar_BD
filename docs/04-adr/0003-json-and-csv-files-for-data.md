---
status: accepted
date: 2026-10-30
decision-makers: project maintainers
---

# Store data in JSON and CSV files

## Context and Problem Statement

The app runs on one computer and holds a few hundred price rows (the sample data has about 260 records). The README says the data files are plain text that can be read and edited. The course asks for persistent data through files (`plan.md`, section 18). How should the prices, accounts, baskets and settings be stored?

## Decision Drivers

* No database to install or run
* Data that a person can read and copy
* Rules for missing, corrupt and malformed files (`plan.md`, section 8)

## Considered Options

* Five JSON and CSV files in the `data/` folder
* SQLite through the standard `sqlite3` module
* A database server (for example PostgreSQL)

## Decision Outcome

Chosen option: "Five JSON and CSV files in the `data/` folder", because there is no database to install or configure, the files can be opened in a text editor, and a copy of the folder is a backup. All data lives in `data/products.json`, `data/price_records.csv`, `data/users.json`, `data/baskets.json` and `data/settings.json`. The class `Storage` in `storage.py` is the code that reads and writes them.

### Consequences

* Good, because no database is needed, and the files can be opened in a text editor.
* Good, because copying the folder backs up all the data.
* Bad, because every change rewrites whole files. `BazarManager.save_all` in `manager.py` writes all five.
* Bad, because there is no file locking. Two running copies of the app can overwrite each other's changes.

### Confirmation

`storage.py` is the only module that opens the five data files, and the five files are tracked in `data/` in the repository.

## Pros and Cons of the Options

### SQLite through the standard `sqlite3` module

* Good, because it gives queries, transactions and partial updates instead of whole-file rewrites.
* Bad, because the data is not readable as plain text, and a schema must be kept in step with the code.
* Neutral, because the course plan asks for plain files and file handling (`plan.md`, sections 8 and 18) (inferred as the reason it was not chosen).

### A database server (for example PostgreSQL)

* Good, because several devices could share one copy.
* Bad, because a server has to run and be kept up.
* Neutral, because the online multi-device version is future work (`plan.md`, section 19).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `storage.py`, `manager.py`, `data/`, `README.md`, `plan.md`. The original reasoning was not recorded; points marked (inferred) are reconstructed. The earliest evidence is the project plan, added on 2026-10-30.

Risk: lost updates if two copies of the app write the same `data/` folder. Each file is still replaced safely, so no file is half-written, but the last writer wins. See [ADR-0007](0007-save-data-files-by-replacing-them.md).
